---
title: Lean4で作ったコードをLambda上で実行できるようにしてみた！
tags:
  - lean
  - 形式検証
  - API
  - AWS
  - lambda
private: false
updated_at: '2026-12-17T00:08:03+09:00'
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

-- 出力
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

# Leanコードが動くようにバイナリファイルをインストール＆パスを通す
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
✅  LeanApiGatewayDynamoDb

✨  Deployment time: 77.26s

Outputs:
LeanApiGatewayDynamoDb.FunctionName = LeanApiGatewayDynamoDb-ItemsHandler<固有値>
LeanApiGatewayDynamoDb.ItemsUrl = https://<固有値>.execute-api.ap-northeast-1.amazonaws.com/items
LeanApiGatewayDynamoDb.LogGroupName = LeanApiGatewayDynamoDb-Logs<固有値>
LeanApiGatewayDynamoDb.TableName = LeanApiGatewayDynamoDb-Items<固有値>
```

早速APIを呼び出してみましょう！

```bash
# Hello from Lean というシンプルなデータを書き込んで呼び出してみるサンプルスクリプト
(
  set -e
  items_url="$(aws cloudformation describe-stacks --stack-name LeanApiGatewayDynamoDb \
    --query "Stacks[0].Outputs[?OutputKey=='ItemsUrl'].OutputValue | [0]" --output text)"
  curl -fsS --request PUT --json '{"value":"Hello from Lean"}' "$items_url/demo"
  printf '\n'
  # GET メソッドで呼び出し
  curl -fsS "$items_url/demo"
  printf '\n'
)
```

以下のように結果が返ってくれば成功です！！

```json
{
  "id":"demo",
  "value":"Hello from Lean"
}
```

ちゃんとDynamoDB側でもデータが入っていることが確認できました！！

![0.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/6b500ff0-48f2-4275-adf7-47fafe3e9f16.jpeg)

検証が終わったら忘れずにクリーンアップしましょう！

```bash
(cd infra/apigateway-lambda-dynamodb && npx --no-install cdk destroy LeanApiGatewayDynamoDb)
```

# コードの解説

Lean用のDynamoDBクライアントSDKがなかったのでLeanで自作してみました！

```lean
import AwsLambda.Http
import Lean.Data.Json

namespace DynamoDb
open Lean

structure Item where
  id : String
  value : String
  deriving ToJson

private structure StringAttribute where
  S : String
  deriving ToJson, FromJson

private structure ItemAttributes where
  id : StringAttribute
  value : StringAttribute
  deriving ToJson, FromJson

private structure PutRequest where
  TableName : String
  Item : ItemAttributes
  deriving ToJson

private structure ItemKey where
  id : StringAttribute
  deriving ToJson

private structure GetRequest where
  TableName : String
  Key : ItemKey
  ConsistentRead : Bool := true
  deriving ToJson

private structure GetResponse where
  Item : Option ItemAttributes
  deriving FromJson

private inductive Operation where
  | getItem
  | putItem

private def Operation.target : Operation → String
  | .getItem => "DynamoDB_20120810.GetItem"
  | .putItem => "DynamoDB_20120810.PutItem"

inductive Error where
  | transport
  | rejected (status : Nat)
  | invalidResponse

private abbrev Transport := Operation → Json → IO (Except Error String)

structure Client where
  private mk ::
  private table : String
  private send : Transport

private def curlTransport (region : String) : Transport := fun operation payload => do
  let suffix := if region.startsWith "cn-" then "amazonaws.com.cn" else "amazonaws.com"
  let url := s!"https://dynamodb.{region}.{suffix}/"
  try
    IO.FS.withTempFile fun _ outputFile => do
      -- curl expands the execution-role credentials inside the child process.
      let args := #["-q", "--silent", "--noproxy", "*", "--globoff", "--proto", "=https",
        "--connect-timeout", "3", "--max-time", "8", "--max-filesize",
        toString AwsLambda.maxEventBytes, "--output", outputFile.toString,
        "--write-out", "%{http_code}", "--aws-sigv4", s!"aws:amz:{region}:dynamodb",
        "--variable", "%AWS_ACCESS_KEY_ID", "--variable", "%AWS_SECRET_ACCESS_KEY",
        "--variable", "%AWS_SESSION_TOKEN",
        "--expand-user", "{{AWS_ACCESS_KEY_ID}}:{{AWS_SECRET_ACCESS_KEY}}",
        "--expand-header", "X-Amz-Security-Token: {{AWS_SESSION_TOKEN}}",
        "--header", "Content-Type: application/x-amz-json-1.0",
        "--header", s!"X-Amz-Target: {operation.target}", "--data-binary", "@-", "--", url]
      let out ← IO.Process.output { cmd := "curl", args } (some payload.compress)
      let some status := out.stdout.toNat? | return .error .transport
      if out.exitCode != 0 then return .error .transport
      if status != 200 then return .error (.rejected status)
      return .ok (← IO.FS.readFile outputFile)
  catch _ =>
    return .error .transport

