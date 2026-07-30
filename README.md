# agent-skills-share

スキルを 1 本単位で人に渡すための公開リポジトリ。中身は
[agent-skills](https://github.com/ken-ty/agent-skills) の store から切り出したもの。

## 使い方（受け取った人向け）

渡された URL をそのまま `npx skills` に渡せば入る:

```bash
npx skills add https://github.com/ken-ty/agent-skills-share/tree/<ref>/<name>
```

`npx skills` を使っていなくても、URL を開けばそのまま読める。手で入れるなら
ディレクトリごと `.claude/skills/<name>/` にコピーすればよい（Claude Code の場合）。

## 置いてあるスキル

| スキル | 説明 |
| --- | --- |
| [gh-repo-metadata](./gh-repo-metadata) | GitHub リポジトリの description / topics / homepage を、エージェントが一覧から取捨選択できるフロントマターとして整える手順 |

一時共有（`share-*` ブランチ）はここには載せない。渡した相手だけが URL を知っている。

## ブランチの意味

| ブランチ | 意味 |
| --- | --- |
| `main` | ずっと公開しているスキルの置き場。`tree/main/<name>` で最新が取れる |
| `share-<name>-<id>` | 一時共有。履歴を持たない単発コミットで、予告なく削除される |

`share-*` ブランチは**消えることが前提**。必要なら手元に控えておくこと。
一度公開したものを消しても、既に取得された分は回収できない。

## 注意

各スキルディレクトリの `README.md` は共有時の自動生成物で、元の store には無い。
`SKILL.md` が本体。

<!-- managed by `agent-skills share` (do not edit) -->

| スキル | 説明 |
| --- | --- |
| [gh-repo-metadata](./gh-repo-metadata) | GitHub リポジトリの description / topics / homepage を「エージェントが一覧から取捨選択するためのフロントマター」として整備する手順。「リポジトリの説明を整えたい」「topics を付けたい」「複数リポジトリのメタデータを一括更新したい」「AI にリポジトリを棚卸しさせたい」「どのリポジトリが○○に向いているか判定させたい」といった場面で使う。gh repo list での棚卸しから、規約に沿った値の決定、複数リポジトリへの一括反映までを扱う。 |

<!-- end managed -->
