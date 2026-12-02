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

同じ AWS CDK アプリを手元で合成しました。通常の `cdk synth` は成功しましたが、ProofGate を有効にすると `PG-IAM-004` が出て止まりました。合成した CloudFormation テンプレート内の IAM ポリシーに、別のロールを経由して保護対象の S3 バケットに届きうる権限の組み合わせがあったからです。検査はテンプレート1つずつ行います。デモで試したのは合成までで、AWS 上の操作やデータアクセスは行っていません。[デモのソース](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/src/app.ts)

![synth-comparison-preview.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/fbb13db6-8c42-414d-b575-fca494307970.png)

npm の公開バージョン 1.3.2 でもう一度試したときのログです。

```text
step 1/4 plain synth: exit 0 (as expected)
step 2/4 gated synth: exit 1, PG-IAM-004 (as expected)
    ProofGate version in the CDK report: 1.3.2
step 3/4 fix: removed the iam:PassRole statement (examples/vulnerable-app/fix.patch)
step 4/4 gated synth of the fixed stack: exit 0 (as expected)
```

2026年11月18日に旧評価器を固定 seed の **2,000モデル**で試しました。当時のオラクルが指摘対象としたケースのうち、評価器が見逃したのは **532件**でした。オラクルはテストの期待値を計算する別実装です。評価器の誤りを2か所、順に直すと見逃しは178件、0件と減りましたが、その後オラクルにも別の誤りが見つかりました。[初期検証の記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/specs/proofgate-verification-hardening/summary.md)、[オラクルの修正](https://github.com/mashharuki/proofgate/commit/527a92a)

AI に CDK を書いてもらうと、構成の候補を早く試せます。そのコードの検査まで AI に任せるとしたら、検査コードの誤りにはどう気づけばいいのでしょうか。手元で動かす手順は [合成だけで試す](#合成だけで試す) にあります。

ProofGate は **Kiroween Hackathon 2026** に向けて開発しました。この記事は **AWS Community Builders Advent Calendar 2026** の参加記事です。デモと導入例は npm のバージョン **1.3.2** で、開発中の測定には当時のバージョンかコミットを添えています。[GitHub](https://github.com/mashharuki/proofgate)、[Devpost](https://devpost.com/software/proofgate-zb16u7)、[公式サイト](https://mashharuki.github.io/proofgate/)、[デモ動画](https://youtu.be/4JCRq6Zv5I0)、[Advent Calendar](https://qiita.com/advent-calendar/2026/aws-community-builders)

## `cdk synth` 後に確認する IAM の権限

CDK の Pull Request では合成したテンプレートを開くと、IAM にどんな許可が入るか確認できます。データ処理用のロールなら「Lambda が使う」「このバケットのオブジェクトを読み書きする」と説明できます。そこからもう一歩進んで、そのロールを使うサービスを誰が設定できるかまで確認すると、レビューの範囲が広がります。

IAM ロールは引き受けた主体やサービスが使う権限のまとまりです。信頼ポリシーは誰が引き受けられるかを定め、権限ポリシーは引き受けたあとに何ができるかを定めます。`iam:PassRole` は AWS サービスを設定する際に、そのサービスと同じアカウントのロールを指定するための許可です。`sts:AssumeRole` では呼び出し元がロールを引き受けます。実効権限はリクエストの文脈と適用されるポリシーによって決まります。[AWS の PassRole 解説](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)、[AWS のポリシー評価ロジック](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

デモに出てくる対象ロールの定義です。`assumedBy` に信頼関係を、後半の Statement にバケット内のオブジェクトへの権限を書いています。この抜粋では変数と import の定義を省いています。[CDK ソース](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/src/app.ts#L14)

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

PassRole 型の候補は、1つのテンプレート内で図の4条件を調べます。1と2は起点ロール、3と4は対象ロールを調べます。条件2では共有テーブルに載っている起動関連アクションに一致する `Allow` を探します。照合するのはアクションまでで、その `Resource` は対象外です。条件4で見るのは、保護バケット内のオブジェクトに対する操作や、バケットのポリシー、ライフサイクルなどに影響する対応操作です。[Lean の条件定義](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Spec.lean#L65-L119)、[検査する4条件](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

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

### cdk-nag と IAM Access Analyzer との比較

同じデモを cdk-nag 3.1.0 の `AwsSolutionsChecks` で調べると、`AwsSolutions-IAM5` がワイルドカードを含む箇所を3つ報告しました。PassRole の Statement を削除したあとも、別のワイルドカードの指摘が2件残りました。ProofGate のほうは保護バケットと起点・対象のロールを1件の診断にまとめて報告し、同じ修正を加えたあとは合成が通りました。比較したのはスタック1つとルールパック1つで、ProofGate は 1.2.0 を使いました。[比較計画と生ログ](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/comparison.md)、[cdk-nag 公式](https://github.com/cdklabs/cdk-nag)

IAM Access Analyzer はポリシーの文法や AWS のベストプラクティスを検査でき、組織のセキュリティ基準に合わせたカスタムチェックも用意されています。リソースへの外部アクセス、内部アクセス、未使用アクセスも分析できます。ここで比較したのは合成済みテンプレートから抜き出した開発者ロールのポリシー1枚です。`ValidatePolicy` の指摘は修正前後とも0件でした。`CheckAccessNotGranted` に `iam:PassRole` を指定すると、修正前は FAIL、修正後は PASS でした。[AWS IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)、[実験の入力と結果](https://github.com/mashharuki/proofgate/blob/e2ffb05/comparison/access-analyzer/README.md)

ルールパックで気になる設定を探し、個別のポリシーにどんな許可があるかを確認したうえで、必要に応じて保護データへの経路も調べられます。ProofGate で調べるのは、同じテンプレート内の設定の組み合わせから、アプリが指定した保護先への経路が生じうるかどうかです。

## ProofGate の合成時検査

ProofGate は CDK の Policy Validation Plugin です。CDK がデプロイするリソースを CloudFormation テンプレートに書き出すと、ProofGate がテンプレートを1つずつ読み、判定に必要なロールや許可、信頼関係を取り出します。このデータを IAM モデルと呼びます。[AWS CDK の合成時検査](https://docs.aws.amazon.com/cdk/v2/guide/policy-validation-synthesis.html)、[プラグイン実装](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L124)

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

診断番号から調べる箇所を絞れます。

| 診断 | 何を確認するか |
| --- | --- |
| `PG-IAM-003` | 未対応の構文・ポリシーや、Lean の失敗、タイムアウト、結果の不一致など。メッセージから入力や検証環境を確認する。 |
| `PG-IAM-004` | 指定した保護バケットに届きうる組み合わせ。公開版 1.3.2 では PassRole 型と、対象ロールで既に動く Lambda、CodeBuild、Step Functions に関わる型がある。 |
| `PG-IAM-005` | IAM の更新を通じて権限を広げられる構成。起点ロールが持つ IAM 更新権限と、適用先が自身・別ロール・新しく作るロールのどれかを確認する。 |

ProofGate は抽出器で扱えない入力や照合を完了できない入力を `PG-IAM-003` で拒否します。これが Fail-Closed の設計です。抽出したモデルにロールが1つもなければ評価器も Lean も動かしません。また、別テンプレートにあるロールや名前を対応づけられない保護バケットが関わる場合は、診断が出ないまま合成が通ることがあります。確認方法は導入手順に載せています。[プラグインの分岐](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L193-L260)、[前提と対応範囲](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

`Condition` の扱いはポリシーの種類によって変わります。テンプレートから読んだ権限 Statement に `Condition` があれば、未対応として `PG-IAM-003` を返します。信頼ポリシーでは `Allow` のオブジェクト形式の `Condition` を省いて判定するため、許可を広く見積もります。`Deny` の `Condition` は未対応です。対応する AWS 管理ポリシーの一部は静的なコピーで、`Allow` の `Condition` を省いた箇所があります。実環境で指摘の内容を調べるときも、この読み方を確認することが重要です。[抽出器のポリシー処理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/extractor/src/index.ts#L55-L214)、[管理ポリシーの前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

## 生成テストで見つけた見逃しの原因

固定したデモでは再現しなかった誤りが、ポリシーやロールの組み合わせを変えたモデルで見つかりました。原因を追うと、パターンの照合と S3 の判定にそれぞれ問題がありました。[最初の失敗を記録したコミット](https://github.com/mashharuki/proofgate/commit/83a357a)

IAM の Resource では `?` が任意の1文字に一致します。当時の照合器は `?` をこの意味で扱えず、規則に当てはまる権限を見逃しました。照合器を直すと失敗は178件に減りました。[IAM のワイルドカード仕様](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html)、[照合器の修正](https://github.com/mashharuki/proofgate/commit/0bdee5e)

残った178件は S3 の判定でした。旧実装は、バケット内の全オブジェクトを表すつもりで選んだ `<bucket>/*` を1つの文字列として扱い、ポリシーの Resource パターンと照合していました。たとえばポリシーが `<bucket>/reports/*` にだけ権限を与えていても、比較する文字列には `reports/` がありません。知りたかったのは、ポリシーのパターンに合うキーが保護バケット内に1つでもあるかどうかです。そこで `<bucket>/*` をバケット内の全オブジェクトを表すパターンとして扱い、両方に一致する文字列があるかを判定するようにしました。これで178件の失敗は0件になりました。[S3 判定の修正](https://github.com/mashharuki/proofgate/commit/e11b4b2)、[旧実装の見逃しを示す Lean の反例](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGateChecks/Legacy.lean)

![generated-test-failures.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/3bc51e8b-701e-4807-8ea5-df88b76de7c0.png)

図は2026年11月18日の旧評価器を起点に、固定 seed の2,000モデルで当時のオラクルを基準に数えたものです。オラクルが指摘対象としたケースを評価器が報告できなければ False Negative、対象外と判定したケースを評価器が報告すれば False Positive と数えます。期待値は当時の生成条件とオラクルの判定に基づきます。その後、生成器とオラクルを変更しているので、現在のコードで同じ seed を使っても当時と同じ入力になるとは限りません。[初期検証の分類と結果](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/specs/proofgate-verification-hardening/summary.md)

### オラクルのワイルドカード判定

テストが製品と同じ誤りを引き継がないよう、オラクルの照合器は製品とは別に書きました。それでも、オラクルは ARN の `*` がコロンをまたいで一致する場合を狭く解釈していました。IAM Policy Simulator の `SimulateCustomPolicy` で得た結果をもとに直しました。[オラクルの修正](https://github.com/mashharuki/proofgate/commit/527a92a)、[追加観測](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations-2.json)、[2つの観測ファイルを読むテスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations.test.ts)

2つの判定器が同じ読み違いをすれば、結果は一致し、テストは通ります。結果が食い違ったときも、比較だけではどちらを直すべきか分かりません。Kiro がオラクルを書き換えかけたときは、実装前にコミットした予想が手がかりになりました。

## Kiro で進めた検証強化

公開されている作業ログでは、11月16〜17日の試作に続き、11月18日からの開発に Kiro IDE を使っています。検証を強化したときは、Specs で `requirements.md`、`design.md`、`tasks.md` の順に作りました。要件と設計を確認したあと、どのケースで検証するか、どの段階で作業を止めて確認するかをタスクに記しました。[作業ログ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/steering/kiroween.md)、[検証強化の Spec](https://github.com/mashharuki/proofgate/tree/e2ffb05/.kiro/specs/proofgate-verification-hardening)、[Kiro Specs](https://kiro.dev/docs/specs/)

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

Steering の `security.md` と `development.md` には、TypeScript と Lean の結果を照合し続けること、指摘が減る変更には承認を取ることなどを書きました。Kiro が別のセッションで作業するときにも、それまでに決めた判定とその理由を読み返せます。[セキュリティの Steering](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/steering/security.md)、[Kiro Steering](https://kiro.dev/docs/steering/)

### RS-70 の事前予想と期待値の訂正

IAM の書き換えを検査する `PG-IAM-005` を追加したとき、CDK の10パターンについて実装前に予想をコミットしました。RS-70 はロール名の条件が重ならないように見えたので、当初は「通る」と予想していました。ところが実装は指摘を返しました。Kiro は最初、これを誤検出と判断してオラクルを書き換えかけました。[事前の予想](https://github.com/mashharuki/proofgate/commit/8c8b917)、[開発時の記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)

作業ログによると、次に調べたのは IAM の `CreateRole` の API 仕様です。作成されるロールの `Path` に含められる文字を確認すると、別々に見えたパターンがモデル上では交差しました。ログには、Kiro がオラクルの変更を戻し、人が訂正を承認した経緯が残っています。Git の差分でも、事前予想を残したまま、モデル上で交差することに合わせて正解表を訂正したと確認できます。判断の根拠は `Path` の入力仕様です。実際の API 呼び出しが成功するかどうかは計測していません。[CreateRole の `Path`](https://docs.aws.amazon.com/IAM/latest/APIReference/API_CreateRole.html)、[期待値の訂正](https://github.com/mashharuki/proofgate/commit/596a155)、[Kiro 利用記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)

予想を先にコミットしておいたので、失敗したテストへの対応をレビューするとき、期待値を変えた根拠まで確認できました。

### MCP・調査サブエージェント・Agent Hook

利用記録には、AWS Documentation MCP Server で IAM や S3 の仕様を調べ、AWS MCP Server で `ValidatePolicy` や `SimulateCustomPolicy` の結果を取得したとあります。ワイルドカードの解釈を直す根拠にしたのは、保存していた IAM Policy Simulator の結果です。Serena では実装のシンボルと過去の設計判断を調べたと記録されています。[MCP の利用記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)、[追加観測データ](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations-2.json)

11月22日は、実際のインシデント、既知経路のカタログ、ツールの成熟度を調べる作業を Kiro の調査サブエージェントに並行して任せたと記録しています。3つの調査メモは、PassRole を使わない経路の検査と、公開カタログを使うベンチマークの設計に使われました。[3つの調査メモ](https://github.com/mashharuki/proofgate/tree/e2ffb05/.kiro/specs/proofgate-direction-research/sources)、[作業ログ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/steering/kiroween.md)

Agent Hook には、タスク後に lint、型チェック、テスト、配布物検査を順に実行するスクリプトを設定しています。開発記録で確認できるのはスクリプトを直接実行したことです。そのときに、生成物のコピーに対する Biome エラーや CI の YAML の問題が見つかりました。[Hook 設定](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/hooks/proofgate-quality-gate.json)、[品質スクリプト](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/scripts/proofgate-quality-gate.sh)、[Kiro 利用記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/submission/kiro-usage.md)

## Lean 4 で何を証明できるか

生成テストでは、作った入力ごとに期待どおりの結果が出るかを調べます。形式検証では「任意のモデルについて、指摘一覧に含まれるものは仕様に該当する」といった命題を証明できます。ProofGate の PassRole 型では、何を指摘とするかを Lean の命題で定義しました。

Lean 4 は関数や命題を定義し、証明を組み立てるための定理証明支援系です。下の例は Lean 4.31.0 で単体実行できます。

```lean
example : ([10, 20] : List Nat).length = 2 := by
  decide +kernel
```

証明したい命題は `example` の型に書いた等式です。ここでは `decide` が等式の成否を判定する仕組みを使います。`+kernel` を指定すると、Lean の中核であるカーネルが、証明項を検査するだけでなく決定手続きの簡約も行います。この例ではリストを1つに固定しています。ProofGate では、任意のモデルについての定理と、特定のモデルに対する判定を両方使います。[Lean 4 リファレンス](https://lean-lang.org/doc/reference/latest/)、[`decide` の仕様](https://lean-lang.org/doc/api/Init/Tactics.html)

## 仕様と実装の同値性

### 条件を満たす文字列の存在

ProofGate に同梱する Lean ライブラリの定義と、生成されたモジュールの一部を抜粋します。`EscalatesTo` の引数は `m` が抽出したモデル、`p` が起点ロール、`t` が対象ロール、`b` が保護バケットです。`∧` は両方の条件が成り立つこと、`∃` は条件を満たす値が存在することを表します。[Lean ライブラリ](https://github.com/mashharuki/proofgate/tree/e2ffb05/packages/cdk-plugin/lean)、[Spec.lean](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Spec.lean#L115)

```lean
def EscalatesTo (m : Model) (p t : Role) (b : String) : Prop :=
  t ∈ m.roles ∧ t.id ≠ p.id ∧ t.id ∉ m.exempt ∧
  (∃ x, RoleIdent t x ∧ Allowed p.stmts "iam:passrole".toList x) ∧
  (∃ svc, CanLaunch p svc ∧ Trusts t svc) ∧ Reaches t b
```

2行目は、対象ロールがモデル内にあり、起点ロールと異なり、除外リストにも入っていないという条件です。続く条件は、`RoleIdent` が対象ロールの識別子とみなす文字列に対して PassRole の `Allow` があること、起動関連アクションと信頼先が同じサービスを指すこと、保護バケットについて `Reaches` が成り立つことです。`RoleIdent` はモデル上の ARN の形式、ロール名だけの文字列、論理 ID を扱います。合成時に名前が決まっていない場合も扱い、ロール名だけの文字列と論理 ID は過剰近似として含めています。`Reaches` は、対応する操作が許可されたオブジェクトキーがある場合に成り立ちます。バケット自体に対して、バケットポリシー、複製、ライフサイクルなどに関わる操作が許可されている場合も、操作が表に載っていれば該当します。[RoleIdent と Reaches の定義](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Spec.lean#L84-L119)、[S3 の検査前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

仕様に書くのは、条件を満たす文字列があるかどうかです。S3 の旧実装のように、検査用に選んだ一つの文字列と一致することを条件にはしません。実装では、両方のパターンに一致する文字列があるかを調べます。

### `findings` が仕様を満たすことの証明

評価器の `findings` は起点ロール、対象ロール、保護バケットの組を列挙し、`pathB` が真なら3つの識別子を一覧に入れます。列挙するロールとバケットは有限個なので、すべての ARN や S3 のキーを書き出す必要はありません。[Eval.lean](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Eval.lean#L415)

```lean
def findings (m : Model) : List (String × String × String) :=
  m.roles.flatMap fun p => m.roles.flatMap fun t => m.buckets.filterMap fun b =>
    if pathB m p t b then some (p.id, t.id, b) else none
```

`intersect_iff` は、パターンの交差を計算する関数の結果と、両方のパターンに一致する文字列が存在することの対応を示す定理です。主定理 `findings_iff` は任意のモデルについて、結果の一覧にある三つ組には、同じ識別子を持ち仕様を満たす起点ロール・対象ロール・設定済みバケットの組があることを示します。これが健全性です。逆に、仕様を満たす組の三つ組が一覧に入ることが完全性です。[交差の定理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Glob.lean#L459)、[主定理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Eval.lean#L421)

`safe_iff` が示すのは、一覧が空であることと、モデル内に仕様を満たす組がないことの同値性です。[空リストについての定理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGate/Eval.lean#L431)

### TypeScript と Lean の照合

1.2.1 までは TypeScript が経路候補ごとに4つの真偽値を計算し、Lean はその論理積を確認していました。TypeScript の照合器が ARN を読み違えても、Lean の計算は TypeScript が返した真偽値を前提としていました。1.3.0 では PassRole 型の入力を変更し、Lean も抽出済みのモデルから指摘を計算できるようにしました。[評価器導入の PR #52](https://github.com/mashharuki/proofgate/pull/52)、[生成モジュールの変更](https://github.com/mashharuki/proofgate/commit/a533418)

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

`generateLean` はスタックごとに、モデルと TypeScript の期待リストを Lean モジュールに出力します。以下は `generatedFindings` が確認する等式です。モジュールの冒頭にあるモデルなどの定義は省きました。[証明書の生成](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/core/src/index.ts#L848)、[証明書の構造](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)

```lean
theorem generatedFindings : findings generatedModel = generatedExpected := by
  decide +kernel
```

PassRole 型の指摘一覧が空なら `safe_iff` を使って証明します。指摘があれば、最初の指摘について規則が成り立つことを証明します。カーネル方式でもプラグインは Lean プロセスの終了コード、`#eval` のマーカーと PassRole 型の指摘一覧を読み、出力を TypeScript の結果と照合します。必要な出力がない場合や結果が食い違う場合は `PG-IAM-003` です。既存リソースを変更する 004 と IAM を書き換える 005 では、Lean が TypeScript で求めた真偽値の論理積を確認します。[生成モジュールの出力](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/core/src/index.ts#L916-L945)、[プラグインの照合処理](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L277)

### 証明書の評価方式と制限時間

ProofGate 1.3.0 の特定の合成モデルで測ると、ロールを渡せる組が20組なら約14秒、40組なら約189秒で計算が終わりました。50組では900秒でも終わりませんでした。[CHANGELOG 1.3.1](https://github.com/mashharuki/proofgate/blob/e2ffb05/CHANGELOG.md#131---2026-11-29)

1.3.1 以降は、25組以上ある場合や、サービス名の部分にワイルドカードがあり起動アクションの表を走査する場合などに、最初から `native_decide` で `generatedFindings` を評価します。証明書の検査で Lean を1回実行するごとに、既定の制限時間はカーネル方式で60秒、ネイティブ方式で300秒です。カーネル方式が時間切れになったら、そのプロセスを止めてネイティブ方式で再試行します。ネイティブ方式でも時間切れなら `PG-IAM-003` を返します。Lean ライブラリの初回ビルドや、全テンプレートの処理を合計した時間にはこの上限を適用しません。[評価方式の選択](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/core/src/index.ts#L763)、[制限時間の実装](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L277-L314)

`generatedFindings` の等式を確認する際、`decide +kernel` はカーネルで決定手続きを簡約します。`native_decide` はコンパイル済みのコードを実行して結果を公理を通じて使うため、等式を信頼するには Lean のコンパイラと実行系の正しさも前提になります。使用した方式は端末と `proofgate.lean.method` に記録されます。[Lean の tactic リファレンス](https://lean-lang.org/doc/api/Init/Tactics.html)、[方式のレポート](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)

### Lean の証明が対象とする範囲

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

たとえば抽出器が Statement を抽出し損ねて、その Statement がないモデルを TypeScript と Lean の両方に渡した場合でも、結果は一致し得ます。両者が共有する AWS データ表や正規化の扱いも、テーブルの生成元や入力の解釈に依存します。AWS で最終的に許可されるかは、SCP、明示的な Deny、リソースポリシー、条件、スタック外のリソースなどにも左右されます。証明書の検査とは別に、抽出器を生成テストで試し、IAM Policy Simulator の保存結果や実用的な CDK パターンでも検証しています。[信頼境界と前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)、[対象外と過剰近似](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)

## ProofGate のテストと測定結果

### テストケースの生成と縮小

Property-based Testing（PBT）では、入力と期待値を1件ずつ手書きする代わりに、調べたい性質を決め、生成した入力でその性質が成り立つかを確かめます。ProofGate なら、モデル上で経路が成り立つように作ったケースで、その経路が報告されるかを確かめます。Lean をまとめて起動する設計に合わせ、テストの仕組みは Kiro と一緒にリポジトリ内で実装しました。生成器と縮小器も用意し、Kiro 組み込みの PBT 機能は使っていません。[PBT の解説](https://fast-check.dev/docs/introduction/what-is-property-based-testing/)、[ハーネスの設計と実装](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/README.md)

ケースを生成するときにラベルを付け、製品とは独立したオラクルでも判定します。ラベルとオラクルが食い違えばテスト基盤側の問題として報告し、製品に不具合があるかはその時点では判断しません。失敗したケースは、必要な条件を保ち、失敗を再現できる範囲で小さくします。たとえば無関係な Statement を削っても失敗するなら、削ったあとのケースを回帰テストに使いやすくなります。seed を固定しているので、別の環境でも結果を追えます。[モデルの比較テスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/model-agreement.test.ts)、[縮小器](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/support/shrink.ts)

固定コミットの既定 seed は `0x50524f46` です。生成時のラベルとオラクル、TypeScript、Lean の結果を比較する試験に加え、別に生成した CloudFormation の断片で抽出器を試験します。初期の抽出器試験では、IAM ポリシー変数を含む `Resource` が拒否されない問題も見つかりました。[既定件数と seed](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/support/config.ts)、[初期検証のまとめ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.kiro/specs/proofgate-verification-hardening/summary.md)、[ポリシー変数の修正](https://github.com/mashharuki/proofgate/commit/3315b7a)

### 検証の対象と件数

| 検証 | 入力と判定の範囲 |
| --- | --- |
| Lean の定理と証人 | PassRole 型では `findings_iff` が仕様と評価器の対応を示す。既知の構成を仕様に照らすための証人と、旧実装の反例も用意した。 |
| IAM Policy Simulator | 保存した `SimulateCustomPolicy` の58件を Action と Resource のパターン照合に使った。 |
| 生成テストと差分検証 | 固定ソースでは既定でモデル2,000件と抽出断片1,000件を試す。初期修正の差分検証では18,014入力を比較し、修正前の指摘が消えた入力は0件だった。 |
| CDK 構成例 | 固定コミットに収録した84例。複数のバージョンで段階的に試験した。 |
| 既知の経路をモデルで再現した回帰テスト | pathfinding.cloud の91経路の成立条件をモデル化した。2026年11月22日の記録では60件を指摘した。内訳は004が52件、005が8件。 |

保存した58件を読む TypeScript テストでは、オラクルの照合結果に加え、製品の照合式を複製したコードの結果も比べています。大文字と小文字を区別する AWS の結果との差は4行でした。対象ロールの識別を試した別の13行にも、アカウントが不明な場合とロール名だけの文字列を広く扱うことによる差を記録しています。どちらの試験も、実サービスを呼び出す試験や抽出器を通す試験とは入力が異なります。[観測テスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pbt/aws-observations.test.ts)、[別の13行と意図的な差分](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/PROOFS.md)、[AWS IAM Policy Simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

モデルで候補を判定するときに使う起動関連アクションの表には879件あります。2026年11月21日の AWS Service Reference のスナップショットから抽出し、TypeScript と Lean の両方で使っています。操作と認可アクションの対応情報がそろっているかどうかはサービスによります。[表の検証コミット](https://github.com/mashharuki/proofgate/commit/ec7e9be)、[AWS Service Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/service-reference.html)

84の CDK 構成例を収めた資料では、CDK ライブラリに 2.277.0 を使っています。91経路のうち60件という数字は、当時のモデル上での指摘数です。固定ソースの回帰テストにも同じ集計があります。構成例とカタログの検証は、冒頭の公開 npm バージョンでのデモ再実行とは別の試験です。モデルで試したのは経路の成立条件で、実際に攻撃を実行していないため、60件という数字は AWS 全体の検出率には使えません。[CDK 構成例の記録](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/REAL_STACKS.md)、[11月22日の結果データ](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/data/pathfinding-cloud/results.json)、[回帰テスト](https://github.com/mashharuki/proofgate/blob/e2ffb05/tests/pathfinding-benchmark.test.ts)

### 旧版で見つけた3つの問題

1. Lean の仕様を具体的なリクエスト文字列で書いているときに、旧バージョンの PassRole 判定が Resource に `:role/` を含むことを前提としていたと気づきました。実際にはそれ以外にも対象 ARN と一致するパターンがあり、オラクルもそれを見逃していました。1.2.1 で、対象ロールを表す ARN と Resource パターンの両方に一致する文字列があるかを調べるように直しました。旧実装が規則に当てはまる経路を見逃す例は Lean の反例として残しています。[PR #47](https://github.com/mashharuki/proofgate/pull/47)、[旧実装の反例](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/lean/ProofGateChecks/Legacy.lean)
2. 1.3.0 で Lean が独立に計算するようになると、ロールを渡せる組が多いモデルでは合成に時間がかかりました。この測定をもとに、1.3.1 で評価方法の切り替えと制限時間を追加しました。[PR #55](https://github.com/mashharuki/proofgate/pull/55)
3. 1.3.1 では架空の店舗アプリの27変種がすべて `PG-IAM-003` になりました。どの変種も Step Functions の `EcsRunTask` を使っていました。この際に CDK が IAM の `Resource` を `Fn::Select` と `Fn::Split` を含む式として合成し、リゾルバがその式を扱えなかったのが原因です。修正後の2026年11月29日にコミット `2ea1405` で、規模Sの同じ27変種を各1回ずつ試し直しました。003も含む事前予想と一致したのは26件です。危険と予想した15変種のうち14件には指摘が出ました。残る1件は起点と対象が別のテンプレートにあり、診断が出ないまま合成が通りました。[計測報告の追記](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/scale-stacks/REPORT.md)、[規模Sの再計測データ](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/scale-stacks/data/rerun-as-written-after-fix.tsv)、[修正 PR #64](https://github.com/mashharuki/proofgate/pull/64)

## 合成だけで試す

冒頭のデモでは Node.js 26.13.1、elan で用意した Lean 4.31.0、CDK ライブラリ 2.277.0（CLI 2.1148.1）、ProofGate 1.3.2 を使いました。AWS の認証情報やデプロイは不要です。初回のセットアップでは GitHub、npm、Lean ツールチェーンから必要なファイルを取得します。初回の検査では同梱の Lean ライブラリのビルドが終わるまで待ちます。[日本語ガイド](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/GETTING_STARTED.md)、[CDK の依存バージョン](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/package.json)

Codespaces を使う場合は、リポジトリの **Code → Codespaces → Create codespace on main** を選びます。セットアップ後にリポジトリのルートで次のコマンドを実行し、`ProofGate version in the CDK report` の行でバージョンを確認します。`main` は更新されるので、冒頭と同じバージョンを試すなら下の固定手順を使います。[Codespaces のセットアップ](https://github.com/mashharuki/proofgate/blob/e2ffb05/.devcontainer/post-create.sh)

```bash
node scripts/demo-fix.mjs --app-dir ~/proofgate-npm-demo
```

<details>
<summary>固定コミットと npm 版1.3.2で試す</summary>

Node.js 26 を使い、`PATH` に elan が入っている環境で実行します。新しくクローンしたリポジトリを使って、一時ディレクトリにデモを用意します。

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

この修正で開発者ロールから削るのは、データ用ロールを渡すための不要な許可です。`demo-fix.mjs` は途中のレポートを一時ディレクトリの `gated.out/validation-report.json` に保存し、バージョンと判定を端末に表示します。自分の CDK アプリで `cdk synth` を実行した場合は `cdk.out/validation-report.json` を開きます。`pluginVersion` でバージョン、`metadata` 内の `proofgate.lean.method` で証明書の評価方式が分かります。[修正差分](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/fix.patch)、[ログとレポートを出すスクリプト](https://github.com/mashharuki/proofgate/blob/e2ffb05/scripts/demo-fix.mjs)

### 既存の CDK アプリで使う

既存の CDK アプリでは `npm install --save-exact @proofgate-cdk/cdk-plugin@1.3.2` でプラグインを入れ、elan を用意します。合成前に、既存の `app` へ次の登録を追加します。バケット ARN には確認済みの保護先を指定します。[npm](https://www.npmjs.com/package/@proofgate-cdk/cdk-plugin)、[登録コードの出典](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/vulnerable-app/src/app.ts#L49)

```ts
import { Validations } from "aws-cdk-lib";
import { ProofGateValidator } from "@proofgate-cdk/cdk-plugin";

Validations.of(app).addPlugins(
  new ProofGateValidator({
    protectedBucketArns: ["arn:aws:s3:::your-protected-bucket"],
  }),
);
```

導入時に `cdk.out` の `*.template.json` と `validation-report.json` を並べて確認します。

1. 固定名を持つバケットを選び、設定のリテラル ARN と照合します。`protectedBucketArns` に空配列や空文字を指定すると拒否されますが、ARN の形式やモデル内の名前との対応までは検査しません。テンプレートの `AWS::S3::Bucket` に `BucketName` がない場合、抽出器は合成時に不透明な名前として扱います。過去にデプロイした際の物理名を保護先に書いても、そのバケットとは一致せず、診断が出ないことがあります。既存バケットに `BucketName` を追加すると置換を伴うことがあるため、変更するなら CloudFormation の変更セットで確認します。[ProofGate の前提](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ASSUMPTIONS.md)、[保護先の入力検査](https://github.com/mashharuki/proofgate/blob/e2ffb05/packages/cdk-plugin/src/index.ts#L147-L177)、[CloudFormation の BucketName 仕様](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html#cfn-s3-bucket-bucketname)
2. 起点ロールと渡されるロールがどの `*.template.json` にあるかを調べます。別ファイルにある場合は、リテラル ARN を参照できても検査はテンプレートごとなので、両ロールの関係は判定の対象になりません。`Fn::ImportValue` など読み取れない値は `PG-IAM-003` になる場合があります。診断が出ていなくても、スタックをまたぐ権限は別にレビューします。[適用範囲](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/GETTING_STARTED.md)、[別テンプレートで受理された測定例](https://github.com/mashharuki/proofgate/blob/e2ffb05/examples/scale-stacks/REPORT.md)
3. `PG-IAM-003` が出たら、レポートのテンプレート名と JSON パスから、対象外の AWS 管理ポリシー、`Resource` 内の `Fn::ImportValue`、権限 Statement の `Condition` などを調べます。Lean の処理が失敗した場合は、端末のメッセージと評価方式を確認します。CI では検査付きの `cdk synth` をデプロイ前に実行し、失敗時も CDK レポートを確認できるようにします。[診断の読み方と導入ガイド](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ADOPTION.md)

CDK の `acknowledge` は ProofGate のルール単位、`allowedPassRoleTargets` と `allowedPolicyWriters` は論理 ID で指定したロール単位で例外を設定します。例外設定で変わるのは検査結果です。IAM の許可を削る修正とは効果が異なります。[例外設定](https://github.com/mashharuki/proofgate/blob/e2ffb05/docs/ADOPTION.md)、[Quick Start](https://mashharuki.github.io/proofgate/docs/quick-start)

## まとめ

RS-70 では、事前予想を残していたおかげで、Kiro がテストの期待値を変える前に調べるべきことがはっきりしました。IAM の判定を変えるときは、実装前の予想、判断に使った仕様、計測し直した結果の差分を同じ PR に残します。この進め方は Lean を使わない検査にも応用できます。

[合成だけで試す](#合成だけで試す) の手順なら、検査が読む情報と結果に影響する許可を、AWS にデプロイせずに確認できます。手元の CDK で読み取れなかった Construct や説明しづらい診断があれば、共有できる範囲で Issue に寄せてください。[GitHub の Issue](https://github.com/mashharuki/proofgate/issues)

### 参考資料

- [IAM PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)
- [AWS Service Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/service-reference.html)
- [Property-based Testing の概要](https://fast-check.dev/docs/introduction/what-is-property-based-testing/)
- [Lean4](https://github.com/leanprover/lean4)
