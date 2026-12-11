# Day2: カスケードを制御する(詳細度・`@layer`・`:where()`・nesting)

所要: 約2時間。「書いたのに効かない」の大半はここで解決します。

## 0. ゴール

- 「どの宣言が勝つか」の決定順序を説明できる。
- `!important` と ID セレクタに頼らず、`@layer` で優先順位を設計できる。
- `:is()` / `:where()` / ネストの詳細度の違いが分かる。

## 1. 勝敗の決まり方(上から順に比較。決着した時点で終わり)

1. **重要度・オリジン**(`!important` の有無、ユーザーエージェント/ユーザー/作者)
2. **コンテキスト**(Shadow DOM など)
3. **`@layer` の順序**(`!important` なしの宣言は**後のレイヤーが勝つ**。レイヤー外のスタイルは「最後のレイヤー」扱いで最強)
4. **詳細度**(ID, クラス/属性/擬似クラス, 要素 の3桁)
5. **記述順**(後勝ち)

> [!IMPORTANT]
> **`@layer` は詳細度より先に比較されます。** だから、レイヤーを使うと「詳細度を気にせず」上書きできます。
> 注意点: `!important` を使うと順序が**逆転**します(先のレイヤーの `!important` が最強)。基本的に使わないのが吉です。

```css
@layer reset, base, components, utilities;   /* 先に順序を宣言 */

@layer components { .btn { background: blue; } }
@layer utilities  { .bg-red { background: red; } }   /* 常に勝つ。詳細度が負けていても */
```

## 2. 詳細度の数え方

`(ID, クラス・属性・擬似クラス, 要素・擬似要素)`

| セレクタ | 詳細度 |
|---|---|
| `p` | (0,0,1) |
| `.a .b` | (0,2,0) |
| `#x p` | (1,0,1) |
| `a:hover` | (0,1,1) |
| `:is(.a, #b)` | **引数の中で最大**=(1,0,0) |
| `:where(.a, #b)` | **常に (0,0,0)** |
| `:not(.a)` | 引数の詳細度=(0,1,0) |
| `:has(.a)` | 引数の詳細度=(0,1,0) |

`:where()` は「ベースのスタイルを後から簡単に上書きできるようにしたい」ときの定番です。

```css
:where(.prose) a { color: blue; }   /* (0,0,1) だけ。誰でも簡単に上書きできる */
```

## 3. ネスト(Chromium 120+ で実用)

```css
.card {
  padding: 1rem;
  & .title { font-weight: bold; }     /* .card .title */
  &:hover  { background: #f5f5f5; }   /* .card:hover  */
  &.active { outline: 2px solid; }    /* .card.active (空白なし) */
  @media (width >= 40rem) { padding: 2rem; }
}
```

> [!WARNING]
> ネストした親セレクタの詳細度は `:is()` と同様「最大のもの」で計算されます。深いネストは詳細度を高くしがちなので、**2階層まで**を目安にしましょう。

## 4. 継承と「リセット」系キーワード

| キーワード | 意味 |
|---|---|
| `inherit` | 親の値を強制的に使う |
| `initial` | 仕様上の初期値に戻す |
| `unset` | 継承されるプロパティなら `inherit`、そうでなければ `initial` |
| `revert` | ブラウザのデフォルト(UAスタイル)に戻す |
| `revert-layer` | 1つ前のレイヤーの値に戻す |

## 5. DevTools で見るところ

- Styles ペインでは、レイヤー内の宣言が `@layer app` のように**レイヤー名付き**で表示される。
- 打ち消し線が付いたものは負けた宣言。Computed で勝った宣言を探し、**レイヤー・詳細度・記述順**のどれで決まったかを順に確認する。

## 6. ハンズオン

[`exercise.html`](./exercise.html) を開き、`!important` と `#app` を一掃してください。

条件:

- `!important` を**1つも使わない**。
- `#app` セレクタを使わない。
- 「期待する見た目」(ファイル冒頭コメント)を満たす。

自分でやってから [`solution.html`](./solution.html) と比べましょう。

### 追加課題(任意)

1. `@layer reset` を先頭に足し、`*, *::before, *::after { box-sizing: border-box; margin: 0 }` を入れる。レイヤー外に書いたスタイルとの強弱を確認する。
2. `.btn-ghost` を `:where()` を使って「上書きされやすい」形に書き換える。
3. 同じ要素に `.a`/`.b` クラスを付けて、DevTools の Computed で勝敗を確認する。

## 7. 振り返りチェック

- [ ] `@layer` が詳細度より先に評価される、と説明できる。
- [ ] `:where()` と `:is()` の違いを言える。
- [ ] `!important` が必要になる場面と、そうでない場面を区別できる。

## 8. 参考

- [MDN: Cascade layers](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Cascade_layers) (英語)
- [MDN: Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Specificity)
- [MDN: CSS nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting)
