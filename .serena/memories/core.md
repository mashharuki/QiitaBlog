# QiitaBlog
- Qiita の記事原稿を Git で管理する。編集対象は `public/*.md`。同じ記事が `public/.remote/<id>.md` にもある場合、そちらは Qiita CLI の同期用コピー。
- `.github/workflows/publish.yml` は main・master への push または手動実行で公開処理を起動する。認証にはリポジトリシークレット `QIITA_TOKEN` を使う。
- ローカルと CI のツール構成は `mem:tech_stack`、原稿の作成・確認・同期コマンドは `mem:suggested_commands` を参照。
- ファイル名と記事 ID、公開設定の扱いは `mem:conventions`、変更後の確認手順は `mem:task_completion` を参照。
- メモリーの追加基準と相互参照の書式は `mem:memory_maintenance` を参照。