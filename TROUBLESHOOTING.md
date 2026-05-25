# Troubleshooting

## Counters don't persist between sessions

LibreCounter stores state in `localStorage` keyed by origin. Common reasons state vanishes:

- **You opened the file in a different browser profile.** Each profile has its own `localStorage`.
- **You launched from a different absolute path.** `file:///home/me/counter/index.html` and `file:///opt/counter/index.html` are different origins; their state is separate.
- **The browser cleared site data** (private/incognito session, or "clear browsing data" run).
- **Disk permissions** — if the browser can't write to its profile directory, `localStorage` silently no-ops.

To check state directly, open DevTools (`F12`) → Application → Local Storage → look for the `slate.counter.v1` key.

## Chromeless window opens on the wrong screen

If launched from slate or a multi-monitor setup, the spawned Chrome `--app=` window may land on the primary display instead of the intended screen. Workarounds:

- COSMIC: `Super+Shift+↓` moves the active window to the next output
- GNOME / KDE: `Super+Shift+arrow` (varies)
- Specify the position explicitly: `google-chrome --app=... --window-position=X,Y --window-size=W,H`

## Cascadia Mono not rendering

The CSS stack falls back to other monospaced fonts (`ui-monospace`, `SF Mono`, `Menlo`, then any `monospace`). If you see a serif font instead, your browser is misreading the stack — confirm DevTools shows `monospace` as the resolved font-family.

To get Cascadia Mono specifically:

```bash
# Pop!_OS / Ubuntu
sudo apt install fonts-cascadia-code
```

## `v` doesn't switch views

The `v` shortcut listens on `window` keydown. If focus is inside the rename modal input, `v` types a `v` instead. Close the modal (Escape) and try again.

## Buttons look like pills, not square-rounded

You probably have a browser stylesheet override or a userstyle extension applying a global `border-radius`. Disable userstyles and reload. The repo ships with `4px` corners explicitly set.

## Tile sizes look wrong in grid view

Grid tiles scale inversely with column count via CSS variables set in `renderGrid()`:

| Counters | Cols | Max tile width | Number size | Min height |
|---------|------|---------------|-------------|-----------|
| 1 | 1 | 560px | 156px | 280px |
| 2 | 2 | 440px | 116px | 220px |
| 3+ | 3 | 360px | 88px | 160px |

If you see different sizes, check the browser's console for errors — the CSS-var assignment is JS-driven.

## How do I reset all counters?

There's no UI button (intentional — too easy to misclick). Reset via DevTools:

```js
localStorage.removeItem('slate.counter.v1')
```

Then refresh. Or open a private window to start fresh non-destructively.
