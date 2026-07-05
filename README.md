# threejs-app

Three.js を使ったジェネラティブアート作品を作るためのプロジェクトです。Vite + TypeScript の構成になっています。

## 必要環境

- Docker / Docker Compose(リモートコンテナ上で開発)
- Node.js 24系(コンテナ内は `node:24-bookworm` を使用)

## セットアップ

このプロジェクトは Dev Container(`.devcontainer`)上での開発を想定しています。VS Code の「Dev Containers」拡張でこのフォルダを開くと、コンテナ作成後に自動で `npm install` が実行されます。

## よく使うコマンド

```bash
npm run dev       # Vite 開発サーバーを起動 (http://localhost:5173)
npm run build     # tsc で型チェック後、vite build で本番ビルド (dist/ に出力)
npm run preview   # ビルド済みの dist/ をローカルでプレビュー
```

`npm run dev` はコンテナ内での実行を想定しており、`vite.config.ts` で `server.host: true` を設定しているため、ホスト側のブラウザから `http://localhost:5173` へアクセスできます。

## 構成

- `index.html` — エントリーポイント。`src/main.ts` を `type="module"` で読み込む
- `src/main.ts` — Three.js のシーン・カメラ・レンダラーのセットアップとアニメーションループ
- `.devcontainer/` / `docker-compose.yml` — 開発用リモートコンテナ設定
