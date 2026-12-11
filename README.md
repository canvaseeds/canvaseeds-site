# きゃんばしーず公式サイト

きゃんばしーずの公式Webサイトです。
HTML、CSS、JavaScriptで構成されており、ニュースや活動報告は簡易CMSページから投稿データを作成できます。

## どのファイルを編集するか

- `index.html` - トップページ
- `news.html` - ニュース一覧
- `activities.html` - 活動内容・活動報告一覧
- `blog.html` - ブログ一覧。記事を追加するときはこのページの一覧も編集
- `members.html` - メンバー紹介
- `cms.html` - ニュース・活動報告を管理する簡易CMS
- `css/style.css` - サイト全体のスタイル
- `js/cms-data.js` - CMS投稿データ
- `js/cms-render.js` - CMS投稿の表示処理
- `js/cms-admin.js` - CMS編集ページの処理
- `images/` - サイト内で使用する画像
- `news/` - 個別ニュースページ
- `activities/` - 個別の活動報告ページ
- `blogs/` - 個別ブログ記事
- `guidelines/` - ガイドライン関連ページ
- `sitemap.xml`、`robots.txt` - 公開URLと検索エンジン向けの設定

## ローカルで確認する

ページだけを見る場合は、`index.html` をブラウザで直接開けます。CMSやページ遷移も確認する場合は、Pythonが使える端末で `index.html` のあるフォルダを開き、次を実行します。

```bash
python -m http.server 8000
```

起動後、[トップページ](http://localhost:8000/) または [CMS](http://localhost:8000/cms.html) を開きます。確認が終わったら、端末で `Ctrl+C` を押してサーバーを停止します。

## CMSの使い方

1. `cms.html` をブラウザで開きます。
2. 種別、日付、カテゴリ、タイトル、概要、詳細ページURL、画像URLなどを入力します。
3. `追加する` を押します。
4. 画面下部の生成データをコピー、または `cms-data.js をダウンロード` します。
5. 生成された内容で `js/cms-data.js` を置き換えます。生成データには投稿全体が含まれるため、Gitの差分を見て、既存の投稿に意図しない変更や削除がないか確認します。

CMSページ上の編集内容は、使ったブラウザとサイトのアドレスごとに保存されます。一覧ページに表示するには、`js/cms-data.js` を更新します。詳細ページを用意しない場合は「詳細ページURL」を空欄にできます。

詳細ページURLのある投稿は、同じ種別とURLを入力して「追加する」を押すと上書きできます。URLの変更やURLのない投稿の編集は、投稿一覧で元の投稿を削除してから新しい内容を追加します。編集や削除を公開サイトに反映するときも、生成データで `js/cms-data.js` を更新します。

## 画像を表示する時の注意

画像URLには、サイトのルートから見た相対パスを入力します。

```text
images/activity-event.jpg
images/parkProject.png
```

次の点を確認してください。

- 画像ファイルが `images/` フォルダに入っている
- ファイル名の大文字・小文字、拡張子が一致している
- パスの先頭に不要な `/` や `../` を付けていない
- `cms.html` で投稿を作った後、`js/cms-data.js` に生成データを反映している

## 投稿データの形式

`js/cms-data.js` は次のような形式です。

```javascript
window.CanvaseedsCMS = {
  posts: [
    {
      id: "news-2026-10-01-example",
      type: "news",
      title: "投稿タイトル",
      date: "2026-10-01",
      category: "お知らせ",
      excerpt: "一覧に表示する概要文",
      url: "news/news-20261001.html",
      featured: true,
      image: "images/activity-event.jpg",
      alt: "画像の説明"
    }
  ]
};
```

`type` は `news`（ニュース）または `activity`（活動報告）を指定します。トップページには、ニュースは新しい順に最大2件、活動報告は `featured` が `true` のものを新しい順に最大2件表示します。

## ニュース・活動報告の詳細ページを作る

ニュースは `news/news-yyyymmdd.html`、活動報告は `activities/activities-yyyymmdd.html` をコピーし、同じフォルダに日付を入れたファイル名で保存します。同じ日に複数の記事を追加するときは、ファイル名の末尾に `-1`、`-2` などを付けます。

コピーしたページでは、主に次の部分を書き換えます。

- `<title>` の投稿タイトル
- `<p class="news-category">` のカテゴリ
- `<time datetime="YYYY-MM-DD">` の日付
- `<h1>` の見出し
- 本文の `<p>` やリンク

詳細ページを一覧から開けるようにするには、CMSの「詳細ページURL」（投稿データの `url`）に `news/news-20261010.html` や `activities/activities-20261015.html` のようなパスを入れます。

```javascript
{
  id: "news-2026-10-10-example",
  type: "news",
  title: "投稿タイトル",
  date: "2026-10-10",
  category: "イベント",
  excerpt: "一覧に表示する概要文",
  url: "news/news-20261010.html",
  featured: true,
  image: "images/parkProject.png",
  alt: "イベントの様子"
}
```

詳細ページ内では、トップページや画像へのパスに `../` を付けます。

```html
<link rel="stylesheet" href="../css/style.css">
<a href="../index.html">ホーム</a>
<img src="../images/logo.png" alt="団体ロゴ">
<script src="../js/main.js"></script>
```

ニュース一覧やトップページのCMS投稿データでは、サイトのルートから見たパスを書くため `../` は付けません。

## ブログ記事を追加する

1. `blogs/blog-20260525.html` など既存の記事をコピーし、`blogs/blog-YYYYMMDD.html` の形式で保存します。
2. ページタイトル、見出し、日付、著者、本文、画像を記事に合わせて編集します。
3. `blog.html` の記事一覧にリンクと概要を追加し、「続きを読む」から記事を開きます。

## GitHubで公開する

1. 作業用ブランチで変更し、`git status --short` と `git diff` で差分を確認します。新規ページや画像も含め、公開するファイルを確認してコミットします。
2. 作業用ブランチをGitHubにプッシュし、`main` 宛てのプルリクエストを作ります。テンプレートに変更内容、確認方法、確認結果を記入します。
3. レビュー後にマージし、GitHub Pagesのデプロイが完了したら、公開サイトを開いて変更した箇所を確認します。

### 公開前チェック

- 各ページのリンク切れがないか確認する
- 画像が表示されているか確認する
- スマートフォン幅でレイアウトが崩れていないか確認する
- `cms.html` で作成した投稿が `js/cms-data.js` に反映されているか確認する
- 個別ページを追加した場合は、一覧から詳細ページへ移動できるか確認する
- 公開URLを追加・変更した場合は、`sitemap.xml` の掲載内容を確認する
- 氏名、写真、連絡先などは公開してよい内容か確認し、下書きや秘密情報が差分に含まれていないか確認する

プルリクエストで使う確認欄は [公開前チェックのテンプレート](.github/PULL_REQUEST_TEMPLATE.md) にあります。

## CMSデータ更新時の保存内容

管理画面は公開データの変更を読み込み、ブラウザー内の未公開投稿と編集・削除を引き継ぎます。同じ項目が両方で変更された場合は公開データを優先します。旧形式の保存データには比較元がないため、既存記事は公開データを優先し、未公開投稿は保持します。「初期データに戻す」でブラウザーの編集内容を現在の公開データに戻せます。
