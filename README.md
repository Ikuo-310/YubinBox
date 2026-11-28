# YubinBox

[日本語](README.ja.md) | English

YubinBox is a planned self-hosted Gmail-only webmail client. It uses Gmail for storage and management, and aims to send via Gmail SMTP or external SMTP for custom-domain identities. Existing forwarding services deliver custom-domain mail to Gmail; YubinBox has no receiving server.

The prospective end of Gmail Web external SMTP sending is a planning premise; Google's current availability and schedule have not been verified in this repository.

## Status

Phase 0 defines requirements and reorganizes the repository. The new client is not implemented or validated. OSS research, proofs of concept and technology selection are deferred. Gmail is the source of truth and local mail data is intended as a rebuildable cache. The project prioritizes consistency, lightweight operation, maintainability and familiar Gmail-like workflows over general-purpose webmail.

## Documentation

[Requirements](docs/requirements.md) · [Architecture](docs/architecture.md) · [Development plan](docs/development-plan.md) · [Test plan](docs/test-plan.md) · [Development notes](docs/development-notes.ja.md) · [Research](docs/research/README.md) · [Changelog](CHANGELOG.md) (Japanese)

The former Firefox extension, InboxSDK PoC, gateway design, tests and third-party notices are preserved at branch `legacy/browser-extension` and tag `legacy-extension-poc`, based on commit `4e35546d41eb7b88cb603388074868e16f33e038`. Read the former README with `git show legacy-extension-poc:README.md`.

## License

[AGPL-3.0-only](LICENSE). Third-party code retains its own licenses and notices.
