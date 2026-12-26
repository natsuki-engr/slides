---
theme: light-icons
title: VRTの差分画像をPRコメントに載せる
info: |
  年忘れ勉強会 〜2026年のLLMとウェブ技術を肴に
class: text-center
drawings:
  persist: false
transition: slide-left
duration: 20min
layout: center
colorSchema: light
lineNumbers: true
---

# VRTの差分画像を<br>PRコメントに載せる

カスタムrefで作って、PR artifactsに置き換えた

Natsuki

<!--
年忘れ勉強会 2026-12-26
持ち時間は20分想定。時間がないときは「ハマったところ」「基準画像」を飛ばす。
-->

---

# 話すこと

- UIの変更に、PRで気づけない
- 差分画像の置き場所を探した（Gitのカスタムref）
- 12月15日に、GitHubが答えを出した（PR artifacts）
- 置き換えて、ハマったところ

---

# PRで、UIの変更に気づけない

- フロントの実装を、かなりAIに任せている
- UIの変更はVRTで検出。スナップショットの更新も、AIがやる
- 変わっているのはPNGだけ
  - 流し見するPRでは、見た目が変わったことに気づかない
  - Files changed の画像diffも、数十枚になると、まず見ない

---

# ほしかったもの

PRのコメントに、before / after / diff を並べる

<img src="/vrt-comment-top.png" style="height: 360px; margin: 0 auto; border: solid 1px #ccc;" />

---

# 問題は、diffの画像をどこに置くか

diffはCIで作る。どこかに置いて、PRから参照したい

| 候補 | 困ること |
| --- | --- |
| SaaS（Chromatic など）・S3 | 連携と認証が増える。権限が、リポジトリと別になる |
| 専用ブランチ | 通常のclone・fetchで、全員の手元に画像が落ちてくる |
| Actionsのartifact | HTMLは開けるが、プライベートな画像を読めない |

<br>

条件: **リポジトリの権限だけで見える / 追加費用なし / cloneに入らない**

---

# Gitのrefは、ブランチだけじゃない

- ref = コミットを指す名前。ブランチは `refs/heads/*`、タグは `refs/tags/*`
- `refs/` の下には、自分で名前空間を作れる（例: `refs/vrt/pr-42`）
- GitHubにもpushできて、リポジトリの権限が効く

<img src="/custom-ref-diagram.svg" style="height: 330px; margin: 16px auto 0;" />

---

# カスタムrefに置くと

`refs/vrt/pr-<N>` に画像を置く

- `refs/heads/` の外なので、ブランチ一覧に出ない
- 通常のclone・fetchは、`refs/heads/*` とタグしか取らない
- 5MBの画像1枚で、通常のcloneの `.git` を比べた

| 置き場所 | 通常cloneの `.git` |
| --- | --- |
| カスタムref | 増えない（画像は来ない） |
| 別ブランチ | 約5MB増える（画像ごと来る） |

URLは `blob/<コミットSHA>/…?raw=true`。権限はリポジトリのものがそのまま効く

---

# before / after は、置かなくていい

<img src="/before-after-placement.svg" style="height: 375px; margin: 8px auto 12px;" />

置き場所が要るのは、**CIで作るdiffとレポートだけ**

---

# 件数が多いとき

<div style="display: flex; gap: 40px; align-items: flex-start; margin-top: 8px;">
  <div style="flex: 1;">
    <ul>
      <li>コメントに載せるのは、4件まで</li>
      <li>残りは、件数と、全件レポート（Markdown、50件ごと）へのリンク</li>
    </ul>
    <div style="font-size: 20px; font-weight: 700; margin: 28px 0 10px;">コメント末尾の拡大</div>
    <img src="/vrt-comment-many-links.png" style="width: 100%; border: solid 2px #0072B2;" />
    <div style="font-size: 20px; margin-top: 12px;">全件レポート（Markdown、50件ごと）へのリンク</div>
  </div>
  <img src="/vrt-comment-many.png" style="height: 440px; border: solid 1px #ccc;" />
</div>

---
layout: center
---

# ところが

記事を書いている間に、2026-12-15、GitHubが **Pull request artifacts** を公開プレビューにした

<img src="/github-pr-artifacts-blog.png" style="height: 280px; margin: 24px auto 0; border: solid 1px #ccc;" />

---

# PR artifacts

PRに「Artifacts」タブが付く。MarkdownかHTMLを、PRに紐づけて置ける

最初の狙い: reg-cli のHTMLレポートを、そのまま置く → **だめだった**

- HTMLのプレビューは、CSPが厳しい
  - `img-src` は `data:` と `blob:` だけ。リポジトリの画像は読めない
  - `<script>` タグは動かない（`onclick` などは動く）
  - 1つ約16MBまで。大きいartifactが並ぶと、タブが開けない
- **Markdownなら、画像が出る**
  - `gh pr-artifact publish --attach` で、画像が `user-attachments` のURLになる

<div style="font-size: 18px; margin-top: 20px;">色々詳細に試している記事: <a href="https://zenn.dev/peoplex_blog/articles/github-pr-artifacts">GitHub の新機能 PR artifacts を色々試してみた</a>（PeopleX）<br><span style="font-size: 15px;">https://zenn.dev/peoplex_blog/articles/github-pr-artifacts</span></div>

---

# 最終形

| | カスタムref版 | PR artifacts版 |
| --- | --- | --- |
| before / after | コミットのファイル | 同じ |
| diff画像 | refに保存 | `--attach` で添付 |
| 全件レポート | refのMarkdown | ArtifactsタブのMarkdown |
| クローズ後 | refを削除 | **残る** |
| 書き込み | Git Data API（blob・tree・commit・ref） | `gh pr-artifact` |

<br>

Git Data APIの処理、レート制限の待ち、クローズ時の後始末が、全部なくなった

---

# ハマったところ

- **幅を指定したい**: `--attach` が書き換えるのは `![](file)` だけ。`<img>` は書き換わらない
  - → 2段階で公開: ①画像記法で添付してURLを得る → ②`<img src=URL width>` で同じ名前を更新
- **10MBを超えるdiff**: 添付できない。コメントの先頭に、件数を出す
  - reg-cliのdiffは赤一色で小さく圧縮される。実際には再現できず、単体テストだけ
- **`__screenshots__` が太字になる**: `_` が強調になる。エスケープした
- **古いHEADのレポート**: `--commit` でHEADに紐づけ、`list --commit all` で消す

---

# 基準画像は、リポジトリのまま

「基準画像も、ref・S3・Chromaticに移すべきでは？」

- 履歴上の基準画像は、重複を除いて807個、約17MB
- `.git` 全体（約5.4GiB）の0.3%。重いのは `public/` の動画とpptx
- 移すと、更新・衝突の検出・古いコミットとの対応が、失われる

---

# まとめ

- UIの変更は、PRコメントに画像で出す
- 置き場所が要るのは、CIで作るものだけ（before / after はコミットにある）
- 今は **PR artifacts + `--attach`**（公開プレビュー）。GAしたら、また確かめる
- カスタムrefは、PR artifactsを使えない場合の選択肢

<br>

サンプル: https://github.com/natsuki-engr/vrt-diff-comment-example

---
layout: center
---

# ありがとうございました
