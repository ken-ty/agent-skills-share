# 棚卸し → 計画 → 検算 → 一括反映

複数リポジトリのメタデータをまとめて整える手順。**必ずこの順で進める。**
いきなり書き込むと、人が書いた description を潰す。

## 1. 棚卸し — 穴の数を数える

まず規模を把握する。**`--limit` は必ず渡す**（既定値は 30 件で、黙って
打ち切られる）。

```bash
gh repo list --limit 500 \
  --json nameWithOwner,description,repositoryTopics,homepageUrl,isArchived,pushedAt,viewerPermission \
  --jq '[ .[]
      | select(.isArchived == false)
      | select(.viewerPermission == "ADMIN" or .viewerPermission == "WRITE")
      | { repo: .nameWithOwner,
          desc_len: (.description // "" | length),
          topics: (.repositoryTopics // [] | length),
          home: (if (.homepageUrl // "") == "" then 0 else 1 end) } ]
    | { total: length,
        no_description: ([.[] | select(.desc_len == 0)] | length),
        no_topics: ([.[] | select(.topics == 0)] | length),
        no_homepage: ([.[] | select(.home == 0)] | length) }'
```

`isArchived` と `viewerPermission` で**編集できないものを最初に外す**のが要点。

穴のあるリポジトリを名前つきで出す:

```bash
gh repo list --limit 500 \
  --json nameWithOwner,description,repositoryTopics,isArchived,pushedAt,viewerPermission \
  --jq '.[]
    | select(.isArchived == false)
    | select(.viewerPermission == "ADMIN" or .viewerPermission == "WRITE")
    | select((.description // "") == "" or (.repositoryTopics // [] | length) == 0)
    | [.nameWithOwner, .pushedAt[0:10], ((.description // "")[0:40])] | @tsv'
```

`pushedAt` を併記しておくと、**放置されているものを後回しにする**判断ができる。

## 2. 既存 topics の語彙を調べる — 新設の前に必ず

表記揺れを作らないため、**今どの語が使われているか**を先に見る。

```bash
gh repo list --limit 500 --json repositoryTopics \
  --jq '[.[].repositoryTopics[]?.name] | group_by(.)
        | map({topic: .[0], n: length}) | sort_by(-.n)'
```

似た語がすでにあれば、新語を作らずそれに寄せる。
（例: `dotfiles` と `dotfiles-macos`、`zsh` と `zshrc` のような重複は、
片方に統一するか、粒度の違いを意図として決めておく）

## 3. 計画ファイルを作る

**コマンドを直接書かず、データとして計画を持つ。** 差分をレビューできる形に
してから流す。TSV が扱いやすい。

`plan.tsv`（タブ区切り。topics はカンマ区切り、homepage は空可）:

```
repo	description	topics	homepage
ken-ty/foo	CLI ツール。Go 製。実験用で保守していない。	go,cli-tool,experimental
ken-ty/bar	ドキュメントサイト。Jekyll + GitHub Pages。	jekyll,github-pages,markdown	https://example.com
```

> `plan.tsv` は**リポジトリにコミットしない**（一時作業ファイル）。

## 4. 検算 — 流す前に全件検証する

一括実行の途中で API エラーが出ると、**一部だけ適用された状態**が残る。
先に全件チェックして、違反があれば 1 件も流さない。

```bash
python3 - plan.tsv <<'PY'
import csv, re, sys
ok = True
with open(sys.argv[1]) as f:
    for i, row in enumerate(csv.DictReader(f, delimiter="\t"), start=2):
        repo = row["repo"].strip()
        desc = (row.get("description") or "").strip()
        topics = [t.strip() for t in (row.get("topics") or "").split(",") if t.strip()]
        if len(desc) > 350:
            print(f"L{i} {repo}: description {len(desc)}字 > 350"); ok = False
        if len(topics) > 20:
            print(f"L{i} {repo}: topics {len(topics)}個 > 20"); ok = False
        for t in topics:
            if not re.fullmatch(r"[a-z0-9][a-z0-9-]{0,49}", t):
                print(f"L{i} {repo}: topic 形式違反 '{t}'"); ok = False
        if not re.fullmatch(r"[\w.-]+/[\w.-]+", repo):
            print(f"L{i}: repo 名の形式が不正 '{repo}'"); ok = False
print("OK" if ok else "NG — 修正するまで適用しない")
sys.exit(0 if ok else 1)
PY
```

## 5. dry-run — 現状と計画を並べて差分を見る

```bash
while IFS=$'\t' read -r repo desc topics home; do
  [ "$repo" = "repo" ] && continue
  cur=$(gh repo view "$repo" --json description,repositoryTopics \
        --jq '"desc=" + (.description // "(空)") + " topics=" + ((.repositoryTopics // [] | map(.name) | join(",")) // "(空)")')
  echo "--- $repo"
  echo "  現状: $cur"
  echo "  計画: desc=$desc topics=$topics home=${home:-(変更なし)}"
done < plan.tsv
```

