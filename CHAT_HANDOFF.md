# Chat Handoff

## Project Purpose
ARTEX は Go バックエンドと Next.js の操作画面を持つ、許可されたセキュリティ検証のための自己ホスト型アプリケーション。

## Implemented Capabilities
認証、タスク、チャット、検出事項とレポート、承認履歴、トラフィック、管理設定を操作画面から扱う。Phase 1 で日本語 UI を追加した。日本語のブラウザー設定では初回は英語を表示し、Preferences の Language で「日本語」を選ぶと切り替わる。

## Architecture
Next.js App Router の静的出力を Go の Web UI に埋め込む。英語原文を翻訳キーとし、辞書にキーがない場合は英語原文を表示する。言語切り替えはページを再読み込みし、日時表示には選択言語に対応する Intl ロケールを使う。

## Entry Points
- 操作画面は web/src/app 以下。言語選択は共通ヘッダーの Preferences。
- 辞書とロケール選択は web/src/i18n 以下。
- 検証は web/ で npm run test:i18n と npm run build:static を実行する。

## Persistence
表示言語はブラウザーの localStorage の artex.locale に保存する。日本語のロケールは ja、日時の表示タグは ja-JP。

## Known Limitations
辞書化済みの 2,812 キーが対象。原文と同じ 8 件は単位・略語・技術用語・共通操作名。訳文の独立レビューと対象画面ごとの残件は web/src/i18n/ja-review.md を参照する。

## Validation Status
辞書検査、Web の全17スイート・254テスト、Biome、型検査付き静的ビルドに合格した。最終静的出力をローカルテスト用 API と組み合わせて、英日切替と再読み込み後の保持、ログイン、タスク、検出事項および承認履歴を確認した。認証の入力、URL とクエリ値を言語間で照合した。

## Sensitive / High-Risk Areas
状態コードやツール識別子からラベルへの変換は表示側で行う。プロンプト、API、保存した検出事項・証拠、Go で生成する帳票や配信通知はそれぞれ元データを利用する。

## Current Checkpoint
feature/ja-i18n の Phase 1 実装と検証。稼働サーバーへの反映は行っていない。
