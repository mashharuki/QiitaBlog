---
title: ETHGlobalの受賞率、2022年は54.8%→2026年は15.2%！ 勝つのが難しすぎて2万作品を分析してみた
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

突然ですが、最近ハッカソンで勝つのめちゃくちゃ難しくないですか…？？

僕はよく ETH Globalというハッカソンプラットフォームを利用するのですが、年々レベルが上がってきている感じがしています。

https://ethglobal.com

**これって自分が勝てなくなってきたから、そう感じているだけなのでは…？？**

気になったので[ETHGlobal Showcase](https://ethglobal.com/showcase) の提出作品を集めて開催年ごとに受賞率を出してみました。

調べてみると...

**2022年は54.8%。<br/>それが2026年は、なんと15.2%…！！**

| 開催年 | 大会数 | 提出作品数 | 受賞作品数 | 受賞率 | 1大会あたりの平均提出数 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2022 | 15 | 3,201 | 1,753 | 54.8% | 213.4 |
| 2023 | 13 | 3,895 | 2,036 | 52.3% | 299.6 |
| 2024 | 14 | 3,692 | 1,896 | 51.4% | 263.7 |
| 2025 | 9 | 3,688 | 1,222 | 33.1% | 409.8 |
| 2026 | 9 | 4,042 | 613 | **15.2%** | **449.1** |

> ここでいう受賞率は提出作品のうち、賞またはファイナリストの記録がある作品の割合です。1作品が複数の賞を取っても1件。その年の対象大会の作品を合わせて計算しています。
>
> あとプライズの賞によってはかなり緩いものもあるためそれで受賞率が上がっているのかも...。それにしても落ちすぎ...

[集計データ](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/frontend/public/dashboard.json) ｜ [集計に使っているSQL](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/db/query/api/trends.sql)

競争が激しくなってきている中、どんなプロダクト作れば勝てるのか？<br/>もっと調査が必要だと感じました。

この分析のために[Context.dev](https://context.dev/) とAWSを使って、過去72大会・20,142作品を検索できるOSS **ETHGlobal Winners Insight** を作ってみました！！

> 本プロジェクトでは、[Context.devのアンバサダープログラム](https://www.context.dev/ambassadors)を通じてAPIクレジットの提供を受けています。

**GitHub**

https://github.com/mashharuki/ethglobal-winners-insight

**デモ動画**

https://www.youtube.com/watch?v=THkcNJL5fQo

##  ETHGlobal Tokyo 2026で「AI」と書いてWorldの賞を取った3作品、何を作っていたのか？

自分が次の大会でWorldのプライズを狙うなら、最初に調べたいのはどんな場面で本人確認が必要になったのかというところです。まずは東京大会を例にこんな質問から始めてみます。

> ETHGlobal Tokyo 2026でAI・DeFi・Walletに言及した作品の受賞率を比較して。受賞した作品の具体例も見たい！

ここでは、[テーマ比較用のSQL](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/db/query/api/topic-rates.sql)と同じ条件で[ ETHGlobal Tokyo 2026の公開データ](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/data/public/tokyo2026/projects.json)を集計し直しました。

| タイトル・タグラインに含まれる単語 | 提出作品数 | 受賞作品数 | 受賞率 |
| --- | ---: | ---: | ---: |
| 大会全体 | 254 | 29 | 11.4% |
| AI | 73 | 6 | 8.2% |
| DeFi | 9 | 0 | 0.0% |
| Wallet | 19 | 2 | 10.5% |

英単語単位で、大文字・小文字を区別せずに検索しています。AIとWalletの両方に該当する作品は両方に入ります。DeFiと書かずにDEXやレンディングの仕組みを作っている作品もあり得るので「DeFi系は全部落ちた」とは読めません。

自分が面白いと思ったのはこの先です。

「AI」を含む受賞作6件のうち、次の3件にはいずれもWorldからの受賞記録がありました。

- [Airlock](https://ethglobal.com/showcase/airlock-ph6bx) は、AIエージェントが行動するときに人間の同意をどう挟むか。
- [Lifeline](https://ethglobal.com/showcase/lifeline-mygz6) は、エージェントが後払いでサービスを使ったとき、誰が支払いの責任を負うのか。
- [Surety](https://ethglobal.com/showcase/surety-ms4gx) は、お金を預けたエージェントが騙されたとき、損失をどう補償するか。

実行する前の同意、実行したあとの支払い、失敗したときの補償。切り取っているタイミングがそれぞれ違うんですよね。

## 技術的に難しい作品ほど受賞しているのか？ 100作品で試してみた

技術的に難しいことに挑戦した作品ほど受賞しているのであれば、自分もそこに開発時間を突っ込みたい。

> ただ、実際どうなんだろう…？？

47大会から100作品を選び、**Amazon Bedrock**の**Nova 2 Lite**に作品の提出文を読んでもらいました。候補全体の受賞・未受賞の比率に合わせて抽出し、採点時には受賞フラグや賞一覧、作品URLを入力項目から外しています。

評価の目安は「3」が複数の要素を統合したもの、「5」が複雑な技術課題に対して独自に実装したもの。「4」はその中間です。100作品のうち41作品に受賞記録があり、技術難易度を判定できたのは99作品でした。

> 技術評価については、以下のAgent SKILLを参考に判断させています。
> 
> https://github.com/austintgriffith/ethglobal-judge

| AIが評価した技術難易度 | 作品数 | 受賞作品数 | 受賞率 |
| --- | ---: | ---: | ---: |
| 1 | 1 | 0 | 0.0% |
| 2 | 5 | 1 | 20.0% |
| 3 | 52 | 18 | 34.6% |
| 4 | 35 | 20 | 57.1% |
| 5 | 6 | 2 | 33.3% |

お、3から4に上がると受賞率も上がってる！！ と思ったら、5になると下がってる…

5と評価されたのは6作品だけなので、ここで「4を狙うのがベスト！」と言うのはさすがに早いです。大会ごとに受賞率も違いますし、何より今回AIが読んだのは提出文です。GitHubのコードを読んだり、実際に動かしたり、プレゼンを見たりして採点したわけではありません。

むしろ次に自分が見たいのは、**難易度4と評価されても受賞しなかった15作品と、同じ4で受賞した20作品の違い**です。

- 実装上の工夫をデモで見せられていたのか。
- 解決したい課題が最初の数秒で伝わったのか。

ここまで比較できたら、ハッカソン当日の時間の使い方も変わってきそうです。

なお、公開データには説明文・実装方法の全文や審査コメントを含めていません。この表はローカルに保存した試験採点結果から集計したもので、GitHubの公開JSONだけでは再現できません。

[抽出処理](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/analysis/src/projects/selection.ts) ｜ [採点プロンプト](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/apps/analysis/src/projects/agent.ts) ｜ [比較用のSQL](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/packages/db/migrations/0003_judge_comparison.sql)

## そもそも、参加する大会によって勝ちやすさが違うのでは？

ここで冒頭で紹介した表の話に戻ります。

2024年は14大会で3,692作品。翌年は9大会しかないのに3,688作品。大会数が5つ減っているのに年間の提出数はほぼ同じです。2026年には1大会あたりの平均が約449作品まで増えています。

> 2027年はオフライン開催も4回に減ってさらに難易度が上がりそう...

受賞率の数字を見ると、2022〜2024年が本当にピークだったなと改めて痛感…。

ただ、オンラインと現地開催の構成が年によって異なります。集計対象が変わっただけでも受賞率は動くのでもう少し条件をそろえてみます。

### ETHOnlineだけに絞るとどうなる？

| 大会 | 提出作品数 | 受賞作品数 | 受賞率 |
| --- | ---: | ---: | ---: |
| [ETHOnline 2024](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/data/public/ethonline2024/projects.json) | 417 | 161 | 38.6% |
| [ETHOnline 2025](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/data/public/ethonline2025/projects.json) | 633 | 62 | 9.8% |
| [ETHOnline 2026](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/data/public/ethonline2026/projects.json) | 812 | 63 | 7.8% |

面白いのは、受賞率が下がった経緯が年によって違うことです。

2024年から2025年にかけては、提出作品が増える一方で受賞作品が161件から62件に減りました。ところがその翌年は、受賞作品が62件から63件に。

**提出作品は179件増えてるのに、受賞作品は1件しか増えてない…！！**

では、肝心のスポンサー賞の受賞状況はどうなったのか。

全対象大会に戻って、各作品の受賞明細からファイナリストを除いた行数も数えてみました。

| 開催年 | スポンサー賞の受賞記録 |
| --- | ---: |
| 2024 | 2,978件 |
| 2025 | 1,464件 |
| 2026 | 671件 |

## 次の大会に向けて、受賞作品達をどう見るか

![dashboard-ja.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/0d1cbe8b-805d-4f8d-8892-7665d3a2ceff.png)

今回作ったダッシュボードでやりたかったのは、スポンサーを起点に過去の大会を横断して、気になった作品を開いて最終的には元のShowcaseでデモまで見ることです。

> これを毎回手作業でやるのがなかなか大変だったので、まとめて検索できるようにしました。

### 実際に受賞作品を探してみる

デモ動画では「NpmGuard」と入力しています。  

すると、CannesとLisbonの2件がヒットします。

![lisbon-awards.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/2c17c9e1-12b1-4ddf-9eeb-e992d75bf73a.png)

[LisbonのNpmGuard](https://ethglobal.com/showcase/npmguard-wt7wh) は、AIエージェントがnpmパッケージを調べ、検証可能な結果をオンチェーンに公開するという作品です。受賞したのはこちらの2つ。

| スポンサー | プライズ |
| --- | --- |
| 0G | Keep Building on 0G |
| World | Identity Check Beta Test -- Continuity（2位） |

一方、[Cannesのnpmguard](https://ethglobal.com/showcase/npmguard-aeihd) にはENSの賞とファイナリストの記録があります。

特に気になったのは、**npmパッケージの安全性を調べるプロダクトのどこで、Worldの本人確認が必要になるんだろう？** という点です。作品名と一言紹介だけだと自分にはそこが分かりませんでした。

ここまで絞れると、次にデモを見るときは

- 「誰が何をする瞬間に本人確認が入るのか」
- 「それがないと何が困るのか」

にフォーカスして分析できますよね！

自分がスポンサーの技術を取り入れるときにもまさにそこを考えたいんですよね。

「こういう使い方あるのか」と思わせるぐらいじゃないとプライズもらえないと思っています...。

## 実際に触ってみた感想と、次にやりたいこと

今回一番痛感したのは受賞作の一覧を見て「この技術、最近よく見るなあ」で終わっていたら、めちゃくちゃもったいないということです。

例えば次のハッカソンで、AIエージェントに支払いを任せるプロダクトを作るとします。

自分だったら、つい「エージェントが自動で支払いまでやってくれました！！」という正常系のデモを作って満足してしまいそうです。

でも、 ETHGlobal Tokyoの受賞作を見たあとだと、**「じゃあ、エージェントが間違えて予算を超える決済をしようとしたら？」** というところまで見せたくなります。

最初に予算を設定する。予算内の決済は自動で通る。

**次に、わざと予算を超える決済を投げる。**

そこで初めて本人確認の画面が出て、本人が拒否したら決済は止まる。

これなら、なぜそこに本人確認が必要だったのかを実際に動くところで見せられそうですよね。

成功パターンだけじゃなくて失敗パターンにも対応できて(ちゃんと動いているか)いるのがポイントですね。

コア機能に絞ってしっかり作り込むのがポイントだなと改めて感じました。

次はファイナリストのデモ動画やプレゼンスライドも見比べて、課題の説明にどれくらい時間を使っているのか、どのタイミングで技術的な優位性を見せているのかを分析してみたいです。

AI評価も対象を増やして、同じ大会や同じスポンサーの中で比較してみたいと思っています！

## 自分の大会でも試してみたい方へ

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

冒頭の年別の数字も、リポジトリ直下で以下を実行すれば確認できます。大会別のデータを年ごとに足し合わせてから受賞率を計算しています。

```bash
node --input-type=module <<'JS'
import { readFileSync } from "node:fs";

const { events } = JSON.parse(readFileSync("apps/frontend/public/dashboard.json", "utf8"));
const rows = [];
for (let year = 2022; year <= 2026; year++) {
  const eventsInYear = events.filter(e => e.startedOn?.startsWith(String(year)));
  const submissions = eventsInYear.reduce((n, e) => n + e.submissions, 0);
  const winners = eventsInYear.reduce((n, e) => n + e.winners, 0);
  rows.push({
    year, events: eventsInYear.length, submissions, winners,
    rate: (100 * winners / submissions).toFixed(1) + "%",
  });
}
console.table(rows);
JS
```

一覧の2ページ目でいきなりハマった話やAIに受賞結果を渡さず採点する方法は、[第2弾｜Context.devとAWSで20,142作品をどう集めて分析したか](https://github.com/mashharuki/ethglobal-winners-insight/blob/main/docs/ethglobal-winners-insight-02.ja.md) にまとめました。

## まとめ

今回はContext.devとAWSを使って、ETHGlobalの過去72大会・20,142作品から受賞傾向を分析できるOSSを作ってみました！

最近本当にハッカソンで勝つのが難しくなってきたので、次に参加するときはアイディア出しの段階からこのダッシュボードを使ってみようと思います。

同じようにETHGlobalに挑戦している方がいたら、ぜひ[自分が参加した大会](https://github.com/mashharuki/ethglobal-winners-insight/tree/main/data/public)を開いてみてください。「この作品のデモ、めっちゃ良かったよ！」というのがあったら、ぜひ教えてほしいです！！

どんなに難しくなっても、やっぱりETHGlobalで勝って自分の技術力を証明したいというエゴはまだ抑えられない…。

でも、その想いがあるから、なんとか食らいついて頑張っていこうというモチベになっているので、これからも挑戦は続けていこうと思います！！

