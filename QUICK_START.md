# Quick start

LibreCounter is a single HTML file. There is no build step, no install, no dependency. Three ways to run it.

## In any browser

```bash
git clone git@github-hermetic:HermeticOrmus/Libre-Counter-Claude-Code.git
cd Libre-Counter-Claude-Code
xdg-open index.html      # Linux
open index.html          # macOS
start index.html         # Windows
```

Your counters persist in `localStorage` for that browser profile and origin.

## Chromeless (looks like a native app)

The counter is designed to be launched with Chrome's `--app=` flag so it has no browser chrome, no tabs, no address bar — just the counter, edge to edge.

```bash
google-chrome --app=file:///absolute/path/to/index.html
```

Pin it to a launcher and it becomes a one-tap accessory.

## Launched from slate

If you run [slate](https://github.com/HermeticOrmus) (the Ormus touch surface for the Zenbook Duo bottom screen), add this line to `~/.config/slate/launchers.conf`:

```
COUNTER|/absolute/path/to/Libre-Counter-Claude-Code/index.html
```

Restart slate (`systemctl --user restart slate`), open the launcher strip, tap COUNTER. The window spawns chromeless, sized to the bottom screen.

## First minute

1. Press `n` to create a new counter, type a name, hit Enter.
2. Press `Space` or `+` a few times to increment.
3. Hold `Shift` while pressing `+` to step by 10.
4. Press `v` to cycle through the three views: list → focus → grid.
5. Press `Tab` to move between counters.

That's everything. The footer in list view lists every shortcut.

## Reusing the visual system

To start a new Ormus-style surface from this one:

1. Copy `index.html`.
2. Keep the `:root` CSS block intact — palette, shape tokens, spacing unit are already wired.
3. Keep `.mono` for instrument-feel text (numbers, labels).
4. Replace the counter-specific HTML and JS with your domain.
5. Use `☉` for active markers, `−` and `+` (true minus + plus, never hyphen), and the color-pulse motion for state changes.
