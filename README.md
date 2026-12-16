# おかゆ投資部 — OKAYU Investment System (OIS)

顧問向けのプロジェクト紹介サイト。HTML/CSS/JavaScriptのみ、外部依存なし。

## 公開方法（GitHub Pages）

1. https://github.com/new で `okayuinvest` リポジトリを新規作成。
2. 一般公開可能な内容であることを確認し、Publicを選択（顧問限定なら後述）。
3. `index.html` をmainブランチのルートにアップロードしてコミット。
4. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
5. Pagesの画面に表示されたURLを確認し、顧問へ共有。

想定URL: https://konnai36.github.io/okayuinvest/ （公開後に確認。現在は未公開）

## アクセス制限

GitHub Pagesの通常の公開サイトは、URLを知る顧問だけに限定されません。noindexは検索エンジン向けの指示であり認証ではありません。顧問10名のみに閲覧を限定する場合は、非公開リポジトリ＋Cloudflare Pages/Access等の認証付きホスティングを検討してください。利用プラン・設定条件を確認してください。

## 開発状況

- 実装済み: プロジェクト紹介、4人の優待モデル、操作可能な仮定ベースの収益試算、ロードマップ、リスク管理、顧問向けレビュー項目。
- 未実装: 実データ連携、バックテスト、週次レポート自動公開、認証、注文連携。
- 試算は税引前であり、利益を保証しない。公開ページには個人情報や口座情報を含めない。
