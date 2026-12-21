# 英検準1級 単語アプリ（ver1）

全9,398語を品詞とCEFRで絞り込み、100語ブロックで学べる、英検準1級の単語アプリです。WORD / HINT / QUIZ / SPELL の4つのモードがあります。

## 学習記録について

「覚えた／覚えてない」の記録や、自分で追加した単語は、**各利用者の端末内（ブラウザの localStorage）にのみ保存**されます。サーバーには送信されません。別の端末や別のブラウザでは記録は引き継がれず、ブラウザのサイトデータを削除すると記録も消えます。

## ファイル構成

- `index.html` … アプリ本体（単語データ込み）
- `manifest.webmanifest` … PWA用マニフェスト（アプリ名・アイコン）
- `sw.js` … service worker（network-first。オンライン時は常に最新版を表示し、オフライン時だけキャッシュを使います）
- `assets/` … アイコン類（icon-192 / icon-512 / maskable / apple-touch-icon / favicon）
- `.nojekyll` … GitHub Pages でそのまま配信するための空ファイル
