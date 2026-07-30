---
name: gh-repo-metadata
description: GitHub リポジトリの description / topics / homepage を「エージェントが一覧から取捨選択するためのフロントマター」として整備する手順。「リポジトリの説明を整えたい」「topics を付けたい」「複数リポジトリのメタデータを一括更新したい」「AI にリポジトリを棚卸しさせたい」「どのリポジトリが○○に向いているか判定させたい」といった場面で使う。gh repo list での棚卸しから、規約に沿った値の決定、複数リポジトリへの一括反映までを扱う。
---

# リポジトリのメタデータを「フロントマター」として整える

## 何を解決するか

`gh repo list` でリポジトリ群をエージェントに見せたとき、**description が
空・古い・「何であるか」しか書いていない**と、エージェントは取捨選択できず
全部を実際に開いて読むしかなくなる。数十〜数百リポジトリあると成立しない。

これは skill の SKILL.md と同じ構造の問題で、同じ解き方ができる。

| SKILL.md | リポジトリ | 役割 |
|---|---|---|
| `name` | `name` / `nameWithOwner` | 識別 |
| **`description`** | **`description`** | **判断のトリガー。ここだけで取捨選択される** |
| （相当なし） | **`repositoryTopics`** | 機械的フィルタ（`--topic` で絞れる） |
| 本文 | `README.md` / `CLAUDE.md` | 選ばれた後に読む詳細 |
| `references/` | `ROADMAP.md` / `docs/adr/` 等 | さらに深い参照 |

**核心は `description`。** SKILL.md の description が効くのは「何であるか」
ではなく**「どういう時に使うか」**を書いているから。リポジトリも同じで、
「何のアプリか」だけでは人間向けの説明で終わる。エージェントに判断させたい
なら **状態と、受け入れられる作業の種類**を書く。

## ワークフロー

1. **棚卸し** — `gh repo list --json` で現状を出し、穴（description が空/古い、
   topics が `null`、homepage が空）を洗い出す
2. **規約に沿って値を決める** — [references/conventions.md](references/conventions.md)
3. **計画を作って検算する** — 適用前に文字数・topic 形式を機械的に検証する
4. **一括反映** — dry-run で差分を見てから適用する

棚卸しと一括反映の実コマンドは
[references/batch-update.md](references/batch-update.md)。

## 参照

- [references/field-reference.md](references/field-reference.md) —
  `gh repo list --json` の全フィールドを「設定できる / 観測値 / 閲覧者依存」に分類。
  **どれがフロントマターとして書けるのか**を確認したいとき
- [references/conventions.md](references/conventions.md) —
  description と topics に何を書くかの規約。文字数・形式の制約も
- [references/batch-update.md](references/batch-update.md) —
  棚卸し → 計画 → 検算 → 一括反映のレシピ

## 特に守ること

- **description / topics は外向きの情報**。public リポジトリなら誰でも見える。
  社内固有の用語、未公開の計画、顧客名を書かない。private でも、後で public に
  する可能性があるものは同じ基準で書く
- **既存の良い値を上書きしない。** 一括更新は「空の穴を埋める」と「明らかに
  古いものを直す」に限る。人が考えて書いた description を機械的に置き換えると
  情報が失われる。**必ず現状値を出力してから差分を確認する**
- **topics の全置換は `gh repo edit` ではできない。** `--add-topic` /
  `--remove-topic` しかないので、集合を丸ごと入れ替えるなら REST API の
  `PUT /repos/{owner}/{repo}/topics` を使う（詳細は batch-update.md）
- **投入前に文字数と形式を検算する。** description の上限超過や topic の形式
  違反は API エラーになる。一括実行の途中で落ちると中途半端に適用された
  状態が残るので、先に全件検証してから流す
- **アーカイブ済みリポジトリは対象から外す**（`isArchived` で除外）。編集
  できないか、できても意味がない
