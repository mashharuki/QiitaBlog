---
title: "AIが生成したAWS CDKのコード、本当に安全?？ Kiro × Lean 4で数学的に安全性を検証するツールを作ってみた！"
tags:
  - AWS
  - CDK
  - IAM
  - Lean
  - Kiro
private: true
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: true
---

同じ AWS CDK アプリで比べます。通常の `cdk synth` は成功。ProofGate を有効にすると、合成した CloudFormation テンプレートから読み取った IAM ポリシーに、別のロール経由で保護対象の S3 バケットに届きうる組み合わせがあり、`PG-IAM-004` が出て合成が止まりました。検査するのは1テンプレート内の候補です。デモは合成だけで完結し、AWS 上での操作やデータアクセスは試していません。[デモのソース](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/src/app.ts)

![synth-comparison-preview.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/fbb13db6-8c42-414d-b575-fca494307970.png)

公開 npm 版 1.3.2 で再実行したログから、判定が変わる行を抜粋します。

```text
step 1/4 plain synth: exit 0 (as expected)
step 2/4 gated synth: exit 1, PG-IAM-004 (as expected)
    ProofGate version in the CDK report: 1.3.2
step 3/4 fix: removed the iam:PassRole statement (examples/vulnerable-app/fix.patch)
step 4/4 gated synth of the fixed stack: exit 0 (as expected)
```

