# 開発記録

## Phase 0：方針転換

旧方式はGmail Web向けFirefox拡張とSMTP Gatewayの構想だった。Gmail Webの外部SMTP送信機能終了への対応という企画上の前提から、閲覧・管理も含む独立したGmail専用セルフホストWebクライアントへ転換する。Googleの提供状況や終了時期は本リポジトリでは未検証。

旧実装の基準は `4e35546d41eb7b88cb603388074868e16f33e038`。保存先はブランチ `legacy/browser-extension` とタグ `legacy-extension-poc`。旧Firefox／InboxSDK PoC、Reply routing、Gateway設計、テスト、文書、第三者ライセンスを当該コミットで参照できる。旧実機PoCの結果はその環境に限り、新方式の実現性を証明しない。旧方式のDOM・InboxSDK依存は引き継がない。

引き継ぐ判断は、SMTP ProfileとSending Identityの分離、汎用SMTP、未登録Identityの自動生成禁止、送信元確認、内部IDとRFC Message-IDの区別、SMTP受付と配送の違い、重複送信への配慮、秘密情報のバックエンド保持、第三者ライセンスの保持。新方式ではGmailアドレスも対応IdentityとGmail SMTPで扱い、判定不能・複数一致は手動選択する。旧PoCのGmail native fallbackをそのまま採用するものではない。Archive BCCは直接保存が成立すれば必須としない。

Gmail正本、複数アカウント、直接の送信済み保存、公式UIでのスレッド統合、同期・安全なHTML表示・運用境界などを新要求として整理した。技術選定、保存・スレッド統合の成立性、認証・鍵管理は未決。詳細は[要求仕様](requirements.md)、[基本設計](architecture.md)、[開発計画](development-plan.md)、[検証計画](test-plan.md)を参照。


## Phase 0追加設計判断：言語・ロケール・日時・ショートカット

UI言語、日時ロケール、タイムゾーンを独立設定とし、自動選択と実効値を分けて永続化する。対応言語・ロケール、表示フォーマット、日時変換は共通管理とし、設定変更は原則再読み込みなしで反映する。タイムゾーンは必須でブラウザ追随を初期値にし、IANA識別子で任意指定できる。元日時は保持し、夏時間と日付境界を含む一覧・詳細・検索に共通設定を用いる。カレンダーを採用する場合のみ週初め設定を設ける。Shortcut Registryを割当の唯一の正本とし、ツールチップ等の表示設定を実行可否から分離する。GenzoRoomの一般設定実装を後続工程で参考候補とする。具体的な実装方式と保存構造は未決。
