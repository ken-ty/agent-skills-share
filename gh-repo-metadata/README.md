# gh-repo-metadata

GitHub リポジトリの description / topics / homepage を「エージェントが一覧から取捨選択するためのフロントマター」として整備する手順。「リポジトリの説明を整えたい」「topics を付けたい」「複数リポジトリのメタデータを一括更新したい」「AI にリポジトリを棚卸しさせたい」「どのリポジトリが○○に向いているか判定させたい」といった場面で使う。gh repo list での棚卸しから、規約に沿った値の決定、複数リポジトリへの一括反映までを扱う。

## 入れる

```bash
npx skills add https://github.com/ken-ty/agent-skills-share/tree/main/gh-repo-metadata
```

手で入れるなら、このディレクトリごと `.claude/skills/gh-repo-metadata/` にコピーする
（Claude Code の場合）。読むだけなら [SKILL.md](./SKILL.md) を開けばよい。

## これは何か

[agent-skills](https://github.com/ken-ty/agent-skills) の store にある `kind: own` の
スキルを 1 本切り出したもの。作者は ken-ty。

- 共有形態: **恒久共有**（`main`）。`tree/main/gh-repo-metadata` が常に最新
- store 側で更新したら、ここにも反映される
- 消す予定は無いが、公開をやめる可能性はある

> この README は共有時の自動生成物で、元の store には無い。`SKILL.md` が本体。