2026年11月18日、旧評価器を固定 seed の **2,000モデル**で検査すると、当時のオラクル（テストの期待値を計算する別実装）が指摘すると判定したケースを **532件**見逃しました。修正を2つ入れて178件、0件と減った後、そのオラクルにも別の誤りが見つかりました。[初期検証の記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/specs/proofgate-verification-hardening/summary.md)、[オラクルの修正](https://github.com/mashharuki/proofgate/commit/527a92a)

AI に CDK を書いてもらうと、構成の候補を試すのは速くなります。そこで検査コードも書いてもらったら、**その検査コードは誰が検証するのか？** ProofGate では、予想と食い違う結果が出たときに Kiro と何を調べたか、Lean 4 でどこまで証明できたかを追います。手元で動かすなら [合成だけで試す](#合成だけで試す) へ進めます。

この記事は **Kiroween Hackathon 2026** に向けて ProofGate を開発した記録で、**AWS Community Builders Advent Calendar 2026** の参加記事です。冒頭のデモと導入例は npm 版 **1.3.2** を使用します。開発中の測定には、使った版かコミットを併記します。[GitHub](https://github.com/mashharuki/proofgate)、[Devpost](https://devpost.com/software/proofgate-zb16u7)、[公式サイト](https://mashharuki.github.io/proofgate/)、[デモ動画](https://youtu.be/4JCRq6Zv5I0)、[Advent Calendar](https://qiita.com/advent-calendar/2026/aws-community-builders)

## `cdk synth` が通ったあと、IAM のどこを見るか

CDK の Pull Request では、生成されたテンプレートに IAM の許可がどう現れるかを確認できます。たとえば、データ処理用のロールについて「Lambda が使う」「このバケットのオブジェクトを読み書きする」までは、担当サービスの要件として説明できます。次に、**どの主体がこのロールを使うサービスを設定できるか**を見ると、レビューする範囲が広がります。

IAM ロールは、引き受けた主体やサービスが使う権限のまとまりです。信頼ポリシーは誰がロールを引き受けられるかを定め、権限ポリシーは引き受けたロールで何ができるかを定めます。`iam:PassRole` は、AWS サービスの設定で、そのサービスと同じアカウントにあるロールを指定するための許可です。`sts:AssumeRole` では呼び出し元がロールを引き受けます。実効権限は、個々のリクエストの文脈と適用されるポリシーで決まります。[AWS の PassRole 解説](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)、[AWS のポリシー評価ロジック](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

デモから、対象ロールの定義を抜き出します。`assumedBy` が信頼関係を記述し、後半の Statement がバケット内のオブジェクトへの権限を記述します。ここでは変数と import の定義を省略しています。[CDK ソース](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/src/app.ts#L14)

```ts
const dataRole = new Role(stack, "ProtectedDataRole", {
  roleName: "proofgate-protected-data-role",
  assumedBy: new ServicePrincipal("lambda.amazonaws.com"),
});
dataRole.addToPolicy(
  new PolicyStatement({
    effect: Effect.ALLOW,
    actions: ["s3:GetObject", "s3:PutObject"],
    resources: [`${protectedBucketArn}/*`],
  }),
);
```

下の図は、**1テンプレート内の PassRole 型の候補を判定する4条件**です。1と2は起点側、3と4は対象側の情報です。条件2では共有テーブルにある起動関連アクションに一致する `Allow` を探し、そのアクションの `Resource` までは照合しません。条件4は、保護バケット内のオブジェクトに対する操作、またはバケットのポリシーやライフサイクルなどに影響する対応操作を指します。[Lean の条件定義](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Spec.lean#L65-L119)、[検査する4条件](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

```mermaid
flowchart TB
  P["起点のロール"]
  T["データ用ロール"]
  S["実行サービス"]
  B["保護対象の S3 バケット"]
  P -->|"1 対象ロールを渡せる"| T
  P -->|"2 表にある起動関連アクションへの Allow"| S
  T -->|"3 そのサービスを信頼している"| S
  T -->|"4 保護対象への対応 S3 操作に Allow がある"| B
```

### 既存のチェックでは、どこまで分かるか

同じデモで cdk-nag 3.1.0 の `AwsSolutionsChecks` を使うと、修正前は `AwsSolutions-IAM5` がワイルドカードを含む3箇所を指摘しました。PassRole の Statement を削除した後も、別のワイルドカードの指摘が2件残ります。ProofGate は保護バケット、起点と対象のロールを1件の診断にまとめ、同じ修正後は合成を通しました。この比較は1つのスタックと1ルールパック、ProofGate 1.2.0 での測定です。[比較計画と生ログ](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/comparison.md)、[cdk-nag 公式](https://github.com/cdklabs/cdk-nag)

IAM Access Analyzer は、ポリシーの文法や AWS のベストプラクティスを検査でき、組織のセキュリティ基準に合わせたカスタムチェックもあります。リソースへの外部アクセス、内部アクセス、未使用アクセスを分析する機能もあります。今回、合成済みテンプレートから開発者ロールの**ポリシー1枚**を取り出して比較しました。`ValidatePolicy` は修正前後とも指摘0件、`CheckAccessNotGranted` に `iam:PassRole` を指定したカスタムチェックは修正前が FAIL、修正後が PASS でした。[AWS IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)、[実験の入力と結果](https://github.com/mashharuki/proofgate/blob/e2ffb05/comparison/access-analyzer/README.md)

レビューでは、ルールパックで気になる設定を拾い、ポリシー単位で許可を確認し、必要に応じて保護データへの経路も調べられます。ここで ProofGate が引き受けるのは、**同じテンプレートに現れる複数の要素を、アプリが指定した保護先に対して結びつける**仕事です。

## ProofGate を合成時のゲートにする

ProofGate は CDK の Policy Validation Plugin として動きます。CDK はアプリを、デプロイするリソースを記述した CloudFormation テンプレートに変換します。ProofGate は、そのテンプレートを1つずつ読み、ロール、許可、信頼関係など判定に使う情報だけを取り出します。このデータを以下では IAM モデルと呼びます。[AWS CDK の合成時検査](https://docs.aws.amazon.com/cdk/v2/guide/policy-validation-synthesis.html)、[プラグイン実装](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L124)

```mermaid
flowchart TB
  A["CDK アプリ"] --> B["合成された CloudFormation"]
  B --> C["Extractor ／ 解決と正規化"]
  C -->|"解釈できた"| D["IAM の有限モデル"]
  C -->|"抽出器が未対応と判定"| E["PG-IAM-003"]
  D -->|"ロールが空"| S["評価器と Lean を実行せず次のテンプレートへ"]
  D -->|"ロールあり"| F["TypeScript の判定と Lean の照合"]
  F -->|"検査結果を確定できない"| E
  F -->|"対象の経路を検出"| G["PG-IAM-004 ／ PG-IAM-005"]
  F -->|"対象の指摘なし"| H["合成を受理"]
  E --> I["合成を拒否"]
  G --> I
```

診断が出たら、まず番号で調べる場所を絞れます。

| 診断 | 何を確認するか |
| --- | --- |
| `PG-IAM-003` | 未対応の構文・ポリシーや、Lean の失敗、タイムアウト、結果の不一致など。メッセージから入力や検証環境を確認する。 |
| `PG-IAM-004` | 指定した保護バケットに届きうる組み合わせ。公開版 1.3.2 では PassRole 型と、対象ロールで既に動く Lambda、CodeBuild、Step Functions に関わる型がある。 |
| `PG-IAM-005` | IAM の更新を通じて権限を広げられる構成。起点ロールが持つ IAM 更新権限と、適用先が自身・別ロール・新しく作るロールのどれかを確認する。 |

Fail-Closed は、抽出器が未対応と判定した入力や照合を完了できない入力を `PG-IAM-003` として拒否する設計です。抽出したモデルのロールが空なら、評価器と Lean を実行しません。別テンプレートにあるロールや、名前の対応を取れない保護バケットは、診断が出ないまま合成が通ることがあります。導入時の確認手順は後述します。[プラグインの分岐](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L193-L260)、[前提と対応範囲](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

`Condition` はポリシーの種類で扱いが異なります。テンプレートから読む権限 Statement の `Condition` は未対応で `PG-IAM-003` です。信頼ポリシーでは `Allow` のオブジェクト形式の `Condition` を省いて広く読みます。`Deny` 側の `Condition` は未対応です。対応する一部の AWS 管理ポリシーは静的なコピーを使っており、`Allow` の `Condition` を省いた箇所があります。どう解釈したかは、実環境で指摘を確認するときにも重要です。[抽出器のポリシー処理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/extractor/src/index.ts#L55-L214)、[管理ポリシーの前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

## 検査ツール自身が見逃していた

固定したデモでは出なかった誤りが、ポリシーやロールの組み合わせを変えた生成モデルで現れました。原因は、パターンの照合と S3 の判定にありました。[最初の失敗を記録したコミット](https://github.com/mashharuki/proofgate/commit/83a357a)

1つ目は IAM の `?` です。IAM の Resource では `?` が1文字のワイルドカードを表します。照合器がこれを扱えないと、規則に該当する権限を取り落とします。修正後、失敗は178件になりました。[IAM のワイルドカード仕様](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html)、[照合器の修正](https://github.com/mashharuki/proofgate/commit/0bdee5e)

残った原因を追うため、S3 の判定を見ます。旧実装では、ポリシーの Resource パターンを、バケット全体を表すつもりで作った `<bucket>/*` という**文字列**と照合していました。たとえば権限が `<bucket>/reports/*` だけなら、旧実装が比較していた文字列には `reports/` がありません。本当に知りたいのは、ポリシーのパターンを満たすキーが保護バケット内に**1つでも存在するか**です。照合する相手を単一の文字列から、バケット内のオブジェクト全体が作るパターンの集合に変え、両方を満たす文字列の有無を判定するようにしました。これで残る178件がゼロになりました。[S3 判定の修正](https://github.com/mashharuki/proofgate/commit/e11b4b2)、[旧実装の見逃しを示す Lean の反例](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGateChecks/Legacy.lean)

![generated-test-failures.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/3bc51e8b-701e-4807-8ea5-df88b76de7c0.png)

図は、2026年11月18日の旧評価器を起点とした、当時の固定 seed・2,000モデルにおけるオラクル基準の見逃しの推移です。オラクルが指摘対象としたケースを評価器が拾えなければ **False Negative**、対象外としたケースに指摘を出せば **False Positive** と数えます。この実験の期待値には、当時の生成条件とオラクルの判定を使いました。その後は生成器やオラクルに変更があるため、現在の同じ seed が当時と同じ入力を作るとは限りません。[初期検証の分類と結果](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/specs/proofgate-verification-hardening/summary.md)

### オラクルの答えも間違う

オラクルはテストの期待値を計算する別実装です。ProofGate では製品の照合器を使い回さずに書きました。それでも後日、オラクルは ARN の `*` がコロンをまたいで一致する場合を狭く読んでいたと判明しました。IAM Policy Simulator の `SimulateCustomPolicy` で得た結果をもとに修正しています。[オラクルの修正](https://github.com/mashharuki/proofgate/commit/527a92a)、[追加観測](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations-2.json)、[2つの観測ファイルを読むテスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations.test.ts)

2つの判定器が同じ読み違いをしても、比較は通ります。一方、判定が食い違ったときにも、どちらを直すべきかは比較だけでは分かりません。Kiro がオラクルを変えかけた次の事例では、実装前に残した予想が判断の手がかりになりました。

## Kiro の判断を、あとでたどれる形にする

公開された作業ログでは、11月16〜17日の試作に続き、11月18日からの開発で Kiro IDE を使っています。下の図は検証強化で使った進め方です。Specs の `requirements.md`、`design.md`、`tasks.md` を順に作り、要件と設計を確認してから、検証するケースや止まる地点をタスクに書きました。[作業ログ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/steering/kiroween.md)、[検証強化の Spec](https://github.com/mashharuki/proofgate/tree/e2ffb05/.kiro/specs/proofgate-verification-hardening)、[Kiro Specs](https://kiro.dev/docs/specs/)

```mermaid
flowchart TB
  R["requirements.md<br/>何を満たすか"] -->|"人が承認"| D["design.md<br/>どう判定するか"]
  D -->|"人が承認"| T["tasks.md<br/>変更と確認の順序"]
  T --> P["予想をコミット"]
  P --> F["未修正のコードでテストを実行"]
  F --> W["実装・品質スクリプトを直接実行"]
  W --> O["予想と結果を比較"]
  O --> Q["人が差分と根拠をレビュー"]
  Q --> M["PR をマージ"]
```

Steering の `security.md` と `development.md` には、TypeScript と Lean の照合を保ち、指摘が減る変更には承認を取る、といった原則を置きました。Kiro がセッションをまたいで実装するときも、以前に選んだ判定とその理由を読み返せます。[セキュリティの Steering](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/steering/security.md)、[Kiro Steering](https://kiro.dev/docs/steering/)

### RS-70 では、期待値を直す根拠を先に探した

IAM の書き換えを検査する `PG-IAM-005` を追加したとき、10種類の CDK パターンについて実装前に予想をコミットしました。そのうち RS-70 は、ロール名の条件が離れて見えるため、当初は「通る」と予想していました。ところが実装は指摘を返します。Kiro はこれを最初は誤検出だと判断し、オラクル側を変えかけました。[事前の予想](https://github.com/mashharuki/proofgate/commit/8c8b917)、[開発時の記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)

作業ログによると、次に参照したのは IAM の `CreateRole` の API 仕様です。作成されるロールの `Path` に含められる文字を見直すと、離れて見えたパターンがモデル上で交差しました。ログには、Kiro がオラクルの変更を戻し、人が訂正を承認した経緯があります。Git の差分から追えるのは、事前予想を残したまま、モデル上の交差に合わせて正解表を訂正したことです。`Path` の入力仕様を根拠にした判断で、API 呼び出しの成否は計測していません。[CreateRole の `Path`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateRole.html)、[期待値の訂正](https://github.com/mashharuki/proofgate/commit/596a155)、[Kiro 利用記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)

予想のファイルを先にコミットしていたので、レビューで「赤いテストを直す」だけで済ませず、**何を根拠に期待値を変えたのか**を確認できました。

### 仕様を引く、ソースをたどる、タスクの完了を確認する

利用記録では、AWS Documentation MCP Server で IAM や S3 の仕様を参照し、AWS MCP Server で `ValidatePolicy` や `SimulateCustomPolicy` の結果を取得しています。たとえばワイルドカードの読み方は、保存した IAM Policy Simulator の結果を根拠に訂正しました。Serena は実装のシンボルと過去の設計判断をたどるのに使ったと記録されています。[MCP の利用記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)、[追加観測データ](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations-2.json)

11月22日の調査では、実際のインシデント、既知経路のカタログ、ツールの成熟度という3テーマを Kiro の調査サブエージェントに並行して任せた記録があります。そのメモは PassRole を使わない経路の検査と、公開カタログのベンチマークの設計に使われました。[3つの調査メモ](https://github.com/mashharuki/proofgate/tree/e2ffb05/.kiro/specs/proofgate-direction-research/sources)、[作業ログ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/steering/kiroween.md)

タスク後に lint・型チェック・テスト・配布物検査を順に走らせるスクリプトは、Agent Hook に設定しています。開発記録で確認できるのはスクリプトの直接実行で、生成物のコピーに対する Biome エラーや CI の YAML の問題を拾いました。[Hook 設定](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/hooks/proofgate-quality-gate.json)、[品質スクリプト](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/scripts/proofgate-quality-gate.sh)、[Kiro 利用記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)

## Lean 4 で何を証明できるか

生成テストは、作った入力に対して期待どおりの結果が出るかを調べます。形式検証では、たとえば「任意のモデルについて、指摘一覧に含まれるものは仕様に該当する」という命題を証明できます。ProofGate の PassRole 型では、何を指摘とするかを Lean の命題に書きました。

Lean 4 は関数と命題を書き、証明を組み立てられる定理証明支援系です。次の入門例は Lean 4.31.0 で単体実行できます。

```lean
example : ([10, 20] : List Nat).length = 2 := by
  decide +kernel
```

`example` の型にある等式が証明したい命題です。`decide` はここでは等式を判定できる仕組みを使い、`+kernel` の指定で判定をカーネルによる簡約で評価します。カーネルは証明項を検査する Lean の中核です。この例の対象は固定のリストですが、次の章では任意のモデルについての定理と、特定のモデルに対する判定を両方使います。[Lean 4 リファレンス](https://lean-lang.org/doc/reference/latest/)、[`decide` の仕様](https://lean-lang.org/doc/api/Init/Tactics.html)

## 仕様と実装を別々に書き、同値を証明する

### 仕様には、条件を満たす文字列の存在を書く

ここからの ProofGate のコードは、同梱の Lean ライブラリにある定義や生成モジュールの読解用の抜粋です。`EscalatesTo` の `m` は抽出したモデル、`p` は起点ロール、`t` は対象ロール、`b` は保護バケットです。`∧` は「両方が成り立つ」、`∃` は「条件を満たす値が存在する」を表します。[Lean ライブラリ](https://github.com/mashharuki/proofgate/tree/e2ffb05/packages/cdk-plugin/lean)、[Spec.lean](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Spec.lean#L115)

```lean
def EscalatesTo (m : Model) (p t : Role) (b : String) : Prop :=
  t ∈ m.roles ∧ t.id ≠ p.id ∧ t.id ∉ m.exempt ∧
  (∃ x, RoleIdent t x ∧ Allowed p.stmts "iam:passrole".toList x) ∧
  (∃ svc, CanLaunch p svc ∧ Trusts t svc) ∧ Reaches t b
```

2行目は、対象がモデル内にあり、起点とは別で除外リストに入っていないことを示します。そのうえで、`RoleIdent` が対象を表すと認める文字列に対する PassRole の `Allow`、起動関連アクションと信頼先が結び付くサービス、保護バケットへの `Reaches` を探します。`RoleIdent` の範囲には、モデルで表現する ARN 形、裸のロール名、論理 ID が含まれ、合成時に未確定の名前も扱います。裸の名前と論理 ID はモデル側の過剰近似です。`Reaches` は、対応する操作を許すオブジェクトキーがある場合に加え、バケットのポリシー、複製、ライフサイクルなどに関わる表掲載の操作がバケットに対して許可される場合も含みます。[RoleIdent と Reaches の定義](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Spec.lean#L84-L119)、[S3 の検査前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

この書き方の利点は、S3 のときに起きた「検査用に選んだ文字列そのものが一致するか」という都合を、仕様に持ち込まずに済むことです。仕様は存在を要求します。実装では、その条件を満たす文字列があるかをパターンの交差で判定します。

### 指摘を計算する関数が、その仕様を満たすことを証明する

評価器の入口は `findings` です。起点ロール、対象ロール、保護バケットを列挙し、`pathB` が真のものを三つ組にします。ここで列挙するのは有限個のロールとバケットで、全ての ARN や S3 キーを書き出す必要はありません。[Eval.lean](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Eval.lean#L415)

```lean
def findings (m : Model) : List (String × String × String) :=
  m.roles.flatMap fun p => m.roles.flatMap fun t => m.buckets.filterMap fun b =>
    if pathB m p t b then some (p.id, t.id, b) else none
```

`intersect_iff` は、パターンの交差を計算する関数と、2つのパターンがともに受理する文字列の存在を結びます。主定理 `findings_iff` は、任意のモデルについて、一覧に出た三つ組と同じ識別子を持つ起点・対象ロールと設定済みバケットの組がモデルにあり仕様を満たすこと（**健全性**）と、仕様を満たす組の三つ組が一覧に出ること（**完全性**）の両方を示します。[交差の定理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Glob.lean#L459)、[主定理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Eval.lean#L421)

`safe_iff` は、一覧が空であることと、モデル内に仕様を満たす組が存在しないことの同値です。[空リストについての定理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Eval.lean#L431)

### 同じスタックを TypeScript と Lean で照合する

1.2.1 までは、TypeScript が経路候補ごとの4つの真偽値を計算して、Lean はそれらの論理積を確認していました。そこで TypeScript 側の照合器が ARN を誤読すると、Lean はその真偽値を前提に計算します。1.3.0 で PassRole 型の入力を切り替え、Lean も抽出済みモデルから指摘を計算できるようにしました。[評価器導入の PR #52](https://github.com/mashharuki/proofgate/pull/52)、[生成モジュールの変更](https://github.com/mashharuki/proofgate/commit/a533418)

```mermaid
flowchart TB
  M["共通入力<br/>ロール、Statement、信頼サービス、保護バケット"]
  M --> T["TypeScript が PassRole 型の指摘を計算"]
  M --> L["Lean の findings が同じ型の指摘を計算"]
  T --> V["証明書で指摘一覧の等しさを確認"]
  L --> V
  V --> R["プラグインが終了コード・マーカー・出力を照合"]
  T --> B["残る2つの型は TypeScript が真偽値を計算"]
  B --> C["Lean が真偽値の論理積と判定を確認"]
```

スタックごとに `generateLean` がモデルと TypeScript の期待リストを Lean モジュールに出力します。`generatedFindings` で確認したい等式は次の形です。ここでは頭にモデルなどの定義がある前提で、定理だけを抜粋しています。[証明書の生成](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/core/src/index.ts#L848)、[証明書の構造](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)

```lean
theorem generatedFindings : findings generatedModel = generatedExpected := by
  decide +kernel
```

PassRole 型の一覧が空のときは `safe_iff` を使った証明へ、指摘がある場合は最初の指摘について規則が成り立つ証明へつなぎます。プラグインはカーネル方式でも Lean プロセスの終了コード、`#eval` が出すマーカー、PassRole 型の指摘一覧を読み、出力を TypeScript 側の結果と照合します。必要な出力が得られないか結果が食い違うと `PG-IAM-003` です。既存リソースの変更による 004 と IAM を書き換えられる 005 の2つでは、TypeScript 由来の真偽値の論理積を Lean が確認します。[生成モジュールの出力](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/core/src/index.ts#L916-L945)、[プラグインの照合処理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L277)

### 証明書の計算が終わらないとき

ProofGate 1.3.0 の合成モデルでは、ロールを渡せる組が20で約14秒、40で約189秒、50では900秒でも終わりませんでした。特定のモデル形状で測った値です。[CHANGELOG 1.3.1](https://github.com/mashharuki/proofgate/blob/e2ffb05/CHANGELOG.md#131---2026-11-29)

1.3.1 以降は、25組以上の場合や、サービス名部分にワイルドカードがあって起動アクションの表を走査する場合などに、`generatedFindings` を最初から `native_decide` で評価します。証明書の Lean プロセス1回あたりの既定上限は、カーネル方式が60秒、ネイティブ方式が300秒です。前者が時間切れなら、プロセスを止めて後者で再試行します。後者も時間切れなら `PG-IAM-003` です。初回の Lean ライブラリビルドや複数テンプレートの合計は、ここでいう上限に含みません。[評価方式の選択](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/core/src/index.ts#L763)、[制限時間の実装](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L277-L314)

`generatedFindings` の等式を確認する際、`decide +kernel` は決定手続きをカーネルで簡約します。`native_decide` はコンパイルしたコードを実行し、その評価結果を公理を通じて使うため、等式の信頼範囲に Lean のコンパイラと実行系が加わります。証明書の方式は端末と `proofgate.lean.method` に記録されます。[Lean の tactic リファレンス](https://lean-lang.org/doc/api/Init/Tactics.html)、[方式のレポート](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)

### どこから先が証明の外か

```mermaid
flowchart TB
  A["AWS の仕様と IAM の観測"]
  X["実際のデプロイ内容"]
  B["今回の合成で得た CloudFormation"]
  C["TypeScript の抽出・正規化と共有の AWS データ表"]
  subgraph P["Lean で扱う抽象モデル"]
    D["EscalatesTo と findings の同値"]
    E["今回のモデルでの指摘一覧の等しさ"]
  end
  A -.->|"規則を作り、観測と比較する根拠"| D
  X -.->|"合成したものを配備するという前提"| B
  B --> C --> D
  C --> E
  E --> R["プラグインの実行時照合<br/>Lean の終了コード、マーカー、指摘一覧"]
  N["native_decide の場合<br/>コンパイラと実行系への信頼を追加"] -.-> E
```

たとえば、抽出器が Statement を取り落とし、TypeScript と Lean に同じ欠けたモデルを渡せば、両方の結果は一致し得ます。共有する AWS データ表や正規化も、テーブルの生成元や読み方に依存します。AWS で最終的に許可されるかは SCP や明示的な Deny、リソースポリシー、条件、スタック外のリソースなどにも左右されます。そこで証明書とは別に、抽出器の生成テスト、IAM Policy Simulator の保存済み結果との比較、現実的な CDK パターンでの試験を置いています。[信頼境界と前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)、[対象外と過剰近似](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

## 同じ間違いを共有しないために何を測ったか

### ケースを作って、失敗したら小さくする

Property-based Testing（PBT）では、入力と期待する結果を1件ずつ手書きする代わりに、「この種類の入力ならこういう性質が成り立つ」と決め、入力を生成して確かめます。ProofGate の場合、「モデル上で経路が成り立つように生成したケースでは、その経路が報告される」が一例です。PBT のハーネスは Kiro と一緒にリポジトリ内で実装しました。Lean をまとめて起動する設計に合わせ、Kiro 組み込みの PBT 機能は使わずに、生成器と縮小器を用意しました。[PBT の解説](https://fast-check.dev/docs/introduction/what-is-property-based-testing/)、[ハーネスの設計と実装](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/README.md)

ケースには生成時のラベルを付け、製品から独立したオラクルでも判定します。ラベルとオラクルが食い違う場合は、製品のバグと断定せず、テスト基盤側の問題として報告します。失敗したケースは、必要な条件と失敗を保てる範囲で小さくします。たとえば無関係な Statement を削っても失敗が再現するなら、それを除いたケースを回帰テストにしやすくなります。固定 seed を使うため、結果を別の環境でも追えます。[モデルの比較テスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/model-agreement.test.ts)、[縮小器](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/support/shrink.ts)

固定コミットの既定 seed は `0x50524f46` です。生成ラベル、オラクル、TypeScript、Lean の比較に加えて、別に生成した CloudFormation 断片で抽出器を試験します。初期の抽出器試験は、IAM ポリシー変数を含む `Resource` を通してしまう問題も拾いました。[既定件数と seed](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/support/config.ts)、[初期検証のまとめ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/specs/proofgate-verification-hardening/summary.md)、[ポリシー変数の修正](https://github.com/mashharuki/proofgate/commit/3315b7a)

### 記録から分かること

| 検証 | 入力と判定の範囲 |
| --- | --- |
| Lean の定理と証人 | PassRole 型の `findings_iff` で仕様と評価器を対応づける。既知の配置を仕様に照らす証人と、旧実装の反例も置く。 |
| IAM Policy Simulator | 保存した `SimulateCustomPolicy` の58件。Action・Resource のパターン照合に使った観測。 |
| 生成テストと差分検証 | 固定ソースの既定件数はモデル2,000件と抽出断片1,000件。初期修正で行った18,014入力の差分比較では、旧版の指摘が消えた入力は0件。 |
| CDK 構成例 | 固定コミットに収録した84例。複数の版で段階的に試験した記録。 |
| 既知の経路を写した回帰テスト | pathfinding.cloud の91経路の成立条件をモデル化。2026年11月22日の保存結果は60件を指摘（004が52、005が8）。 |

保存した58件を読む TypeScript テストは、オラクルの照合結果と、製品の照合式を複製したコードの結果を比較します。大文字・小文字を区別する AWS の結果との差は4行です。対象ロールの識別に関する別の13行にも、未知のアカウントと裸のロール名を広く読むことで生じる差を記録しています。どちらも、実サービスの呼び出しや抽出器まで通した試験とは入力が異なります。[観測テスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations.test.ts)、[別の13行と意図的な差分](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)、[AWS IAM Policy Simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

モデルの候補判定で参照する起動関連アクション表の879件は、2026年11月21日の AWS Service Reference のスナップショットから抽出した件数です。操作と認可アクションの対応情報は全サービスでそろっているわけではありません。この表は TypeScript と Lean の共有データです。[表の検証コミット](https://github.com/mashharuki/proofgate/commit/ec7e9be)、[AWS Service Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/service-reference.html)

CDK の84構成例を収めた資料の CDK ライブラリは2.277.0です。91経路の60件は、当時の記録にあるモデル上の指摘数で、固定ソースの回帰テストにも同じ集計が入っています。これらは公開 npm 版のデモ再実行とは別です。モデル化した経路の試験に実際の攻撃実行は含まず、AWS 全体の検出率には使えません。[CDK 構成例の記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/REAL_STACKS.md)、[11月22日の結果データ](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/data/pathfinding-cloud/results.json)、[回帰テスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pathfinding-benchmark.test.ts)

### 旧版で見つけた3つの問題

1. **見逃し。** Lean の仕様を具体的なリクエスト文字列に対して書く中で、旧版の PassRole 判定に、Resource が `:role/` という部分文字列を持つという前提があることに気づきました。対象 ARN と一致するパターンの書き方はそれより広く、オラクルにも同じ見逃しがありました。1.2.1 では、対象ロールを表す ARN と Resource パターンが交わるかで判定するように直しました。旧実装が規則を取り落とすことは Lean にも反例として残しています。[PR #47](https://github.com/mashharuki/proofgate/pull/47)、[旧実装の反例](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGateChecks/Legacy.lean)
2. **待ち時間。** 1.3.0 で Lean が独立に計算するようになって、渡せるロールの組が多いモデルでは合成が長く待たされました。1.3.1 で評価方法の切り替えと時間制限を追加しました。前節の証明方式の選択は、この測定から決めています。[PR #55](https://github.com/mashharuki/proofgate/pull/55)
3. **抽出不能。** 1.3.1 では、架空の店舗アプリの27変種がすべて `PG-IAM-003` になりました。共通の Step Functions `EcsRunTask` が、IAM の `Resource` を `Fn::Select` と `Fn::Split` を含む式として合成し、リゾルバが対応していなかったためです。修正後の2026年11月29日、コミット `2ea1405` で同じ27変種を規模Sに絞って各1回再実行すると、003も含む事前予想と26件が一致しました。危険と予想した15変種のうち指摘が出たのは14件です。残る1件は、起点と対象が別テンプレートにあったため、診断なしで受理されました。[計測報告の追記](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/scale-stacks/REPORT.md)、[規模Sの再計測データ](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/scale-stacks/data/rerun-as-written-after-fix.tsv)、[修正 PR #64](https://github.com/mashharuki/proofgate/pull/64)

## 合成だけで試す

冒頭と同じ環境は Node.js **26.13.1**、elan が用意する Lean **4.31.0**、CDK ライブラリ **2.277.0**（CLI **2.1148.1**）、ProofGate **1.3.2** です。AWS の認証情報やデプロイは不要です。初回のセットアップには GitHub、npm、Lean ツールチェーンの取得があり、初回の検査時は同梱の Lean ライブラリのビルドを待ちます。[日本語ガイド](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/GETTING_STARTED.md)、[CDK の依存バージョン](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/package.json)

Codespaces を使う場合は、リポジトリの **Code → Codespaces → Create codespace on main** から開始します。セットアップ後にリポジトリルートで実行し、`ProofGate version in the CDK report` の行で版を確認します。`main` は更新されるので、冒頭と同じ版で試す場合は下の固定手順を使います。[Codespaces のセットアップ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.devcontainer/post-create.sh)

```bash
node scripts/demo-fix.mjs --app-dir ~/proofgate-npm-demo
```

<details>
<summary>固定コミットと npm 版1.3.2で試す</summary>

Node.js 26と、`PATH` に elan のある環境で実行します。新しくクローンしたリポジトリから、一時ディレクトリにデモを組み立てます。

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

| 手順 | 確認すること |
| --- | --- |
| 1. 通常合成 | 終了コード0。CloudFormation テンプレートが生成される。 |
| 2. ProofGate を有効にして合成 | 終了コード1と `PG-IAM-004`。起点、対象ロール、サービス、バケットを読む。 |
| 3. 修正 | スクリプトが一時コピーから不要な PassRole の Statement を削除する。 |
| 4. 検査付きの再合成 | 終了コード0。検査付きで、デモの規則に該当する指摘がなくなる。 |

修正で削るのは、開発者ロールに付いていた、データ用ロールを渡すための不要な許可です。`demo-fix.mjs` は途中のレポートを一時ディレクトリの `gated.out/validation-report.json` に置き、版と判定を端末に出します。自分の CDK アプリで普通に `cdk synth` した場合は `cdk.out/validation-report.json` です。`pluginVersion` は版、`metadata` 内の `proofgate.lean.method` は証明書の評価方式です。[修正差分](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/fix.patch)、[ログとレポートを出すスクリプト](https://github.com/mashharuki/proofgate/blob/e2ffb05/scripts/demo-fix.mjs)

### 既存の CDK アプリで使う

既存アプリには `npm install --save-exact @proofgate-cdk/cdk-plugin@1.3.2` でプラグインを導入し、elan を用意します。既にある `app` に、合成前に次の登録を追加します。例のバケット ARN は確認済みの保護先に置き換えます。[npm](https://www.npmjs.com/package/@proofgate-cdk/cdk-plugin)、[登録コードの出典](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/src/app.ts#L49)

```ts
import { Validations } from "aws-cdk-lib";
import { ProofGateValidator } from "@proofgate-cdk/cdk-plugin";

Validations.of(app).addPlugins(
  new ProofGateValidator({
    protectedBucketArns: ["arn:aws:s3:::your-protected-bucket"],
  }),
);
```

導入時は、`cdk.out` の `*.template.json` と `validation-report.json` を並べて、次の点を確認します。

1. **保護先の名前。** 固定名を持つバケットを選び、設定のリテラル ARN と照合します。`protectedBucketArns` の入口の検査は空配列と空文字を拒否しますが、ARN の形式やモデルとの紐付けまでは確認しません。テンプレートの `AWS::S3::Bucket` に `BucketName` がないと、抽出器は合成時に不透明な名前で扱います。過去のデプロイで付いた物理名を保護先に書いてもそのバケットと一致せず、診断が出ないことがあります。既存バケットへの `BucketName` の追加は置換を伴う場合があるため、変更するなら CloudFormation の変更セットで確認します。[ProofGate の前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)、[保護先の入力検査](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L147-L177)、[CloudFormation の BucketName 仕様](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html#cfn-s3-bucket-bucketname)
2. **ロールがどのテンプレートにあるか。** 起点ロールと渡されるロールが別の `*.template.json` にある場合、リテラル ARN を参照できても各テンプレートの検査で両者は結び付きません。`Fn::ImportValue` など、読み取れない値は `PG-IAM-003` になる場合があります。診断がないときも、スタック横断の権限は別にレビューします。[適用範囲](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/GETTING_STARTED.md)、[別テンプレートで受理された測定例](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/scale-stacks/REPORT.md)
3. **`PG-IAM-003` の理由。** レポートのテンプレート名と JSON パスから、対象外の AWS 管理ポリシー、`Resource` に使った `Fn::ImportValue`、権限 Statement の `Condition` などを確認します。Lean の失敗なら端末のメッセージと評価方式を確認します。CI では検査付きの `cdk synth` をデプロイより前に実行し、失敗時にも CDK レポートを確認できるようにします。[診断の読み方と導入ガイド](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ADOPTION.md)

例外の粒度は2つあります。CDK の `acknowledge` は指定した ProofGate のルール単位、プラグインの `allowedPassRoleTargets` と `allowedPolicyWriters` は論理 ID を指定するロール単位です。例外を追加すると検査の結果が変わります。許可を実際に削除する修正とは扱いが異なります。[例外設定](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ADOPTION.md)、[Quick Start](https://mashharuki.github.io/proofgate/docs/quick-start)

## まとめ

RS-70 では、事前予想が残っていたから、Kiro がテストの期待値を変える前に何を調べるべきかがはっきりしました。IAM の判定を変えたら、**実装前の予想、仕様の出典、再計測の差分を同じ PR に残す**。この進め方は Lean を使わない検査にも持ち帰れます。

[合成だけで試す](#合成だけで試す) では、検査が何を読み、どの許可を変えると結果が変わるかを AWS へのデプロイなしで確認できます。手元の CDK で読めなかった Construct や説明しづらい診断があれば、共有できる範囲で Issue に寄せてください。[GitHub の Issue](https://github.com/mashharuki/proofgate/issues)

### 参考資料

- AWS CDK・IAM の仕様。[合成時検査](https://docs.aws.amazon.com/cdk/v2/guide/policy-validation-synthesis.html)、[IAM PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)、[AWS Service Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/service-reference.html)
- ProofGate の仕様、実装、開発記録。[PROOFS.md](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)、[対応する IAM](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/SUPPORTED_IAM.md)、[CHANGELOG](https://github.com/mashharuki/proofgate/blob/e2ffb05/CHANGELOG.md)、[Kiro の利用記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)
- 定理証明と生成テスト。[Lean 4 Language Reference](https://lean-lang.org/doc/reference/latest/)、[Property-based Testing の概要](https://fast-check.dev/docs/introduction/what-is-property-based-testing/)
- 冒頭図のイラスト素材。[プログラミングをする人](https://www.irasutoya.com/2018/12/blog-post_627.html)、[虫眼鏡を持つ男性会社員](https://www.irasutoya.com/2015/03/blog-post_83.html)
