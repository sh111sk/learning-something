# Day1: DevTools でCSSデバッグを体系化する

所要: 約2〜3時間。**この教材全体で一番重要な日**です。以降の日もすべて、この手順で調べます。

## 0. ゴール

- 「なんとなくいじって直す」から、**原因を特定してから直す**に切り替える。
- DevTools の各ペインが「何を教えてくれるか」を言える。
- よくある7種の不具合の原因パターンを覚える。

## 1. デバッグの型(5ステップ)

| # | やること | 使う場所 |
|---|---|---|
| 1 | **症状を言語化**する(「何が」「どう」違うか) | 頭の中 / メモ |
| 2 | **対象要素を特定**する | Elements で右クリック → 検証、または `$0` |
| 3 | **最終値を確認**する(結局どの値が効いているか) | **Computed** |
| 4 | **勝者を探す**(なぜその値になったか、負けた宣言は何か) | **Styles**(打ち消し線、継承、`@layer`)/ Computed の値をクリックして展開 |
| 5 | **仮説を DevTools 上で試す**。直ったら**初めて**ソースを直す | Styles のチェックボックス、値の編集 |

ポイントは **3 → 4 の順序**です。Styles を上から眺めるのではなく、まず Computed で「最終的な値」を見て、その値の出どころを逆引きします。

## 2. DevTools の見どころ

### Elements パネル

- **Styles ペイン**
  - 打ち消し線 = 他の宣言に負けた/上書きされた。
  - **黄色の警告アイコン** = 無効なプロパティ名・値(タイプミス)。ホバーすると理由が出る。
  - セレクタ右の `style.css:12` = 定義位置。クリックでSourcesへ。
  - `Inherited from ...` = 継承されてきた値。
- **Computed ペイン**
  - 最終的な値の一覧。値の左の矢印を展開すると**勝った宣言**が分かる。
  - 「Show all」で初期値も含めて全部見える。
  - ボックスモデル図(margin/border/padding/content)。数字にホバーすると画面上でハイライトされる。
- **Layout ペイン**
  - Flexbox / Grid のオーバーレイを有効にする。
  - Grid は**行線・列線の番号**や領域名を重ねて表示でき、`grid-area` の指定が正しいか分かる。
- **`:hov` ボタン**: `:hover` `:focus` `:active` などの状態を強制する。ホバーしないと見えないスタイルを調べるときに必須。
- **`.cls` ボタン**: クラスをチェックボックスでON/OFFできる。
- **要素のバッジ**: DevToolsのElementsツリーで `flex` / `grid` / `scroll` / `container` などのバッジが出る。クリックでオーバーレイや `container` の情報を表示。
- **Changes タブ**(Ctrl/Cmd+Shift+P → "Show Changes"): DevTools上で試した変更の差分が出る。ソースに反映するときの写経元になる。

### Console で役立つ小技

```js
$0                                  // Elementsで選択中の要素
getComputedStyle($0).display        // 最終値をJSで取る
$0.getBoundingClientRect()          // 実際の寸法
[...document.querySelectorAll('*')].filter(e => e.scrollWidth > document.documentElement.clientWidth)
                                    // 横スクロールの原因(はみ出している要素)を探す
```

### 「全要素に枠線」ワンライナー(昔ながらの強力な手)

```css
* { outline: 1px solid rgb(255 0 0 / .4); }   /* layoutに影響しない outline を使う。border だとズレる */
```

Elements上でも、`html` に上のスタイルを追加するだけで、どこに何が居るか一目で分かります。

## 3. 原因パターン早見表(今日の7件に対応)

| 症状 | 疑うところ |
|---|---|
| 書いたのに効かない | 詳細度、記述順、`@layer`、typo(警告アイコン)、そもそもセレクタが当たっていない |
| `width`/`height` が効かない | `display: inline` の要素(`span` など) |
| `z-index` が効かない | `position`が`static`(flex/grid子は例外)、または別の**スタッキングコンテキスト**の中にいる |
| flex で `…` 省略されず、はみ出す | flex子の `min-width: auto` |
| `height: 100%` が効かない | 親の高さが「決まっていない」 |
| 値が無効 | typo、単位忘れ、スペース混入、存在しない値 |
| 余白が思ったところに出ない | マージン相殺 |

## 4. ハンズオン

[`broken.html`](./broken.html) をブラウザ(Chromium系)で開き、7つのケースを直します。

ルール:

1. **ソースを触る前に**、DevTools で原因を言語化する(紙やメモでよい)。
2. 直し方は DevTools 上で先に試す。
3. 直したら、原因を1行で書き留める。

> [!TIP]
> 詰まったら、5ステップのどこで止まったかを確認してください。「Computed で最終値を見る」を飛ばして Styles だけを眺めていることが多いです。

### 解答

> [!NOTE]
> <details><summary>Case 1〜7 の原因と修正(まず自力で!)</summary>
>
> **Case 1** — 詳細度の負け。`#c1 p` は (1,0,1)、`.alert` は (0,1,0)。IDセレクタを含む側が勝つ。
> 修正: IDセレクタをやめる。`#c1 p` を `p` に変えれば `.alert`(0,1,0) が勝つ。
> ```css
> p { color: gray; }          /* (0,0,1) */
> .alert { color: crimson; }  /* (0,1,0) */
> ```
> Computed で `color` を展開すると、勝っているのが `#c1 p` だと分かる。
>
> **Case 2** — `span` は `display: inline`。インライン要素に `width/height` は効かない。
> 修正: `.badge { display: inline-block; }`(または `inline-flex`)。
>
> **Case 3** — `.a` は `position: static`。static な要素には `z-index` が効かない。`position: relative` の `.b` が上に描画される。
> 修正: `.a { position: relative; }`。
>
> **Case 4** — `.title` の `overflow:hidden` は効いているが、その親 `.main` が flex 子で `min-width: auto`(=中身の幅)のため縮めない。
> 修正: `.main { flex: 1; min-width: 0; }`。
>
> **Case 5** — パーセント高さは、親の高さが**明示**されていないと `auto` 扱いになる。親は `min-height` だけ。
> 修正: 親を `display: grid`(子はデフォルトで `stretch`)にするか、`height: 150px` にする。モダンなのは前者。
> ```css
> .parent { display: grid; min-height: 150px; }
> .child { /* height: 100% は不要 */ }
> ```
>
> **Case 6** — 3つのミス: `backgrond`(typo)、`12 px`(スペース混入)、`justify-content: middle`(無効値、正しくは `center`)。Styles ペインに黄色い警告が3つ出る。
>
> **Case 7** — 親子のマージン相殺。親に padding/border/新しい整形コンテキストがないと、子の `margin-top` が親の外側に出る。
> 修正: `.hero { display: flow-root; }`(副作用の少ない定番)。
>
> </details>

## 5. 振り返りチェック

- [ ] Computed の値から、勝った宣言までたどれる。
- [ ] 警告アイコンの意味を説明できる。
- [ ] `:hov` で状態を強制して調べられる。
- [ ] 「`z-index` が効かない」ときに疑う2つを言える。

## 6. 参考

- [Chrome DevTools: View and change CSS](https://developer.chrome.com/docs/devtools/css)
- [Chrome DevTools: Inspect CSS Grid / Flexbox](https://developer.chrome.com/docs/devtools/css/grid)
- [MDN: Stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Understanding_z-index/Stacking_context)
