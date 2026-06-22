# やぐら型ソーラー＋風力 3Dビュー

三重県伊賀市・山上に設置を想定した「やぐら型 太陽光＋風力ハイブリッド架台」の3D閲覧ページ。
ブラウザで開くと、ドラッグで回転・ホイール/ピンチでズーム・テーパー/ストレート切替ができる。
単一の静的HTML（`index.html`）で完結し、ビルドは不要。

## ローカルで見る
`index.html` をブラウザで直接開くだけ。（ネット接続が必要：Three.js を CDN から読み込む）

## はじめての公開（初回だけ）
1. このフォルダを GitHub リポジトリにする
   ```bash
   git init
   git add -A
   git commit -m "初回コミット: やぐら3Dビュー"
   git branch -M main
   git remote add origin <あなたのGitHubリポジトリURL>
   git push -u origin main
   ```
2. [Vercel](https://vercel.com/) で「Add New… → Project → Import Git Repository」から
   このリポジトリを選ぶ。フレームワークは自動検出（ビルド設定は不要、そのまま Deploy）。
3. 発行された公開URL（`https://<プロジェクト名>.vercel.app`）を共有すれば、誰でも閲覧できる。

## 2回目以降の更新
`main` に push するだけで Vercel が自動で再デプロイし、公開URLが最新版に差し替わる。
URL は変わらないので、一度共有したリンクが常に最新を映す。

```bash
git add -A
git commit -m "<変更内容>"
git push origin main
```

Claude Code に任せる場合は、上記の add → commit → push をそのまま実行させればよい。

## 注意
- 寸法・出力（効率36%・約50kW 等）はスケッチ／ヒアリングからの**推定値**。最終設計前に実スペックで要検算。
- Supabase Edge Functions では配信しないこと（HTMLがソース表示になる仕様）。
