# 変更後の確認
- 記事変更時は `yarn preview` を起動し、対象記事の見出し、コードブロック、画像やリンクの表示を確認する。
- `git status --short` で新規原稿も含めた変更対象を確認。`git diff -- public/<ベース名>.md` で追跡済み原稿の本文と front matter の差分を確認する。
- `package.json` に test・lint・format・typecheck 用スクリプトはない。公開を伴う操作のトリガーは `mem:core` を参照。