**ここで「現状に良い description が入っているのに置き換えようとしている」
ものを見つけて、計画から外す。**

## 6. 適用

`gh repo edit` のフラグ（`gh repo edit --help` で確認できる）:

| やること | フラグ |
|---|---|
| description | `-d, --description` |
| homepage | `-h, --homepage` |
| topic 追加 | `--add-topic`（カンマ区切り可） |
| topic 削除 | `--remove-topic` |

**`--set-topic` は存在しない。** 集合を丸ごと入れ替えたいときは REST API を使う
（`PUT` なので**全置換**になる）:

```bash
# topics を「ちょうどこの集合」にする
gh api -X PUT "repos/$repo/topics" \
  -f "names[]=flutter" -f "names[]=dart" -f "names[]=roadmap-driven"
```

計画ファイルから流す。**このスクリプトは bash 前提**（`read -ra` が bash 専用）
なので、ファイルに書き出して `bash` で実行する:

`apply.bash`:

```bash
while IFS=$'\t' read -r repo desc topics home; do
  [ "$repo" = "repo" ] && continue
  echo "==> $repo"

  # description
  if [ -n "$desc" ]; then
    gh repo edit "$repo" -d "$desc" || { echo "  !! description 失敗"; continue; }
  fi

  # topics（全置換）
  if [ -n "$topics" ]; then
    args=()
    IFS=',' read -ra ts <<< "$topics"
    for t in "${ts[@]}"; do args+=(-f "names[]=$t"); done
    gh api -X PUT "repos/$repo/topics" "${args[@]}" >/dev/null \
      || echo "  !! topics 失敗"
  fi

  # homepage
  if [ -n "$home" ]; then
    gh repo edit "$repo" -h "$home" || echo "  !! homepage 失敗"
  fi
done < plan.tsv
```

実行:

```bash
bash apply.bash
```

**ヒアドキュメントで `bash -c '...'` に流し込むのは避ける。** クォートが層をまたぐ
たびに壊れやすく、実際に `$'\t'` がリテラルの `$\t` に潰れて区切りが効かず、
全件 404（`repos//topics` を叩く）になったことがある。ファイルに書いて
`bash apply.bash` で実行するのが確実。

`continue` で次に進めているのは、**1 件の失敗で全体を止めない**ため。
最後にまとめて検証するので、取りこぼしは次のステップで拾える。

## 7. 検証 — 意図した値になったか確認する

```bash
cut -f1 plan.tsv | tail -n +2 | while read -r repo; do
  gh repo view "$repo" --json nameWithOwner,description,repositoryTopics,homepageUrl \
    --jq '[.nameWithOwner,
           ((.description // "")[0:50]),
           ((.repositoryTopics // []) | map(.name) | join(",")),
           (.homepageUrl // "")] | @tsv'
done
```

計画と突き合わせて、反映されていないものがあれば個別に直す。

## 落とし穴

- **`gh repo list` の既定 `--limit` は 30。** 渡し忘れると静かに一部だけ処理して
  「全部やった」と誤認する。必ず明示する
- **jq のオブジェクトキーに日本語を使うならクォートが必要。**
  `{ 対象数: length }` は構文エラーになる。`{ "対象数": length }` とするか、
  英字キーにする
- **`repositoryTopics` は topics が無いと `null`**（空配列ではない）。
  `// []` で受けないと `length` が落ちる
- **`PUT /topics` は全置換。** 既存 topic を残したいなら、先に取得して
  マージした集合を渡す。`--add-topic` を使う方が安全な場面もある
- **`updatedAt` は description 編集でも動く。** 一括更新後は「最終更新日」で
  活動状況を判断できなくなる。活動を見るなら `pushedAt`
- **API のレート制限**。数百件を一気に回すなら、失敗時のリトライと間隔を
  考える。`gh api` は 403/429 を返しうる
- **アーカイブ済みリポジトリは編集できない。** 棚卸しの段階で除外する
- **「6. 適用」のスクリプトは bash 前提。zsh に直接貼ると壊れる。**
  `IFS=',' read -ra ts` の `-a` は bash 専用で、zsh は `read: bad option: -a` で
  落ちる（zsh は `read -A`）。しかも description の `gh repo edit` は先に成功して
  いるので、**topics だけ全件失敗した中途半端な状態**が残る — この文書が
  冒頭で警告している「一部だけ適用された」がまさに起きる。
  `apply.bash` に書き出して `bash apply.bash` で実行すること。
  他の節（4 の python ヒアドキュメント、5 の `while IFS=$'\t' read`）は
  zsh でもそのまま動く
