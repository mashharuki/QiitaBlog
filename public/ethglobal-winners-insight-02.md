---
title: Context.dev × Amazon BedrockでETHGlobalの20,142作品を分析するOSSを作ってみた！！
tags:
  - 'context.dev'
  - 'TypeScript'
  - 'ハッカソン'
  - 'データ分析'
  - 'AI'
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

皆さん、こんにちは！

「最近ETHGlobalで勝つの、めちゃくちゃ難しくないですか…？？」という疑問から、過去72大会を分析できるOSS **ETHGlobal Winners Insight** を作りました。

一番最初にやりたかったのは「どのスポンサーがどの作品に賞を出したのか」を調べることでした。ところが、受賞率を比べようとした瞬間、集めるデータも、AIに渡すデータも設計を考え直すことになりました。

今回は、その裏側の話です！！ 

> 年別の受賞率や100作品の試験採点結果から読みたい方はこちら。
> 
> [第1弾｜ETHGlobalの受賞率を調べて分かったこと](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/docs/ethglobal-winners-insight-01.ja.md)

> 本プロジェクトでは、[Context.devのアンバサダープログラム](https://www.context.dev/ambassadors)を通じてAPIクレジットの提供を受けています。

GitHub 

https://github.com/mashharuki/ethglobal-winners-insight

デモ動画

https://www.youtube.com/watch?v=THkcNJL5fQo

## まず、どんなものができたのか

![dashboard-ja.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/0d1cbe8b-805d-4f8d-8892-7665d3a2ceff.png)

プロジェクト名や技術タグ、スポンサーを組み合わせて検索したり、チャットでテーマごとの受賞率を比較したりできます。例えばLisbonのNpmGuardは、0GとWorldの賞を獲得した作品です。

![lisbon-awards.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/2c17c9e1-12b1-4ddf-9eeb-e992d75bf73a.png)

スポンサー別にはそれぞれ1作品、Lisbon全体の受賞作品としては1作品。賞と作品を分けて集計するため、一覧と詳細ページの情報を作品IDで結びました。

## システムアーキテクチャ

![Context.devからのデータ投入、AWS上のダッシュボード、認証付きチャットのシステム構成図](https://raw.githubusercontent.com/mashharuki/ethglobal-winners-insight/main/docs/aws-architecture.png)

[draw.ioで編集できる構成図](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/docs/aws-architecture.drawio)

アプリ側はほぼすべてAWS上に構築しました。図の中で特に見てほしいのは、RDSにつながっている3つのLambdaです。

| Lambda | 何をするか |
| --- | --- |
| Import | ローカルで収集・加工した公開用JSONを、管理者の操作で一括投入する |
| API | ダッシュボードからの検索・集計リクエストに応える |
| Tools | AIエージェントが必要とするデータを検索・集計する |

データベースには **Amazon RDS for PostgreSQL** を使い、インターネットへの経路を持たないVPCの隔離サブネットに配置しました。LambdaがDBの認証情報を取得するときは、VPCエンドポイント経由でAWS Secrets Managerに接続します。

フロントエンドはReactとTypeScriptで実装し、AWS Amplify Hostingで配信。GitHub ActionsからOIDCでAWSのロールを引き受け、CIを通過したフロントエンドを公開する構成です。インフラは[AWS CDK](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/cdk/lib/cdk-stack.ts)で管理しています。

通常の検索はAPI Gateway経由で、自由質問はAmazon Cognitoで認証した上でチャット専用のLambda Function URLに送ります。自由質問の回答をストリーミングで返すために経路を分けました。

## Context.devで20,142作品をどう集めたのか

今回、一番最初にぶつかったのが「そもそも過去のShowcaseのデータをどうやってまとめて取得するんだっけ？」という問題でした。

自分が欲しい形式で大会を横断して一括取得できる公式APIを見つけられなかったので、今回はContext.devのScrape APIを使って、公開ページから必要な情報を取り出しました。

### 受賞作を調べたいのに、なぜ全作品を集めたのか

最初の目的は「どのスポンサーがどの作品に賞を出したか」を調べること。これなら受賞作の詳細だけを取得すれば十分です。

でも「AI関連の作品は受賞しやすいのか？」を調べようとすると、受賞しなかったAI関連の作品が何件あったのかも必要になります。さらに、受賞作とそうでない作品の技術的な違いも調べたい。

そこで、一覧と詳細を別々に取得できるようにしました。

| 取得するページ | Context.devに指定する形式 | 取り出す情報 |
| --- | --- | --- |
| 大会ごとの作品一覧 | `bytes` | 作品ID、タイトル、賞ロゴ、次のページへのリンク |
| 個別の作品ページ | `markdown` | 説明文、実装方法、スポンサー、賞名、順位 |

### 2ページ目に進んだはずが、全部さっき見た作品だった

実際に全大会分を流してみたところ、こんなエラーが出ました。

```text
hackmoney: 一覧 2 ページ目に既出の作品だけです（event=hackmoney）
```

え、2ページ目なのに全部既出…？？

調べてみると、ブラウザで描画されたHTMLではページ番号が消えてしまい、2ページ目を指定したのに先頭と同じ作品が返ってくることがありました。

ここで助かったのが、**Context.devで元のHTTPレスポンスをバイト列として取得できること**です。

実際の[取得処理](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/ingest/src/fetch/fetcher.ts)がこちらです。

```ts
const list = req.format === "html";
const res = await this.client.web.scrape({
  url: req.url,
  formats: list ? { bytes: true } : { markdown: true },
  maxAgeMs: req.fresh ? 0 : this.maxAgeMs,
  sharedParams: req.mainContentOnly ? { mainContentOnly: true } : {},
  tags: ["ethglobal-winners-insight"],
});
```

一覧では `res.bytes.data.base64` をデコードして、Cheerioで作品カードとページ送りのリンクを抽出します。カード内の `img[alt="prize"]` が受賞の目印です。詳細ではMarkdownの「Winner of」から受賞明細を抽出し、一覧のロゴと突き合わせます。

さらに[一覧取得処理](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/ingest/src/fetch/listPages.ts)で既出の作品IDを記録し、新しい作品が見つからない不自然なページでは `maxAgeMs: 0` でキャッシュを使わずに一度だけ再試行します。それでも解消しない場合は、その大会を未完了として報告します。

ページを取得できたかどうかだけ見ていたら、同じ作品を何回も取得していたかもしれません。これはハマりました…。

### 残り3大会だけのために、最初からやり直したくない

しかも、しばらく流していると今度はこんな状態に。

```text
未完了（--resume で再開）: sanfrancisco2024, ethonline2024, brussels
```

残り3大会！！ ここまで来てもう一度全部取得するのは、時間的にもクレジット的にもつらいですよね…。

そこで、取得したページをローカルに保存して、途中から再開できるようにしています。

- 一度取得した一覧と詳細は `--resume` で再利用する
- パーサーだけ直した場合は `reparse` で保存済みのファイルを読み直す
- 再取得する場合もContext.dev側のキャッシュを既定で3日間利用する

通常はリクエストの間隔を最低2.2秒空け、1件ずつ取得します。詳細をまとめて取得する[Batch APIの実装](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/ingest/src/fetch/details.ts)も用意しました。並列度はContext.dev側で決まるため、`--detail-mode batch` を明示した場合のみ使います。

「結局2万作品で何クレジット使ったの？」というところも気になりますよね。

実は今回、ここに一つ反省点があります。[Lisbonのレポート](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/data/public/lisbon2026/report.json)を見ると、詳細取得済みは173件なのに、今回のリクエストは0件、消費も0クレジットです。保存済みの173件を再利用した実行の記録だからです。

大会ごとのレポートを上書きする作りにしていたため、現在のファイルを合計しても初回取得やリトライを含む累計は復元できません。次は実行ごとの消費量を追記で残したいです。

### 手元で試したい方へ

公開用のJSONをGitHubに入れているので、集計だけならContext.devのAPIキーもAWSアカウントも不要です！

Node.js 26とpnpm 10を用意して、以下を実行します。

```bash
git clone https://github.com/mashharuki/ethglobal-winners-insight.git
cd ethglobal-winners-insight
pnpm install --frozen-lockfile
pnpm ingest summary --event lisbon2026 --out data/public
```

うまくいっていれば、以下のように表示されます。

```text
- 提出作: 173
- 受賞作（ファイナリストを含む）: 55
- ファイナリスト: 10
- スポンサー賞を 2 つ以上取った作品: 7
```

先ほどのNpmGuardも、この7作品のうちの1つです！

自分でデータを取得したい方は、リポジトリ直下の `.env` に `CONTEXT_DEV_API_KEY` を設定してください。次のコマンドはクレジットを消費するので、一覧1ページ、詳細最大3件に絞っています。

```bash
pnpm ingest ingest --event lisbon2026 --max-pages 1 --limit-details 3 \
  --out data/trial --raw raw/trial
```

取得後は `data/trial/lisbon2026/report.json` でクレジット消費量やキャッシュのヒット数、`projects.json` で実際に取得できた賞の内訳を確認できます。

## Amazon Bedrock × Strands Agentsで受賞作品を分析する

せっかくここまでデータを集めたので、チャット欄に「次のハッカソンでどんなプロダクトを作ると面白そう？」と入力したら、過去の作品を調べて一緒に考えてくれたらめっちゃいいなと思ったんですよね。

ということで、作りました！！

### AIエージェントにどこまでデータを渡すか

最初に考えたのは「収集した作品の情報をコンテキストに入れて、モデルに分析してもらえばいいんじゃないか？」という方法です。

でも、例えば検索でヒットした受賞作を5件だけ見せて「このテーマは受賞しやすいですか？」と聞いても、そもそも何作品が挑戦したのか分かりません。これ、データを集めるときに悩んだ分母の話と全く同じなんですよね…。

そこで、[Strands Agents](https://strandsagents.com/) にAmazon BedrockのNova 2 Liteを指定し、以下の[6つのTool](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/analysis/src/chat/tools.ts)を持たせました。

| Tool | 調べられること |
| --- | --- |
| `lookup` | 大会、スポンサー、タグの候補 |
| `event_summary` | 1大会の提出数、受賞数、スポンサー別の内訳 |
| `search_projects` | 条件に合う作品の総数と最大5件の事例 |
| `project_detail` | 指定した作品の受賞記録やタグ |
| `statistics` | 年別の推移やスポンサーのランキング |
| `compare_topics` | テーマごとの提出数、受賞数、受賞率 |

ポイントは、**事例を探す処理と、全件を集計する処理を分けたこと**です。

モデルが実行できるのは用意したToolだけです。集計にはあらかじめ書いたSQLを使い、画面のグラフや表にも集計結果をそのまま渡します。表とグラフを切り替えるたびにモデルを呼ぶ必要もありません。

### 検索と全件集計で、結果がどう変わるのか

例えば「Tokyo 2026でAI関連の作品は受賞しやすかった？」と聞いてみます。受賞作の事例を最大5件返す `search_projects` だけだと、5件すべて良い例が出てきて終わってしまいます。

そこで [`compare_topics` のSQL](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/db/query/api/topic-rates.sql) は、対象大会の全作品について、タイトルとタグラインを小文字にして英数字以外を空白に置き換えます。前後にも空白を足しておけば、`AI` を検索したときに `chain` の真ん中の `ai` まで拾うこともありません。

この条件で[Tokyo 2026の公開データ](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/data/public/tokyo2026/projects.json)を集計すると、AIに言及した73件のうち受賞したのは6件。ここで初めて「受賞率は8.2%」と答えられます。さらに個々の事例を探すときに検索用のToolを使います。

### AIに受賞結果を教えずに、100作品を採点する

そこで [ethglobal-judge](https://github.com/austintgriffith/ethglobal-judge) を参考に、作品の提出文をレビューする[審査用のSkill](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/analysis/skills/ethglobal-judge/SKILL.md)を用意しました。Strandsの `Skill.fromFile` で読み込み、比較用の採点モードでは技術難易度と独自性をそれぞれ5段階で評価します。

ここで受賞結果を最初から教えてしまうと、何を比較しているのか分からなくなります。なので、以下のように処理を分けました。

1. 受賞記録がある大会のうち、説明文か実装方法が残っている作品を候補にする。
2. 候補全体の受賞・未受賞の比率に合わせ、固定シードで100作品を抽出する。
3. 作品名、タグライン、説明文、実装方法をモデルに渡す。受賞フラグ、賞一覧、作品URLは入力項目から外す。
4. 採点結果を保存してから、作品IDで実際の受賞結果と突き合わせる。

[抽出処理](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/analysis/src/projects/selection.ts) ｜ [採点プロンプト](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/analysis/src/projects/agent.ts) ｜ [比較用のSQL](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/db/migrations/0003_judge_comparison.sql)

この比較はチャットのたびに100作品を採点し直すと大変なので、CLIで事前に実行して結果を保存しています。まずは次のコマンドで対象件数と費用の見積もりだけを確認できます。

※ この処理にはローカルに収集した説明文や実装方法が必要です。公開用JSONではどちらも省いています。

```bash
pnpm analyze --all-events --bedrock --judge --score --eligible-only \
  --limit 100 --sample-seed pilot-v1 --dry-run
```

同じ候補とシードなら、同じ100作品を選び直せます。説明文から判断できない項目は `null` にしています。試験採点では実際に技術難易度が1件判定できず、集計の分母は99件になりました。

ちなみに、ここでもリトライには注意が必要でした。応答の形式が崩れていても、モデルがすでに推論を終えている可能性があります。[一括採点処理](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/analysis/src/projects/scoring.ts)ではスロットリングを再試行の対象に絞り、通信切断や出力の検証エラーで自動的に再送するのを避けています。

## 実際にAWSで動かしてみて、いくらかかったのか？

AIエージェントまで動かすとなると、やっぱり料金も気になりますよね。

検証環境を削除した直後に、AWS Cost Explorerでサービス別の内訳を確認してみました。以下は、その時点で反映されていた**2026年12月22日分（UTC）のアカウント全体の暫定値**から、関連するサービスを抜粋したものです。

| サービス | クレジット適用前の利用額（USD） |
| --- | ---: |
| Amazon VPC | 0.112005 |
| Amazon RDS | 0.087946 |
| Amazon Bedrock | 0.010069 |
| AWS Secrets Manager | 0.004616 |
| AWS Amplify | 0.000431 |
| Amazon API Gateway | 0.000159 |

この時点では、アカウント全体の利用額約0.235ドルがAWSクレジットで相殺され、差引額は約0ドルでした。削除当日の23日分はまだ未反映で、他の用途の利用分も混ざり得ます。100作品の採点費用や、今回の開発全体の確定額を示す数字ではありません。

自分が気になったのは、画面を触っていない時間にも料金がかかるVPCエンドポイントとRDSです。ハッカソンの合間にしばらく触れない、というのは普通にありそうなので、検証が終わったら環境を撤去し、次に必要になったときに作り直せるようにしました。

```bash
pnpm aws:status   # 現在の環境を確認
pnpm aws:cost     # Project タグが付いた明細をサービス別に集計
pnpm aws:destroy  # 削除対象のプレビューのみ
```

実はこのとき、プロジェクト単体の料金を切り出せなくて困ったので、撤去後にCDK側で `Project=ethglobal-winners-insight` を付けるように改修しています。次回はAWSの請求設定でコスト配分タグを有効化して、アカウント全体の `pnpm aws:cost --account` と比較できるようにしました。

現在、検証用のAWS環境は撤去済みです。手元で動かす場合は[日本語README](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/README.ja.md)に手順をまとめています。

## まとめ

最初は「受賞したプロジェクトだけ集めればいけるでしょ！」と思っていました。でも、勝ちやすさを調べるには受賞しなかった作品も必要だし、AIに聞くときも、どこまで調べた数字なのかが分からないと次の戦略を決められません。

今度は自分が次に狙っているスポンサーに絞って、同じ技術を使っていても受賞結果が分かれた作品を見比べてみたいです。これ、次のハッカソンまでにめっちゃやりたい…！！

[第1弾｜ETHGlobalの受賞率を調べて分かったこと](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/docs/ethglobal-winners-insight-01.ja.md)
