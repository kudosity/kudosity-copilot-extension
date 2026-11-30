# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-11-30

### Fixed

- `create-list` skill: adding a number that is already an active contact on a list is rejected with HTTP `400` and the error code `KEY_EXISTS`, and a number that has opted out is rejected with `OPTOUT`. The skill previously said a duplicate contact is ignored.

### Changed

- The `User-Agent` value in the request examples is now `kudosity-copilot-extension/1.0.1`.

## [1.0.0] - 2026-05-15

### Added

- **Send SMS** skill — send text messages to single recipients (V2 API) or contact lists / multiple numbers (V1 API), with support for scheduling, link tracking, and delivery callbacks
- **Send MMS** skill — send multimedia messages with images, GIFs, video, or audio attachments (V2 API)
- **Create Contact List** skill — create lists and add contacts for campaign sends (V1 API)
- **Setup Webhook** skill — configure webhooks for delivery status, inbound messages, MMS events, link hits, and opt-outs (V2 API)
- **Kudosity Assistant agent** — coordinates multi-step messaging operations with API routing rules baked in
- **`.github/copilot-instructions.md`** — persistent Copilot context with auth rules, API routing table, and behavior guidelines
- **MCP server integration** — `.vscode/mcp.json` connects Copilot to `developers.kudosity.com/mcp` for API documentation lookup (`get-endpoint`, `search-endpoints`, `route-kudosity-operations`)
- **`configs/`** — VS Code user-level settings snippet + `.env.example`
- `LICENSE` (MIT)
- `CHANGELOG.md`
- `.gitignore`
