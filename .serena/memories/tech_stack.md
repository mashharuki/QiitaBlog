# ツール構成
- 原稿は YAML front matter 付き Markdown。ローカルは Yarn Classic 形式の `yarn.lock` を使用。`package.json` の開発依存 `@qiita/qiita-cli@^1.6.2` はロック上 1.6.2。同バージョンの Node.js 要件は 18.18.0 以上。
- 公開ワークフローは `increments/qiita-cli/actions/publish@v1` をリポジトリルートで実行する。ローカルの CLI バージョンは Yarn のロックファイルで確認する。