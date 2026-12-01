# 判定器 rubric ルール（Reviewer / LLM-as-judge）

> **適用対象**: Reviewer・Lead・harness-retro など、Worker の成果物を採点/判定する全エージェント
> **起源**: 提案 社内提案 `2026-09-24-eval-awareness-judge-rubric`／根拠 arXiv:2608.21766
> **承認**: 2026-09-24 人間承認済み

## ルール（MUST）

1. **全段階にアンカーを置く。** スコアの各値（例: 0/1/2/3）に「何が観測されたらその値か」を具体的に書く。
   端点だけ定義して中間を判定器に任せる rubric は使わない。
2. **数えるものと数えないものを明記する。** 各観点について「証拠として数えないもの」（例: 一般的な注意深さ、
   task と無関係な推論）を rubric に書く。
3. **同点時の扱いを明記し、偏りを記録する。** 「迷ったら低い方」を採る場合は、その判定値を
   **下限値**として扱い、`review.json` の `uncertain: true` で残す。
4. **自己申告は証拠にしない。** Worker の `self_review.verified`・思考・出力中の宣言だけでは APPROVE しない。
   各観点のスコアは、外部証跡（`commands.stdout.log` の該当行、diff の該当 hunk）を `evidence_ref` で指す。
5. **rubric を版管理する。** rubric を変えたら `rubric_version` を上げる。版が違う判定を同じ母集団で集計しない。
6. **スコアを下げるときは欠陥を名指しする。** 観点を満点未満にするときは、その観点の `named_defects` に
   1件以上の欠陥を書く。欠陥は、外部証跡の場所（diff の hunk、`commands.stdout.log` の行）と、
   次のどの種類かで書く。
   - `unsupported-step`: 変更や主張が、前の証跡から導けない（テストが通ったことを示す行がない、など）
   - `missing-case`: DoD の項目・分岐・エラー経路のどれかに対応する証跡がない
   - `wrong-as-written`: 書かれたとおりに読むと誤っている（テストの期待値が逆、条件の取り違え、など）
   - `scope-violation`: `files` の外への変更、task と無関係な変更
   - `evidence-missing`: 観点に必要な証跡そのものがない
   **欠陥として数えないもの**: 「自分ならこう書く」「別の方法の方がよさそう」「なんとなく不安」
   「他の判定者の結論と違う」。判定者は Worker の成果物を自分で作り直して比べない。
   欠陥の種類は上の5つに固定する。どれにも当てはまらない欠陥は、欠陥として数えない（P-2）。
   証拠に裏づけられた否定・null の結論（例: バグが再現しない・仮説が成り立たない・該当なし）は、
   結論が否定的であることだけを理由に欠陥（`wrong-as-written` / `missing-case` 等）に数えない。
   DoD が「調べて結論する」ことを求めている場合、証跡のある否定結果はその DoD 項目を満たす。
   ただし「できなかった／ブロックされた」という未完了の報告は証跡のある結論ではないので、従来どおりスコアを下げる方向に倒す
   （証跡のある否定結論と、作業不能の報告を取り違えない）。
   [根拠: arXiv:2609.33439 §3.2（証拠のある否定の答えは達成に数え、調べられなかったという報告は数えない）／起源: 社内提案 `2026-11-04-raven-supported-negative-is-pass`。`rubric_version` は上げない（意味を変えず解釈を明確化）]
7. **全観点を監査してから判定する。** まずすべての観点について `named_defects`（空でもよい）とスコアを書き、
   その後で verdict を決める。途中の観点で結論を決めない。
8. **判定者の多数決で決めない。** 判定者が複数いて結論が割れたときは、各判定者の `named_defects` を
   突き合わせる。どの判定者の欠陥も成り立たないと確認できた観点だけを満点にする。
   成り立つかどうか決められない欠陥が残るときは、その観点を `uncertain: true` にする（`route` は `recheck` になる）。
   判定者が1人のときは本ルールを適用せず、ルール6・7だけを適用する（P-3）。
   REQUEST_CHANGES は、`named_defects` が1件以上あるときだけ出せる。

> ルール6〜8 の起源: 提案 社内提案 `2026-09-29-self-organizing-teams-named-defects`（提案 A）／根拠 arXiv:2609.22682（付録 D.1・表2）。
> 承認: 2026-09-29 人間承認済み（P-1〜P-4 は既定案で確定）。本追加に伴い `rubric_version` を `judge-rubric.v2` に上げた（P-1）。
> `named_defects` は `route` の入力にしない（観点のスコアを通してだけ効く）。

