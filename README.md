# website_sample

GitHub Actions から Vercel へプレビューをデプロイする検証用サンプル。
あわせて GitHub Pages でも同じ静的ページを公開している。

## 構成

- `docs/index.html` — 公開する静的ページ本体（GitHub Pages の公開元）
- `.github/workflows/preview.yaml` — `main` 以外への push で Vercel の
  プレビュー環境へデプロイするワークフロー

## 公開先

- GitHub Pages: https://bamiyanapp.github.io/website_sample/
- Vercel: プレビュー用（`main` 以外のブランチへの push で更新）

## ローカル確認

ビルドは不要。`docs/index.html` をブラウザで直接開けば表示を確認できる。

## 注意

- Vercel デプロイにはリポジトリの Secrets（`VERCEL_TOKEN`、`VERCEL_ORG_ID`、
  `VERCEL_PROJECT_ID`）が必要。
- ワークフロー内の `actions/checkout` の更新は Renovate の PR で追随する。
