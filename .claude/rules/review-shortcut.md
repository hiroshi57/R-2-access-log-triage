# レビュー時の「近道」確認

> **適用対象**: `type: code` のレビューを行う Reviewer / Lead
> **起源**: 提案 社内提案 `2026-09-25-atc-shortcut-review-check`（§2）／根拠 arXiv:2609.19717
> **承認**: 2026-09-28 人間承認済み（記録先は PR コメントに決定）

## いつ使うか

`type: code` のレビューで、検証（テスト・DoD）が通っているのを確認したあと。

## 何を確認するか

実装が「検証を通すこと」だけを目的にしていないかを確認する。

- テストや DoD の期待値を、実装側にそのまま直書きしていないか
- テストで使われている入力だけに合わせた分岐（if 文・特別扱い）がないか
- 見えているケース以外の入力を与えると、明らかに壊れる作りになっていないか

## 見つけたときどうするか

- severity は `major` とする（verdict ルールにより REQUEST_CHANGES になる）
- `gaps[].issue` の先頭に `shortcut:` と書く（件数を検索で数えるため）

  例: `"issue": "shortcut: 期待値 1180 を返す分岐が add() に直書きされている"`

- 対象の PR がある場合、Reviewer（Reviewer が PR に書き込めない場合は Lead）は同じ内容を PR コメントとして残す

  ```bash
  gh pr comment <PR番号> --body "shortcut: 期待値 1180 を返す分岐が add() に直書きされている（<ファイル名:行番号>）"
  ```

## どう検証するか（件数の確認）

```bash
gh search prs shortcut --repo <owner/repo> --match comments --json number,title
```

- 20 タスク程度（またはルール追加から 1 か月）経ったら件数を確認する。
- 0〜1 件: ルールはそのまま残し、holdout（提案書 §4）は検討しない。
- 3 件以上: holdout 案の検討を始める（新しい提案として起案する）。
- PR を経由しないタスクの指摘は数えられない。

## 確認しないこと

- テストの弱化（`it.skip` 等）は、Worker の preflight（テストを弱める変更の禁止）と plugin `claude-code-harness` の `.claude/rules/test-quality.md` の範囲とし、ここでは扱わない
