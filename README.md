# ZipSite Editor

ZIPにまとめたWebサイト／単一HTML／単一SVGをブラウザで開き、プレビュー上で
文字・オブジェクト・表・SVGの点をWord/PowerPoint風に編集できる単一HTMLアプリです。
外部ライブラリ・サーバー不要。`index.html` を開くだけで動きます。
GitHub Pages等に置くとPWAとしてインストールでき、オフラインでも起動します。

## GitHub Pagesへの配置

リポジトリのルートに次のファイルを置き、Settings → Pages で
「Deploy from a branch / main / (root)」を選ぶだけです。

- `index.html`（アプリ本体）
- `manifest.webmanifest`
- `sw.js`（Service Worker）
- `icon.svg` / `icon-192.png` / `icon-512.png` / `icon-maskable-512.png`

更新時は `index.html` を差し替え、`sw.js` の `CACHE` のバージョン文字列も
上げてください（index.html自体はネットワーク優先で取得するので、
通常は再読み込み1回で新版になります）。

## できること

- ZIP／フォルダ／単一HTML／単一SVGの読み込み（ドラッグ＆ドロップ、貼り付け）
- タップ選択・ドラッグ移動（スナップガイド付き）、ダブルタップで文字編集
- リボン（ホーム／挿入／表／図形）、表編集、SVG点・直線編集、直線・折れ線描画
- 印刷/PDF（用紙・余白・倍率、解答 `class="answer"` を隠して生徒用/解答用を刷り分け）
- 用紙表示（印刷可能幅でプレビューし、ページ境界線と境界にかかる要素数を表示。目安）
- AI用ZIP書き出し（before/after/geometry.json/PROMPT.md）でAIにレスポンシブ再構成を依頼
- ZIP／HTML／SVG書き出し

## プライバシーと注意

- ファイルは端末内だけで処理され、どこにも送信されません。
- プレビューでは読み込んだHTMLのJavaScriptが実行されます（同一オリジンのiframe）。
  **信頼できないZIP/HTMLを開く場合は、ファイル一覧下の「プレビューでJSを実行」をオフ**にしてください。
- 編集したHTMLは再シリアライズされるため、元のインデント等の書式は正規化されます。
- JSが生成した要素は選択できても書き戻せません。ZIP64・パスワード付きZIPは未対応です。
- 他人の著作物（サイト・画像・フォント等）を編集・再配布する場合は、権利者の許諾を確認してください。

## ライセンス

（公開時に選択してください。例: MIT）
