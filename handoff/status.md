# Handoff Status

| TASK_ID | Date | Summary |
| --- | --- | --- |
| 20261231-01 | 2026-12-31 | 新規Publicリポジトリ `hipon9games/mv-map-editor` を作成し、`mv-map-editor-v0.2.zip` の `index.html` を配置。`.github/workflows/deploy-itch.yml`（itch.io `hipon9/mv-map-editor:html5` 自動デプロイ）、`AGENTS.md`、`CHANGELOG.md`、`handoff/status.md` を追加。 |
| 20261231-02 | 2026-12-31 | `mv-map-editor-v0.3.zip` の `index.html` で上書き更新（`AUTOSAVE_KEY` 互換維持）。マリオメーカー2風クラフト工房UI全面リデザイン、スマホ下部操作ドックのSVGアイコン刷新、部屋エディタの直線・矩形ツールにおける足場到達範囲ハイライト改善を反映し、`CHANGELOG.md` を更新。 |
| 20261231-03 | 2026-12-31 | `.github/workflows/deploy-itch.yml` の `manleydev/butler-publish-itchio-action@v1` を廃止し、itch.io 公式 `butler` バイナリ直接ダウンロード＆push 方式へ置換。`workflow_dispatch` を追加し、`CHANGELOG.md` に1行追記。 |
| 20261231-04 | 2026-12-31 | PWA（standalone）対応として `icon.svg` と `manifest.json` を追加し、`index.html` の `<head>` に `manifest` リンクと `theme-color` メタタグを追加（`v0.3.1` へ更新）。`deploy-itch.yml` の `dist/` コピー対象にも両ファイルを追加し、`CHANGELOG.md` を更新。 |
| 20261231-05 | 2026-12-31 | Android Chrome の PWA インストール対応として `icon-192.png`（192×192）と `icon-512.png`（512×512）を生成・配置し、`manifest.json` の `icons` を `image/png` の2ファイルへ変更（`v0.3.2` へ更新）。`deploy-itch.yml` の `dist/` コピー対象にも追加し、`CHANGELOG.md` を更新。 |
| 20270102-01 | 2027-01-02 | `mv-map-editor-v0.4-pwa.zip` の `index.html` で上書き更新（PWA設定 `manifest.json` / `theme-color` および `AUTOSAVE_KEY` 互換維持、`node --check` 通過）。システムプロパティ（テーマプリセット4種＋カスタム配色）追加、無効通路の赤い「×」マーカーをワンタップで塞ぐ機能を追加し、`CHANGELOG.md` を更新（v0.4デプロイ）。 |
| 20270102-02 | 2027-01-02 | v0.5 テストプレイ強化を実装（`index.html` のみ更新、PWA設定および `AUTOSAVE_KEY` 維持、`node --check` 通過）：1マス隙間くぐりスライディング（`Shift`/`C`/`SLIDE`・通常床`↓`+J、天井クリアランスガード付）、2段J/SLIDE能力ON/OFFトグル、現在部屋の「✎ 編集」即切替ボタン、ジャンプ軌跡表示（1段目シアン/2段目黄・直前残像）を追加し、`CHANGELOG.md` を更新。 |
| 20270102-03 | 2027-01-02 | auto-merge.yml 追加（同一リポジトリPRを `AUTO_MERGE_TOKEN` で自動マージ＆ブランチ削除する `.github/workflows/auto-merge.yml` を追加し、`CHANGELOG.md` を更新）。 |
