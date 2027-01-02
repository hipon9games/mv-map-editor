# Changelog

- v0.2 (2026-12-31): 初回リポジトリ化・UI改善・スマホクイックタイル・テストプレイ対応
- v0.3 (2026-12-31): スーパーマリオメーカー2風クラフト工房UIリデザイン・スマホ下部ドックSVGアイコン刷新・直線/矩形ツールの足場届き範囲ハイライト改善
- CI (2026-12-31): `.github/workflows/deploy-itch.yml` を itch.io 公式 `butler` バイナリ直接実行方式へ置き換え、`workflow_dispatch` を追加
- v0.3.1 (2026-12-31): PWA対応（`icon.svg`・`manifest.json` 追加、`index.html` に manifest / theme-color 追加、`deploy-itch.yml` の dist コピー対象に追加）
- v0.3.2 (2026-12-31): Android Chrome PWAインストール対応として `icon-192.png`・`icon-512.png` を追加し、`manifest.json` の `icons` をPNGへ変更（`deploy-itch.yml` の dist コピー対象にも追加）
- v0.4 (2027-01-02): システムプロパティ（テーマプリセット4種＋カスタム配色）追加、無効通路の赤い「×」マーカーをワンタップで塞ぐ機能を追加（PWA対応維持）
- v0.5 (2027-01-02): テストプレイ強化（1マス隙間くぐりスライディング・2段J/SLIDE能力ON/OFFトグル・現在部屋の即編集ボタン・ジャンプ軌跡表示）
- CI (2027-01-02): 同一リポジトリPRを AUTO_MERGE_TOKEN で自動マージする .github/workflows/auto-merge.yml を追加
