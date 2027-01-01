# men's brief factory 公式HP

静的サイト（HTML/CSSのみ、JS不要）。`index.html` がトップ、メンバー個別ページ9枚。

## 公開方法（どれか1つ）

### Netlify Drop（最速・無料）
1. https://app.netlify.com/drop を開く
2. この `site` フォルダ（または zip 解凍後のフォルダ）をドラッグ＆ドロップ
3. 発行されたURLが公式HP。独自ドメインも後から付けられる

### Cloudflare Pages（無料）
1. Cloudflareダッシュボード → Workers & Pages → Pages → アップロード
2. フォルダをアップロードしてデプロイ

### GitHub Pages（無料）
1. リポジトリを作り、このフォルダの中身をpush
2. Settings → Pages → ブランチを選んで公開

## 更新方法
- ニュース・リリース追加は `index.html` の該当セクションを編集
- メンバープロフィールは `member_*.html`
- 画像は `img/`（WebP最適化済み）

## 注意
- hero画像とメンバー画像はヘルメット・作業着姿の旧素材（2026-03制作）。現在のメンバー設定（作業着・ヘルメット描写なし）と異なるため、作り直し推奨。
- 24時間メンブリアワーは「準備中」表記。開始したら文言を差し替えること。
