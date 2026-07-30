# `gh repo list --json` の全フィールド分類

`gh repo list --json` に何も渡さずに実行すると、指定できるフィールド一覧が
出る（`gh repo view --json` も同じ集合）。

```bash
gh repo list --json
```

以下は取得した 60 フィールドを **フロントマターとして書けるか**で分類したもの。

## A. 自分で設定できる — これが「フロントマター」

エージェントに読ませる前提で、意図して整えられる部分。

| フィールド | 設定手段 | 備考 |
|---|---|---|
| `description` | `gh repo edit -d "..."` | **最重要**。全ての一覧に出る |
| `repositoryTopics` | `gh repo edit --add-topic` / REST `PUT .../topics` | 機械的フィルタに使える |
| `homepageUrl` | `gh repo edit -h URL` | 1 つだけ |
| `name` / `nameWithOwner` | `gh repo rename` | 変更は参照先を壊すので慎重に |
| `isArchived` | `gh repo archive` | アーカイブ済みは編集対象外にする |
| `isTemplate` | `gh repo edit --template` | |
| `isPrivate` / `visibility` | `gh repo edit --visibility` | 影響が大きい。要 `--accept-visibility-change-consequences` |
| `hasIssuesEnabled` | `gh repo edit --enable-issues` | 「依頼を Issue で受ける」運用なら必須 |
| `hasDiscussionsEnabled` | `--enable-discussions` | |
| `hasWikiEnabled` | `--enable-wiki` | |
| `hasProjectsEnabled` | `--enable-projects` | |
| `defaultBranchRef` | `gh repo edit --default-branch` | |
| `deleteBranchOnMerge` | `--delete-branch-on-merge` | |
| `squashMergeAllowed` / `mergeCommitAllowed` / `rebaseMergeAllowed` | `--enable-squash-merge` 等 | マージ運用の宣言になる |
| `licenseInfo` | LICENSE ファイルを置く | |
| `codeOfConduct` / `isSecurityPolicyEnabled` / `securityPolicyUrl` | 該当ファイルを置く | |
| `issueTemplates` / `pullRequestTemplates` | `.github/` にテンプレを置く | |
| `labels` / `milestones` | `gh label` / `gh api` | |
| `fundingLinks` | `.github/FUNDING.yml` | |
| `contactLinks` | `.github/ISSUE_TEMPLATE/config.yml` | |
| `usesCustomOpenGraphImage` | リポジトリ設定（Web UI） | |

> `gh repo edit` の正確なフラグは `gh repo edit --help` で確認する。
> **`--set-topic` は存在しない**（add / remove のみ）。

## B. 自動で決まる観測値 — 設定できないが判断材料になる

「動いているか」「規模」「言語」を判断するのに使える。フロントマターとして
**書けはしないが、読む側は使える**。

| 分類 | フィールド |
|---|---|
| 鮮度 | `pushedAt`（実質の最終活動）、`updatedAt`（メタデータ含む）、`createdAt`、`archivedAt` |
| 言語 | `primaryLanguage`、`languages`（バイト数つき） |
| 規模 | `diskUsage`、`forkCount`、`stargazerCount`、`watchers` |
| 活動 | `issues`、`pullRequests`、`milestones`、`labels`、`latestRelease` |
| 構造 | `defaultBranchRef`、`isEmpty`、`isFork`、`isMirror`、`mirrorUrl`、`isInOrganization`、`templateRepository`、`projects`、`projectsV2` |
| 識別子 | `id`、`url`、`sshUrl` |
| 人 | `assignableUsers`、`mentionableUsers` |
| その他 | `openGraphImageUrl`、`isBlankIssuesEnabled`、`isUserConfigurationRepository` |

**`updatedAt` と `pushedAt` を混同しない。** description を編集するだけでも
`updatedAt` は動く。「最後にコードが動いた日」を見たいなら `pushedAt`。

## C. 閲覧者依存 — 他人のリポジトリの性質判定には使えない

実行しているアカウントとの関係を表す値。棚卸しの分類軸には向かない。

`viewerPermission` / `viewerCanAdminister` / `viewerHasStarred` /
`viewerSubscription` / `viewerDefaultMergeMethod` /
`viewerDefaultCommitEmail` / `viewerPossibleCommitEmails`

ただし `viewerPermission` は「そもそも編集できるか」の事前確認には使える
（一括更新の対象から権限のないものを除くとき）。

## 補足: 一覧に出ない情報をどう補うか

`gh repo list` は**リポジトリの中身を読まない**。以下はエージェントが「選んだ後」
に読む対象で、フロントマターの本文にあたる。

| 置き場所 | 何を書くか |
|---|---|
| `README.md` の冒頭 | 何ができるか、どう動かすか |
| `CLAUDE.md` | エージェント向けの前提・禁止事項・運用ルール |
| `.claude/skills/` | そのリポジトリ固有のドメイン知識 |
| `ROADMAP.md` 等 | 次に何をやるか（バックログ） |

**description に全部書こうとしないこと。** 350 字に押し込むと読みにくくなる。
description は「開くべきか」を判断させるためのもので、詳細は上記に置く。
