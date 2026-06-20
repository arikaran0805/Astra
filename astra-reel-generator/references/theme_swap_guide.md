# Theme Swap Guide

This documents the exact color substitutions used to derive the light-blue Python
Notes theme (`template_blue.html`) from the original warm-amber SQL theme
(`template_amber.html`). Use this same pattern — find every occurrence of the old
theme's colors and replace with a new accent color's equivalents — when deriving
a theme for any future language.

## Why this approach

Rather than writing a new Notes window from scratch per language, it's far more
reliable to take a known-working themed template and do a systematic find/replace
of every color reference. This guarantees the new theme inherits all the layout
fixes (status bar position, minimap sizing, fixed pixel heights) without
re-introducing bugs that were already solved.

## The exact substitution table (amber → blue)

| Element | Amber (SQL) value | Blue (Python) value |
|---|---|---|
| Paper background | `#fdf9f0` | `#f4f8fb` |
| Title bar gradient start | `#e8e0cc` | `#dde9f2` |
| Title bar gradient end | `#ddd5bc` | `#cfe0ee` |
| Toolbar background | `#f0e8d5` | `#e8f0f7` |
| Toolbar border | `#d8ccaa` | `#c2d9ea` |
| Title bar border | `#c5bb9e` | `#bdd6e9` |
| Toolbar separator | `#c8b888` | `#a9c8e0` |
| Star icon / heading accent | `#c8860a` | `#3776AB` |
| Date stamp text | `#b09060` | `#7a9bb8` |
| Notes file icon stroke | `#9a7010` | `#2d5d87` |
| Main heading text | `#2a1a00` | `#16344d` |
| Handle / link accent | `#b87000` | `#3776AB` |
| Signature italic text | `#5a3a00` | `#3a6f94` |
| Divider line | `rgba(150,120,60,0.5)` | `rgba(55,118,171,0.35)` |
| Toolbar button hover/active bg | `rgba(120,90,30,0.12)` / `rgba(200,140,20,0.18)` | `rgba(55,118,171,0.1)` / `rgba(55,118,171,0.15)` |
| Misc secondary text | `#6a5030` | `#2d5d87` |

## How to apply this for a new language

1. Pick the new accent color (e.g. a violet `#7C5CBF` for a hypothetical new language).
2. Take whichever existing template is closest in structure (`template_amber.html` is the canonical original).
3. Run a `sed` pass substituting each row above, but swap in the new accent
   color wherever `#3776AB` appears in this table, and derive lighter/darker
   tints of the new color for the paper background, title bar gradient, etc.
   (roughly: paper background should be a very light, low-saturation tint of
   the accent; title bar gradient two slightly-deeper tints of that; heading
   accent text should be the full-saturation accent color itself).
4. Re-render and visually check against the checklist in `known_pitfalls.md`
   before considering the new theme done.

## Example sed command pattern (from the actual Python derivation)

```bash
sed -i \
  -e 's/#fdf9f0/#f4f8fb/g' \
  -e 's/#e8e0cc/#dde9f2/g' \
  -e 's/#ddd5bc/#cfe0ee/g' \
  -e 's/#f0e8d5/#e8f0f7/g' \
  -e 's/#d8ccaa/#c2d9ea/g' \
  -e 's/#c5bb9e/#bdd6e9/g' \
  -e 's/#c8b888/#a9c8e0/g' \
  -e 's/#c8860a/#3776AB/g' \
  -e 's/#b09060/#7a9bb8/g' \
  -e 's/#9a7010/#2d5d87/g' \
  -e 's/#2a1a00/#16344d/g' \
  -e 's/#b87000/#3776AB/g' \
  -e 's/#5a3a00/#3a6f94/g' \
  -e 's/rgba(150,120,60,0.5)/rgba(55,118,171,0.35)/g' \
  template_amber.html > template_newcolor.html
```

Note: the code-block syntax highlighting colors (the VS Code Dark+ palette —
`#dcdcaa`, `#ce9178`, `#569cd6`, etc.) do NOT change between themes — those stay
fixed across every language since they represent the code itself, not the Notes
paper styling.

## Signature block contrast (important — apply to every new theme)

The bottom "Follow @unlockmemory.official... — Astra, Guardian of Reason"
signature block has previously shipped with too-light text against the paper
background (insufficient contrast at small sizes, especially the italic
signature line). When deriving a new theme, do NOT just lightly tint the
signature text the same way as other paper-toned elements — keep it
**significantly darker and bolder** than you might expect:

- Main signature text color: a near-black shade of the accent hue (e.g. for
  blue: `#0a1f30`; for amber: `#1a0e00`) — NOT a medium-tone tint
- Font weight: 600 for body text, 800 for the @handle specifically
- Font size: 19px minimum (not 18px) for this block specifically

This was a real bug reported by the end user after shipping — always sanity
check this block's contrast against the paper background before considering a
new theme done.
