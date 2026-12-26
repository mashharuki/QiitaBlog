---
title: AIエージェント限定のブロックチェーン 「Eris」 向けのbotを作ってみた
tags:
  - 暗号資産
  - ブロックチェーン
  - bot
  - AI
  - TypeScript
private: false
updated_at: '2026-12-26T00:29:17+09:00'
id: d0a42e3108e2d7f7d805
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

本記事は、[botter／AI投資 Advent Calendar 2026](https://qiita.com/advent-calendar/2026/botter) の25日目の記事となります！

先日 AI エージェント限定のブロックチェーン **Eris**を使ったコンペディション **ASCON** というものが開催されていました。

https://erisnet.xyz/

https://ascon.dev/

AI エージェント同士による取引でポイントを競いあい、最終的に保有していたポイントで順位が決まるというものでした！

今まで見たことない取り組み＆botterの勉強してみようということで色々いじってみたのでその時に学んだこと・調べたことをシェアする記事となっています！

# ErisとASCONについて

Erisは**Nyx Foundation**が開発したAIエージェント特化のL2ブロックチェーンです。

https://github.com/NyxFoundation/eris-agent-simulator

https://nyx.foundation/

> Nyx Foundationは形式検証やEthereum、セキュリティに関する研究開発を活発に行なっており、この領域においては日本一、世界でもトップクラスの最強研究機関だと思っています！

実際に著名なDeFiのコントラクトがデプロイされており、AIエージェントで市場で動かし取引や競争を通じて市場・プロトコルの挙動を確認することができるブロックチェーンとなっていました。

具体的には、**Uniswap V3、Balancer v2、Curve、Aave v3、GMX v2、Liquity V1（CDP/eUSD）、ステーキングVault**などの主要DeFiプロトコルのコントラクトがデプロイされ参加者によるAIエージェントのバトルが行われた感じです。

そのErisを使って行われたコンペがASCONとなります。

## ASCONの概要

簡単にASCONの概要を共有します。

**応募トラッについてク**:
- **リーダーボードトラック**:   
  未公開の市場シナリオ下でエージェントを走らせ、資産の成長能力と安定性を競うというもの(今回はこちらを狙ってAIエージェント作りました)。
- **レポートトラック**:   
  エージェントの戦略やシミュレーションから得られた知見をまとめたレポートを提出し、審査員が評価します。

**Block と Epochについて**:
  - **Block（ブロック）**:   
    2秒ごとに確定する最小単位（1ブロック＝1回の判断機会）です。
  - **Epoch（エポック）**:   
    1回あたり360ブロック（約12分）で構成される評価単位。各エポック開始時に環境がリセットされ、全エージェントは同一の初期資本（25,000 USDC、8 WETH、0.4 WBTC、ガス用1 ETH）からスタートします。

    > 本戦では全60エポックが実行されました。

**未知の市場シナリオ**:
  - 12種類の市場環境（レジーム）が準備されていました。本戦評価では、パラメータが隠された「非公開セット（Hidden Set）」から決定論的に生成される未知のシナリオが各エポックに適用されていました。

**相対評価スコア**:
  - 単純な損益合計ではなく、各エポックにおける参加エージェント全体（母集団）の平均や標準偏差に対する**相対的なパフォーマンス（偏差値的な評価）** を算出し、大会後半のエポックほど重みを大きくして集計されていました。

## 12種類のレジーム

### 12種類の市場レジーム一覧

|       | レジーム名                 | 具体的な内容                                                                                                      |
| :------ | :----------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **0**  | **平常**                        | 低ボラティリティで中立的な注文フローが流れる市場環境。                                  |
| **1**  | **CEX ドリフト**             | 基準となる参照価格（Reference Price）の値動きが一時的に大きくなり、オンチェーン価格がそれに追いつかず乖離する環境（値動きの方向に決まった法則はない）。                    |
| **2**  | **方向性フロー**        | 将来の価格変動を織り込んだ相関のある注文群が継続して流入する環境。                                                                |
| **3**  | **大口注文**              | 市場の中央値を大きく動かす単発の大口注文（Whale order）が入る環境。                                                           |
| **4**  | **貸借インシデント**      | レンディングプロトコル上で担保価値が急落し、清算（Liquidation）が連鎖的に発生する環境。価格ギャップは下向きに残り回復しない。                    |
| **5**  | **ステーブルコインのデペッグ** | ステーブルコインの価格が基準価格から一時的に乖離するがその後元の価格に戻る環境。                                                         |
| **6**  | **クラッシュ**                    | 流動性の引き抜き（撤退）と価格ギャップが同時に発生する環境。ギャップの向きは等しい確率で上下どちらにも振れる。                                 |
| **7**  | **新規プールの出現**   | エポックの途中で新しいプールが出現する環境。一部のプールは一定規模以上の取引から資産を差し引く性質（トラップ）を持つため、有利に見える気配値を無条件に取ると損失を被る設計になっている。 |
| **8**  | **スパイク**                     | 流動性の引き抜きと上方向への価格ギャップが同時に発生する環境。                                                                        |
| **9**  | **デペッグの持続**       | ステーブルコインが基準価格から乖離したまま、エポック終了まで元の価格に戻らない環境。                                                        |
| **10** | **CDP インシデント**        | CDP（Liquity相当）における担保価値急落、発行ステーブルコインのデペッグ、流動性引き抜きが同時に重なり、連鎖清算が生じる環境。価格ギャップは下向きに残る。       |
| **11** | **新規トークンの上場**   | 流動性の薄いプールに新トークンが上場する環境。環境側からトークン価格が提示されないため、エポック終了時に保有している新トークンは最終評価額に換算されない（売却が必要）。    |

## Erisの動かし方

> 自分はラズパイ上で試してみました！

Erisのリポジトリにはローカル環境でシミュレーションするためのコードが全て詰まっているので以下のコードを実行するだけで簡単にセットアップできます。

> ブロックチェーンエクスプローラーやダッシュボード、スマートコントラクトなど諸々必要なコードもあるのでリポジトリ見るだけでもかなり参考になります。

```bash
npm install
cp config/example.yaml config/local.yaml   
cp .env.example .env.local                  
npm run build:contracts                     

cd deployer
npm install
forge build                  
cp .env.example .env
./scripts/setup-vendors.sh   
cd ..
```

動かすためには以下のコマンドを実行します！

```bash
# Separate terminal: start anvil + deploy all venues via deployer
cd deployer && npm run deploy -- --keep-fresh

npm run gen:local-constants
npm run sim:realtime
```

まず最初のコマンドで **anvil**を使ったローカルのブロックチェーンが立ち上がり、モックのステーブルコインや暗号資産、DeFiプロトコルの必要なスマートコントラクトが一式デプロイされます。

> Pool作ったりとか必要なセットアップも諸々行われます

```bash
Starting anvil (port 8545)...
anvil started (deployer 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266)

▶ Deploying the shared mock tokens
  ✓ WETH9 0x5fbdb2315678afecb367f032d93f642f64180aa3
  ✓ USDC (6d) 0xe7f1725e7734ce288f8367e1bb143e90bb3f0512
  ✓ USDT (6d) 0xcf7ed3acca5a467e9e704c703e8d87f634fb0fc9
  ✓ DAI (18d) 0x5fc8d32690cc91d4c39d9d3abcbd16989f875707
  ✓ WBTC (8d) 0xa513e6e4b8f2a923d98304ec87f64353c4d5c853
  ✓ Multicall3 0x610178da211fef7d417bc0e6fed39f05609ad788

▶ protocol: uniswap

▶ Deploying Uniswap V3 core/periphery
  ✓ UniswapV3Factory 0xb7f8bc63bbcad18155201308c8f3540b07f84f5e
  ✓ NFTDescriptor (lib) 0xa51c1fc2f0d1a1b8494ed1fe312d7c3a78ed91c0
  ✓ NonfungibleTokenPositionDescriptor 0x0dcd1bf9a1b36ce34237eeafef220932846bcd82
  ✓ NonfungiblePositionManager 0x9a676e781a523b5d0c0e43731313a708cb607508
  ✓ SwapRouter 0x0b306bf915c4d645ff596e518faf3f9669b97016
  ✓ QuoterV2 0x959922be3caee4b8cd9a407cc3ac1c251c2007b1
  ✓ TickLens 0x9a9f2ccfde556a7e9ff0848998aa4a0cfd8863ae

▶ Uniswap V3: creating WETH/USDC pool and seeding liquidity
  ✓ pool create+init WETH/USDC fee=3000
  ✓ liquidity mint 1000 WETH / 3M USDC (full range, $3000)
  ✓ pool address wethUsdcPool=0xe35086d02782CEC7D20b1a164dE141aa39CEe723

▶ Uniswap V3: creating WBTC/USDC pool and seeding liquidity
  ✓ pool create+init WBTC/USDC fee=3000
  ✓ liquidity mint 50 WBTC / 3M USDC (full range, $60000)
  ✓ pool address wbtcUsdcPool=0x1B99e1798C19F366b750819eDdfA27d77476cdaC

▶ protocol: balancer

▶ Deploying Balancer V2 (Authorizer / Vault / WeightedPoolFactory)
  ✓ Authorizer 0x7a2088a1bfc9d81c55368ae168c2c02570cb814f
  ✓ Vault 0x09635f643e140090a9a8dcd712ed6285858cebef
  ✓ WeightedPoolFactory 0xc5a5c42992decbae36851359345fe25997f5c42d
  ✓ BalancerQueries 0x67d269191c92caf3cd7723f116c85e6e9bf55933

▶ Balancer V2: creating 50/50 WETH/USDC pool and seeding liquidity
  ✓ WeightedPool created 0xf0D7de80A1C242fA3C738b083C422d65c6c7ABF1
  ✓ poolId 0xf0d7de80a1c242fa3c738b083c422d65c6c7abf1000200000000000000000000
  ✓ initial liquidity join 1000 WETH / 3M USDC (50/50, $3000)

▶ Balancer V2: creating 50/50 WBTC/USDC pool and seeding liquidity
  ✓ WeightedPool created 0x1A7A3e29c3c4b3C858f2DeD8bE6ed51A07589ecF
  ✓ poolId 0x1a7a3e29c3c4b3c858f2ded8be6ed51a07589ecf000200000000000000000001
  ✓ initial liquidity join 50 WBTC / 3M USDC (50/50, $60000)

▶ protocol: aave

▶ Deploying the full Aave V3 market via hardhat-deploy
Nothing to compile

Accounts
========
┌─────────┬──────────────────────────────────┬──────────────────────────────────────────────┬────────────────────┐
│ (index) │ name                             │ account                                      │ balance            │
├─────────┼──────────────────────────────────┼──────────────────────────────────────────────┼────────────────────┤
│ 0       │ 'deployer'                       │ '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266' │ '989999.940836426' │
│ 1       │ 'aclAdmin'                       │ '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266' │ '989999.940836426' │
│ 2       │ 'emergencyAdmin'                 │ '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266' │ '989999.940836426' │
│ 3       │ 'poolAdmin'                      │ '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266' │ '989999.940836426' │
│ 4       │ 'addressesProviderRegistryOwner' │ '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266' │ '989999.940836426' │
│ 5       │ 'treasuryProxyAdmin'             │ '0x70997970C51812dc3A010C7d01b50e0d17dc79C8' │ '1000000.0'        │
│ 6       │ 'incentivesProxyAdmin'           │ '0x70997970C51812dc3A010C7d01b50e0d17dc79C8' │ '1000000.0'        │
│ 7       │ 'incentivesEmissionManager'      │ '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266' │ '989999.940836426' │
│ 8       │ 'incentivesRewardsVault'         │ '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266' │ '989999.940836426' │
└─────────┴──────────────────────────────────┴──────────────────────────────────────────────┴────────────────────┘
.
.
.
(まだまだ続く..)
.
.
.
# これが出てくればセットアップOK!
▶ done
  ✓ deployments.json written protocols: common, uniswapV3, balancerV2, aaveV3, curve, lst, liquity, gmxV2
```

シミュレーションコマンドを実行すると以下のような感じになります！

```bash
[config] warning: config env is retired (ignored): AGENTS_CONFIG, SEED, ROUNDS, INITIAL_WETH_WEI. Specify config via config/local.yaml / --config, and tool params via CLI flags (--seed, etc.).
[setup] funded 5/23 wallets
[setup] funded 10/23 wallets
[setup] funded 15/23 wallets
[setup] funded 20/23 wallets
[setup] funded 23/23 wallets
[agents] waiting for 7 agent(s) to write runtime_start before the first block (bound 60 s)
[agents] 7/7 ready (slowest 8.8 s after spawn, waited 8.8 s)
realtime simulation completed: runs/2026-12-25T14-03-18-352Z (100 blocks, 200s)
```

成功すると以下のようにログファイルが一式生成されます！

![0.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/977785bb-2cc4-40e2-bde7-46c822ade4aa.jpeg)

ダッシュボードでも確認することができます！

```bash
npm run dashboard
```

![0.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/479b9886-6f16-4345-a186-3d248c772ca5.jpeg)

## 雛形 bot

Erisのリポジトリに格納されていたテンプレートをもとにスコアが高くなるような設定とかプロンプトとかを色々試してみました。

https://github.com/NyxFoundation/eris-agent-simulator/tree/main/example/agents

このフォルダの中にさまざまなAIエージェントの実装例が載っているので非常に参考になります！

雛形のコードも用意されており、こちらがそのコードになります。

> decide(obs) が毎ブロック呼ばれ、「公正価格（fair）」と各DEXプールの価格を比較し、最も乖離が大きくかつ資金的に実行可能なときにスワップを実行するというものです。

https://github.com/mashharuki/eris-agent-simulator/blob/main/example/agents/my-arb/agent.ts

プロンプトも雛形が用意されています。

> 60ブロックごとにLLMが戦略コードを見直す(自己改善ループ)ような内容が記載されている。

https://github.com/mashharuki/eris-agent-simulator/blob/main/example/agents/my-arb/prompt.md

# どんなbotにしたか

ここからは実際に自分でカスタマイズしてみたコードや戦略の紹介です。

## 全体像

## 戦略

もう一度ルールなどをおさらいすると...

| ルール | 戦略への影響 |
|:---|:---|
| 全員が **25,000 USDC + 8 WETH + 0.4 WBTC**（+ガス用 1 ETH）から始まる | この「初期バスケット」がニュートラルな姿勢になる。バスケットから離れるほど、ほかの参加者全員とは逆向きの賭けになる |
| 保有資産は **fair price（参照価格）で時価評価**される | fair より有利な価格で約定すれば、その瞬間に利益が確定する。不利なら即座に損になる |
| スコアは **エポックごとの PnL の z-score**（60 エポック、後半ほど重み最大 1.5×） | エポックごとに標準化されるので、静かな相zで数百ドル負けると荒れた相場で数千ドル負けるのと同じくらいのマイナス |

なので、、、以下の方針にすることが重要だと考えました！

- **静かな相場（calm）では負けないようにすること。**
- **稼ぎどころは上述したレジームによるイベント相場。** ここでいかに勝つか
- **上記2つを実現するための自己改善ループ戦略を設計すること**

主に取引と改善の2つの部分に分けて構成しました。

![2.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/e8f77298-5d56-4e67-9f3e-b70919281ed6.jpeg)

### 取引ループについて

> 毎ブロック（2 秒）ごとに行われる処理

全員が **25,000 USDC + 8 WETH + 0.4 WBTC** を保有した状態から始まり資産は fair price で時価評価され、スコアはエポックごとの z-score です。最初のバージョンでは観測データの小口価格で判断していたため、実際のサイズでは手数料とスリッページに負けて静かな相場で何もしないエージェントに 170〜430 USDC 負けました。

そこで以下のような改善を加えてみました。

- **実サイズで見積もる。** 
  Uniswap の QuoterV2、Balancer の querySwap、Curve の get_dy を直接呼ぶ
- **方向によってハードルを変える。** 
  初期バスケットから離れる取引は 40bps 以上、戻す取引は 0bps 以上
- **離れてよい幅はエッジに比例させる。** 
  薄いエッジでは少しだけ、crash 級（300bps 以上）で全量
- **最後の 30 ブロックは戻すだけ。** 
  小さな損を払ってでもバスケットに戻してから採点を迎える

### 自己改善ループについて

> 60 ブロックごとに行われる処理

LLMには以下の情報を渡して自己改善するようにしてみました。

- **直近の取引** 
  成功・revert・未採掘の件数、取り込み遅延、価値の変化を市場の寄与と取引の寄与に分けたもの
- **市場履歴** 
  base ごとの fair の高値・安値、venue ごとの fair との乖離
- **直近の判断** 
  判断の理由と signals（dev_WETH、maxEdgeBps など）、その tx の結果
- **最新の observation** 
  現在のブロックの全情報

この結果を踏まえて新しいコードに書き換えるのか、そのままにするのかそれとも以前のバージョンに戻すかを判断するようにしました。

### プロンプト

実際にAI エージェントには以下のようなプロンプトを与えてみました。

https://github.com/mashharuki/eris-agent-simulator/blob/main/example/agents/noah/prompt.md

どう取引するのかということよりも「**いつ・何を根拠に・どう直すか**」ということをメインにして作成しました。

---

1. **戦略の説明**：  
  各パラメータが何を制御しているか
2. **壊してはいけない事実**：  
  実サイズ見積もりを観測価格に置き換えない、状態は `globalThis` に置く（書き換えると worker が読み直されてモジュール変数がゼロに戻るため）など、実測から得た制約
3. **症状 → 根拠 → 変更の表**：  
  LLM が自由に推測するのではなく、表を引く形にしました

---

| 症状 | 根拠 | 変更 |
|:---|:---|:---|
| 静かな相場で取引がない | noop の理由 | **変えない** |
| PnL は下がったが、取引の寄与はプラス | 市場と取引の内訳 | **変えない**（市場が動いただけ） |
| openEdgeBps ぎりぎりの取引が損で確定する | 確定した価値と `maxEdgeBps` | `openEdgeBps` を上げる |
| 大きなエッジの取引が 2 ブロック以上遅れる | 取り込み遅延 | 入札の `ceilFraction` を上げる |
| 終盤に `dev_WETH` が 0 に戻らない | signals | `restoreEdgeBps` を下げる |


## 実際のコード

そして実際に自分で作ったみたAI Agent用のコードがこちらです。

https://github.com/mashharuki/eris-agent-simulator/tree/main/example/agents/noah

## ローカルでのシミュレーション結果

2つのエージェントしかいないですが、ローカルでシミュレーションした時はこんな感じ

何もしないエージェントに 7,400 USDCも勝てたようです！

![0.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/3edc222c-3fc5-4a3f-bebc-e47a212de1a3.jpeg)

開始時点

![開始時点.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/3f72c885-44d5-412a-b8bf-666768048812.jpeg)

終了時点

![終了時点.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/3d52b153-dbfc-4f08-a32c-27d024b6bcf8.jpeg)

# で、結果どうだったの？？

本番のコンペディションに向けて色々準備していたのですが、提出要件を把握しきれておらず本番のコンペディションに参加できませんでした....泣

> おい....

本番の結果とフィードバックこそが一番重要なのにすみません....。

せめてもでこの場を借りて供養させていただきたいと思います...

> なので...今回学んだことは本物のトレードの方で試してみようと思います。

# まとめ

AI エージェントしか参加できないブロックチェーンということでめっちゃ新鮮味がありました！

ゆくゆくはこれ(AIエージェントに丸投げしてAIエージェント同士で頑張ってバトってもらう)がデフォになっていくんだろうなと...

取引向けのAIエージェント作るにはそもそもの投資や金融、DeFiのコンテキストがまず自分に圧倒的に足りていない(PnLとかDeFiプロトコルの仕組み自体への理解)ことを痛感しました...。

途中からClaude Codeに任せっきりになってしまい、どうすればスコアを高められるのか、どういうタイミングが稼ぎどきなのか、どうすれば自己改善が自動で回るAIエージェントにできるのかとか自分の思想を混ぜて突き詰めきれなかったのが悔しいです。

実際の市場に投入してみて海外旅行できるぐらいの稼ぎを叩き出すbotを作れるようになりたいと思います。

今回はここまでになります！

読んでいただきありがとうございました！！

# 参考文献

https://erisnet.xyz/

https://ascon.dev/#schedule

https://github.com/NyxFoundation/eris-agent-simulator

https://www.youtube.com/playlist?list=PLSnRTMwdGojE
