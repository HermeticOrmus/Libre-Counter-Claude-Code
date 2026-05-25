# Contributing

Pull requests welcome. The bar is: the change must respect the Ormus visual system and keep the project single-file.

## Constraints

This repo intentionally has these constraints. Please honor them in any PR:

- **One file.** Everything ships in `index.html`. No build step, no framework, no npm, no bundler.
- **No external assets.** No remote fonts, no CDN scripts, no images that require fetching. CSS variables and SVG inline only.
- **No dependencies.** Vanilla HTML / CSS / JS. If you find yourself reaching for a library, the change probably belongs in a separate project.
- **Visual system compliance.** Anything visible must match the palette, shape grammar, type, and spacing conventions documented in the README. See the `:root` block in `index.html` for the canonical token set.

## Before you open a PR

1. Open `index.html` in a browser and verify the change works in all three views (list, focus, grid).
2. Verify the keyboard map in the README is still accurate.
3. Verify the counter still works with zero counters, one counter, and many counters.
4. Verify `localStorage` persistence still works (refresh and confirm state survived).
5. If you changed visible styling, confirm it matches the visual system tokens — no new hex values, no off-grid spacing.

## Commit messages

This repo follows the [Ormus Commit Standard (OCS v1.0)](https://github.com/HermeticOrmus). In short:

- `type(scope): imperative summary` (max 72 chars, no period)
- Types: `feat fix refactor perf docs test style chore build ci revert`
- Body wraps at 72, leads with why
- No emoji, no AI footers, no " and " in the subject

## Reporting bugs

Use the issue templates in `.github/ISSUE_TEMPLATE/`. Include browser, OS, and a reproduction recipe (which view, which key sequence, what you expected, what happened).

## License

By contributing you agree your contribution is licensed under the project's MIT license.
