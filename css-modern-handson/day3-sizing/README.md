# Day3: サイズ・ボックス・スタッキング

所要: 約2時間。「込み入ったレイアウト」が崩れる原因の多くは、サイズの決まり方の誤解です。

## 0. ゴール

- 「幅・高さは誰が決めるのか」(内容 or 親 or 自分)を考えてCSSを書ける。
- `clamp()` `min()` `max()` `aspect-ratio` `inset` と論理プロパティを使いこなす。
- `position: sticky` や `z-index` が効かないときの原因を調べられる。

## 1. ボックスサイズの基本

```css
*, *::before, *::after { box-sizing: border-box; }
```

`width` に padding と border を**含める**。これを最初に入れるのが定石です。

## 2. サイズを決める3つの方向

| 方向 | 例 | 意味 |
|---|---|---|
| 内容から | `width: fit-content`, `min-content`, `max-content` | 中身に合わせる |
| 親から | `width: 100%`, flex/grid の `1fr` | 親の余りを使う |
| 自分で | `width: 20rem` | 固定 |

実務では**固定を避けて、`min()` `max()` `clamp()` で範囲指定**するほうがシンプルです。

```css
.page   { width: min(70rem, 100% - 2rem); margin-inline: auto; }  /* 最大70rem、狭いときは左右1rem余白 */
.hero h1 { font-size: clamp(1.5rem, 1rem + 2.5vw, 3rem); }        /* min, 推奨, max */
.thumb  { aspect-ratio: 16 / 9; }                                  /* 比率を維持 */
.thumb img { width: 100%; height: 100%; object-fit: cover; }       /* 歪めず覆う */
```

### 単位の使い分け

| 単位 | 基準 | 用途 |
|---|---|---|
| `rem` | ルートの font-size | 余白・文字サイズ |
| `em` | **その要素**の font-size | ボタンのpaddingなど、文字サイズに連動させたいとき |
| `%` | 親(プロパティで異なる) | 幅 |
| `vw`/`vh` | ビューポート | 大きなレイアウト |
| `dvh`/`svh`/`lvh` | 動的/小/大ビューポート | モバイルのアドレスバー対応。`100vh` の代わりに `100dvh` |
| `ch` | 「0」の幅 | 行の長さ(`max-width: 65ch`) |

## 3. 論理プロパティ

`left/right/top/bottom` ではなく、**文章の流れ**基準で書く方法です。

| 物理 | 論理 |
|---|---|
| `width` / `height` | `inline-size` / `block-size` |
| `margin-left/right` | `margin-inline` |
| `margin-top/bottom` | `margin-block` |
| `padding: 0 1rem` | `padding-inline: 1rem` |
| `top/left/right/bottom` | `inset-block-start` / `inset-inline-start` / ... |
| `top:0;left:0;right:0;bottom:0` | `inset: 0` |

横書き中心のサイトでも、`margin-inline: auto` や `inset: 0` は短くて読みやすいので使う価値があります。

## 4. はみ出し・スクロール

| 値 | 動作 |
|---|---|
| `overflow: visible` | はみ出す(初期値) |
| `overflow: hidden` | 切る。**スクロールコンテナを作る** |
| `overflow: clip` | 切る。**スクロールコンテナを作らない**(sticky を壊さない) |
| `overflow: auto` | 必要ならスクロールバー |

`overflow-x: hidden` だけ書いても、`overflow-y` は `visible` から `auto` に変わります(片方だけ visible は不可)。

## 5. スタッキングコンテキスト(`z-index` の本質)

`z-index` は**同じスタッキングコンテキスト内**でだけ比較されます。次のどれかで新しいコンテキストができます。

- `position: relative/absolute/fixed/sticky` + `z-index` が `auto` 以外
- `transform`, `opacity < 1`, `filter`, `will-change`, `isolation: isolate` など
- flex/grid の子で `z-index` が `auto` 以外

> [!TIP]
> 「`z-index: 9999` にしても前に来ない」ときは、**親の側に新しいコンテキストができていないか**を Elements で祖先をたどって確認します。`isolation: isolate` を意図的に付けて、コンポーネントごとに独立させるのが安全です。

## 6. `position: sticky` が効かない4大原因

1. 祖先に `overflow: hidden/auto/scroll`(←今日の課題)
2. `top`(または `inset-block-start`)を指定していない
3. 親要素の高さがsticky要素と同じ(動ける範囲がない)
4. flex/grid の子で、`align-self: stretch`(初期値)のまま親の高さいっぱいに伸びている(`align-self: start` が必要)

## 7. ハンズオン

[`exercise.html`](./exercise.html) の TODO を埋めてください。メディアクエリは使いません。
5番(sticky)は**DevTools で原因を特定してから**直してください。

答え合わせ: [`solution.html`](./solution.html)

## 8. 振り返りチェック

- [ ] `width: min(70rem, 100% - 2rem)` の意味を説明できる。
- [ ] `overflow: hidden` と `clip` の違いを言える。
- [ ] z-index が効かない2つの原因を言える。

## 9. 参考

- [MDN: Intrinsic sizing / `min()` `max()` `clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)
- [MDN: Logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values)
- [MDN: Stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Understanding_z-index/Stacking_context)
