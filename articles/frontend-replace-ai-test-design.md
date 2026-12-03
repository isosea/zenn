---
title: "フロントエンドリプレイスのつまづきから考える、AI時代のテスト設計"
emoji: "⛴️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["テスト", "テスト設計", "ai", "claudecode", "react"]
published: true
published_at: 2026-12-04 09:00
publication_name: "hacobell_dev"
---

## はじめに

ハコベルのシステム開発部でエンジニアをしている磯貝です。
[Hacobell Developers Advent Calendar 2026](https://qiita.com/advent-calendar/2026/hacobell) 4日目の記事になります。

ハコベルではフロントエンドを Vue.js から React へ置き換えるリプレイスプロジェクトを進めています。

この記事では、そのリプレイスでテスト設計に AI をどう活用してきたか、それから、その反省について書いていきます。

## フロントエンドリプレイスプロジェクト

このプロジェクトは、2024年から続いている息の長いプロジェクトです。

私は去年の10月にオーナーを引き継ぎました。
このころはプロジェクトのノウハウも蓄積され、開発スピードを上げつつ主要機能のリプレイスも進めていこうというフェーズでした。
さらに、当時は社内に Claude Code が導入された直後だったこともあり、AI を使って爆速で開発してやるぜ、という雰囲気がありました。

オーナーを引き継いだ私の心境は、

> AI使えば余裕やろ

でした。

なんてったって、システムリプレイスには正解がありますからね。

で、結果どうなったかというと、今年に入って大きな障害を起こしてしまいました。

## フロントエンドリプレイスにおけるテスト

リプレイスのテストは置き換え対象のすべての仕様について検証した上で、新旧で振る舞いが変わっていないかを確かめる作業です。
つまり、テストケースは膨大になります。

そこで我々は、テスト設計に AI を活用していました。

## これまでの開発プロセス

当時は次のような流れで開発を行っていました。

| 担当 | 作業 |
| --- | --- |
| Eng + AI | 既存実装から仕様を書き出す |
| Eng | 開発者間で仕様の認識合わせ |
| AI | 仕様に基づく開発 |
| AI | 仕様からテストケースを作成 |
| Eng | テストケースのレビュー |
| Eng | テストの実施・リリース |

いわゆる仕様駆動開発ですね。

既存実装から仕様を書き出し、その仕様をもとに実装とテストケースの作成を行うという、一見合理的なプロセスです。

## 実際に発生した障害

実際に起きた障害はリクエストパラメータの不備でした。
画面上から異常を検知しづらく、障害の発覚も遅れてしまいました。

直接的な対策としては新旧のリクエストパラメータを比較すれば解決する話です。

ただ、今回の障害を振り返ると、テスト設計という活動そのものへの理解が不十分だったのではないかと思います。

## テスト設計とは何をすることか

我々はテスト設計を、仕様をインプットとして、テストケース、つまりテスト手順や期待結果をアウトプットする作業だと捉えていました。

じゃあ、それを AI に置き換えれば効率化できますよね、と。

```html-embed
<div class="fig" role="img" aria-label="当時の捉え方。インプットの仕様を、テスト設計で手順と期待結果に書き下し、アウトプットのテストケースにする。これならAIに置き換えられると考えていた。">
  <p class="caption">当時の捉え方</p>
  <div class="flow">
    <div class="col">
      <p class="label">インプット</p>
      <p class="pill">仕様</p>
    </div>
    <div class="arrow" aria-hidden="true"></div>
    <div class="core">
      <p class="core-title">テスト設計</p>
      <p class="core-sub">仕様を読んで、手順と期待結果に書き下す</p>
      <p class="judge">🤖 これならAIに置き換えられる</p>
    </div>
    <div class="arrow" aria-hidden="true"></div>
    <div class="col">
      <p class="label">アウトプット</p>
      <p class="pill">テストケース</p>
    </div>
  </div>
</div>
<style>
  :root {
    --bg: #ffffff; --surface: #f5f5f5; --text: #1a1a1a; --sub: #666666;
    --brand-fill: #0d63e5; --core: #1a1a1a; --core-text: #ffffff; --core-sub: #cccccc;
    --core-border: transparent; --line: #bbbbbb;
  }
  :root[data-theme="dark"] {
    --bg: #1e2228; --surface: #2c323a; --text: #ececec; --sub: #a8a8a8;
    --core: #0f1216; --core-border: #3a414a; --line: #5a626c;
  }
  body { margin: 0; background: var(--bg); color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", Meiryo, sans-serif; }
  p { margin: 0; }
  .fig { padding: 16px; }
  .caption { font-size: 13px; font-weight: 500; color: var(--sub); margin-bottom: 12px; }
  .flow { display: flex; align-items: center; gap: 8px; }
  .col { width: 120px; display: flex; flex-direction: column; gap: 6px; }
  .label { font-size: 12px; font-weight: 500; color: var(--sub); }
  .pill { border-radius: 8px; padding: 10px 12px; font-size: 15px; font-weight: 500; background: var(--surface); }
  .arrow { flex: none; width: 24px; height: 24px; position: relative; }
  .arrow::before { content: ""; position: absolute; left: 0; right: 8px; top: 11px; height: 2px; background: var(--line); }
  .arrow::after { content: ""; position: absolute; right: 0; top: 6px; border: 6px solid transparent; border-left: 10px solid var(--line); border-right: 0; }
  .core { flex: 1; border-radius: 12px; padding: 16px; background: var(--core); color: var(--core-text);
    border: 1px solid var(--core-border); display: flex; flex-direction: column; gap: 8px; }
  .core-title { font-size: 18px; font-weight: 700; }
  .core-sub { font-size: 13px; color: var(--core-sub); }
  .judge { border-radius: 8px; padding: 8px 12px; font-size: 14px; font-weight: 500; background: var(--brand-fill); color: #ffffff; }
  @media (max-width: 640px) {
    .flow { flex-direction: column; align-items: stretch; }
    .col { width: auto; }
    .arrow { align-self: center; transform: rotate(90deg); }
  }
</style>
```

ただ、人間がテストを設計するとき、本当に仕様書だけを参照していたのでしょうか。

実際には、業務知識や過去の障害経験などを踏まえて、

* どのような観点で、どこまで検証するのか
* どの機能を重点的に検証するのか
* 何をもって正解とするのか

といった判断を暗黙的に行っていたはずです。

```html-embed
<div class="fig" role="img" aria-label="実際に人間がやっていたこと。インプットは仕様に加えて業務知識と過去の障害経験。テスト設計の裏で、どんな観点でどこまで検証するか、どの機能を重点的に検証するか、何をもって正解とするかを暗黙的に判断し、テストケースにしていた。">
  <p class="caption">実際に人間がやっていたこと</p>
  <div class="flow">
    <div class="col">
      <p class="label">インプット</p>
      <div class="pills">
        <p class="pill">仕様</p>
        <p class="pill new">＋ 業務知識</p>
        <p class="pill new">＋ 過去の障害経験</p>
      </div>
    </div>
    <div class="arrow" aria-hidden="true"></div>
    <div class="core">
      <p class="core-title">テスト設計</p>
      <p class="core-sub">その裏で、暗黙的に判断していたこと</p>
      <p class="judge">① どんな観点で、どこまで検証するか</p>
      <p class="judge">② どの機能を重点的に検証するか</p>
      <p class="judge">③ 何をもって正解とするか</p>
    </div>
    <div class="arrow" aria-hidden="true"></div>
    <div class="col out">
      <p class="label">アウトプット</p>
      <p class="pill">テストケース</p>
    </div>
  </div>
</div>
<style>
  :root {
    --bg: #ffffff; --surface: #f5f5f5; --text: #1a1a1a; --sub: #666666;
    --brand-fill: #0d63e5; --brand-light: #e2eeff; --brand-strong: #0044aa;
    --core: #1a1a1a; --core-text: #ffffff; --core-sub: #cccccc;
    --core-border: transparent; --line: #bbbbbb;
  }
  :root[data-theme="dark"] {
    --bg: #1e2228; --surface: #2c323a; --text: #ececec; --sub: #a8a8a8;
    --brand-light: #1d3355; --brand-strong: #c1dbff;
    --core: #0f1216; --core-border: #3a414a; --line: #5a626c;
  }
  body { margin: 0; background: var(--bg); color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", Meiryo, sans-serif; }
  p { margin: 0; }
  .fig { padding: 16px; }
  .caption { font-size: 13px; font-weight: 500; color: var(--sub); margin-bottom: 12px; }
  .flow { display: flex; align-items: center; gap: 8px; }
  .col { width: 150px; display: flex; flex-direction: column; gap: 6px; }
  .col.out { width: 120px; }
  .pills { display: flex; flex-direction: column; gap: 6px; }
  .label { font-size: 12px; font-weight: 500; color: var(--sub); }
  .pill { border-radius: 8px; padding: 10px 12px; font-size: 15px; font-weight: 500; background: var(--surface); }
  .pill.new { background: var(--brand-light); color: var(--brand-strong); }
  .arrow { flex: none; width: 24px; height: 24px; position: relative; }
  .arrow::before { content: ""; position: absolute; left: 0; right: 8px; top: 11px; height: 2px; background: var(--line); }
  .arrow::after { content: ""; position: absolute; right: 0; top: 6px; border: 6px solid transparent; border-left: 10px solid var(--line); border-right: 0; }
  .core { flex: 1; border-radius: 12px; padding: 16px; background: var(--core); color: var(--core-text);
    border: 1px solid var(--core-border); display: flex; flex-direction: column; gap: 8px; }
  .core-title { font-size: 18px; font-weight: 700; }
  .core-sub { font-size: 13px; color: var(--core-sub); }
  .judge { border-radius: 8px; padding: 8px 12px; font-size: 14px; font-weight: 500; background: var(--brand-fill); color: #ffffff; }
  @media (max-width: 640px) {
    .flow { flex-direction: column; align-items: stretch; }
    .col, .col.out { width: auto; }
    .fig { padding: 12px; }
    .pills { flex-direction: row; flex-wrap: wrap; }
    .pill { padding: 8px 10px; }
    .core { padding: 12px; gap: 6px; }
    .judge { padding: 6px 10px; }
    .arrow { align-self: center; transform: rotate(90deg); }
  }
</style>
```

我々はテスト設計という作業を AI に移行しましたが、その作業を支えていたコンテキストまでは十分に移行できていなかったのではないかと思います。

ここからは、この三つの判断それぞれについて、どんなコンテキストが足りなかったのかを書いていきます。

### ① 検証観点と網羅性

例えば、フロントエンドのコードを AI に渡して、すべての分岐を網羅するテストを書かせたとしましょう。
果たして、それで十分な検証ができているのでしょうか。

今回の障害でいえば、フロントエンドのコードをいくら網羅しても、実際にどんなデータが DB に保存されるかまでは分かりません。
ユーザーが入力する値や操作のパターンは多岐にわたり、コードだけでは実際の使われ方を把握しきれないのです。

フロントエンドの中でも、例えば Windows 端末でのみ発生する不具合に遭遇したことがあります。
これも、そもそも考慮していなければ検証されません。

AI によって大量のテストケースを生成できたとしても、そもそもどのような観点でテストするのかという問題は残ります。
プロダクトの利用環境やプロジェクトの特性など、機能仕様以外のコンテキストも必要になるわけです。

### ② 検証の優先順位

現状では AI を使ったとしても、時間やコストの制約から、あらゆるケースを検証することは現実的ではないことも多いです。
そこで、どこを重点的に検証するかが重要になります。

ここでは、重点的に検証すべきものの例を二つ挙げます。

一つ目は利用者数は少ないけれども、その利用者の業務への影響度が高い機能です。

機能の利用者数と、その利用者の業務への影響度という二軸で考えてみます。

```html-embed
<div class="fig" role="img" aria-label="利用者数と業務への影響度の2軸の図。利用者が多く影響が大きい機能はよく知られていて、開発者も詳しくE2Eテストも整備されがち。利用者が少なく影響が大きい機能は見落としやすく、今回の障害はここで起きた。">
  <div class="matrix">
    <p class="axis">業務への<br>影響：大</p>
    <div class="cell hl"><p class="cell-text">⚠️ 見落としやすい</p><p class="cell-sub">今回の障害はここ</p></div>
    <div class="cell"><p class="cell-text">よく知られている</p><p class="cell-sub">開発者も詳しく、E2Eテストも整備されがち</p></div>
    <p class="axis">業務への<br>影響：小</p>
    <div class="cell muted"></div>
    <div class="cell muted"></div>
    <p class="axis"></p>
    <p class="axis axis-x">利用者：少</p>
    <p class="axis axis-x">利用者：多</p>
  </div>
</div>
<style>
  :root {
    --bg: #ffffff; --surface: #f5f5f5; --text: #1a1a1a; --sub: #666666;
    --alert-fill: #d32f2f; --border: #cccccc;
  }
  :root[data-theme="dark"] {
    --bg: #1e2228; --surface: #2c323a; --text: #ececec; --sub: #a8a8a8;
    --border: #4a525c;
  }
  body { margin: 0; background: var(--bg); color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", Meiryo, sans-serif; }
  p { margin: 0; }
  .fig { padding: 16px; }
  .matrix { display: grid; grid-template-columns: 80px 1fr 1fr; grid-template-rows: auto auto auto; gap: 8px; }
  .axis { font-size: 12px; font-weight: 500; color: var(--sub); display: flex; align-items: center; line-height: 1.4; }
  .axis-x { justify-content: center; }
  .cell { border-radius: 10px; padding: 16px; min-height: 64px; box-sizing: border-box; background: var(--surface);
    display: flex; flex-direction: column; gap: 4px; }
  .cell.hl { background: var(--alert-fill); color: #ffffff; }
  .cell.muted { background: transparent; border: 2px dashed var(--border); }
  .cell-text { font-size: 16px; font-weight: 700; line-height: 1.4; }
  .cell-sub { font-size: 13px; line-height: 1.5; color: var(--sub); }
  .cell.hl .cell-sub { color: #ffffff; font-weight: 500; }
  @media (max-width: 640px) {
    .matrix { grid-template-columns: 56px 1fr 1fr; gap: 6px; }
    .cell { padding: 12px; }
    .cell-text { font-size: 14px; }
    .cell-sub { font-size: 12px; }
  }
</style>
```

利用者数が多く、業務への影響度も高い機能は、開発者もよく知っていますし、既存の E2E テストも整備されている傾向があります。
一方、見落としがちなのが、利用者数は少ないけれども、その利用者の業務への影響度が高い機能です。

今回障害を起こしてしまったのもまさにこういう機能でした。

二つ目はデータを書き換える操作です。

フロントエンドのリプレイスだと、どうしても画面の見た目や動きに目が行きがちです。
ただ、データを書き換える操作に不具合があると、障害発生時にコードを修正するだけでは解決できない場合があります。
今回の障害も、画面上からは異常に気づきにくいものでした。

フロントエンドのリプレイスであっても、画面だけを見て終わりにせず、その操作の結果データがどうなるかまで見に行く必要があります。
そのため、データを書き換える操作は重点的に検証すべきだと考えています。

こうした業務上の重要度やリスクは、必ずしもソースコードから読み取れるものではありません。
AI に適切な重み付けでテストを設計してもらうためには、こうした情報も必要になります。

### ③ 検証における正解の定義

三つ目は何を正解として検証するのか、いわゆるテストオラクルの定義です。

冒頭で私は、システムリプレイスには正解があると書きました。
しかし実際には、レガシーシステムをリプレイスしていると、未知の仕様、使われていない機能、意図が不明なコードなどが次々と発掘されます。
そのたびに、仕様を維持するのか、改善するのか、廃止するのかという意思決定が発生します。

```html-embed
<div class="fig" role="img" aria-label="開発中に次々と発掘される未知の仕様、使われていない機能、意図が不明なコードについて、そのまま移行する維持、直してから移行する改善、移行しない廃止のどれにするかを決める。">
  <div class="branch">
    <div class="src">
      <p class="src-label">開発中に次々と発掘される</p>
      <p class="src-item">未知の仕様</p>
      <p class="src-item">使われていない機能</p>
      <p class="src-item">意図が不明なコード</p>
    </div>
    <div class="links" aria-hidden="true"></div>
    <div class="down" aria-hidden="true"></div>
    <div class="dsts">
      <div class="dst"><p class="dst-name">維持</p><p class="dst-sub">そのまま移行する</p></div>
      <div class="dst"><p class="dst-name">改善</p><p class="dst-sub">直してから移行する</p></div>
      <div class="dst"><p class="dst-name">廃止</p><p class="dst-sub">移行しない</p></div>
    </div>
  </div>
</div>
<style>
  :root {
    --bg: #ffffff; --surface: #f5f5f5; --text: #1a1a1a; --sub: #666666;
    --brand-light: #e2eeff; --brand-strong: #0044aa; --line: #999999;
  }
  :root[data-theme="dark"] {
    --bg: #1e2228; --surface: #2c323a; --text: #ececec; --sub: #a8a8a8;
    --brand-light: #1d3355; --brand-strong: #c1dbff; --line: #6a727c;
  }
  body { margin: 0; background: var(--bg); color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", Meiryo, sans-serif; }
  p { margin: 0; }
  .fig { padding: 16px; }
  /* 行き先の箱は高さ 64px、間隔 10px。中心は上から 32px / 106px / 180px */
  .branch { display: grid; grid-template-columns: 1fr 56px 1fr; align-items: stretch; }
  .src { height: 212px; box-sizing: border-box; border-radius: 12px; padding: 18px 20px; background: var(--surface);
    display: flex; flex-direction: column; justify-content: center; gap: 8px; }
  .src-label { font-size: 12px; font-weight: 500; color: var(--sub); }
  .src-item { font-size: 16px; font-weight: 500; }
  .links { position: relative; }
  .links::before { content: ""; position: absolute; left: 0; width: 28px; top: 105px; height: 2px; background: var(--line); }
  .links::after { content: ""; position: absolute; left: 27px; width: 2px; top: 32px; bottom: 32px; background: var(--line); }
  .down { display: none; }
  .dsts { display: flex; flex-direction: column; gap: 10px; }
  .dst { position: relative; height: 64px; box-sizing: border-box; border-radius: 10px; padding: 0 16px; background: var(--brand-light);
    display: flex; align-items: center; gap: 14px; }
  .dst::before { content: ""; position: absolute; left: -28px; width: 18px; top: 31px; height: 2px; background: var(--line); }
  .dst::after { content: ""; position: absolute; left: -10px; top: 26px; border: 6px solid transparent; border-left: 10px solid var(--line); border-right: 0; }
  .dst-name { font-size: 20px; font-weight: 700; color: var(--brand-strong); }
  .dst-sub { font-size: 13px; color: var(--sub); }
  @media (max-width: 640px) {
    .branch { grid-template-columns: 1fr; }
    .src { height: auto; }
    .links { display: none; }
    .down { display: block; justify-self: center; width: 24px; height: 24px; position: relative; margin: 4px 0; }
    .down::before { content: ""; position: absolute; left: 11px; top: 0; bottom: 8px; width: 2px; background: var(--line); }
    .down::after { content: ""; position: absolute; left: 6px; bottom: 0; border: 6px solid transparent; border-top: 10px solid var(--line); border-bottom: 0; }
    .dst { height: 52px; }
    .dst::before, .dst::after { display: none; }
  }
</style>
```

仮に AI が新旧の実装を網羅的に比較できたとしても、その差分が意図した変更なのか、不具合なのかは、比較するだけでは判断できません。
しかも、その正解はプロジェクトの進行に伴って変化していきます。

既存システムは仕様の情報源ではありますが、必ずしも正解ではありません。
何を正解とするのかという意思決定も、AI が参照できる状態にしておく必要があります。

## これからのテスト設計

では、これからどうしていくべきなのか。

私は、AI によってテスト設計を効率化するという方向性自体は、間違っていなかったと思っています。
むしろ、テスト設計も実行も可能な限り AI に任せていきたいと思っています。

そのためには、これまで人間が暗黙的に参照していたコンテキストを、AI も参照できるようにする必要があります。

例えば、

* 過去の障害情報や検証観点
* プロダクトの利用環境や利用状況
* 機能ごとの業務上の重要度
* プロジェクトのテスト方針
* 仕様変更の意思決定

といった情報です。

過去の障害情報や利用状況から、AI が検証の優先順位を判断してもいいですし、仕様変更の意思決定をもとに、テストケースを更新してもいいと思います。

これまではプロダクトの仕様を AI に渡していましたが、これからは、テスト設計に必要なコンテキストも自然と AI に渡されるような仕組みを作っていきたいと考えています。

## まとめ

* 生成 AI によってテスト設計を効率化することは可能
* しかし、目に見える作業だけを AI に置き換えると、その作業を支えていた暗黙的な判断やコンテキストが失われてしまう可能性がある

これはテスト設計に限った話ではないと思います。

AI に何ができるのかを考えるだけでなく、そもそも人間が何をしていたのかを理解する。
業務を AI に移行するのであれば、その業務を支えていたコンテキストも移行する必要がある。

これが、今回のフロントエンドリプレイスの経験から得られた教訓です。
