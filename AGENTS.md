# Repository Guidelines

## Project Structure

Edit Qiita articles in `public/*.md`. The Qiita CLI uses `public/.remote/` for synchronization, so make editorial changes in the top-level article file. Each article starts with YAML front matter followed by the Markdown body. The root `package.json` defines CLI shortcuts, `yarn.lock` pins dependencies, and `qiita.config.json` sets the preview host and port.

## Local Development

Run these commands from the repository root with Node.js 18.18 or later and Yarn Classic.

- `yarn install --frozen-lockfile` installs the locked dependencies.
- `yarn new my-article` creates an article from the CLI template.
- `yarn preview` starts the local preview at `http://localhost:8888`.
- `yarn pull` syncs articles from Qiita, including private articles under the current configuration. Check local changes before syncing.

## Writing and Naming

Existing filenames include descriptive names and Qiita article IDs. Choose a descriptive basename for a new article and retain the filename and front matter ID when revising an existing one. Follow the generated template’s indentation, including two spaces before each list item under `tags`. Preserve publication settings such as `private`, `ignorePublish`, and `organization_url_name` unless the change specifically calls for updating them.

## Verification

The project defines no build, test, or lint scripts. Open the changed article in the local preview and check headings, code fences, images, and link destinations. Run `git status --short` to catch new files and review the article diff for unintended metadata changes.

## Commits, Pull Requests, and Publication

Recent commits use short Japanese or English subjects, including `リンクを追加` and `fix`. Name the article and the change so reviewers can identify the edit. In a pull request, list the affected article, summarize the change, and mention what you checked in preview. Include a screenshot when the rendered result matters to the review.

Pushing to `main` or `master` triggers the Qiita publishing workflow. Check the article’s visibility before merging. The workflow reads `QIITA_TOKEN` from GitHub Actions secrets.
