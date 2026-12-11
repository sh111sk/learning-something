# モダンCSS ハンズオン(7日間)

「込み入ったレイアウトを、シンプルに書けるようになる」「CSSのデバッグを体系化する」ための1週間コースです。

## 対象読者

- Flex / Grid は雰囲気では分かる。リファレンスを読みながら試行錯誤すれば、望みの画面にはできる。
- 複雑なレイアウトになると、シンプルな実現方法が分からなくなる。
- DevTools の使い方は自己流で、自信がない。
- React + CSS-in-JS で開発している。
- ブラウザは **Chromium 系(Chrome / Edge)のみ**を前提にしてよい。

## 進め方

- すべて**ビルド不要**です。各日のHTMLファイルをChromium系ブラウザで直接開いて取り組みます。
- 各日: README(解説)→ 演習(`exercise.html` / `broken.html` / `dashboard.html`)→ 答え合わせ(`solution.html` または README の解答)。
- 解答は先に見ないでください。「壊れたCSSを調べて直す」練習が、デバッグ力を上げる一番の近道です。
- 1日 2〜3時間 × 7日が目安です。詰め込むなら、1日で Day を2つ進めても構いません(Day1 と Day6 は飛ばさないでください)。

## カリキュラム

| Day | テーマ | 中心の演習 | ねらい |
|---|---|---|---|
| 1 | [DevToolsデバッグの型](./day1-debugging/README.md) | 壊れたCSS 7件 | 原因を特定してから直す手順を身につける |
| 2 | [カスケード制御](./day2-cascade/README.md) | `!important` 一掃リファクタ | 詳細度・`@layer`・`:where()`・nesting |
| 3 | [サイズ・ボックス・スタッキング](./day3-sizing/README.md) | fluid 化 + sticky 不具合調査 | `clamp()`、論理プロパティ、z-index の仕組み |
| 4 | [Flex / Grid の選び方と罠](./day4-flex-grid/README.md) | アプリシェル / カード / flex の罠 | `minmax(0,1fr)`、`auto-fit`、`subgrid` |
| 5 | [モダンCSS](./day5-modern/README.md) | コンテナクエリ / `:has()` | JS・メディアクエリ・余計なクラスを減らす |
| 6 | [バグ探し](./day6-bughunt/README.md) | 壊れたダッシュボード 8件 | ヒントなしで原因を特定する総合演習 |
| 7 | [総合課題とCSS-in-JS](./day7-capstone/README.md) | 分析ダッシュボードを70行で | 統合と、Reactへの持ち帰り |

## 前提環境

- Chrome または Edge(最新版)。
- エディタ(VS Code など)。ライブリロード(Live Server 等)があると快適ですが、なくても構いません。

## デバッグノートのすすめ

Day1 以降、バグを直すたびに次の5行を残します。1週間後に見返すと、自分が弱い領域が分かります。

```
症状:
疑った原因:
確認した方法:
本当の原因:
修正:
```
