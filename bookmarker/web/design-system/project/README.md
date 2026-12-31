# bookmarker

URL 入力は最大 480px、記事と投稿先を収める領域は最大 1080px です。768px から記事と投稿フォームを左右に並べます。色と書体は @fohte/ui のダークテーマを使います。

[画面の実装](https://github.com/fohte/bookmarker/tree/7e0ae3cb08ed6ca0cfbe83c9e42aeeecfee4380b/web/src) に合わせた静的な部品です。表示データは架空です。共通部品の定義は ui/design-system にあります。画面では components/bundle.css を読み込みます。

- ComposeHeader (下書きと保存状態)
- ComposeArticle (記事と要約)
- ComposePostBar (投稿バー)
- Destinations (投稿先)
- StartForm (URL 入力)
