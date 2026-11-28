# YubinBox

[English](README.md) | 日本語

YubinBoxはセルフホスト型のGmail専用Webメールクライアントとして計画されています。Gmailを保存・管理基盤とし、Gmail SMTPまたは独自ドメイン用の外部SMTPからの送信を目指します。独自ドメイン宛メールは既存転送サービスからGmailへ届け、YubinBox自身は受信サーバーを持ちません。

Gmail Webの外部SMTP送信機能終了は企画上の前提であり、Googleの現在の提供状況や終了時期を本リポジトリでは検証していません。

## 現在の状態

Phase 0では要求仕様とリポジトリ構成を整備します。新クライアントは未実装・未検証です。OSS調査、PoC、技術選定は後続工程で行います。Gmailを正本とし、ローカルメールデータは再構築可能なキャッシュとする方針です。汎用Webメールよりも整合性、軽量性、保守性、Gmailに親和性のある操作を重視します。

## 文書

[要求仕様](docs/requirements.md)・[基本設計](docs/architecture.md)・[開発計画](docs/development-plan.md)・[テスト計画](docs/test-plan.md)・[開発記録](docs/development-notes.ja.md)・[調査](docs/research/README.md)・[変更履歴](CHANGELOG.md)

旧Firefox拡張、InboxSDK PoC、Gateway設計、テスト、第三者ライセンス表示は、コミット `4e35546d41eb7b88cb603388074868e16f33e038` を指すブランチ `legacy/browser-extension` とタグ `legacy-extension-poc` に保存しています。旧READMEは `git show legacy-extension-poc:README.md` で参照できます。

## ライセンス

[AGPL-3.0-only](LICENSE)。第三者コードにはそれぞれのライセンスと表示が適用されます。
