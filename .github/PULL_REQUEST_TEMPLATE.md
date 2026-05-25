# Pull request

## Summary

<!-- One paragraph: what does this PR change and why? -->

## Type of change

- [ ] Bug fix (non-breaking)
- [ ] New feature (non-breaking)
- [ ] Breaking change (visual or keyboard behavior the user has to relearn)
- [ ] Documentation update
- [ ] Refactor (no observable change)

## Visual system checklist

- [ ] No new hex values — all colors use the `:root` palette tokens
- [ ] No new border-radius values outside `4px` (standard) or `6px` (panels)
- [ ] No pills, no hard squares
- [ ] Spacing uses multiples of `--u` (8px)
- [ ] Numbers, labels, and key hints use the `.mono` class (Cascadia Mono)
- [ ] No emojis added anywhere
- [ ] Motion uses color/glow pulses, not transforms

## Constraint checklist

- [ ] Still a single file (`index.html`)
- [ ] No new dependencies
- [ ] No remote assets (no CDN, no remote fonts)
- [ ] No build step introduced

## Testing notes

<!-- How did you verify this works? Which views, which keys, which counter counts? -->

## References

<!-- Issues, related PRs, design discussions -->
