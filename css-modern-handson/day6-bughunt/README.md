# Day6: バグ探し(総合デバッグ演習)

所要: 約2〜3時間。ここまでの知識を使って、**自力で原因を特定する**日です。

## 0. ゴール

- ヒントなしで、症状から原因までたどれる。
- 原因ごとの「最小の修正」を選べる(`!important` や `z-index: 9999` に逃げない)。

## 1. 進め方

[`dashboard.html`](./dashboard.html) を開き、ファイル冒頭コメントの**症状1〜8**を1つずつ直します。

各症状で、次の「デバッグノート」を書いてください(メモ帳で構いません)。

```
症状:
疑った原因(仮説):
確認した方法(DevToolsのどこを見たか):
本当の原因:
修正:
```

> [!IMPORTANT]
> 修正の前にノートを書いてください。これが「体系化」の本体です。後で見返すと、自分がどのパターンに弱いかが分かります。

制約:

- `!important` 禁止。
- `z-index` は新しく増やさない(減らす/外すのはOK)。
- 修正は**原因の箇所**に入れる。上から被せて見た目だけ直すのは禁止。

## 2. 使えるヒント(段階式)

> [!NOTE]
> <details><summary>ヒント(詰まったら1つずつ)</summary>
>
> 1. ヘッダー: Elements で `.site-header` から**祖先をたどって** `overflow` が付いていないか探す。
> 2. 横の突き抜け: Layout ペインで Grid のオーバーレイを出し、列の実際の幅を見る。表は `white-space: nowrap`。
> 3. アバター: Computed の `width` が 48px のままか。flex のとき**縮む**のは誰か。
> 4. メニュー: Elements でメニュー要素を選択し、祖先の `overflow` を探す。
> 5. モーダル: モーダルの祖先に、**スタッキングコンテキストを作る**ものがないか(`position` + `z-index`)。
> 6. 保存ボタン: `height` の固定値は、文字サイズが変わると崩れる。
> 7. 縦スクロール: `console.log(document.documentElement.scrollHeight - innerHeight)` を見て、余りがいくつか確認。`body` の初期スタイルを思い出す。
> 8. メール: 途中で切れているのは、誰の `overflow` のせいか。長い単語はどう折り返すか。
>
> </details>

## 3. 解答

> [!NOTE]
> <details><summary>原因と修正(自力でやってから)</summary>
>
> | # | 原因 | 修正 |
> |---|---|---|
> | 1 | `.app` の `overflow-x: hidden`。祖先がスクロールコンテナになり、sticky の基準がそちらになる(そのコンテナ自体はスクロールしない)。 | `.app` の `overflow-x: hidden` を削除。必要なら `overflow-x: clip`。 |
> | 2 | `grid-template-columns: 12rem 1fr` の `1fr` は `minmax(auto, 1fr)`。表の最小幅(`white-space: nowrap`)で列が広がる。 | `12rem minmax(0, 1fr)` にし、表を包む `div` に `overflow-x: auto`。 |
> | 3 | `.avatar` が flex 子で、`flex-shrink: 1`。長い文章の側に押されて縮む。 | `.avatar { flex: none; }`。`aspect-ratio: 1` も併用すると堅い。 |
> | 4 | `.card { overflow: hidden }`。カードの高さを超えたメニューが切れる。 | カードの `overflow` を削除(角丸のはみ出しが不要なら)。 画像を角丸にしたいなら画像側に `border-radius`。さらに堅牢にするなら `popover` + Anchor Positioning。 |
> | 5 | `.main { position: relative; z-index: 0 }` が新しいスタッキングコンテキストを作り、中の `z-index: 100` のモーダルが `.main` 全体としてヘッダー(10)と比較される(0 < 10)。 | `.main` の `z-index: 0` を削除(`position: relative` だけならコンテキストは作られない)。または `<dialog>` を使い top layer に出す。 |
> | 6 | `.save { height: 2rem }` の固定高さ。文字が `1.5rem`(行の高さ約 36px)で枠に収まらない。 | `height` を削除し `padding-block: .4em` にする。最小だけ保証したいなら `min-block-size: 2rem`。 |
> | 7 | `body` のデフォルト `margin: 8px` に `.app { min-height: 100vh }` が足されて、100vh + 16px になる。 | `body { margin: 0 }`。`min-height: 100dvh` に変えるのも推奨。 |
> | 8 | `.card { overflow: hidden }` で、折り返せない長いメールが切れて見える。 | `span { overflow-wrap: anywhere }`(または `word-break: break-all`)。 |
>
> **1 と 2 の関係**: 1 を直す(`overflow-x: hidden` を外す)と、2 のバグが**ページ全体の横スクロール**として表に出ます。隠れていたバグが見えるようになるだけで、悪化したわけではありません。
>
> </details>

## 4. 追加課題

1. `<dialog>` と `showModal()` でモーダルを作り替え、`z-index` を全部消す。
2. `.menu` を `popover` と Anchor Positioning で書き換え、`.card { overflow: hidden }` を残してもメニューが切れないようにする。
3. 自分が普段書いているReactのコンポーネントから、「前に詰まったバグ」を1つ再現する最小のHTMLを作る(**最小再現**を作る練習)。

## 5. 振り返りチェック

- [ ] 8つのうち、**DevTools だけ**で原因特定できたものはいくつか。
- [ ] 最も時間がかかった症状は何番か。何を見落としたのか。
- [ ] 「祖先をたどる」操作が自然にできたか。

## 6. 参考

- [Chrome DevTools: CSS features reference](https://developer.chrome.com/docs/devtools/css/reference)
- [MDN: `<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog)
- [MDN: Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)
