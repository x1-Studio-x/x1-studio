# X1 Studio

**[English](#english)** · **[中文](#中文)** · **[日本語](#日本語)**

![X1 Studio overview](docs/overview.png)

---

## English

**X1 Studio — A Lightweight, Single-File, Offline Storyboard & Compositing Tool for Comics and Images**

*Arrange AI-generated art into comic panels, then adjust and add effects.*

### Overview

AI image generation has made artwork easy to produce, yet turning it into comic or storyboard pages, then adjusting the images and adding effects, still calls for a simple tool; X1 Studio grew out of that need. It is a storyboard and compositing tool for comics and images that runs right in your browser. The whole program is a single HTML file: no installation, no internet connection, no sign-in. Just double-click and it runs on your own computer. Laying out panels, placing images, adding text and speech bubbles, screentones, effects and local adjustments, all the way to exporting the finished image, everything happens inside this one file. Comics come first, but it also handles other "multi-image layout + compositing" jobs: illustrated posters, social media collages, storyboards, product image sets and more. Development started on September 30, 2026. It was built mainly with Grok Bot, with assistance from Grok Build beta; all of its code comes from Grok Build beta and Grok Bot. Current version: V0.126.7. The interface supports Chinese and English, with more languages coming.

### Key Features

- **Panel layout**: multiple page sizes and preset templates; split, equalize, straighten and fill empty panels; adjustable gutters, margins, borders and paper color. Each border can be adjusted on its own: move or tilt a single edge of a single panel, and it snaps when it meets a neighboring panel. Each panel can have its own border width, with a separate fade on each of its four sides. Up to 8 overlay panels.
- **Images**: load many at once and they fill the panels in reading order; scale, rotate, fill, fit and lock.
- **Text & bubbles**: horizontal and vertical text, custom font import, stepped text; stroke and gradient fill; double-click to edit on the canvas; more than ten bubble styles, plus PNG stickers.
- **Vector graphics**: built-in assets, or import your own SVG / PNG into an asset library (automatic PNG background removal works on black backgrounds only).
- **Lines & screentones**: 12 types, including dots, lines, crosshatch, focus lines, speed lines and radial lines; drag the center point directly on the canvas.
- **Effects**: motion blur, afterimages, motion streaks, impact lines, local black-and-white and face effects.
- **Image processing**: mosaic / blur (20 per page), local zoom (2 per page), local recolor (10 per page).
- **Layer control**: reorder elements by category or one by one; a per-page element list with locking.
- **Pages & projects**: up to 9 pages; project files store the images inside them; local autosave, plus a one-click reset to factory state.
- **Export**: one PNG or JPG per page at the actual pixel size; editing guides never appear in the exported image.
- **Usability**: per-page undo, up to 120 steps; multi-select, context menus and keyboard shortcuts; dark and light themes; switch between Chinese and English at any time; 21 built-in help sections.

### How to use

1. Download `X1-Studio.html`.
2. Double-click it to open it in your browser. No installation, no sign-in; it runs offline on your own computer.
3. Load images by double-clicking, dragging and dropping, or right-clicking a panel; lay out the panels, adjust, add text and effects, then export one PNG or JPG per page.

Interface fonts are loaded from Google Fonts when you are online; offline, the system fonts are used automatically and everything still works.

Tested in Google Chrome.

### File facts

- Version: V0.126.7
- One HTML file, about 1.18 MB (1,184,617 bytes)
- Zero code dependencies: no frameworks, no build step, no server

### Architecture

1. **Single file, zero code dependencies**: no frameworks, no build step, no server.
2. **Fully offline, data stays on your computer**: no account, images are never uploaded, and autosave uses the browser's built-in IndexedDB.
3. **Canvas 2D rendering**: the screen preview and the export share the same drawing pipeline, so the export matches what you see on screen.
4. **Clean data model**: the layout is a split tree, each element type has its own table, and project files are versioned JSON.
5. **Snapshot-based undo**: each page has its own history, so undo and page switching never interfere with each other.
6. **Pixel-level edge handling**: with a border of 0, no image leaks onto the paper and slanted edges have no jaggies; this is covered by dedicated regression tests.
7. **Lightweight localization**: interface text is replaced at runtime from a lookup table, so adding a new string only takes one new entry.

The version number V0.126.7 represents 1,267 rounds of changes, debugging and testing in total.

### Screenshots

All images are real screenshots and exports of X1 Studio V0.126.7.

![Introduction in English, Chinese and Japanese](docs/intro-3lang.png)

**01 Free edges**

![Free edges](docs/card-01.png)

**02 Zero-border clean edges**

![Zero-border clean edges](docs/card-02.png)

**03 Lines & screentones**

![Lines & screentones](docs/card-03.png)

**04 Motion effects**

![Motion effects](docs/card-04.png)

**05 Local recolor**

![Local recolor](docs/card-05.png)

**06 SVG & custom fonts**

![SVG & custom fonts](docs/card-06.png)

**07 Mosaic & blur**

![Mosaic & blur](docs/card-07.png)

**08 Text & speech bubbles**

![Text & speech bubbles](docs/card-08.png)

**09 Layer control**

![Layer control](docs/card-09.png)

**10 Pages & export**

![Pages & export](docs/card-10.png)

### Author

x1 · [X: @lincoln6e1](https://x.com/lincoln6e1)

### License

To be decided by the author.

---

## 中文

**X1 Studio —— 單一檔案、輕量、離線運行的漫畫與圖片分鏡合成工具**

*把 AI 生成圖排進分鏡格，調整畫面、加上特效。*

### 概述

如今用 AI 生成圖片已經很容易，但要把這些圖排成漫畫或分鏡頁，再調整畫面、加上特效，卻少有簡單順手的工具，X1 Studio 便是為補上這一步而生。它是一款在瀏覽器裡打開就能用的漫畫與圖片分鏡合成工具，整個程序只有一個 HTML 文件，不用安裝，也不用聯網和登錄，雙擊就能在本機運行。從排分鏡、放圖片、加文字氣泡，到網點、特效、局部處理，再到導出成品，整套流程都在這一個文件裡完成。除了漫畫，圖文海報、社交媒體拼圖、故事板、產品圖組等「多圖排版 + 合成」的場景也都能用。項目於 2026 年 9 月 30 日開始開發，主要藉助 Grok Bot 完成，Grok Build beta 做了輔助；全部代碼均來自 Grok Build beta 和 Grok Bot。當前版本 V0.126.7，界面支持中文和英文。（後續會增加更多的語言）

### 主要功能

- **分鏡佈局與格子**：多種頁面尺寸和預設模板；可以分割、平均、拉直、填滿空白格；間距、邊距、邊框和紙色都可調。邊框能獨立調整，可以只移動或傾斜某一格的某條邊，碰到相鄰格子會自動吸附。每格可以單獨設邊框粗細，四邊各自做漸變。疊加面板最多 8 個。
- **圖片**：一次載入多張，按閱讀順序自動填格；可以縮放、旋轉、填滿、完整顯示，也能鎖定。
- **文字氣泡**：支持橫排和豎排，可以導入自定義字體，有階梯文字；描邊和漸變填充都有，雙擊直接改字；內置十多種氣泡樣式，還能加 PNG 貼圖。
- **矢量圖形**：自帶素材，也可以導入 SVG / PNG 建自己的素材庫（PNG 自動去背景僅限黑色背景）。
- **線條網點**：點、線、交叉線、集中線、速度線、放射線等 12 種，中心點可以在畫布上直接拖。
- **添加特效**：運動模糊、殘影、運動流線、衝擊線、局部黑白、面部特效。
- **畫面處理**：馬賽克 / 模糊（每頁 20 個），局部放大（每頁 2 個），局部改色（每頁 10 個）。
- **分層控制**：各類元素可以整類或單個調整上下順序；有本頁元素列表，支持鎖定。
- **多頁與項目**：最多 9 頁；項目文件把圖片一起存進去；本地自動保存，可以一鍵恢復出廠狀態。
- **導出**：每頁導出一張 PNG 或 JPG，按實際像素輸出，編輯輔助線不會出現在導出圖裡。
- **操作體驗**：每頁單獨撤銷，最多 120 步；支持多選、右鍵菜單和快捷鍵；有深色和淺色主題，中英文隨時切換；內置 21 類功能說明。

### 使用方法

1. 下載 `X1-Studio.html`。
2. 雙擊用瀏覽器打開即可使用，不用安裝、不用登錄，離線也能在本機運行。
3. 雙擊、拖拽或右鍵格子載入圖片，排好分鏡、調整畫面、加上文字和特效，再按頁導出 PNG 或 JPG。

界面字體在聯網時從 Google Fonts 載入；沒有網絡時自動改用系統字體，不影響使用。

已在 Google Chrome 中測試。

### 檔案資訊

- 版本：V0.126.7
- 1 個 HTML 文件，約 1.18 MB（1,184,617 字節）
- 代碼零依賴：不用框架、不需要編譯，也不需要伺服器

### 框架特點

1. **單文件、代碼零依賴**：不用框架，不需要編譯，也不需要服務器。
2. **完全離線，數據留在本機**：不需要賬號，圖片不會上傳，自動保存用瀏覽器自帶的 IndexedDB。
3. **Canvas 2D 渲染**：屏幕預覽和導出共用同一套繪製流程，所以導出結果和屏幕上看到的一致。
4. **清晰的數據模型**：分鏡是一棵分割樹，各類元素各自單獨成表，項目文件是帶版本號的 JSON。
5. **快照式撤銷**：每頁各有一份歷史，撤銷和換頁不會互相干擾。
6. **像素級邊緣處理**：邊框為 0 時，紙上不會漏出圖片，斜邊也沒有鋸齒；這部分有專門的迴歸測試。
7. **輕量多語言**：用對照表在運行時替換文字，新增一句只要補一條對照。

版本號 V0.126.7 代表總共進行了 1,267 次修改、調試、測試

截圖請見英文部分的 [Screenshots](#screenshots)。

### 作者

x1 · [X: @lincoln6e1](https://x.com/lincoln6e1)

### 授權

待作者決定。

---

## 日本語

**X1 Studio —— 単一ファイル・軽量・オフラインで動くマンガ・画像のコマ割り＆合成ツール**

*AI 生成画像をコマに配置して、調整・エフェクトまで。*

### 概要

AI で画像を生成するのは簡単になりましたが、それをマンガや絵コンテのページに組み、調整やエフェクトまで仕上げる手軽な道具は、まだ多くありません。X1 Studio は、その一歩を埋めるために生まれました。ブラウザで開くだけで使えるマンガ・画像のコマ割り＆合成ツールで、プログラム全体がひとつの HTML ファイル。インストールもネット接続もログインも不要で、ダブルクリックするだけで手元のパソコンで動きます。コマ割り、画像の配置、テキストやフキダシ、トーン、エフェクト、部分加工から完成画像の書き出しまで、すべてこのファイルひとつで完結します。マンガが中心ですが、イラスト入りポスター、SNS 用のコラージュ、絵コンテ、商品画像セットなど、「複数画像のレイアウト＋合成」が必要な場面でも使えます。開発開始は 2026 年 9 月 30 日。主に Grok Bot で開発し、Grok Build beta が補助しました。コードはすべて Grok Build beta と Grok Bot によるものです。現在のバージョンは V0.126.7。インターフェースは中国語と英語に対応しており、今後さらに言語を追加予定です。

### 主な機能

- **コマ割り**：多彩なページサイズとプリセットテンプレート。分割・均等化・直線化・空きコマの一括埋め。コマ間隔、余白、枠線、紙の色を調整可能。枠線は 1 本ずつ独立して調整でき、特定のコマの特定の辺だけを移動・傾斜でき、隣のコマに当たると自動でスナップします。コマごとに枠線の太さを設定でき、四辺それぞれにグラデーションをかけられます。重ねコマは最大 8 個。
- **画像**：複数枚をまとめて読み込むと、読む順番に自動でコマに配置。拡大縮小、回転、フィット、全体表示、ロックに対応。
- **テキスト・フキダシ**：横書き・縦書き、カスタムフォントの読み込み、階段文字。フチ取りとグラデーション塗り、キャンバス上でダブルクリックして直接編集。10 種類以上のフキダシに加え、PNG ステッカーも使えます。
- **ベクター素材**：内蔵素材のほか、SVG / PNG を読み込んで自分の素材ライブラリを作れます（PNG の自動背景除去は黒背景のみ対応）。
- **線・トーン**：ドット、線、クロスハッチ、集中線、スピード線、放射線など 12 種類。中心点はキャンバス上で直接ドラッグできます。
- **エフェクト**：モーションブラー、残像、動きの流線、衝撃線、部分モノクロ、顔エフェクト。
- **画像処理**：モザイク / ぼかし（1 ページ 20 個）、部分拡大（1 ページ 2 個）、部分色変え（1 ページ 10 個）。
- **レイヤー管理**：要素を種類ごと、または 1 つずつ前後に並べ替え。ページ内の要素リストとロック機能。
- **複数ページ・プロジェクト**：最大 9 ページ。プロジェクトファイルに画像も一緒に保存。ローカル自動保存、ワンクリックで初期状態にリセット可能。
- **書き出し**：1 ページごとに PNG または JPG を実ピクセルサイズで出力。編集用のガイド線は書き出し画像に含まれません。
- **操作性**：ページごとの取り消し（最大 120 ステップ）。複数選択、右クリックメニュー、キーボードショートカット。ダーク／ライトテーマ、中国語と英語の切り替え。21 項目の機能説明を内蔵。

### 使い方

1. `X1-Studio.html` をダウンロードします。
2. ダブルクリックしてブラウザで開くだけで使えます。インストールもログインも不要で、オフラインでも手元のパソコンで動きます。
3. コマをダブルクリック、ドラッグ＆ドロップ、または右クリックで画像を読み込み、コマ割り・調整・テキストやエフェクトを加えたら、1 ページずつ PNG／JPG で書き出します。

UI フォントはオンライン時に Google Fonts から読み込みます。オフラインではシステムフォントに自動で切り替わり、そのまま使えます。

Google Chrome で動作確認済み。

### ファイル情報

- バージョン：V0.126.7
- HTML ファイル 1 つ、約 1.18 MB（1,184,617 バイト）
- コード依存ゼロ：フレームワーク不要、ビルド不要、サーバー不要

### 設計の特徴

1. **単一ファイル・コード依存ゼロ**：フレームワーク不要、ビルド不要、サーバー不要。
2. **完全オフライン、データは手元に**：アカウント不要、画像はアップロードされません。自動保存にはブラウザ内蔵の IndexedDB を使用。
3. **Canvas 2D 描画**：画面プレビューと書き出しが同じ描画処理を共有しているため、書き出し結果は画面の見た目と一致します。
4. **整理されたデータモデル**：コマ割りは分割ツリー、要素は種類ごとに別テーブル、プロジェクトファイルはバージョン付き JSON。
5. **スナップショット方式の取り消し**：ページごとに履歴を持つため、取り消しとページ切り替えが干渉しません。
6. **ピクセル単位の縁処理**：枠線 0 でも紙に画像がはみ出さず、斜めの辺にもギザギザが出ません。この部分は専用の回帰テストで確認しています。
7. **軽量な多言語対応**：対訳表で実行時に文字を置き換えるので、新しい文言は 1 行追加するだけで対応できます。

バージョン番号 V0.126.7 は、累計 1,267 回の修正・デバッグ・テストを表しています。

スクリーンショットは英語セクションの [Screenshots](#screenshots) をご覧ください。

### 作者

x1 · [X: @lincoln6e1](https://x.com/lincoln6e1)

### ライセンス

作者が決定予定です。