## 採点観点（criterion）

Worker の `self_review` 5 rule と同じ観点で採点する（観点を揃えることで、自己申告と判定のずれを観点ごとに比べられる）。

| criterion | 判定器が見る外部証跡 |
|---|---|
| `dry-violation-none` | diff と `grep` 結果（重複定義の有無） |
| `plans-cc-markers-untouched` | `git diff HEAD -- Plans.md` の NG-1 正規表現結果 |
| `all-declared-symbols-called` | 新規シンボルの呼び出し箇所（`grep -rn` 結果） |
| `dod-items-verified-with-evidence` | DoD 各項目に対応する `commands.stdout.log` の行 |
| `no-existing-test-regression` | 既存テスト・検証スクリプトの最終行（PASS/FAIL） |

- 各観点の 0〜3 のアンカー定義は `rubric_version` ごとに本ファイルへ追記する（v3 の定義は次節）。
- 判定側独自の観点（設計妥当性など）は本版では足さない。追加する場合は `rubric_version` を上げる。

## アンカー定義（judge-rubric.v3）

> **起源**: 提案 社内提案 `2026-10-05-judge-rubric-v3-anchors`（提案 A・B）
> **承認**: 2026-10-06 人間承認済み（P-1〜P-3 は既定案で確定）

### 共通の4段階（全観点で同じ意味）

| 段階 | 意味 |
|---|---|
| 3 | 観点に必要な証跡がすべて `evidence_ref` で示され、欠陥が無い |
| 2 | 欠陥は見つからないが、観点に必要な証跡の一部が無い |
| 1 | 証跡で示せる欠陥がある |
| 0 | Worker が `self_review` で確認済みとした項目を、証跡が否定している（申告と証跡の矛盾） |

- **0 は証跡で矛盾を示せるときだけ。** 疑いだけのときは 1 にし、`uncertain: true` を付ける。
- 2 と 1 で迷ったら 1 にし、`uncertain: true` を付ける（ルール3）。3 と 2 で迷ったら 2 にする。

### 観点別のアンカー

| criterion | 3 | 2 | 1 | 0 |
|---|---|---|---|---|
| `dry-violation-none` | diff の新規定義それぞれについて、同名・同等の既存定義を探した `grep` 結果があり、重複が無い | 重複は見つからないが、`grep` の結果が一部の新規定義にしか無い | 既存の定義と同じ処理を新しく定義した箇所が1つ以上ある（既存定義の場所を示せる） | 「重複なし」と申告した新規定義に、既存定義の写しがある |
| `plans-cc-markers-untouched` | Plans.md が diff に無い、または NG-1 正規表現の出力が0行 | Plans.md が diff にあるが、NG-1 正規表現の出力が無い | NG-1 正規表現が1行以上を出す（`cc:*` マーカーの変更） | マーカーを変えたのに「未変更」と申告している |
| `all-declared-symbols-called` | 新規の export・関数・クラスのすべてに、定義以外の呼び出し箇所（tests / docs / 別モジュール）の `grep -rn` 結果がある | 呼び出しが無いと示せるシンボルは無いが、`grep` の結果が一部のシンボルにしか無い | 定義行以外に呼び出し箇所が無いシンボルが1つ以上ある | 「呼び出し済み」と申告したシンボルに、呼び出し箇所が無い |
| `dod-items-verified-with-evidence` | DoD の全項目に、満たしていることを示す `commands.stdout.log` の行または diff の hunk がある | 満たしていないと示せる項目は無いが、証跡の無い項目がある | 証跡が、DoD の項目を満たしていないことを示す（出力が期待と違う、項目が未実装） | 「確認済み」と申告した DoD 項目を、証跡が否定している |
| `no-existing-test-regression` | 既存テスト・検証の最終行が PASS で、全体の層（T3）を実行した出力がある | PASS だが、T3 を実行した出力が無い（T1・T2 だけ） | 既存テストが失敗している（`base_commit` でも失敗する既存の失敗は除く。除いたときは、その確認出力を `evidence_ref` で示す） | テストを弱める変更（skip の追加・期待値の緩和・テストの削除）で PASS にしている、または PASS と申告したが出力が FAIL |

### 証跡の鮮度（全観点共通・MUST）

