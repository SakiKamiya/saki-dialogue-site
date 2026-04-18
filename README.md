# Personal Dialogue Landing Page

やわらかく、余白の多い世界観を大切にした、個人活動紹介の1ページサイトです。

## Files

- `index.html`: ページ本体
- `styles.css`: デザインとレスポンシブ設定
- `script.js`: 最小限のフェード表示

## Local Preview

```bash
cd /Users/earth/Documents/Codex/2026-04-18-1-web-studio-lp-7-1
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開くと確認できます。

## GitHub Pages

このリポジトリには `.github/workflows/deploy.yml` が入っているので、`main` ブランチに push すると GitHub Pages に自動デプロイされます。

### 1. GitHub で新しいリポジトリを作る

例: `saki-dialogue-site`

### 2. ローカルで初回セットアップ

```bash
cd /Users/earth/Documents/Codex/2026-04-18-1-web-studio-lp-7-1
git init
git checkout -b main
git add .
git commit -m "Initial site"
git remote add origin https://github.com/YOUR_NAME/saki-dialogue-site.git
git push -u origin main
```

### 3. GitHub Pages を有効化

GitHub のリポジトリで次を設定します。

1. `Settings`
2. `Pages`
3. `Build and deployment` の `Source` を `GitHub Actions` にする

しばらくすると公開URLが発行されます。

例:

`https://YOUR_NAME.github.io/saki-dialogue-site/`

## Update Flow

修正したら次で更新できます。

```bash
cd /Users/earth/Documents/Codex/2026-04-18-1-web-studio-lp-7-1
git add .
git commit -m "Update content"
git push
```

push のたびに GitHub Pages が更新されます。