def Client.fromEnvironment : IO Client := do
  let some table ← IO.getEnv "DYNAMODB_TABLE_NAME"
    | throw (IO.userError "Missing DynamoDB table name")
  let some region ← IO.getEnv "AWS_REGION"
    | throw (IO.userError "Missing AWS region")
  if table.isEmpty then throw (IO.userError "Missing DynamoDB table name")
  let validRegionChar := fun c => ('a' ≤ c && c ≤ 'z') || ('0' ≤ c && c ≤ '9') || c == '-'
  unless !region.isEmpty && region.length ≤ 63 && region.toList.all validRegionChar do
    throw (IO.userError "Invalid AWS region")
  return ⟨table, curlTransport region⟩

def Client.putItem (client : Client) (item : Item) : IO (Except Error Unit) := do
  let request : PutRequest := { TableName := client.table, Item := ⟨⟨item.id⟩, ⟨item.value⟩⟩ }
  return (← client.send .putItem (toJson request)).map fun _ => ()

def Client.getItem (client : Client) (id : String) : IO (Except Error (Option Item)) := do
  let request : GetRequest := { TableName := client.table, Key := ⟨⟨id⟩⟩ }
  match ← client.send .getItem (toJson request) with
  | .error error => return .error error
  | .ok body =>
    match Json.parse body >>= fromJson? (α := GetResponse) with
    | .error _ => return .error .invalidResponse
    | .ok result => return .ok (result.Item.map fun item => ⟨item.id.S, item.value.S⟩)

end DynamoDb
```

そして Lambda側で以下のように使っています！

```lean
import AwsLambda
import DynamoDb

open Lean AwsLambda

-- パスパラメータの定義
private structure PathParameters where
  id : String
  deriving FromJson

-- HTTPリクエストのイベント定義
private structure HttpEvent where
  version : String
  routeKey : String
  pathParameters : Option PathParameters
  body : Option String
  isBase64Encoded : Bool
  deriving FromJson

private structure PutBody where
  value : String
  deriving FromJson

-- HTTPレスポンスの定義
private structure HttpResponse where
  statusCode : Nat
  headers : Json := Json.mkObj [("content-type", toJson "application/json")]
  body : String
  isBase64Encoded : Bool := false
  deriving ToJson

private def respond (statusCode : Nat) (body : Json) : HttpResponse :=
  { statusCode, body := body.compress }

private def message (status : Nat) (text : String) : HttpResponse :=
  respond status (Json.mkObj [("message", toJson text)])

-- DynamoDBのデータを読み込むメソッド
private def readItem (client : DynamoDb.Client) (id : String) : IO HttpResponse := do
  -- getItemで値を読み取る
  match ← client.getItem id with
  | .ok (some item) => return respond 200 (toJson item)
  | .ok none => return message 404 "Item not found."
  | .error _ => return message 502 "Storage request failed."

-- DynamoDBにデータを書き込むメソッド
private def writeItem (client : DynamoDb.Client) (id : String) (event : HttpEvent) :
    IO HttpResponse := do
  if event.isBase64Encoded then
    return message 400 "Send a JSON body as text."
  let some body := event.body | return message 400 "Send a JSON body with a string value."
  let .ok input := Json.parse body >>= fromJson? (α := PutBody)
    | return message 400 "Send a JSON body with a string value."
  if input.value.utf8ByteSize > 16 * 1024 then
    return message 413 "Value exceeds 16 KiB."
  let item : DynamoDb.Item := ⟨id, input.value⟩
  -- putItemでデータを書き込む
  match ← client.putItem item with
  | .ok () => return respond 200 (toJson item)
  | .error _ => return message 502 "Storage request failed."

-- ハンドラーメソッド
private def handler (client : DynamoDb.Client) (event : HttpEvent) : IO HttpResponse := do
  if event.version != "2.0" then
    return message 400 "Expected an HTTP API payload version 2.0."
  let some path := event.pathParameters | return message 400 "Missing item ID."
  if path.id.isEmpty || path.id.utf8ByteSize > 128 then
    return message 400 "Item ID must be between 1 and 128 UTF-8 bytes."
  -- メソッドの種類によって呼び出すメソッドを切り替え
  match event.routeKey with
  | "GET /items/{id}" => readItem client path.id
  | "PUT /items/{id}" => writeItem client path.id event
  | _ => pure (message 404 "Route not found.")

-- メイン関数
def main : IO Unit :=
  Lambda.runWithInit do
    let client ← DynamoDb.Client.fromEnvironment
    return fun _ => handler client
```

# まとめ

今回はここまでになります！

実は今回取り上げたこのカスタムランタイムをテーマにJAWS Day 2027にワークショップのCFPを出してみました！

https://fortee.jp/jawsdays-2027/proposal/d635f3ce-eab8-44c3-8895-80be70e77441

もし採択されたらぜひ遊びにきてください！！

読んでいただきありがとうございました！
