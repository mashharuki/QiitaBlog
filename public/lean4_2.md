---
title: Lean4でAPIを実装してみよう！
tags:
  - lean
  - 形式検証
  - API
private: false
updated_at: '2026-12-13T09:15:06+09:00'
id: 812695067aa553922833
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

この記事は [Lean 定理証明支援系言語 Advent Calendar 2026](https://qiita.com/advent-calendar/2026/lean) の18日目の投稿になります！

https://qiita.com/advent-calendar/2026/lean

# 前回のおさらい

前回の記事であいうえお作文を題材にLean入門の記事を書きました！

https://qiita.com/mashharuki/items/d45e5bb174dfbfcbf7cf

Leanの概要や書き方動かし方などを取り上げました。

# 今回シェアすること

**「Leanで形式検証できることはわかった、でもさ普段使っている言語と別に新しい言語が増えるのか...」**

と思った方もいるはずです。

Leanで実装したコードをTypeScriptなどの別言語に変換する機能もあるみたいですが、どうせならLeanでバックエンドも実装したいですね？

実装できたら面白そうですよね？

# leanapiなるものを発見！

調べたらあった....！！！

https://github.com/theoriclabs/leanapi

LeanでAPI実装できるじゃん！

形式検証ずみのコードをそのまま言語使えずにAPI動かせるじゃん！！

# 早速試してみよう！

というわけで前回のあいうえお作文のロジックをAPIとして呼び出せるように試してみました！

エントリーポイントのコードは以下で確認ができます！

https://github.com/mashharuki/acrostic-lean/blob/main/src/Main.lean

先に動かし方や起動結果だけ共有してしまいます！

```bash
# ビルド
lake build acrostic-api
# APIサーバー起動！
lake exe acrostic-api
```

問題なければ[http://127.0.0.1:3000](http://127.0.0.1:3000)でAPIしてヘルスチェックが実行できるはず！

## ヘルスチェック

```bash
curl -X GET localhost:3000/health | jq
```

```json
{
  "status":"ok"
}
```

それではあいうえお作文のメソッドを成功パターンと失敗パターンで呼び出してみようと思います！

## 成功パターン

```bash
curl -X POST localhost:3000/verify \
  -H 'Content-Type: application/json' \
  -d '{"keyword":"あいうえお","poem":["あしたから本気出す","いつもそう言っている","うっかり昼まで寝て","えらい人に怒られて","おなじことを繰り返す"]}' | jq
```

```json
{
  "reason":null,
  "valid":true
}
```

## 失敗パターン

```bash
# あいうえお ではなく あいうえわ にしてみます。
curl -X POST localhost:3000/verify \
  -H 'Content-Type: application/json' \
  -d '{"keyword":"あいうえお","poem":["あしたから本気出す","いつもそう言っている","うっかり昼まで寝て","えらい人に怒られて","たなじことを繰り返す"]}' | jq
```

```json
{
  "reason": {
    "actual": "た",
    "code": "line_initial_mismatch",
    "expected": "お",
    "line": 5,
    "message": "5行目の先頭文字が「た」です（「お」であるべきです）"
  },
  "valid": false
}
```

# コードの解説

書き方はLeanのルールに沿っていますが、**Hono**とかでAPIを実装したことがある方なら見慣れたコードのはず。

ライブラリをインポートして、リクエストボディとレスポンスボディを定義したあと、エンドポイントの登録して起動するという実装です！

```lean
-- API用のライブラリをインポートする
import LeanApi
import Acrostic
open LeanApi Lean

/-- Request body of `POST /verify`. -/
structure VerifyRequest where
  keyword : String
  poem : List String

-- `VerifyRequest` を JSON から読み込むためのインスタンスを定義する。
instance : FromBody VerifyRequest :=
  .record (VerifyRequest.mk <$> .req "keyword" <*> .req "poem")

/-- Failure reason as JSON. `line` is 1-based. -/
def reasonJson : Acrostic.Reason → Lean.Json
  | .emptyKeyword =>
    Lean.Json.mkObj [
      ("code", "empty_keyword"),
      ("message", "キーワードが空です")
    ]
  | .lineCountMismatch expected actual =>
    Lean.Json.mkObj [
      ("code", "line_count_mismatch"),
      ("message", s!"行数がキーワードの文字数と一致しません（期待 {expected} 行、実際 {actual} 行）"),
      ("expected", toJson expected), ("actual", toJson actual)]
  | .lineInitialMismatch i expected none =>
    Lean.Json.mkObj [
      ("code", "empty_line"),
      ("message", s!"{i + 1}行目が空です（先頭文字は「{expected}」であるべきです）"),
      ("line", toJson (i + 1)), ("expected", toJson (toString expected))]
  | .lineInitialMismatch i expected (some actual) =>
    Lean.Json.mkObj [
      ("code", "line_initial_mismatch"),
      ("message", s!"{i + 1}行目の先頭文字が「{actual}」です（「{expected}」であるべきです）"),
      ("line", toJson (i + 1)),
      ("expected", toJson (toString expected)), ("actual", toJson (toString actual))]

-- あいうえお作文判定用の API。`POST /verify` に対して JSON を返す。
-- Judgement itself is `Acrostic.verify`, proved sound and complete in Acrostic.lean.
-- The reason comes from `Acrostic.diagnose`; `diagnose_none_iff` proves that
-- "no reason" holds exactly when `verify` accepts.
def verifyHandler (body : Body VerifyRequest) : Json :=
  -- リクエストボディを読み込む。`body.val` は `VerifyRequest` 型。
  let r := body.val
  -- Reason is optional; if `diagnose` returns none, it means the acrostic is valid.
  let reason : Lean.Json :=
    match Acrostic.diagnose r.keyword r.poem with -- Acrostic の diagnoseメソッドを呼び出す 
    | none => Lean.Json.null
    | some e => reasonJson e
  -- Acrostic.verify の結果と理由を JSON で返す。
  json% {"valid": $(Acrostic.verify r.keyword r.poem), "reason": $(reason)}

-- ヘルスチェック用のエンドポイント。常に {"status": "ok"} を返す。
def healthCheck : Json := json% {"status": "ok"}

-- API のルーティングを定義する。
-- `app.listen` でサーバーを起動する。
def app : Api Unit := api! [
  .get  "/health" healthCheck,
  .post "/verify" verifyHandler ]

-- サーバーを起動する。ポート番号は 3000。
def main : IO Unit := app.listen 3000
```

# まとめ

以上 LeanでAPIを動かしてみた話でした！！

導入めちゃくちゃ簡単なので皆さんもお試しあれ！

さらに LambdaでもLean動かせるようになれば形式検証ファーストのサーバーレスAPI実装できるんじゃね？ ってことで Lean4向けのLambdaのカスタムランタイム作ったりしています！

https://github.com/mashharuki/lean-lambda-runtime

今回はここまでになります！

読んでいただきありがとうございました！
