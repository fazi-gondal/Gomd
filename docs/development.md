# Development

## Package map

| Package | Role |
| --- | --- |
| `internal/app` | App lifecycle and wiring |
| `internal/ui/shell` | Window chrome / layout frame |
| `internal/ui/home` | Welcome / empty state |
| `internal/ui/workspace` | Editor + preview composition |
| `internal/ui/editor` | Source editor |
| `internal/ui/preview` | Live preview |
| `internal/ui/dialogs` | Open/save and modals |
| `internal/ui/components` | Shared widgets |
| `internal/document` | Document model |
| `internal/markdown` | Parse / render (UI-agnostic) |
| `internal/files` | File open/save |
| `internal/export` | HTML / PDF |
| `internal/workspace` | Session / multi-doc workspace state |
| `internal/settings` | Preferences and themes |
| `internal/platform` | Platform interfaces |
| `internal/platform/desktop` | Desktop adapters |
| `internal/platform/mobile` | Mobile adapters |

Root `main.go` remains the MyGo entry point. Do not add another `main` under `internal/`.

## Assets / tests

- `assets/` — icons, fonts, themes, sample `.md` files
- `scripts/` — helper scripts
- `tests/fixtures` — Markdown fixtures
- `tests/integration` — integration tests
