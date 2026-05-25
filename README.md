<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_abacus.gif" alt="LibreCounter Claude Code" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">LibreCounter Claude Code</h1>

<p align="center">
  <em>A keyboard-first counter — and a reference implementation of the Ormus visual system, built with Claude Code.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/Libre-Counter-Claude-Code/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/Libre-Counter-Claude-Code?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/Libre-Counter-Claude-Code/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/Libre-Counter-Claude-Code?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/Libre-Counter-Claude-Code/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/Libre-Counter-Claude-Code?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Single_File-aa8142?style=flat-square&logo=html5&logoColor=white" alt="Single File" />
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

---

> A single-file counter web app, keyboard-driven, and a working reference for the Ormus visual system (gold-on-obsidian, square-rounded, Cascadia Mono numbers).

## Why this exists

Most counter apps are throwaway. This one is small enough to read end-to-end in five minutes and large enough to demonstrate a complete visual system: palette, shape grammar, type, spacing rhythm, glyph conventions, motion, and a three-step view cycle. Take the `:root` block and the layout primitives, replace the domain logic, and you have a new Ormus-style surface without re-deriving the design.

Built as a chromeless companion to the [slate](https://github.com/HermeticOrmus) touch surface but works standalone in any modern browser.

## What's inside

A single `index.html` — no build step, no framework, no dependencies. Open it in a browser, or launch it chromeless with Chrome's `--app=` flag.

| Feature | Detail |
|---------|--------|
| **Multi-counter** | Create, name, rename, reset, delete counters; values persist in `localStorage` |
| **Three view modes** | `List` (sidebar + hero), `Focus` (hero only, with notches navigation), `Grid` (tile grid, cap 3 columns, tiles scale inversely with count) |
| **Keyboard-first** | Every action has a shortcut; no mouse required |
| **±10 with shift** | Hold shift while bumping for steps of 10 |
| **State-truth across views** | Bumping a counter pulses every visible representation of it (sidebar, hero, tile) at once |
| **Chromeless-ready** | Designed to look native when launched with `--app=` (no browser chrome) |

## The Ormus visual system

This counter is a working reference for the visual vocabulary used across Ormus and Hermetic surfaces. Lift it.

**Palette** — gold on obsidian. Surface `#111114`, gold `#d29e3d`, parchment `#faf6f0`, copper `#c87a3b` for negative motion (no alarm-red, ever).

**Shape grammar** — square-rounded only. `4px` standard radius, `6px` for larger panels. Never pills, never hard squares.

**Type** — Cascadia Mono for all numbers, counter labels, key hints, section titles. Sans for body. Mono signals "instrument, not app."

**Spacing rhythm** — 8px base unit. Multiples only. If you reach for 17px, you mean 16.

**Glyphs** — `☉` (Ormus-Sun) marks the active item in any list. True minus and plus, never hyphen.

**Motion** — color and glow pulses, not translation bumps. `+1` pulses to gold-ink; `−1` pulses to copper.

The full system reference lives in the codebase's `:root` CSS block — copy it as the starting point for any new Ormus surface.

## Keyboard map

| Keys | Action |
|------|--------|
| `Space` `+` `=` `↑` `j` | increment |
| `-` `↓` `k` | decrement |
| `Shift` + arrow | ±10 |
| `Tab` `→` `l` | next counter |
| `←` `h` | previous counter |
| `v` | cycle view: list → focus → grid → list |
| `n` | new counter |
| `r` | rename current |
| `0` | reset current to 0 |
| `Delete` `Backspace` | delete current (confirm) |

## Quick start

```bash
git clone git@github-hermetic:HermeticOrmus/Libre-Counter-Claude-Code.git
cd Libre-Counter-Claude-Code
xdg-open index.html
```

See [QUICK_START.md](QUICK_START.md) for chromeless launch and slate integration.

## Compatibility

Modern Chromium and Firefox. Uses `safe center` for flex alignment, CSS Grid, and `localStorage` — no exotic features. Designed and tested on Pop!_OS COSMIC + Chrome but works anywhere.

## Contributing

Pull requests and issues welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT © 2026 [Diego Bodart](https://github.com/HermeticOrmus) — see [LICENSE](LICENSE). Built under the [Gold Hat principle](GOLD_HAT.md).
