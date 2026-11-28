# 原稿作業のコマンド
- ルートで `yarn install --frozen-lockfile`。初回認証は `npx qiita login`。既存のチェックアウトには `qiita.config.json` と公開ワークフローがある。
- `yarn new <ベース名>` で記事を作成。`yarn preview` でプレビューを起動。設定先は `http://localhost:8888`。
- `yarn pull` は Qiita 側の記事をローカルへ同期する。`qiita.config.json` の `includePrivate` は true。
- 個別に公開する操作は `npx qiita publish <ベース名>`。引数にはパスや拡張子を含めず、原稿のファイル名から `.md` を除いた部分を指定する。