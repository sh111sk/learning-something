# Day5: モダンCSS(Chromium前提)

所要: 約2〜3時間。これまでJSやメディアクエリ、余計なクラスで書いていたものを、CSSだけで書けるようにします。

> [!NOTE]
> 以下は Chromium 系(Chrome / Edge)で使える機能に絞っています。対応バージョンは目安です。公開前に [MDN](https://developer.mozilla.org/) や [caniuse](https://caniuse.com/) で確認してください。

## 0. ゴール

- **コンポーネント自身の幅**で見た目を変えられる(Container Queries)。
- 親/兄弟の状態でスタイルを切り替えられる(`:has()`)。
- 色・折り返し・登場アニメーションを、JSなしで書ける。

## 1. Container Queries(Chromium 105+)

メディアクエリは**ビューポート**の幅、コンテナクエリは**親コンテナ**の幅を見ます。同じコンポーネントを広い場所にも狭い場所にも置けるので、「ページごとに上書き」が不要になります。

```css
.slot { container: product / inline-size; }         /* name / type */

@container product (width >= 28rem) {
  .product { grid-template-columns: 8rem 1fr; }
}
```

- **コンテナ自身は**クエリの対象にならない。中身の要素にスタイルを当てる。
- `container-type: inline-size` は、横幅をコンテナの外から決める必要がある(中身で決まる幅だと循環する)ため、`display: inline` では使えない。
- 単位: `cqw`(コンテナ幅の1%)、`cqi` など。`font-size: clamp(1rem, 4cqi, 2rem)` のように使える。

> [!TIP]
> DevTools の Elements に **`container` バッジ**が出ます。クリックするとコンテナの境界と、現在どのクエリが一致しているかが分かります。

## 2. `:has()`(Chromium 105+)

「子孫・兄弟にXを持つ要素」を選べる、いわゆる**親セレクタ**です。

```css
.field:has(input:required) label::after { content: " *"; }
.option:has(input:checked) { background: #dcfce7; }
.card:has(> img) { grid-template-columns: 8rem 1fr; }       /* 画像があるカードだけ */
label:has(+ input:focus-visible) { color: var(--brand); }   /* 次の兄弟の状態 */
body:has(dialog[open]) { overflow: clip; }                  /* モーダル表示中は背景スクロール停止 */
```

- フォームの検証には `:user-invalid` / `:user-valid`(Chromium 119+)が便利。ユーザーが触る前にエラー表示になる `:invalid` の問題を避けられる。
- 詳細度は引数の最大。範囲を狭めておかないと重くなることがあるので、`:has()` の中で `*` やグローバルなものを使いすぎない。

## 3. 色

```css
background: color-mix(in srgb, var(--brand) 20%, white);   /* 20% の濃さの薄い色 */
color: light-dark(#111, #eee);                              /* color-scheme: light dark が必要 */
background: oklch(0.7 0.15 250);                            /* 知覚的に均等な色空間 */
border-color: rgb(from var(--brand) r g b / .3);            /* 相対色構文(Chromium 119+) */
```

テーマ色のバリエーションを、JS やSassなしで作れます。

## 4. テキストの折り返し

```css
h1, h2, h3 { text-wrap: balance; }   /* 行の長さを均等に(Chromium 114+) */
p          { text-wrap: pretty; }    /* 孤立行を避ける(Chromium 117+) */
```

## 5. 登場アニメーション(`@starting-style`、Chromium 117+)

要素が追加された/表示された直後の「開始状態」を宣言できます。`display: none` → 表示の遷移にも使えます(`transition-behavior: allow-discrete`)。

```css
.panel { transition: opacity .6s, translate .6s; }
@starting-style { .panel { opacity: 0; translate: 0 .5rem; } }
```

## 6. 他に知っておくと良いもの

| 機能 | 用途 | 目安 |
|---|---|---|
| `popover` 属性 / `popovertarget` | JSなしのポップアップ/メニュー。top layer に出るので z-index 問題がない | Chromium 114+ |
| `<dialog>` + `::backdrop` | モーダル。同じく top layer | 古くから |
| Anchor Positioning(`anchor-name` / `position-anchor`) | ツールチップやドロップダウンを基準要素に追従配置 | Chromium 125+ |
| `scroll-snap-type` | カルーセル | 古くから |
| `animation-timeline: scroll()/view()` | スクロール連動アニメ | Chromium 115+ |
| View Transitions | ページ・状態遷移のアニメ | Chromium 111+ |
| `interpolate-size: allow-keywords` | `height: auto` へのアニメ | Chromium 129+ |

Day6の**「ドロップダウンがはみ出して切れる」バグ**には、`popover` + Anchor Positioning が根本的な解決策になります。

## 7. ハンズオン

[`exercise.html`](./exercise.html) の3パートを解いてください。

- Part A: コンテナクエリ(同じ `.product` が広い領域と狭い領域で別々に切り替わること)
- Part B: `:has()` + `:user-invalid`
- Part C: `color-mix` / `text-wrap` / `@starting-style`

答え合わせは [`solution.html`](./solution.html)。

## 8. 振り返りチェック

- [ ] メディアクエリとコンテナクエリの使い分けを説明できる。
- [ ] `:has()` を使って「JS/クラス追加が不要になる例」を2つ挙げられる。
- [ ] `popover` が z-index 問題を避けられる理由が言える(top layer)。

## 9. 参考

- [MDN: CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- [MDN: `:has()`](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
- [MDN: `@starting-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style)
- [Chrome for Developers: CSS and UI](https://developer.chrome.com/docs/css-ui)
