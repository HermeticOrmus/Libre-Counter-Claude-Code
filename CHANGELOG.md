# Changelog

All notable changes to LibreCounter are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] — 2026-05-25

Initial public release.

### Features

- Multi-counter with create, rename, reset, delete
- localStorage persistence (`slate.counter.v1` key)
- Three view modes: **list** (sidebar + hero), **focus** (hero only, notches navigation), **grid** (tile grid, cap 3 cols, tiles scale inversely with count)
- Keyboard-first: every action has a shortcut, no mouse required
- `Shift` + arrow for ±10 steps
- State-truth across views — bumping a counter pulses every visible representation simultaneously
- Color-pulse motion (gold-ink for +1, copper for −1), no translation bumps
- Chromeless-ready: designed for Chrome's `--app=` launch mode
- Single file, zero dependencies, no build step

### Visual system

- Palette mirrors the slate `theme.rs` palette exactly (obsidian / gold / parchment / copper)
- Square-rounded shape grammar (4px standard, 6px panels) — never pills
- Cascadia Mono for all numbers, labels, and key hints
- 8px spacing rhythm
- `☉` (Ormus-Sun) marks the active item in any list
