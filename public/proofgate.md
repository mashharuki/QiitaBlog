---
title: AIが生成したAWS CDKのコード、本当に安全？ Kiro × Lean 4で数学的に安全性を検証するツールを作ってみた！
tags:
  - AWS
  - CDK
  - IAM
  - lean
  - Kiro
private: false
updated_at: '2026-12-16T23:23:36+09:00'
id: c265e89881b20e74e376
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

この記事は [AWS Community Builders Advent Calendar 2026](https://qiita.com/advent-calendar/2026/aws-community-builders) の17日目の投稿です！

---

開発者ロールに S3 の読み取り権限は付けていません。

ところが、このロールで Lambda 関数を作成しS3 を読める実行ロールを指定できたらどうでしょうか？

**開発者が書いたコードからLambda 経由で S3 のデータを読める可能性がありますよね。**

こうした権限の組み合わせをCDKのデプロイ前に見つけたくて、Kiroween Hackathon 2026 で AWS CDK プラグイン **ProofGate** を作りました！

ProofGate は `cdk synth` が生成する CloudFormation テンプレートを調べます。

そして指定した S3 バケットへの意図しないアクセスにつながりうる権限の組み合わせを見つけるとエラーで開発者に教えてくれるというものです。

https://github.com/mashharuki/proofgate

https://devpost.com/software/proofgate-zb16u7

## S3 の権限を変えずに指摘が消えた理由

[デモの CDK アプリ](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/src/app.ts)をそのまま合成すると成功します。

ProofGate を有効にすると同じコードでも `PG-IAM-004` というエラーが出てデプロイが中止されます。

![通常の合成は成功し、ProofGate を有効にすると PG-IAM-004 で停止する](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/fbb13db6-8c42-414d-b575-fca494307970.png)

診断に登場するのは次の2つのロールです。

| ロール | デモで設定した権限と信頼関係 |
| --- | --- |
| 開発者用の `DeveloperRole` | Lambda 関数を作成・更新・実行できる。<br/>実行ロールに `ProtectedDataRole` を指定できる |
| データ用の `ProtectedDataRole` | Lambda を信頼し、保護バケット内のオブジェクトに `s3:GetObject` と `s3:PutObject` を許可する |

ここで注目したのが、開発者ロールに付けた次の許可です。

```ts
developer.addToPolicy(
  new PolicyStatement({
    effect: Effect.ALLOW,
    actions: ["iam:PassRole"],
    resources: ["arn:aws:iam::*:role/proofgate-protected-data-role"],
  }),
);
```

[`iam:PassRole`](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html) は、AWS サービスを設定するときに、同じアカウントの IAM ロールをそのサービスに渡すための許可です。今回、データ用ロールを引き受けて S3 を読み書きするのは Lambda です。

デモでは開発者がこのデータ用ロールを渡す必要はありません。そこで[上の許可だけを削除](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/fix.patch)すると、**Lambda 用の S3 権限を残したまま、検査付きの合成が通りました。**

## AWS にデプロイせずに試す

[リポジトリ](https://github.com/mashharuki/proofgate)の **Code → Codespaces → Create codespace on main** から環境を作り、セットアップが終わったら次のコマンドを実行します。AWS の認証情報は不要です。

```bash
node scripts/demo-fix.mjs --app-dir ~/proofgate-npm-demo
```

[デモスクリプト](https://github.com/mashharuki/proofgate/blob/e2ffb05/scripts/demo-fix.mjs)が一時コピーに修正を加え、再合成まで実行します。以下は ProofGate 1.3.2 での出力の抜粋です。**2回目の合成で `exit 1` が出れば想定どおりです。**

```bash
step 1/4 plain synth: exit 0 (as expected)
step 2/4 gated synth: exit 1, PG-IAM-004 (as expected)
step 3/4 fix: removed the iam:PassRole statement (examples/vulnerable-app/fix.patch)
step 4/4 gated synth of the fixed stack: exit 0 (as expected)
```

<details>
<summary>手元で記事と同じバージョンを試す</summary>

Codespaces の `main` は更新されるので、バージョンを固定したい場合はこちらを使ってください。Node.js 26 と elan を用意し、`PATH` に通しておきます。初回は Lean のダウンロードとライブラリのビルドに時間がかかります。

確認環境は Node.js 26.13.1、Lean 4.31.0、aws-cdk-lib 2.277.0、CDK CLI 2.1148.1 です。

```bash
git clone https://github.com/mashharuki/proofgate.git proofgate-demo-src
cd proofgate-demo-src
git checkout --detach e2ffb0572e142675b916db861bd80437db821866
demo_dir="$(mktemp -d)"
node scripts/prepare-npm-demo.mjs "$demo_dir" 1.3.2
(
  cd "$demo_dir" &&
    npm install --ignore-scripts --no-audit --no-fund &&
    ./node_modules/.bin/tsc -p tsconfig.json
) && node scripts/demo-fix.mjs --app-dir "$demo_dir"
```

</details>

## Lean 4 で何を証明したのか

一番苦労したのは、IAM のどの情報を使って「経路がある」と判定するかを決めるところでした。

ProofGate は [CDK の合成時検査](https://docs.aws.amazon.com/cdk/v2/guide/policy-validation-synthesis.html)を使い、テンプレートごとにロール、許可、信頼関係を取り出します。このデータと保護対象のバケットをまとめたものをここでは「モデル」と定義しています。

デモのように別のロールを渡す経路では、次の4条件がすべてそろうかを調べます。

| 条件 | デモで該当した設定 |
| --- | --- |
| ① 開発者が対象ロールを渡せる | `iam:PassRole` の対象にデータ用ロールが含まれる |
| ② 開発者にサービスの起動に関わる許可がある | `lambda:CreateFunction` |
| ③ 対象ロールがそのサービスを信頼している | 信頼先が `lambda.amazonaws.com` |
| ④ 対象ロールに保護バケットへの操作が許可されている | バケット内のオブジェクトを読み書きできる |

ここで定理証明支援系の Lean 4 を使いました。検証は2段階です。

- **判定ロジックの検証**  
  どんなモデルでも、[仕様](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Spec.lean#L117)を満たす「起点ロール・対象ロール・バケット」の組と、Lean の判定関数が報告する組が一致することを[定理 `findings_iff`](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Eval.lean#L421)で証明しました。
- **合成時の検証**. 
  今回のモデルを TypeScript と Lean に渡し、それぞれが計算した指摘一覧が一致するかを確認します。不一致なら合成を止めます。

<details>
<summary>Lean で書いた PassRole の判定ルールを見る</summary>

`p` が起点ロール、`t` が対象ロール、`b` が保護バケットです。`∧` は「かつ」、`∃` は「条件を満たす値が存在する」を表します。

```lean
def EscalatesTo (m : Model) (p t : Role) (b : String) : Prop :=
  t ∈ m.roles ∧ t.id ≠ p.id ∧ t.id ∉ m.exempt ∧
  (∃ x, RoleIdent t x ∧ Allowed p.stmts "iam:passrole".toList x) ∧
  (∃ svc, CanLaunch p svc ∧ Trusts t svc) ∧ Reaches t b
```

2行目で、対象がモデル内の別ロールであり、検査の除外対象に入っていないことを確認します。3行目が①、最後の行が②〜④です。`CanLaunch` と `Trusts` に同じ `svc` を渡すことで、起動するサービスと信頼先が一致することを表しています。

</details>

:::note warn
**合成が通っても、AWS 環境全体の安全性は保証できません。**

たとえば②ではアクション名だけを照合するので、`Resource` で対象を絞っていても指摘が出ることがあります。逆に、2つのロールが別々のテンプレートにあるとその間の経路は追えません。抽出時に情報が抜ければ、TypeScript と Lean の両方が同じ経路を見逃す可能性もあります。
:::

実際のアクセス可否には明示的な拒否や組織のサービスコントロールポリシー（SCP）なども影響します。詳しくは [ProofGate の検査範囲](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)と [AWS のポリシー評価ロジック](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)を参照してください。

## Kiro と作ったテストで旧版の見逃しが532件見つかった

Kiro と一緒に、IAM の設定を自動生成して、製品とは別に実装した判定プログラムと結果を比べるテストを作りました。[生成した2,000件のうち、旧版が経路を見逃したのは532件](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md#L36)です。

![同じテストで見逃しが532件から178件、最後に0件へ減った](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/3bc51e8b-701e-4807-8ea5-df88b76de7c0.png)

まず、IAM の [`?` が任意の1文字に一致する](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html)ように修正すると見逃しは178件に減りました。残りの原因が S3 の判定です。

旧版はバケット内の全オブジェクトを代表するつもりで、`bucket/*` という**文字列を1つだけ**用意していました。これを許可パターンの `bucket/reports/*` と照合しても`reports/` がないので一致しません。

でも`bucket/reports/2026.csv` なら両方のパターンに一致します。そこで、**両方のパターンに一致するオブジェクト ARN が1つでもあるか**を調べるように変更しました。同じ2,000件を再実行したところ、見逃しは0件になりました。

### テストの予想が間違っていたこともある

Kiro との開発で役に立ったのが、**実装前にテスト結果の予想をコミットしておく**ことです。

たとえば、ロールを作成できる範囲が `role/ci-*`、ポリシーを付けられる範囲が `role/data-*` なら、両方に該当するロールはないと予想しました。ところが、テストケース RS-70 で指摘が出ました。

見落としていたのは、どちらの ARN もアカウント部分が `*` だったこと。さらに [IAM ロールの Path](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateRole.html) には `:` を含められます。たとえば次の3行目は、ProofGate のモデル上で上の2パターンに一致します。

```bash
arn:aws:iam::*:role/ci-*
arn:aws:iam::*:role/data-*
arn:aws:iam::123456789012:role/ci-x:role/data-y
```

2行目の最初の `*` が `123456789012:role/ci-x` までを含むと考えると後ろに `:role/data-y` が残ります。

Kiro も最初は誤検出と判断しました。事前の予想を残していたおかげでどの前提を見直したのか、[訂正の根拠まで記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md#L40)できました。ここで確認したのはモデル上の一致までで実際の AWS API では試していません。

## 既存の CDK アプリで使うには

Node.js 26 と elan を用意し、CDK アプリにプラグインを追加します。

```bash
npm install --save-exact @proofgate-cdk/cdk-plugin@1.3.2
```

合成前に既存の `app` に次の設定を追加します。  
`protectedBucketArns` には保護したいバケットの ARN を指定してください。

```ts
import { Validations } from "aws-cdk-lib";
import { ProofGateValidator } from "@proofgate-cdk/cdk-plugin";

Validations.of(app).addPlugins(
  new ProofGateValidator({
    protectedBucketArns: ["arn:aws:s3:::your-protected-bucket"],
  }),
);
```

`cdk synth` を実行し、エラーが出たら `cdk.out/validation-report.json` で診断を確認します。

| 診断 | 最初に確認すること |
| --- | --- |
| `PG-IAM-003` | 検査を完了できなかった理由。権限ポリシーの `Condition` など未対応の記述や、Lean の実行エラーを確認する |
| `PG-IAM-004` | 保護バケットへの経路。ロールを渡す許可や、既存の Lambda 関数などを変更できる権限を確認する |
| `PG-IAM-005` | IAM を変更して権限を広げられる可能性。誰がどのロールの権限や信頼関係を変更できるかを確認する |

1.3.2 で Lean がモデルから独自に経路を計算するのはデモで紹介した PassRole 型です。

既存リソースの変更や IAM の書き換えについては、TypeScript が判定した各条件の真偽値を Lean が受け取り、その組み合わせを検証します。[検証方法の詳細](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)

**初回は、指摘がなくても `cdk.out/*.template.json` を開いてみてください。** 2つのロールが同じテンプレートにあるか設定した ARN とバケット名が対応しているかがポイントです。合成時に名前が決まらないバケットは、デプロイ後の物理名を指定しても検査から漏れることがあります。

## おわりに

今回はここまでになります。

CDKのプラグインを自作してみたのは初めてだったので色々と勉強になりました。

時間切れで作り込めなかった部分やまだ形式検証の対象にできていない部分があるので、次はスタックをまたぐロールの関係も追えるようにしたいです。

手元の CDK アプリで試して、読み取れない構成や分かりづらい診断があればぜひ [GitHub の Issue](https://github.com/mashharuki/proofgate/issues) で教えてください！

読んでいただきありがとうございました！！
