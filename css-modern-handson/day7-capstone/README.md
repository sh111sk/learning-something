# Day7: 総合課題と React / CSS-in-JS への接続

所要: 約3時間。(1) 総合課題でここまでの内容を統合し、(2) 普段の CSS-in-JS に持ち帰る方法を整理します。

## 0. ゴール

- 「込み入ったレイアウト」を、**ラッパーdivとメディアクエリを増やさず**に書ける。
- CSS-in-JS(Emotion / styled-components)でも、DevTools を使った調査ができる。

## 1. 総合課題

[`exercise.html`](./exercise.html) を開き、`<style>` に CSS を書きます。冒頭コメントの仕様7項目を満たしてください。

**考え方の手順(設計メモ)**

1. **シェルは Grid(areas)**。2次元で領域を決める。
2. **カード群は `auto-fit` + `minmax(min(12rem, 100%), 1fr)`**。列数を数えない。
3. **コンポーネント内の切替はコンテナクエリ**。ビューポートに依存させない。
4. **はみ出す可能性があるもの**(表、長文)は、トラックに `minmax(0, 1fr)`、子に `min-width: 0` / `overflow-x: auto`。
5. **優先順位は `@layer` で設計**する。

完成したら [`solution.html`](./solution.html) と比べ、違いを言葉にしてください。解答例が唯一の正解ではありません。

### 自己採点

- [ ] 360px / 800px / 1400px のいずれでも、ページ全体が横スクロールしない。
- [ ] 内容が少なくても footer が下端にある。
- [ ] `!important`、`px` ブレークポイント、ラッパー `div` を使っていない。
- [ ] DevTools の Layout ペインで grid の線を表示し、意図どおりか確認した。

## 2. React / CSS-in-JS に持ち帰る

CSS-in-JS は、CSSそのものを書き換えるものではありません。**出力されるCSSは同じ**です。違いは次の3点です。

1. クラス名が自動生成され、DevTools で探しにくい。
2. `<style>` の挿入順で、スタイルの上書きが決まる。
3. ビルド設定(Babel / SWC プラグイン)の影響を受ける。

### 2.1 DevTools で追いやすくする

- **Emotion**: Babel プラグイン(`@emotion/babel-plugin`)の `autoLabel`(開発時のみがデフォルト)と `labelFormat` で、クラス名に変数名などのラベルが入る。例: `css-<hash>-BrownView--brownStyles`。
- **styled-components**: Babel/SWC プラグインが `displayName` とファイル名をクラス名に足す。`displayName` / `fileName` オプションで調整できる。React DevTools にもコンポーネント名が出る。
- どちらも**クラス名が分かれば、Elements のStyles ペインで定義元の `<style>` を特定**できる。

> [!NOTE]
> 本番ビルドではスタイルの挿入方式が開発時と異なることがあり、`<style>` タグの中身が空に見えることがあります。デバッグは開発ビルドで行いましょう(ライブラリごとの設定は、利用中バージョンの公式ドキュメントを参照)。

### 2.2 詳細度・順序の落とし穴

| 症状 | 原因の例 | 対処 |
|---|---|---|
| 子コンポーネントのスタイルを親から上書きできない | 同じ詳細度で、**`<style>` の挿入順**が負けている | 親側のセレクタに子を明示して詳細度を上げるより、まず**レイヤー**や設計(props/variant)で解決 |
| グローバルCSS(reset 等)と競合する | 挿入位置・順序が不定 | グローバル側を `@layer` に入れる(後述) |
| `&&` で詳細度を上げた | styled-components の定番ハックだが、増殖すると詳細度戦争に | 乱用しない。Day2 の `@layer` を優先 |

### 2.3 `@layer` を CSS-in-JS で使う

`@layer` は通常のCSSなので、文字列/テンプレートの中にそのまま書けます(Emotion のオブジェクト記法でも `'@layer ...'` のキーで書ける)。ただし、**レイヤーの順序は最初に登場した宣言で決まる**ため、アプリの最初(グローバルスタイル)で順序だけを宣言しておくと安全です。

```tsx
// Emotion の例(イメージ)
import { Global, css } from '@emotion/react'

export const LayerOrder = () => (
  <Global styles={css`@layer reset, base, components, utilities;`} />
)
```

> [!WARNING]
> ライブラリが生成する `<style>` の**挿入順**と、**レイヤー宣言の順序**は別の話です。「宣言が一番最初の `<style>` に入っているか」は、Elements でスタイルタグの順序を見て確認してください。

### 2.4 モダンCSSは、そのまま使える

コンテナクエリ、`:has()`、`color-mix()`、`@starting-style` も、CSS-in-JS の中でそのまま書けます。

```tsx
const Slot = styled.div`
  container: product / inline-size;
`
const Card = styled.article`
  display: grid; gap: .75rem;
  @container product (width >= 28rem) { grid-template-columns: 8rem 1fr; }
  &:has(input:checked) { background: #dcfce7; }
`
```

- テーマ値(`theme.colors.brand`)は **CSS変数**として出力し、`color-mix(in srgb, var(--brand) 20%, white)` で派生色を作ると、JS側の分岐が減る。
- 動的な値は、**props でスタイルを再生成するより `style={{ '--x': value }}` で CSS 変数を渡す**ほうが、クラスの生成が増えずデバッグしやすい。

```tsx
<Bar style={{ '--ratio': ratio } as React.CSSProperties} />
// const Bar = styled.div`width: calc(var(--ratio) * 100%);`
```

### 2.5 デバッグの型(Day1)を React 向けにすると

1. 症状を言語化する。
2. 要素を特定する(React DevTools の Components → DOM で `$0` と対応づける)。
3. Computed で最終値を見る。
4. Styles で勝者(どの `css-xxxx` クラスか、`@layer` か)を探す。
5. DevTools 上で修正を試す → **コンポーネントのコードへ反映**する。

## 3. 1週間のあとで

- 自分の実プロジェクトで、**最近直したCSSバグ**を3つ選び、Day1のデバッグノートを書いてみる。
- 既存コンポーネントのうち、メディアクエリを使っているものを1つ選び、コンテナクエリに置き換える。
- 次の発展テーマの候補: Anchor Positioning / View Transitions / Scroll-driven animations / `@property` / デザイントークン設計。

## 4. 参考

- [Emotion: Babel plugin](https://emotion.sh/docs/@emotion/babel-plugin)
- [styled-components: Tooling](https://styled-components.com/docs/tooling)
- [MDN: CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
