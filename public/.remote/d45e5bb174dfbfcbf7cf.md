---
title: あいうえお作文を使ってLeanで遊んでみた
tags:
  - lean
  - 形式検証
  - 静的解析
private: false
updated_at: '2026-12-13T08:42:41+09:00'
id: d45e5bb174dfbfcbf7cf
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

この記事は [Lean 定理証明支援系言語 Advent Calendar 2026](https://qiita.com/advent-calendar/2026/lean) の17日目の投稿になります！

https://qiita.com/advent-calendar/2026/lean

今流行りのLeanを勉強しているんですが、Leanも形式検証もめっちゃとっつきにくい....。

だから馴染みのあるものを題材に勉強してみることにしました！

そこで選んだのがあいうえお作文！！

「なんかLeanわかりづらいんだよな〜」という方はもうちょっと読んでいってね〜〜！！

## Leanや形式検証の概要

AIの成果物を機械的かつ数学的な安全性に基づいて検証できる方法として形式検証が注目されています。

その中でも今最もホットなのが定理証明で、そのためのプログラミング言語である **Lean4** が大きな話題となっています。

https://github.com/leanprover/lean4

他の方もたくさん記事で取り上げているので細かい紹介は割愛します。

気になる方ぜひ下記の書籍などに目を通してみてはいかがでしょうか？

## 流行っている理由

以下の記事にもあるようにこれからはAIの作った生成物をチェックするための検証をどんどん自動化することが想定されています(というかその流れが加速しています)。

https://zenn.dev/karamage/articles/506ee10c5fdc59

フォーマッター、リンター、ビルド、テスト、SCA、SAST、重複チェックなど検証の仕組みをいかに自動化し厳格にできるか...そこがポイントになっています。

それで最近話題になっているのがプログラムのロジックを数学的に安全性を担保する形式検証で、そのうち定理証明というアプローチを実現させるためのプログラミング言語のLeanというやつです。

Leanはビルド時に型検査に加えて実装した定理証明が成立かを検証します。

> ただし保証されるのは「仕様どおりであること」までです。 仕様が要求にちゃんと応えられているかどうかの確認はまた別の話...。
> 
> しっかり要件定義でプログラムが満たすべき仕様を正しく言語化して初めて価値のある命題が出来上がる感じですね。

**Leanの処理のイメージ**

![0.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1299653/66d30c56-0ca6-4a72-affb-7d755b50c0d8.jpeg)

# あいうえお作文とは？

簡単にあいうえお作文のルールについて説明します。

あいうえお作文とは、決めたお題（単語など）の各文字を文章や句の頭文字に順番に使って作る言葉遊びのことです。

基本的なルールは以下の2つだけ

- お題をひらがなにする：  
  漢字やカタカナが含まれる場合は、ひらがなに直してから考えます。
- 各文字を頭文字にする：  
  お題の1文字目から順に、それぞれの行や句の最初の文字に当てて文をつなぎます。文字数に決まりはありません。

## **証明すべき命題**

ここからちょっと難しくなります...。

上記で挙げた条件を全て満たしていると言うために命題化する必要があります(命題化というこのステップが一番難しい...)。

今回はこのように命題を整理してみました！

---

**任意のキーワード K と作文 P に対して、下記の条件をすべて満たす場合、かつその場合に限り、P は K に対する正しいあいうえお作文である。**

- **非空性**：  
  キーワードは1文字以上である。
- **行数の一致**：  
  作文の行数はキーワードの文字数と等しい。
- **各行の非空性**：  
  作文の各行は少なくとも1文字以上を含む。
- **先頭文字の一致**：  
  作文の第n行の先頭文字は、キーワードの第n文字と一致する。
- **順序の保持**：  
  各行の先頭文字を上から順番に連結すると元のキーワードと完全に一致する。

---

> 今回は以下を保証対象外とします。

- 文法的な正しさ
- 文章としての意味や一貫性
- 作文の面白さ

つまり、**どんなにつまらない作文でも、構造的に正しければ数学的に正しいあいうえお作文である**、という仕様です！

> 文章としての意味や一貫性も証明できる方法知っている方がいたら教えてください。

# 作ってみたLeanのコード

で上記の命題をコード化してみたのがこちらのコードになります！！

https://github.com/mashharuki/acrostic-lean/blob/main/src/Acrostic.lean

Leanの開発環境構築については以下のサイトが参考になります！

https://zenn.dev/labbase/articles/b24dca38e0420d

もしローカルで動かせなくても Playgroundがあるのでそちらでも実行することができます。

https://live.lean-lang.org/

---

ではここからはLeanのコードの中身を見ていきたいと思います！

このコードは大きく5つのパートに分かれています！

- 数学的仕様を定義した部分
- 引数として渡された入力データがあいうえお作文の命題を満たしているか検証する部分
- 検証器の正当性の証明する部分
- 本質的なあいうえお作文の性質の証明する部分
- 検証に失敗した理由を特定する部分

細かく見ていきます！

## 数学的仕様を定義した部分

```lean
-- 各行の先頭文字を取得する。
-- 空行は none になる。
def initials (poem : Poem) : List (Option Char) :=
  poem.map (fun line => line.toList.head?)

-- 以下の条件を満たしているかをチェックする
-- ・キーワードが空ではない
-- ・行数がキーワードの文字数と一致する
-- ・各行が空ではない
-- ・各行の先頭文字が一致する
-- ・文字の順序が一致する
def IsAcrostic (keyword : String) (poem : Poem) : Prop :=
  keyword.toList ≠ [] ∧
  initials poem = keyword.toList.map some
```

## 引数として渡された入力データがあいうえお作文の命題を満たしているか検証するメソッド

```lean
def verify (keyword : String) (poem : Poem) : Bool :=
  decide (keyword.toList ≠ []) && -- 空ではないことを確認する
  (initials poem == keyword.toList.map some) -- initials メソッドが呼ばれる
```

## 検証器の正当性の証明する部分

ここから先は実行より前にビルド時にチェックされる部分です！

Leanでは **ビルド時に通常の型検査に加えて、プログラムが満たすべき性質を数学的に証明できます。**

よって以下の定理証明がビルドされれば verify メソッドの正当性が上がるわけです(普通のプログラミング言語なら verifyメソッドまで作って終わり)！

```lean
-- verifyメソッドの健全性（Soundness）を確認する証明
-- 偽物のあいうえお作文を受理しない。
theorem verify_sound
    (keyword : String)
    (poem : Poem) :
    verify keyword poem = true →
    IsAcrostic keyword poem := by
  simp [verify, IsAcrostic]

-- verifyメソッドの完全性（Completeness）を確認する証明
-- 正しいあいうえお作文を拒否しない。
theorem verify_complete
    (keyword : String)
    (poem : Poem) :
    IsAcrostic keyword poem →
    verify keyword poem = true := by
  simp [verify, IsAcrostic]

-- verifyメソッドの正当性（Correctness）を確認する証明
-- 任意の入力について検証結果と数学的仕様が一致する。
theorem verify_correct
    (keyword : String)
    (poem : Poem) :
    verify keyword poem = true ↔
    IsAcrostic keyword poem :=
  ⟨verify_sound keyword poem,
   verify_complete keyword poem⟩
```

## 本質的なあいうえお作文の性質の証明する部分

```lean
-- 正しい作文はキーワードと同じ行数を持つことの証明
theorem valid_line_count
    (keyword : String)
    (poem : Poem)
    (h : IsAcrostic keyword poem) :
    poem.length = keyword.toList.length := by
  have h' := congrArg List.length h.2
  simpa [initials] using h'

-- 正しい作文のキーワードは空ではない証明
theorem valid_keyword_nonempty
    (keyword : String)
    (poem : Poem)
    (h : IsAcrostic keyword poem) :
    keyword.toList ≠ [] :=
  h.1

-- 空のキーワードは常に拒否される証明
theorem reject_empty_keyword (poem : Poem) :
    verify "" poem = false := by
  rfl
```

## 検証に失敗した理由を特定する部分

```lean
-- 不合格の理由。行番号は 0 始まり。
inductive Reason where
  | emptyKeyword
  | lineCountMismatch (expected actual : Nat)
  | lineInitialMismatch (index : Nat) (expected : Char) (actual : Option Char)
  deriving Repr, DecidableEq

-- 先頭文字を先頭から順に比べ、最初の不一致を返す。
def firstMismatch : Nat → List (Option Char) → List Char → Option Reason
  | i, a :: as, c :: cs =>
    if a = some c then firstMismatch (i + 1) as cs
    else some (.lineInitialMismatch i c a)
  | _, _, _ => none

-- 最初に見つかった不合格の理由。合格なら none。
def diagnose (keyword : String) (poem : Poem) : Option Reason :=
  if keyword.toList = [] then some .emptyKeyword
  else if poem.length ≠ keyword.toList.length then
    some (.lineCountMismatch keyword.toList.length poem.length)
  else firstMismatch 0 (initials poem) keyword.toList

theorem firstMismatch_none_iff :
    ∀ (as : List (Option Char)) (cs : List Char) (i : Nat),
      as.length = cs.length →
      (firstMismatch i as cs = none ↔ as = cs.map some)
  | [], [], _, _ => by simp [firstMismatch]
  | [], _ :: _, _, h => by simp at h
  | _ :: _, [], _, h => by simp at h
  | a :: as, c :: cs, i, h => by
    have ih := firstMismatch_none_iff as cs (i + 1) (by simpa using h)
    by_cases hac : a = some c
    · simp [firstMismatch, hac, ih]
    · simp [firstMismatch, hac, List.map_cons]

-- 理由なしであることと、検証が通ることは同値。
theorem diagnose_none_iff
    (keyword : String) (poem : Poem) :
    diagnose keyword poem = none ↔ verify keyword poem = true := by
  rw [verify_correct]
  unfold diagnose IsAcrostic
  by_cases hk : keyword.toList = []
  · simp [hk]
  · by_cases hl : poem.length = keyword.toList.length
    · have key := firstMismatch_none_iff (initials poem) keyword.toList 0
        (by simpa [initials] using hl)
      simp [hk, hl, key]
    · simp [hk, hl]
      intro h
      exact hl (valid_line_count keyword poem ⟨hk, h⟩)
```

# 作ってみたLeanのコードをテストしてみる

失敗パターンも含めて何通りかテストコードを用意

https://github.com/mashharuki/acrostic-lean/blob/main/test/AcrosticTest.lean

あいうえお作文の条件を満たしている変数を二つ用意！

```lean
-- 正しいあいうえお作文
def goodPoem : Poem :=
  ["あしたから本気出す",
   "いつもそう言っている",
   "うっかり昼まで寝て",
   "えらい人に怒られて",
   "おなじことを繰り返す"]

-- 偽物のあいうえお作文
def badPoem : Poem :=
  ["あしたから本気出す",
   "いつもそう言っている",
   "うっかり昼まで寝て",
   "えらい人に怒られて",
   "もう帰りたい"]
```

実際には以下のように呼び出します。

```lean
-- 正常系
#eval verify "あいうえお" goodPoem
-- true

-- 先頭文字の不一致
#eval verify "あいうえお" badPoem
-- false

-- 行数不足(本当は う と え と お が必要)
#eval verify "あいうえお" ["あ", "い"]
-- false

-- 行数超過
#eval verify "あい" ["あ", "い", "う"]
-- false
```

今回はこちらを一つずつ試していきました。

```bash
# ビルド
make build
# テスト
make test
```

実行結果は以下のとおり

```bash
lake build AcrosticTest
ℹ [4/6] Replayed AcrosticTest
info: src/AcrosticTest.lean:63:0: true
info: src/AcrosticTest.lean:67:0: false
info: src/AcrosticTest.lean:71:0: false
info: src/AcrosticTest.lean:75:0: false
info: src/AcrosticTest.lean:79:0: false
info: src/AcrosticTest.lean:83:0: false
info: src/AcrosticTest.lean:87:0: false
info: src/AcrosticTest.lean:91:0: true
info: src/AcrosticTest.lean:135:0: 'Acrostic.verify_sound' depends on axioms: [propext, Classical.choice, Quot.sound]
info: src/AcrosticTest.lean:136:0: 'Acrostic.verify_complete' depends on axioms: [propext, Classical.choice, Quot.sound]
info: src/AcrosticTest.lean:137:0: 'Acrostic.verify_correct' depends on axioms: [propext, Classical.choice, Quot.sound]
info: src/AcrosticTest.lean:138:0: 'Acrostic.valid_line_count' depends on axioms: [propext, Classical.choice, Quot.sound]
info: src/AcrosticTest.lean:139:0: 'Acrostic.good_poem_valid' depends on axioms: [propext, Classical.choice, Quot.sound]
info: src/AcrosticTest.lean:140:0: 'Acrostic.bad_poem_invalid' depends on axioms: [propext, Classical.choice, Quot.sound]
info: src/AcrosticTest.lean:141:0: 'Acrostic.diagnose_none_iff' depends on axioms: [propext, Classical.choice, Quot.sound]
Build completed successfully (6 jobs).
```

> 最後の数行は各定理が依存する公理の一覧です。
> 
> sorryAx が含まれていないことが大事で、これは sorry（証明の先送り）を使わずに証明が閉じている証拠になります。

最後に `successfully` と表示されていればOKです！

# まとめ

なんとか少しだけLeanや形式検証のことがわかった気がする...。

でも作りたいものやコンセプトから任意の命題に書き起こし、完全にLean4を使いこなせるようになるにはもう少し時間がかかりそうなので引き続きキャッチアップをしていこうと思います。

あと LeanでAPIを動かすことができる`leanapi`なるものを発見してめっちゃ注目しています！！

https://github.com/theoriclabs/leanapi

命題を整理してそこからテストとコードを実装して動くAPIまで作れたらもうこれで良いのではと思いました！

皆さんもはじめの一歩として身近な事例を命題化してみて**Lean**を試してみては？

ここまで読んでいただきありがとうございました！
