# Orchestra Changelog

## v1.1.0 (2026-06)
- トライアルシステム実装（30日間・Google OAuth認証）
- CF Worker: POST /api/trial/start / GET /api/trial/status
- TrialManager (trial.js): OAuth認証・KV問い合わせ・1時間キャッシュ
- manifest.json: identity / identity.email パーミッション追加
- popup.html: trial-banner UI（none/active/expired 3状態）
- 残日数カウンター表示
- Proライセンス所持者はバナー非表示

## v1.0.0 (2026-06)
- 初回リリース
- 5言語対応（日/EN/中/한/ES）
- Free/Pro/One ライセンス構造
- HMAC-SHA256オフライン鍵検証