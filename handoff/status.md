# Handoff Status

| TASK_ID | Date | Summary |
| --- | --- | --- |
| 20261231-01 | 2026-12-31 | 新規Publicリポジトリ `hipon9games/mv-map-editor` を作成し、`mv-map-editor-v0.2.zip` の `index.html` を配置。`.github/workflows/deploy-itch.yml`（itch.io `hipon9/mv-map-editor:html5` 自動デプロイ）、`AGENTS.md`、`CHANGELOG.md`、`handoff/status.md` を追加。 |
| 20261231-02 | 2026-12-31 | `mv-map-editor-v0.3.zip` の `index.html` で上書き更新（`AUTOSAVE_KEY` 互換維持）。マリオメーカー2風クラフト工房UI全面リデザイン、スマホ下部操作ドックのSVGアイコン刷新、部屋エディタの直線・矩形ツールにおける足場到達範囲ハイライト改善を反映し、`CHANGELOG.md` を更新。 |
| 20261231-03 | 2026-12-31 | `.github/workflows/deploy-itch.yml` の `manleydev/butler-publish-itchio-action@v1` を廃止し、itch.io 公式 `butler` バイナリ直接ダウンロード＆push 方式へ置換。`workflow_dispatch` を追加し、`CHANGELOG.md` に1行追記。 |