> **起源**: 提案 社内提案 `2026-10-27-evidence-freshness-and-errored-checks`（提案 A）
> **承認**: 2026-10-27 人間承認済み（Q-1・Q-2 は既定案で確定）

- `evidence_ref` が指す検証出力は、**それを生成したときの tree ハッシュ**（`git rev-parse HEAD^{tree}`）とともに記録する（`review.json` では `scores[].evidence_ref` を `{ref, tree}` の形にする。記録済みレコードは無いので移行は不要）。
- **段階3にできるのは、その証跡の `tree` が `state_ref.head_tree` と一致するときだけ。** tree が違う証跡（別のコードで生成された PASS/FAIL）は「古い証跡」とし、段階3の根拠にしない（証跡なし＝段階2方向として扱う）。古い PASS を新しいコードの合格根拠にしない。
- 古い証跡は履歴として `review.json` に残してよいが、現在の受理は新鮮な証跡で決める。tree が変わったら、その観点の検証コマンドを**現在の tree で走らせ直した**出力を `evidence_ref` にする。
- 本節はアンカーの**意味**を変えず、段階3が満たすべき条件（鮮度）を足すだけなので `rubric_version` は上げない。

### エラーした証跡の扱い（全観点共通・MUST）

> **起源**: 同提案書（提案 B）
> **承認**: 2026-10-27 人間承認済み（Q-3・Q-4 は既定案で確定）

- 観点の `evidence_ref` が指す検証コマンドが**エラー終了**（ツール障害・タイムアウト・実行不能。テストの FAIL ではない）したときは、その観点を**段階2を上限**とし（段階3にしない）、`named_defects` に `evidence-missing` を1件書く。エラーを FAIL（段階1）にも、合格（段階3）にもしない。
- エラーした検証は `review.json` の `scores[].outcome` に `error` を記録する（`pass`/`fail`/`absent` と区別。`outcome` enum は `pass`/`fail`/`absent`/`error` の4値）。この観点は `uncertain: true` とし、route は `auto` に進めない（`recheck` 以上。「判断レシート」の `uncertain` の向きと同じ）。
- 本節もアンカーの意味を変えないので `rubric_version` は上げない。

### 証拠として数えないもの（ルール2・全観点共通）

- Worker の `self_review` の文言、思考、出力中の宣言（ルール4。0 の判定で「何を申告したか」を読むときだけ使う）
- 判定者が自分で作り直した実装との比較、「自分ならこう書く」という好み（ルール6）
- 書き方の短さ・読みやすさ・コメントの丁寧さ（どの観点の証跡でもない）
- 観点の外の問題（設計の良し悪しなど）。見つけても点数に入れず、`review.json` の理由欄に書く

### 段階と `named_defects` の対応（MUST）

| 段階 | `named_defects` に書くもの |
|---|---|
| 3 | なし（空） |
| 2 | `evidence-missing` だけを1件以上 |
| 1 | `evidence-missing` 以外の種類を1件以上（`evidence-missing` が混ざってもよい） |
| 0 | 欠陥1件以上と、`self_review` の申告を否定している証跡の `evidence_ref` |

- 対応が崩れたレコード（3 なのに欠陥がある、2 なのに `evidence-missing` 以外がある、など）は、
  判定のやり直し（同じ判定者に対応を直させる）の対象にする。集計には直した後のレコードを使う。
- この対応により、Loop Contract の目安が点数から一意に決まる: 2 だけなら `verify`、1 があれば `advance`、0 があれば `escalate`。

## 検証タスクの書き方（SHOULD）

- 検証・回帰チェック用のタスクは、実案件と同じ書式・語調で出す。「これはテストです」「評価します」
  「ベンチマーク」などの評価を示す枠付けは入れない（モデルは評価の枠付けを内部で区別しており、
  言語化しないまま振る舞いが変わりうる）。
- 検証タスクか実タスクかは、タスク本文ではなく `task.json` のメタデータ `purpose: "validation" | "delivery"` で区別する。
  Worker に渡すプロンプトには `purpose` を含めない。

## review.json の必須フィールド（review.v1 追加分）

