# AGENTS.md

- ビルド不要の単体 `index.html` 構成（リポジトリ直下の `index.html` をそのまま `dist/index.html` へコピーして itch.io へデプロイ）。
- 変更対象以外の不要なファイル探索をしないこと。
- バージョニング規則: 通常更新は `v0.2`→`v0.3`、微小修正は `v0.2.1` のように小数点を刻む。
- `index.html` 内の `AUTOSAVE_KEY`（`'mv_map_editor_v2_autosave'`）は互換維持のため変更禁止。
- 更新時は `<title>`・`.version-badge`・`editorVersion` のバージョンを更新し、`CHANGELOG.md` に1行追記するのみ（既存ログは書き換えない）。
- 完了した `TASK_ID`・変更概要・日付を `handoff/status.md` に追記し、`main` ブランチへ commit & push する。
