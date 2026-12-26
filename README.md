# ZenMark

Native Markdown editor built with [MyGo](https://github.com/egoist/mygo) (Go). Aims for a Markpad-like writing experience without porting Svelte, Monaco, or Tauri.

**Status:** early — MyGo starter shell in place; renamed from Gomd.

## Stack

- Go + MyGo (`github.com/egoist/mygo`)
- Desktop first; `mygo.json` already sets iOS 17+ and Android API 26 mins

## Principles

1. **Markdown text is the source of truth** — even if rich-text editing comes later.
2. **Rendering stays independent of UI** — reuse for HTML export and PDF.
3. **Document state ≠ window state** — so multi-window and mobile stay possible.
4. **Platform I/O behind interfaces** — file access and printing differ per OS.
5. **Export/PDF independent of the editor screen.**

## Roadmap

### Phase 1 — Markpad core experience

- Native MyGo application shell
- Markdown source editor
- Live Markdown preview
- Desktop split view
- Open and save `.md` files
- Formatting toolbar
- GitHub-style Markdown
- HTML export and PDF printing
- Light and dark themes

### Phase 2 — Feature parity

- Tabs and multiple documents
- Recent documents and session restoration
- Table of contents and heading navigation
- Synchronized scrolling
- Mermaid and KaTeX
- Code syntax highlighting
- Image paste and drag-and-drop
- Zen mode and typography settings
- External file change detection

### Phase 3 — Advanced writing

- WYSIWYG editing mode
- Source and rich-text sync
- Advanced Markdown formatting
- Custom themes / theme importing
- Wikilinks, embeds, callouts
- Better PDF page configuration
- Document templates

### Phase 4 — Mobile and platform

- Android and iOS builds
- Native file access / document picker
- Mobile editing and preview
- Tablet split view
- Background autosave and recovery
- Native share and export

## Package map

| Package | Role |
| --- | --- |
| `internal/app` | Lifecycle and commands |
| `internal/ui` | MyGo views (shell, editor, preview, …) |
| `internal/document` | Buffers, dirty state, autosave, recovery |
| `internal/markdown` | Parse, extensions, render |
| `internal/files` | Open/save, watchers, images |
| `internal/export` | HTML / print / PDF |
| `internal/workspace` | Sessions, recent docs |
| `internal/settings` | Appearance, typography, shortcuts |
| `internal/platform` | Desktop / mobile specifics |

Track Phase 1 work in [GitHub Issues](https://github.com/fazi-gondal/ZenMark/issues).

## Run

Requires the MyGo toolchain (`go` + `mygo`). From the repo root:

```bash
go run .
```

See [docs/development.md](docs/development.md) for package notes.
