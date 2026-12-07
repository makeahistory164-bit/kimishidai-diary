# Expo HAS CHANGED

Read the exact versioned docs at https://docs.expo.dev/versions/v57.0.0/ before writing any code.

---

# キミシダイ日記 — エージェント向けルール

共通ルール: `../harness/AGENTS.shared.md`（Codex）／ `../CLAUDE.md`（Claude）。セキュリティ基準: `../harness/SECURITY.md`。

## 最初に読むもの
- `PROJECT_STATE.md` — 設計意図と事業方針。**着手前に必ず全部読む。**知らずに変えると意図を壊す箇所がある。
- 指示書は `docs/spec/NNN-*.md`、完了メモは `docs/handoff/NNN-*.md`、監査結果は `docs/review/`。

## コマンド
- 検証: `../harness/check.sh .`（型チェック）／ `../harness/check.sh . --full`
- 起動（Web プレビュー）: `npx expo start --web --port 8081`
- 自動テストはまだない。挙動の確認は受け入れ基準に「未確認」と書いて人間に渡す。

## 方針
- **第0段階（AI なし・費用0円）で運用中。**AI 機能（`src/services/ai/`）を有効にしたり、外部 API を呼ぶ処理を足したりしない。
- 文言は「責めない・寄り添う」口調を守る。断定や説教の口調にしない。
- App Store で公開中。課金（`react-native-purchases`）、無料範囲の判定、DB スキーマは利用者に直接影響するので、指示書で許可された範囲だけ変える。
- `store/`、`store-assets/`、`legal-site/`、`eas.json`、`app.json` のバージョンは、指示書で指定されたときだけ変える。

## セキュリティ上の注意
- **`src/services/ai/claudeClient.ts` は `EXPO_PUBLIC_ANTHROPIC_API_KEY` をアプリから直接使う作りになっている。**
  このままキーを設定してビルドすると、キーがアプリに埋め込まれて誰でも取り出せる。第1段階で AI を入れるときは、必ずサーバー経由に作り直す。
- 日記の本文は最も機微な個人情報。ログ、解析、外部への送信に含めない。端末内（expo-sqlite）だけに保存する方針を守る。
- 有料機能は RevenueCat の entitlement で判定する。購入情報を読み込めないときは解放しない。
