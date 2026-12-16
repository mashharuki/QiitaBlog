---
title: Lean4で作ったコードをLambda上で実行できるようにしてみた！
tags:
  - lean
  - 形式検証
  - API
  - AWS
  - lambda
private: false
updated_at: '2026-12-14T23:30:15+09:00'
id: f46edacda6428d3e7867
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

この記事は [AWS Community Builders Advent Calendar 2026](https://qiita.com/advent-calendar/2026/aws-community-builders) の23日目の投稿になります！

https://qiita.com/advent-calendar/2026/aws-community-builders

# 前回のおさらい

前回はLean4でAPIを実装するということをテーマに記事を執筆しました！

形式検証できるのはいいけど、普段使っているプログラミング言語と別になるのがキツイ...

と思ったらやっぱり似たようなことを感じている人がいて **「Lean4でAPIを動かせるライブラリが出ていた！」** みたいな話をしていました。

https://qiita.com/mashharuki/items/812695067aa553922833

形式検証したままプログラミング言語を変えずにAPIの実装までできてしまうので非常に便利ですよね！

# Lean4を使っていて感じた課題

で、これ作ったコードをLambdaとかでも動かせるようになったらいいんじゃね？

と思いました。

# Lean4向けのLambdaのカスタムランタイム作ってみた！

というわけでカスタムランタイム作ってみました！！！

## GitHub

OSSとして出しているのでご意見あればぜひイシューやPRなど出していただけると！

https://github.com/mashharuki/lean-lambda-runtime

## LPサイト

LPサイトも出してみました！

https://mashharuki.github.io/lean-lambda-runtime/

## クイックスタート

https://mashharuki.github.io/lean-lambda-runtime/docs/cdk-quickstart

## 仕組み

簡単に仕組みだけ解説します！

カスタムライタイムの作成は公式ドキュメントで紹介されている方法に沿って進めました！

https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/runtimes-custom.html

具体的にはここのしくみを作ってあげればOKです！

> カスタムランタイムでは、特定の初期化タスクと処理タスクを完了する必要があります。ランタイムは、関数のセットアップコードの実行、環境変数からのハンドラ名の読み取り、Lambda ランタイム API からの呼び出しイベントの読み取りを行います。ランタイムは、イベントデータを関数ハンドラに渡し、ハンドラからのレスポンスを Lambda に戻します。

今回だとこんなコードになりました(一部抜粋になります)！

```lean
import Lean.Data.Json
import AwsLambda.Context

namespace AwsLambda
open Lean

inductive Outcome where
  | response (json : Json)
  | error (kind : String)

/-- Decode before calling application code. Static error kinds keep payloads and exception text private. -/
def dispatch [FromJson α] [ToJson β] (handler : Context → α → IO β)
    (ctx : Context) (body : String) : IO Outcome := do
  match Json.parse body >>= fromJson? with
  | .error _ => return .error "InvalidEvent"
  | .ok value =>
    try return .response (toJson (← handler ctx value))
    catch _ => return .error "HandlerError"

end AwsLambda
```

全部のコードは以下のフォルダから参照ができます！

https://github.com/mashharuki/lean-lambda-runtime/tree/main/lean/AwsLambda

Lambdaの仕様に合うように処理できるハンドラーを実装してあげて、実際にLambdaにデプロイするときには以下のような感じでDockerコンテナとして動かせればOKです。

```yaml
# まず baseイメージ作成
FROM public.ecr.aws/lambda/provided:al2023@sha256:07c2fb90a115c4abd85c1b3981fa1e3a7178ae39f6a58b3c3e9142eb06d251aa AS base
FROM base AS build
RUN dnf install -y tar-1.34-1.amzn2023.0.4 zstd-1.5.5-1.amzn2023.0.1 gzip-1.12-1.amzn2023.0.1 && dnf clean all
WORKDIR /src/lean
COPY lean/lean-toolchain .

RUN version=$(sed 's@leanprover/lean4:v@@' lean-toolchain) && \
    curl -fsSL --retry 3 "https://github.com/leanprover/lean4/releases/download/v${version}/lean-${version}-linux.tar.zst" -o /tmp/lean.tar.zst && \
    echo '07a633cc8d9151cbc08825ea4cdda50d4b02a2c9cb852c0131b13046f49cad7f  /tmp/lean.tar.zst' | sha256sum -c - && \
    mkdir /opt/lean && tar --zstd -xf /tmp/lean.tar.zst -C /opt/lean --strip-components=1 && rm /tmp/lean.tar.zst
ENV PATH="/opt/lean/bin:${PATH}"
# lean配下のコードをコピー
COPY lean/ .
ARG LEAN_EXECUTABLE=hello
# Leanのコードをビルド(この時点で型チェックの他、形式検証もステップも入る！)
RUN lake build "${LEAN_EXECUTABLE}" && install -m 755 ".lake/build/bin/${LEAN_EXECUTABLE}" /src/bootstrap

# baseを元にlean-lambda-runtime用にカスタマイズ
FROM base
COPY LICENSE /usr/share/licenses/lean-lambda-runtime/LICENSE
COPY --from=build /opt/lean/LICENSE /usr/share/licenses/lean/LICENSE
COPY --from=build /opt/lean/LICENSES /usr/share/licenses/lean/LICENSES
COPY --from=build /src/bootstrap /var/runtime/bootstrap
RUN test -x /var/runtime/bootstrap && curl --version && \
    ldd /var/runtime/bootstrap > /tmp/dependencies && cat /tmp/dependencies && \
    ! grep -q 'not found' /tmp/dependencies
CMD ["hello"]
```

CDKスタックからではこんな感じで実装します。

```ts
/**
 * Lean4をLambdaで動かすための最小構成 
 */
const fn = new lambda.DockerImageFunction(stack, id, {
  code: lambda.DockerImageCode.fromImageAsset(
    path.resolve(__dirname, "../../.."),
    {
      platform: assets.Platform.LINUX_AMD64,
      buildArgs: { LEAN_EXECUTABLE: executable },
      // Stage the same build inputs as a local Docker build.
      ignoreMode: IgnoreMode.DOCKER,
    },
  ),
  architecture: lambda.Architecture.X86_64,
  timeout: Duration.seconds(15),
  // The Lean runtime fails to create threads on Lambda at 256-512 MiB (verified working from 768 MiB).
  memorySize: 1024,
  role,
  logGroup: group,
});
```

# 早速試してみよう！

サンプルとして実装したサーバーレスアプリケーションをCDKでデプロイしてみようと思います！

**API Gateway** + **Lambda** + **DynamoDB** で作るAPIです！

CDKスタックファイルは以下のフォルダに格納されています！

[https://github.com/mashharuki/lean-lambda-runtime/tree/main/infra/apigateway-lambda-dynamodb](https://github.com/mashharuki/lean-lambda-runtime/tree/main/infra/apigateway-lambda-dynamodb)

では動かすためのセットアップを行います！

```bash
git clone https://github.com/mashharuki/lean-lambda-runtime.git
# CDKスタックをデプロイ
make deploy CDK_PROJECT=apigateway-lambda-dynamodb
```

正常にデプロイされれば以下のように表示されるはずです！

```bash

```

早速APIを呼び出してみましょう！

```bash
(
  set -e
  items_url="$(aws cloudformation describe-stacks --stack-name LeanApiGatewayDynamoDb \
    --query "Stacks[0].Outputs[?OutputKey=='ItemsUrl'].OutputValue | [0]" --output text)"
  curl -fsS --request PUT --json '{"value":"Hello from Lean"}' "$items_url/demo"
  printf '\n'
  curl -fsS "$items_url/demo"
  printf '\n'
)
```

検証が終わったら忘れずにクリーンアップしましょう！

```bash
(cd infra/apigateway-lambda-dynamodb && npx --no-install cdk destroy LeanApiGatewayDynamoDb)
```

# まとめ

今回はここまでになります！

実は今回取り上げたこのカスタムランタイムをテーマにJAWS Day 2027にワークショップのCFPを出してみました！

https://fortee.jp/jawsdays-2027/proposal/d635f3ce-eab8-44c3-8895-80be70e77441

もし採択されたらぜひ遊びにきてください！！

読んでいただきありがとうございました！
