# 記事の編集規約
- `public/` 直下には記事 ID をファイル名にした原稿と、内容を表すベース名の原稿が混在する。既存記事と Qiita の対応は front matter の `id` で確認する。
- 新規記事には CLI のテンプレートを使う。既存記事の本文修正では `id` と `updated_at` を維持する。
- `private` は限定共有、`ignorePublish` は公開処理からの除外、`organization_url_name` は投稿先組織の指定。本文と独立した設定として扱う。