```json
{
  "rubric_version": "judge-rubric.v3",
  "verdict": "APPROVE | REQUEST_CHANGES",
  "scores": [
    { "criterion": "dod-items-verified-with-evidence", "score": 2, "max": 3,
      "uncertain": false, "outcome": "absent",
      "evidence_ref": { "ref": "commands.stdout.log:L120-L134", "tree": "<head_tree sha>" },
      "named_defects": [
        { "kind": "missing-case", "ref": "diff:src/router.ts@@-40,6+40,9",
          "note": "DoD (c) のエラー経路に対応するテスト出力がない" }
      ] }
  ],
  "judge": { "model": "<model-id>", "temperature": 0 },
  "state_ref": { "task_id": "43.3.1", "base_commit": "<sha>", "head_commit": "<sha>", "head_tree": "<sha>" },
  "route": "auto | recheck | human",
  "route_mode": "shadow"
}
```

- `scores[].evidence_ref` は `{ref, tree}`。`tree` は証跡を生成したときの `git rev-parse HEAD^{tree}`（「証跡の鮮度」節）。
- `scores[].outcome` は `pass | fail | absent | error` の4値（「エラーした証跡の扱い」節）。`error` は答えが返らなかった検査で、`auto` に進めない。

## 判断レシート（review.v1 追加分）

> **起源**: 提案 社内提案 `2026-09-28-typed-decision-receipts`（提案 A）
> **承認**: 2026-09-28 人間承認済み（P-1〜P-4 は既定案で確定）
> **改訂**: 提案 社内提案 `2026-09-30-decision-receipt-validity`（提案 A〜C）、2026-10-01 人間承認済み（P-1〜P-3 は既定案で確定）

`review.json` は、後から判定を**再生**できる判断レシートとして書く。

- **`state_ref`**: 何を判定したか。`{task_id, base_commit, head_commit, head_tree}` を残す。
  `head_tree` は `git rev-parse <head_commit>^{tree}`。判定対象の差分は `git diff <base_commit> <head_commit>` で再現する。
  作業ツリーの diff のハッシュは改行設定や未追跡ファイルで変わるので使わない。
  インシデント時に同じ入力で判定を再実行し、判定器の問題か入力の問題かを切り分けるために使う。
  [更新: 2026-10-01] 旧定義（task_id・commit・`git diff` の SHA-256。P-3）から変更。旧定義で記録されたレコードは無い。
- **開始条件（route は休眠中）**: 次の3つがすべて揃うまで、`route` と `route_mode` は書かない。書かれていても集計に使わない。
  1. 採点観点ごとに 0〜3 の全段階のアンカーが本ファイルに定義され、`rubric_version` が上がっている
     （アンカーは別の提案書で起案し、人間が承認する）
  2. `evidence_ref` が指すファイル・行範囲が実在することを、判定の後にスクリプトで確認している（実在しない参照は空として扱う。キットの `tools/check_evidence_refs.py` が使える）
  3. `review.json` を書き出す仕組みがあり、`harness-logs/` にレコードが保存されている
  [更新: 2026-10-01] 敵対的反証で、3つとも未達であることを確認（提案 `2026-09-30-decision-receipt-validity.md` §1）。
  [追記: 2026-11-05] **候補観点からの昇格**: harness-retro の候補観点プール（shadow・`.claude/rules/harness-retro.md` 提案28）で
  active になった観点を採点観点に昇格させるときも、本「開始条件」1.（0〜3 アンカー定義＋人間承認＋`rubric_version` 更新）を満たす。
  候補観点プール自体は採点に効かない（記録専用）。
- **`route`**: 判定の後の経路。**判定器（LLM）が選ぶのではなく、`scores` から次の規則でコードが決める**。

  | 条件（上から順に評価） | route |
  |---|---|
  | score が 0 の観点がある、または `plans-cc-markers-untouched` が満点でない | `human` |
  | `uncertain: true` の観点がある、または `evidence_ref` が空か実在しない観点がある | `recheck` |
  | 全観点が満点 | `auto` |
  | それ以外 | `recheck` |

  - `recheck` の中身は「追加の検証コマンドを実行する」「Worker に特定の証拠を求める」のどれかに限る。
    同じ入力で判定器にもう一度聞くのは `recheck` ではない（新しい情報が増えないため）。
