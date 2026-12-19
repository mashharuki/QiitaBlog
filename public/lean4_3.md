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

前回はLean4でAPIサーバーを立ち上げました。では、Lambdaで動かす場合もHTTPサーバーを立ち上げておく必要があるんでしょうか？？

実は今回、**Lean4のプログラムの方からLambdaに次のイベントを取りに行く**ようにしています！

### そもそもLambdaのランタイムって何をしているの？

普段Node.jsでLambda関数を書くときって、こんな感じでハンドラーを定義しますよね。

```js
export const handler = async (event) => {
  return { message: `Hello, ${event.name}!` };
};
```

ここでふと疑問に思ったのが、**誰がこの`handler`を呼び出しているんだろう？** ということです。

Lambdaからイベントを受け取って、ハンドラーを呼び出して、結果をLambdaに返す。この一連の処理を担当してくれているのがランタイムです！

AWSはこのやり取りのために[Lambda Runtime API](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/runtimes-api.html)というHTTP APIを用意しています。今回はこのAPIを呼び出す部分もLean4で書いてみました！

```mermaid
sequenceDiagram
    participant L as Lambda Runtime API
    participant R as Lean4製ランタイム
    participant H as Lean4のハンドラー
    Note over R: bootstrapを起動して初期化
    loop 呼び出しごとに繰り返す
        R->>L: GET /invocation/next
        Note over L,R: イベントが届くまで待機
        L-->>R: イベントJSONとリクエストID
        R->>R: JSONをLean4の型に変換
        R->>H: ハンドラーを呼び出す
        H-->>R: 処理結果
        R->>L: POST /invocation/{requestId}/response
        L-->>R: 受付完了
    end
```

図は正常に処理できたときの流れです。パスの共通部分の`/2018-06-01/runtime`は省略しています。

ポイントは最初の矢印の向きです！ ランタイムが`GET /invocation/next`を送ると、イベントが届くまでLambdaが応答を待ってくれます。空振りするたびに何度もGETする必要はありません。

### Lean4で書いたプログラムをどうやって起動するの？

Lean4は定理証明に使えるだけでなく、書いたプログラムをネイティブバイナリにコンパイルできます！

例えばリポジトリのルートから、Lean4のビルドツールであるLakeを使ってHello Worldをビルドしてみます。

```bash
(cd lean && lake build hello)
```

これで`lean/.lake/build/bin/hello`という実行ファイルができます。中にはハンドラーも、先ほどの図のランタイムも入っています。

あとはこの実行ファイルを[カスタムランタイムの起動ファイル](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/runtimes-custom.html)である`bootstrap`として配置します。Lambdaが実行環境を立ち上げると、ここからLean4の`main`が動き出すわけです！

### Lambda Runtime APIとの通信をLean4で実装する

