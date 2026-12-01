# NeoNotes

Markdown notes in your macOS menu bar — always one click away.

<img alt="NeoNotes" src="preview-edit.png" height="500" /><img alt="NeoNotes" src="preview-md.png" height="500" />

## Features

- **Menu bar native** — no dock icon
- **Plain markdown files** — notes are `.md` files in a folder you choose
- **Live syntax highlighting** while you type
- **Preview mode** — rendered markdown with tables and clickable checkboxes
- **Tasks** — `- [ ]` checkboxes, toggle in editor or preview
- **List autocomplete** — Return continues bullets, numbers, and tasks; Tab / Shift-Tab nest and unnest
- **Auto-sync** — external file changes are picked up automatically
- **Note tabs** — click to switch, right-click for color, drag to reorder
- **Resizable panel, launch at login**

## Install

```sh
brew install --cask lodev09/tap/neonotes
```

Or download the DMG from [Releases](https://github.com/lodev09/neonotes/releases/latest). Requires macOS 14+.

Or build from source (requires Xcode 15+):

```sh
git clone https://github.com/lodev09/neonotes.git
cd neonotes
open NeoNotes.xcodeproj
```

Then build and run the `NeoNotes` scheme.

The project is generated with [XcodeGen](https://github.com/yonaskolb/XcodeGen) — after changing `project.yml`, run `xcodegen`.

## Shortcuts

| Shortcut | Action |
| --- | --- |
| ⌘N | New note |
| ⌘E | Toggle preview |
| ⌘[ / ⌘] | Previous / next note |
| ⌘, | Settings |

## Notes Storage

Notes live in the app's sandbox container by default, or any folder you pick in Settings (e.g. `~/Documents/Notes`). Existing `.md` files there are loaded automatically.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

Made with ❤️ by [@lodev09](http://linkedin.com/in/lodev09/)
