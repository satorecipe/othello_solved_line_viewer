# 要件定義書：Othello Solved Line Viewer

## 1. 概要

本プロジェクトは、Hiroki Takizawa “Othello is Solved” の Figure 1 に示された棋譜を、ブラウザ上で1手ずつ再生できる小さなWebアプリである。

目的は、8×8オセロの弱解決における代表的な引き分け進行を視覚的に確認できるようにすることである。

本アプリは弱解決そのものを検証するものではない。あくまで、論文中に示された1つの棋譜を可視化するビューアである。

本プロジェクトは、GitHub上のパブリックリポジトリとして公開する前提とする。

## 2. 成果物

以下のファイル構成で実装する。

```text
index.html
README.md
LICENSE
```

初期実装ではビルドツールを使わず、`index.html` 単体で動作することを目標とする。

外部ライブラリは原則として使用しない。HTML、CSS、JavaScriptのみで実装する。

本プロジェクトは GitHub上のパブリックリポジトリとして公開する前提とする。そのため、第三者が閲覧・利用・再利用しやすいように、README、ライセンス、出典表記、注意書きを明確に整備すること。

論文の図版画像は同梱しない。棋譜テキストのみを使用する。

## 3. 対象ブラウザ

最新版の以下ブラウザで動作すること。

* Chrome
* Safari
* Firefox
* Edge

ローカルファイルとして `index.html` を直接開いて動作すること。

## 4. 入力棋譜

以下の棋譜をアプリ内に定数として保持する。

```js
const moves = `
F5 D6 C3 D3 C4 F4 F6 F3 E6 E7
D7 C5 B6 D8 C6 C7 D2 B5 A5 A6
A7 G5 E3 B4 C8 G6 G4 C2 E8 D1
F7 E2 G3 H4 F1 E1 F2 G1 B1 F8
G8 B3 H3 B2 H5 B7 A3 A4 A1 A2
C1 H2 H1 G2 B8 A8 G7 H8 H7 H6
`.trim().split(/\s+/);
```

座標系は、左から A〜H、上から 1〜8 とする。

初期盤面は通常のオセロ配置とする。

* D4: 白
* E4: 黒
* D5: 黒
* E5: 白

先手は黒とする。

## 5. 基本機能

### 5.1 盤面表示

8×8のオセロ盤を表示する。

各マスには以下を表示する。

* 黒石
* 白石
* 空白マス

盤面の外側に列ラベル A〜H、行ラベル 1〜8 を表示する。

### 5.2 棋譜再生

以下の操作を提供する。

* 最初に戻る
* 1手戻る
* 1手進む
* 最後まで進む
* 自動再生開始
* 自動再生停止

自動再生の間隔は初期値500ms程度とする。

### 5.3 手数表示

現在の状態について、以下を表示する。

* 現在の手数
* 直前の着手
* 次の手番
* 黒石数
* 白石数
* 空きマス数

例：

```text
Move: 12 / 60
Last move: C5
Next: Black
Black: 10
White: 6
Empty: 48
```

### 5.4 着手ハイライト

直前に置かれた石を視覚的に分かるようにハイライトする。

実装方法は任意だが、背景色、枠線、アニメーションなどで識別できるようにする。

### 5.5 合法手処理

各手について、通常のオセロルールに従って処理する。

1. 指定座標に現在手番の石を置く
2. 8方向を調べる
3. 相手石を1個以上挟み、その先に自分の石がある方向について、途中の相手石を反転する
4. 反転対象がない手はエラーとして扱う

パスは今回の棋譜には含まれない前提とする。ただし、実装上はパスに対応しなくてよい。

### 5.6 エラー表示

棋譜の処理中に不正な手が見つかった場合、画面上にエラーメッセージを表示する。

例：

```text
Invalid move at move 23: E3
```

その場合、処理を停止する。

## 6. UI要件

### 6.1 全体レイアウト

画面は以下の構成とする。

```text
タイトル
説明文
盤面
操作ボタン
現在状態表示
棋譜一覧
注記
```

### 6.2 タイトル

タイトルは以下とする。

```text
Othello Solved Line Viewer
```

### 6.3 説明文

以下の趣旨の説明を表示する。

```text
This is a small browser-based viewer for one draw line shown in Figure 1 of Hiroki Takizawa's "Othello is Solved".
It is a visualization aid, not a verifier of the weak solution.
```

### 6.4 棋譜一覧

棋譜一覧を表示し、現在の手を強調表示する。

例：

```text
1. F5
2. D6
3. C3
...
```

棋譜一覧の各手をクリックすると、その手数まで盤面を進めることができると望ましい。

初期実装で余裕がなければ、クリック機能は後回しでよい。

### 6.5 レスポンシブ対応

スマートフォン幅でも盤面が画面内に収まるようにする。

盤面サイズはCSSで調整し、最大幅を指定する。

