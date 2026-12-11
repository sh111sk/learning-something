# Day4: Flex と Grid を「迷わず選ぶ」

所要: 約3時間。すでに雰囲気は掴んでいる前提で、**選び方**と**罠**に絞ります。

## 0. ゴール

- Flex と Grid のどちらを使うか、一言で理由を言える。
- `minmax(0, 1fr)` / `min-width: 0` の理由を説明できる。
- `auto-fit` + `minmax`、`grid-template-areas`、`subgrid` で、メディアクエリとラッパーdivを減らせる。

## 1. 選び方

| 問い | 答え |
|---|---|
| **1次元**(1列 or 1行に並べたい、中身に合わせたい)? | **Flex** |
| **2次元**(行と列の両方を揃えたい、親が枠を決める)? | **Grid** |
| 要素の大きさを「内容」から決めたい? | Flex |
| 枠(トラック)を先に決め、そこへ要素を入れたい? | Grid |

> [!TIP]
> 「Flex を入れ子にして列を揃えようとしている」ときは、たいてい Grid の出番です。

## 2. Flex の要点

### `flex` ショートハンド

```css
flex: 1;        /* = 1 1 0%   : 余りを均等に分け、縮みもする */
flex: auto;     /* = 1 1 auto : 内容幅が基準 */
flex: none;     /* = 0 0 auto : 伸びも縮みもしない(アイコン向け) */
```

### 最大の罠: `min-width: auto`

flex子の最小幅は初期値が `auto`(=中身の最小内容幅)です。長い単語やURL、`white-space: nowrap`、`<pre>` があると**縮まず**親からはみ出します。

```css
.media > p { min-inline-size: 0; overflow-wrap: anywhere; }   /* 縮めるようにする */
```

### 余白の押し出し

```css
.toolbar { display: flex; gap: .5rem; }
.toolbar .spacer-after { margin-inline-start: auto; }   /* 以降を右端へ */
```

`gap` を使うと、子要素に margin を付ける必要がありません。

### よく使う整列

```css
display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 1rem;
```

## 3. Grid の要点

### トラックの書き方

```css
grid-template-columns: 12rem 1fr;                         /* 固定 + 余り */
grid-template-columns: repeat(3, 1fr);                    /* 3等分 */
grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr));  /* 列数が自動(メディアクエリ不要) */
```

| 関数 | 意味 |
|---|---|
| `auto-fill` | 入る数だけ列を作る(空の列も残る) |
| `auto-fit` | 入る数だけ列を作り、**空の列は潰す**(要素が伸びる) |
| `minmax(a, b)` | a以上b以下 |
| `fit-content(x)` | 内容に合わせ、上限 x |

> [!WARNING]
> `1fr` は `minmax(auto, 1fr)` の略です。中身が大きい(`<pre>`、長い表、画像)と、**1fr が縮まず**、ページ全体が横に伸びます。
> `minmax(0, 1fr)` にすると解決します。`repeat(auto-fit, minmax(min(14rem, 100%), 1fr))` の `min()` も、狭い画面での突き抜けを防ぎます。

### 領域名でレイアウトを書く

```css
body {
  display: grid;
  grid-template:
    "header header" auto
    "nav    main"   1fr
    "footer footer" auto
    / 12rem minmax(0, 1fr);
}
header { grid-area: header; }
```

マークアップ側のラッパー div が不要になり、**CSSを見るだけでレイアウトが分かります**。

### Subgrid(Chromium 117+)

親グリッドのトラックを子が共有します。カードごとに「タイトル/本文/ボタン」の高さを行内で揃える定番です。

```css
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr)); column-gap: 1rem; }
.card  { display: grid; grid-row: span 3; grid-template-rows: subgrid; }
```

### 整列まとめ

| プロパティ | 対象 | 向き |
|---|---|---|
| `justify-content` / `align-content` | **トラック全体**(余りがあるとき) | 主軸 / 交差軸 |
| `justify-items` / `align-items` | **全アイテム**(セル内) | 横 / 縦(Grid) |
| `justify-self` / `align-self` | **1アイテム** | 横 / 縦 |
| `place-items: center` | `align-items` と `justify-items` の短縮 | |

## 4. DevTools で見る

- Elements の要素横の `grid` / `flex` バッジをクリック → オーバーレイ。
- Layout ペインで **「Show line numbers」「Show area names」** をON。
- Computed の `grid-template-columns` に、**実際のpx値**が出る(`1fr` が実際に何pxになったか分かる)。

## 5. ハンズオン

[`exercise.html`](./exercise.html) の Part A〜C を解いてください。

1. Part A: `grid-template-areas`(`minmax(0, 1fr)` の罠付き)
2. Part B: `auto-fit` + `subgrid`
3. Part C: flex の `margin-inline-start: auto` と `min-width: 0`

罠にハマったら、**Day1 の5ステップ**で調べましょう。答え合わせは [`solution.html`](./solution.html)。

## 6. 振り返りチェック

- [ ] `1fr` と `minmax(0, 1fr)` の違いを説明できる。
- [ ] `auto-fit` と `auto-fill` の違いを説明できる。
- [ ] flex の長文がはみ出すとき、`min-width: 0` を思いつく。
- [ ] subgrid が必要な場面を言える。

## 7. 参考

- [MDN: Basic concepts of grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Basic_concepts_of_grid_layout)
- [MDN: Subgrid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Subgrid)
- [MDN: Controlling ratios of flex items](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Controlling_ratios_of_flex_items_along_the_main_axis)