では、起動した後にどんな処理をしているのか、[Runtime.lean](https://github.com/mashharuki/lean-lambda-runtime/blob/main/lean/AwsLambda/Runtime.lean)を見てみましょう！

`runWithInit`で環境変数`AWS_LAMBDA_RUNTIME_API`から接続先を取得したら、以下の`serve`を呼び出します。今回はHTTP通信に`curl`を使っています。

```lean
def serve [FromJson α] [ToJson β] (api : RuntimeApi)
    (prepare : IO (Context → α → IO β)) : IO Unit := do
  let handler ← try prepare catch _ =>
    api.post "init/error" (errorJson "InitializationError")
    throw <| IO.userError "Handler initialization failed"
  repeat step api handler
```

注目していただきたいのは最後の1行です！

```lean
repeat step api handler
```

`prepare`でハンドラーを一度準備したら、あとは`step`を繰り返すだけです。先ほどの図のループ1周が、ちょうど`step`の1回分にあたります！

[`step`の実装](https://github.com/mashharuki/lean-lambda-runtime/blob/main/lean/AwsLambda/Runtime.lean#L6-L24)から、イベントを受け取って結果を返す部分を抜き出してみます。

```lean
-- 次のイベントを取得して、レスポンスヘッダーからIDを取り出す
let reply ← api.next
let some id := header? reply "lambda-runtime-aws-request-id"
  | throw <| IO.userError "Missing or ambiguous request ID"

-- 中略（IDの検査、Contextの生成、トレースの設定、サイズの検査など）

-- dispatchの結果を受けて、同じIDの宛先に結果を返す
let path := "invocation/" ++ id ++ "/"
match outcome with
| .response json => api.post (path ++ "response") json
| .error kind => api.post (path ++ "error") (errorJson kind)
```

例えばリクエストIDが`abc123`なら、成功したときの送信先は`/invocation/abc123/response`です。ハンドラーで例外が発生した場合は`/invocation/abc123/error`に報告します。

このように**受け取ったIDをそのまま返送先に使う**ことで、どの呼び出しに対する結果なのかが分かるようになっています！

### イベントのJSONをLean4の型に変換する

では、イベントを取得してから結果を返すまでの間に何をしているんでしょうか？

ここで登場するのが[Handler.lean](https://github.com/mashharuki/lean-lambda-runtime/blob/main/lean/AwsLambda/Handler.lean)の`dispatch`です。`step`の中で`dispatch handler ctx reply.body`と呼び出しています。

```lean
def dispatch [FromJson α] [ToJson β] (handler : Context → α → IO β)
    (ctx : Context) (body : String) : IO Outcome := do
  match Json.parse body >>= fromJson? with
  | .error _ => return .error "InvalidEvent"
  | .ok value =>
    try return .response (toJson (← handler ctx value))
    catch _ => return .error "HandlerError"
```

`α`は入力の型、`β`は出力の型です。`[FromJson α]`でJSONから入力を読み取れること、`[ToJson β]`で出力をJSONに変換できることを要求しています。

実際に[Hello Worldのコード](https://github.com/mashharuki/lean-lambda-runtime/blob/main/lean/examples/hello-world/Main.lean)と見比べると分かりやすいです！

```lean
import AwsLambda

open Lean AwsLambda

structure Request where
  name : String
  deriving FromJson

structure Response where
  message : String
  deriving ToJson

def handler (req : Request) : IO Response :=
  pure { message := s!"Hello, {req.name}!" }

def main : IO Unit := Lambda.run handler
```

冒頭のJavaScriptと同じ処理をLean4で書いてみました！

例えば`{"name":"Mash"}`というイベントが届いたとき、`dispatch`の中では次のようにデータが変わっていきます。

1. `fromJson?`でJSONを`Request`に変換する。ここで`req.name`が`"Mash"`になる
2. `handler`が`message`に`"Hello, Mash!"`を入れた`Response`を返す
3. `toJson`で`{"message":"Hello, Mash!"}`に変換する

逆に`{"name":123}`が届いたらどうなるでしょうか？ `name`は`String`なので変換に失敗し、ハンドラーを呼び出す前に`InvalidEvent`が返ります。

`deriving FromJson`と`deriving ToJson`で変換処理をLean4に生成してもらえるので、ハンドラーの中では最初から`req.name`を文字列として扱えるのが嬉しいですね！

### DockerコンテナにしてLambdaにデプロイする

ここで先ほどの`bootstrap`の話に戻ります。[Dockerfile](https://github.com/mashharuki/lean-lambda-runtime/blob/main/Dockerfile)からビルドと配置に関わる部分を抜粋しました！

```dockerfile
# ベースイメージのダイジェストとツールのインストール手順は省略
FROM public.ecr.aws/lambda/provided:al2023 AS base
FROM base AS build
WORKDIR /src/lean
# ここでLean4のツールチェーンをインストール
COPY lean/ .
ARG LEAN_EXECUTABLE=hello
RUN lake build "${LEAN_EXECUTABLE}" && install -m 755 ".lake/build/bin/${LEAN_EXECUTABLE}" /src/bootstrap

FROM base
COPY --from=build /src/bootstrap /var/runtime/bootstrap
CMD ["hello"]
```

```mermaid
flowchart TD
    A["Lean4のハンドラー"] --> C["lake build"]
    B["Lean4製ランタイム"] --> C
    C --> D["実行ファイル"]
    D -->|実行権限を付けてコピー| E["実行用イメージの /var/runtime/bootstrap"]
    E --> F["Lambdaが起動"]
```

マルチステージビルドにしているので、実行用イメージにLean4のコンパイラやLakeを入れずに済みます。

では、後ほど紹介するDynamoDBのサンプルとHello Worldをどうやって切り替えるのかというと、ビルド時に渡す`LEAN_EXECUTABLE`を変えています！

| ビルド対象 | サンプル |
|---|---|
| `hello` | Hello World |
| `apigateway` | API Gatewayとの連携 |
| `itemapi` | API GatewayとDynamoDBとの連携 |

[CDKのコード](https://github.com/mashharuki/lean-lambda-runtime/blob/main/infra/sample-function.ts)では`buildArgs`でこの値を渡しています。

<details><summary>CDKでLambda関数を定義している部分を見る</summary>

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

</details>

:::note warn
今回の構成で実際にLambdaにデプロイしたところ、メモリが256 MiB、512 MiBのときはLean4のランタイムがスレッドを作成できずに失敗しました。768 MiBで動作を確認できたので、サンプルでは1,024 MiBを指定しています。[検証結果はこちら](https://github.com/mashharuki/lean-lambda-runtime#verification-and-known-limitations)
:::

### ちなみに形式検証もしています！

先ほど、イベントを受け取ったときのリクエストIDを使って結果を返すと説明しました。

ここで別のIDを使ってしまったら困りますよね？ せっかくLean4を使っているので、[ランタイムの状態遷移をモデル化](https://github.com/mashharuki/lean-lambda-runtime/blob/main/lean/AwsLambda/Verification/Lifecycle.lean)して、この性質を証明してみました！

```mermaid
stateDiagram-v2
    [*] --> initializing
    initializing --> waiting : 初期化完了
    waiting --> processing : イベント取得
    processing --> responding : 処理完了
    responding --> waiting : 応答受付完了
```

図は正常系だけを抜き出しています。処理中の`processing`から応答中の`responding`に移るルールは以下の1つです。

```lean
| finish : Step (.processing requestId) (.responding requestId success)
```

左右に同じ`requestId`が出てきていますよね。このルールから、処理中と応答中のIDが一致することを証明できます！

```lean
theorem responseId (h : Step (.processing received) (.responding sent result)) :
    received = sent := by cases h; rfl

theorem initializingCannotProcess : ¬ Step .initializing (.processing requestId) := by
  intro h
  cases h
```

1つ目の`responseId`では、`cases h`で条件に合う遷移を調べると`finish`だけが残ります。すると左右のIDが同じになるので、`rfl`で証明できます。

2つ目の`initializingCannotProcess`は「初期化中からいきなり処理中には移れない」という定理です。こちらは該当する遷移が1つもないので、`cases h`で証明が終わります！

:::note info
ここで証明したのは、定義した状態遷移モデルの性質です。実際の`step`が常にこのモデルどおりに動くことや、HTTP通信、AWSの実行環境まで含めた正しさは証明の対象外です。
:::

# 早速試してみよう！

サンプルとして実装したサーバーレスアプリケーションをCDKでデプロイしてみようと思います！

**API Gateway** + **Lambda** + **DynamoDB** で作るAPIです！

CDKスタックファイルは以下のフォルダに格納されています！

[https://github.com/mashharuki/lean-lambda-runtime/tree/main/infra/apigateway-lambda-dynamodb](https://github.com/mashharuki/lean-lambda-runtime/tree/main/infra/apigateway-lambda-dynamodb)

GNU Make、Node.js 24とnpm、AWS CLI v2、Linux x86_64向けにビルドできるDockerを用意して、Dockerを起動しておきます。AWSの認証情報とリージョンも設定しておいてください。初めてCDKを使うアカウント・リージョンでは[クイックスタート](https://mashharuki.github.io/lean-lambda-runtime/docs/cdk-quickstart)に沿ってCDKのブートストラップを済ませておきましょう！

:::note warn
このサンプルでは認証なしで読み書きできるAPIが公開されます。検証用のデータだけを使い、動作確認が終わったらスタックを削除してください。
:::

```bash
git clone https://github.com/mashharuki/lean-lambda-runtime.git
cd lean-lambda-runtime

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

スタックを削除してもDynamoDBのテーブルとCloudWatch Logsのロググループは残ります。不要な場合は、出力された`TableName`と`LogGroupName`を確認して個別に削除してください。共有のCDKToolkitスタックやECRのイメージも残ります。

# コードの解説

先ほどの`PUT /items/demo`で、`demo`と`Hello from Lean`がどうやって1件のデータになるのか追いかけてみましょう！

## DynamoDBクライアントはいつ作る？

[ItemApi.lean](https://github.com/mashharuki/lean-lambda-runtime/blob/main/lean/examples/apigateway-lambda-dynamodb/ItemApi.lean)の最後にある`main`から見ていきます。

```lean
def main : IO Unit :=
  Lambda.runWithInit do
    let client ← DynamoDb.Client.fromEnvironment
    return fun _ => handler client
```

ここで先ほどの`serve`に出てきた`prepare`の出番です！ `runWithInit`に渡した処理が初期化時に実行され、環境変数からテーブル名とリージョンを読み取ってクライアントを作ります。

`handler client`のように先にクライアントだけ渡しておくと、あとはイベントを受け取れば実行できる関数になります。同じ実行環境で次のGETを処理するときも、このクライアントを使い回せます！

## PUTしたデータはどうやってDynamoDBに届く？

実はここ、JSONを読み取る処理が2回登場します。

1. ランタイムの`dispatch`がAPI Gatewayから届いたイベント全体を`HttpEvent`に変換します。`pathParameters.id`は`"demo"`、`routeKey`は`"PUT /items/{id}"`です。
2. ハンドラーが`writeItem`を呼び出し、イベントの`body`に入っている文字列をさらに`PutBody`に変換します。ここでようやく`input.value`として`"Hello from Lean"`を取り出せます！

```lean
let item : DynamoDb.Item := ⟨id, input.value⟩
match ← client.putItem item with
| .ok () => return respond 200 (toJson item)
| .error _ => return message 502 "Storage request failed."
```

URLから取得した`id`とリクエストボディから取得した`value`がここで合流します！

ちなみに、DynamoDBへの書き込みに失敗して`502`を返した場合も、ハンドラーは`HttpResponse`を返せています。そのためランタイムは`/response`に結果を送ります。先ほどの`/error`を使うのは、ハンドラーで例外が発生した場合などです。APIのHTTPステータスとLambdaの呼び出しエラーは区別しているんですね！

今回は[GetItemとPutItemに対応したクライアント](https://github.com/mashharuki/lean-lambda-runtime/blob/main/lean/examples/apigateway-lambda-dynamodb/DynamoDb.lean)もLean4で自作しました。DynamoDBへのHTTPSリクエストの署名には`curl`の`--aws-sigv4`を使っています！

<details><summary>DynamoDBクライアントの実装を見る</summary>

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

</details>

<details><summary>API Gatewayのイベントを処理するハンドラーの実装を見る</summary>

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

</details>

# まとめ

「前回作ったLean4のコードをLambdaでも動かせたらいいのに」というところから始めて、今回はランタイムまでLean4で作ってみました！

個人的に一番面白かったのは、普段何気なく書いている`handler`が呼び出されるまでの流れを、`repeat step api handler`という1行で表現できたことです。

さらに、リクエストIDを取り違えないというルールを、実装と同じLean4でモデル化して証明するところまで試せました！

実は今回取り上げたこのカスタムランタイムをテーマにJAWS DAYS 2027にワークショップのCFPを出してみました！

https://fortee.jp/jawsdays-2027/proposal/d635f3ce-eab8-44c3-8895-80be70e77441

もし採択されたらぜひ遊びにきてください！！

読んでいただきありがとうございました！