## 7. 実装方針

### 7.1 データ構造

盤面は8×8の2次元配列で表す。

```js
const EMPTY = 0;
const BLACK = 1;
const WHITE = -1;
```

例：

```js
let board = Array.from({ length: 8 }, () => Array(8).fill(EMPTY));
```

### 7.2 座標変換

棋譜の `"F5"` を、配列インデックスに変換する。

```js
function parseMove(move) {
  const col = move.charCodeAt(0) - "A".charCodeAt(0);
  const row = Number(move.slice(1)) - 1;
  return { row, col };
}
```

### 7.3 反転処理

8方向を定義する。

```js
const directions = [
  [-1, -1], [-1, 0], [-1, 1],
  [ 0, -1],          [ 0, 1],
  [ 1, -1], [ 1, 0], [ 1, 1],
];
```

各方向について、反転対象の石を一時配列に集め、自分の石に到達した場合のみ反転する。

### 7.4 状態再構築

「1手戻る」や「任意の手数へジャンプ」を簡単にするため、盤面状態は差分で戻すのではなく、初期盤面から指定手数まで再計算する方式とする。

```js
function rebuildBoard(moveCount) {
  initializeBoard();
  for (let i = 0; i < moveCount; i++) {
    applyMove(moves[i], i);
  }
}
```

これにより実装を単純に保つ。

## 8. 非機能要件

### 8.1 軽量性

外部依存なしで、単一HTMLファイルとして動作すること。

### 8.2 可読性

コードは読みやすさを優先する。

関数は以下のように分割する。

* `initializeBoard()`
* `parseMove(move)`
* `applyMove(move, moveIndex)`
* `getFlips(row, col, color)`
* `rebuildBoard(moveCount)`
* `renderBoard()`
* `renderStatus()`
* `renderMoveList()`
* `goToMove(moveCount)`
* `nextMove()`
* `prevMove()`
* `play()`
* `pause()`

### 8.3 ライセンス

コードのライセンスはMIT Licenseとする。

論文の図版画像は同梱しない。棋譜テキストのみを使用する。

### 8.4 公開前提

本リポジトリはパブリックリポジトリとして公開するため、以下を満たすこと。

* 再配布条件が不明な素材を含めない
* 論文図版画像を同梱しない
* 出典をREADMEに明記する
* 弱解決の検証器ではないことをREADMEと画面上に明記する
* コードライセンスを明記する

## 9. README要件

`README.md` には以下を記載する。

### 9.1 プロジェクト名

```md
# Othello Solved Line Viewer
```

### 9.2 概要

```md
A tiny browser-based viewer for one draw line shown in Figure 1 of Hiroki Takizawa's "Othello is Solved".
```

### 9.3 Public repository notice

このリポジトリはパブリックリポジトリとして公開する前提であるため、READMEには以下の趣旨を明記する。

```md
This is a public repository intended as a small educational visualization project.
```

### 9.4 注意書き

必ず以下の趣旨を含める。

```md
This project visualizes one move sequence from the paper.
It is not a verifier of the weak solution itself.
```

### 9.5 使い方

```md
Open `index.html` in your browser.
```

### 9.6 出典

以下の論文を参照元として記載する。

```md
Hiroki Takizawa, "Othello is Solved"
```

URLはREADMEに記載してよい。

## 10. やらないこと

初期実装では以下は行わない。

* 弱解決の証明検証
* Edax連携
* 任意局面の最善手探索
* 任意棋譜のインポート
* 動画エクスポート
* 画像エクスポート
* PWA化
* TypeScript化
* React/Vue等のフレームワーク導入
* 論文中の図版画像の同梱
* 非公開データや再配布条件が不明なデータの同梱

## 11. 将来拡張案

将来的には以下を検討する。

* 任意棋譜の貼り付け再生
* SGF風フォーマットへの対応
* 盤面画像のPNG出力
* MediaRecorder APIによる動画出力
* GitHub Pagesでの公開
* 棋譜の各手にコメントを付ける機能
* 最終盤面の32-32確認表示
* 論文の該当セクションへのリンク表示
* 英語・日本語切り替え

## 12. 受け入れ条件

以下を満たせば初期版完成とする。

* `index.html` をブラウザで開くと盤面が表示される
* 初期盤面が通常のオセロ配置になっている
* 「1手進む」で棋譜どおりに石が置かれ、反転される
* 60手目まで進められる
* 最終局面の黒石数・白石数が表示される
* 最終局面が32-32の引き分けであることを確認できる
* 「1手戻る」「最初に戻る」「最後まで進む」が動作する
* 自動再生が動作する
* 現在手数、直前の手、石数が表示される
* READMEに「これは弱解決の検証器ではない」と明記されている
* READMEにパブリックリポジトリとして公開する前提であることが明記されている
* 論文図版画像や再配布条件が不明な素材を含めていない

