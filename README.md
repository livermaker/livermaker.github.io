# 電子工学 計算ツール集 — 公開手順

静的サイト一式です。ビルド不要で、このフォルダの中身をそのまま公開できます。
`index.html` をブラウザで開けば（file:// でも）全ツールが動作します。

## ファイル構成

- `index.html` … トップページ（ツール一覧）
- `color-code.html` … 抵抗カラーコード計算
- `opamp-gain.html` … オペアンプ ゲイン計算
- `rc-filter.html` … RCフィルタ カットオフ周波数
- `lc-resonance.html` … LC共振周波数
- `decibel.html` … デシベル変換
- `voltage-divider.html` … 分圧回路
- `led-resistor.html` … LED制限抵抗
- `parallel-series.html` … 並列抵抗・直列容量
- `about.html` … サイトについて・免責事項・問い合わせ
- `privacy.html` … プライバシーポリシー
- `style.css` … 共通CSS（レスポンシブ・ダークモード対応）
- `sitemap.xml` / `robots.txt` … 検索エンジン向け（ドメイン差し替えが必要）

## 公開前に差し替える箇所

1. **ドメイン**：`sitemap.xml` と `robots.txt` の `https://example.com/` を実際の公開URLに置換する
   （例：`https://ユーザー名.github.io/リポジトリ名/`。末尾のスラッシュに注意）
2. **運営者名・連絡先**：`about.html` と `privacy.html` の「運営者」と連絡先（準備中）を実際の情報に差し替える
3. **制定日**：`privacy.html` の「20XX年XX月XX日」を公開日に差し替える

## GitHub Pages で公開する手順

1. GitHubアカウントを作成する（https://github.com/ ）
2. 新しいリポジトリを作成する（例：`denko-tools`、Public にする）
3. このフォルダ（`site/`）の中身をリポジトリにアップロードする
   - ブラウザから：リポジトリ画面の「Add file」→「Upload files」で全ファイルをドラッグ＆ドロップ
   - Gitを使う場合：このフォルダで `git init` → `git add .` → `git commit` → リモートへ push
4. リポジトリの「Settings」→「Pages」を開く
5. 「Build and deployment」の Source を「Deploy from a branch」にし、
   Branch を `main` / フォルダを `/ (root)` にして Save する
6. 数分待つと `https://ユーザー名.github.io/リポジトリ名/` で公開される
7. 公開URLが決まったら、上記「ドメイン」の差し替えをして再アップロードする

### 代替の無料ホスティング

- **Cloudflare Pages**：フォルダをドラッグ＆ドロップで公開可能。独自ドメインの設定も簡単
- **Netlify**：同様にドラッグ＆ドロップ公開が可能

独自ドメイン（年1,000円程度）を使う場合は、各サービスのドメイン設定画面から
DNSを設定する。AdSense審査では独自ドメインの方が通りやすいと言われている。

## Google Search Console 登録

1. https://search.google.com/search-console/ にGoogleアカウントでログイン
2. プロパティを追加し、公開URLを登録する
3. 所有権の確認（HTMLタグ方式なら、表示されたmetaタグを各ページの `<head>` に追加する。
   `index.html` のコメント「アクセス解析タグはここに追加します」の位置が目安）
4. 「サイトマップ」メニューから `sitemap.xml` を送信する
5. 数日〜数週間で検索流入のデータが見られるようになる

## Google AdSense 申請の前提条件

- 独自ドメインでの公開が望ましい（github.io のサブドメインでは申請できない場合がある）
- プライバシーポリシーのページがあること（`privacy.html` を差し替え済みにしておく）
- コンテンツが十分にあること（ツール8ページ＋解説があるので最低限は満たす想定。
  記事コンテンツを増やすと審査に有利）
- 審査用コードを各ページの `<head>` に追加する
  （コメント「Google AdSenseの審査用コードはここに追加します」の位置）
- 審査に通ったら、広告コードを各ページの「広告スペース」
  （`<!-- 広告スペース：… -->` のコメント直下の div）と置き換える

## アフィリエイト・教材販売の導線

- 電子部品・参考書のアフィリエイトリンクは、各ツールページの関連ツール欄の下や
  解説内に追加すると自然（例：LED制限抵抗ページにLED・抵抗セットの紹介）
- note / BOOTH の教材販売ページへのリンクは、トップページと関連ツール欄に追加する
- アフィリエイトを利用する場合は、プライバシーポリシーにその旨を明記済み（第4項）。
  景品表示法のステマ規制対応として、広告・PRである旨の表示も検討すること

## 更新方法

- ページを編集したら、GitHubに再アップロード（または git push）するだけで反映される
- ツールを追加する場合は、新規HTMLを作成し、`index.html` の一覧と
  各ページのナビゲーション、`sitemap.xml` にも追加する