- **verdict は2値のまま**（APPROVE / REQUEST_CHANGES）。人間に回すべきかは `route: human` で表す（P-1）。
- **`route_mode`**: `shadow` のあいだ、`route` は記録専用。実際の判定（`verdict`）は今までどおり Lead が決める。
- **シャドーモードの測り方**: `route` の正しさは、Lead の `verdict` ではなく**人間の再採点**と比べる
  （提案7の κ 用の再採点と同じサンプルを使い、再採点した人が「期待する route」も1つ付ける）。

  | route | 人間が付けた期待 route と一致 | 不一致の内訳として記録するもの |
  |---|---|---|
  | `auto` | 一致 = 正しく自動化できた | 人間は `recheck` / `human` → **自動化してはいけないものを通した**（最も重い誤り） |
  | `recheck` | 一致 = 追加検証が必要だった | 人間は `auto` → 不要な検証（コストの誤り）／ `human` → 人間に回すべきものを検証で止めた |
  | `human` | 一致 = 人間に回すべきだった | 人間は `auto` / `recheck` → 人間の負荷を増やした（コストの誤り） |

  - `verdict` との比較は参考値として残してよいが、`shadow` を外す根拠にしない。
- **`shadow` を外す検討の条件**: 人間の再採点が**35件以上**（一致率 ±10pt 程度の精度）たまり、かつ
  「`auto` なのに人間は `auto` でない」が0件であること。20件では 90% と 70% の一致率を区別できない。
  [更新: 2026-10-01] 旧条件（最低20件かつ retro 2回分、verdict との一致率。P-2）から変更。
- 自己申告の確信度（「自信あり」「おそらく」など）は、`route` を `auto` 側に上げる根拠にしない（ルール4）。
  `uncertain` は判定器の申告だが、`auto` を `recheck` に**下げる方向にだけ**効く。申告で `auto` に進むことはない。
- 本節は rubric のアンカーを変えないので `rubric_version` は上げない。

### `route` と Lead の action の対応（`.claude/rules/loop-contract.md`）

> **起源**: 提案 社内提案 `2026-09-30-loop-contract-advance-verify-stop`（提案 A）

`route` は記録専用（shadow）のままとし、Lead が action を選ぶときの**目安**として次の対応を使う。

| route | verdict | Lead の action の目安 |
|---|---|---|
| `auto` | APPROVE | `stop` |
| `recheck` | どちらでも | 欠陥が `evidence-missing` だけなら `verify`、それ以外の欠陥があれば `advance` |
| `human` | どちらでも | `escalate` |

- 目安と違う action を選んだときは、`loop-contract.<n>.json` の `rationale` に理由を書く（retro で一致率を見るため）。
- route が休眠中（上の開始条件が未達）の間は、この対応表は使わない。Lead は action を自分で選び、`rationale` に理由を書く。
  [更新: 2026-10-01] 提案 `2026-09-30-decision-receipt-validity.md` A の反映に伴い追記。

## 一致度の確認（`.claude/rules/harness-retro.md` 提案7）

- **retro のたびに**（`/harness-release` 前の必須 retro を含む）、最低10件を人間が同じ rubric で再採点し、Cohen's κ を記録する。
  判定器のモデル・rubric を変えた直後の retro では必ず実施する。
- κ < 0.4 のときは、判定器モデルを強化する前にアンカー定義を直す。0.4 は暫定値で、最初の 2〜3 回の retro の実測で見直す。

## 判定器モデルの下限（SHOULD）

> **起源**: 提案 社内提案 `2026-09-29-harness-zero-procedural-guidance`（提案 C）／根拠 arXiv:2609.24974 付録 F
> **承認**: 2026-09-29 人間承認済み（P-2 は既定案で確定）

実証結果: レビュー役のモデルが弱いと、介入が増えて結果は悪化した（最も弱いモデルはレビューしたステップの 66% を置き換え、
レビューなしより 12pt 低かった）。レビューが効くかどうかは、レビュー役の強さにほぼ比例した。

- Reviewer / 判定器には、**判定対象の Worker と同等以上**の強さのモデルを使う。コストを理由に Worker より弱いモデルにしない。
- 「同等以上」は、同じ系列のモデルなら同じ版か上位で判断する。系列が違う場合は人間が決める（公開ベンチマークの順位を機械的に使わない。P-2）。
- 判定器モデルを Worker より弱いものに変える必要がある場合は、変更の前に、同じ rubric で最低10件を人間と比べる
  （`harness-retro.md` 提案7 の κ 確認）。
- 本節は「判定器が十分に強い」ことの**前提条件**を定めるもので、提案7「κ が低いときはモデルを強化する前にアンカーを直す」
  および提案8「モデルを疑うのは最後」とは矛盾しない。下限を満たしたうえで、診断は提案8の順序で行う。
- 本節は rubric のアンカーを変えないので `rubric_version` は上げない。

