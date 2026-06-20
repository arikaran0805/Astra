# Known Pitfalls — Read Before Debugging

These are real bugs encountered while building and iterating on this template.
If a rendered image looks wrong, check this list before re-deriving a fix from
scratch — all three of these have already happened once and have known root
causes.

## Pitfall 1: Status bar appears mid-screen instead of at the bottom

**Symptom:** The blue VS Code status bar (`» main ... Python 3.12.0 UTF-8 ...`)
renders directly below the tab bar instead of at the very bottom of the 1920px
canvas. The code area appears almost completely empty/black.

**Root cause:** The `<div class="statusbar">` was nested *inside* the still-open
`<div class="vscode-body">` instead of being a sibling that comes after it closes.
Because `.vscode-body` is `display: flex`, this squeezes the status bar onto the
same row as the sidebar/editor (as a flex item with near-zero width) rather than
letting it stack below as a separate block.

**Fix:** Make sure the HTML closes `.vscode-body` BEFORE opening `.statusbar`:

```html
<div class="vscode-body">
  <div class="activity-bar">...</div>
  <div class="sidebar">...</div>
  <div class="editor">...</div>
</div>  <!-- vscode-body MUST close here -->

<div class="statusbar">...</div>  <!-- statusbar is a sibling, not a child -->
```

**How to verify it's fixed:** Use the `view` tool on the rendered PNG and confirm
the blue strip sits flush against the bottom edge of the image, and that code
lines are visible filling the space between the Notes window and both the top
and bottom of the canvas.

**Debugging technique that found this:** When the bug isn't obvious from reading
the CSS, extract the actual `<style>` and `<body>` blocks from the HTML file into
an isolated test file, load it with Playwright, and use `page.evaluate()` to read
`getBoundingClientRect()` on each suspect element. Compare the `top` value of
`.statusbar` against `.vscode-body` — if they're equal, the status bar is
rendering inside/alongside the body rather than below it, confirming this exact
bug.

## Pitfall 2: Minimap looks like chunky disconnected bars instead of a smooth overview

**Symptom:** The thin colored minimap strip on the right edge of the VS Code
editor renders as a handful of thick, jagged, unevenly-spaced bars instead of
many thin proportional lines.

**Root cause:** Two compounding issues —
1. Too few `.mm` line elements were defined relative to how many actual code
   lines exist (e.g. only 25 minimap lines for 66 code lines), so each one
   rendered abnormally tall/spaced to fill the container.
2. `.minimap` wasn't `display: flex; flex-direction: column`, so without an
   explicit layout mode the line heights weren't reliably controlled.

**Fix:**
- Set `.minimap { display: flex; flex-direction: column; }`
- Set each `.mm` line to a small fixed height (`height: 2px`) with
  `flex-shrink: 0` so it can't be stretched
- Provide roughly one `.mm` div per actual code line (don't need to be exact,
  but should be in the same ballpark — e.g. 60-70 minimap divs for 60-70 code
  lines), with blank/zero-width ones for empty code lines

## Pitfall 3: Image overflows or appears tiny when imported into DaVinci Resolve (or any video editor)

**Symptom:** A generated overlay (like a CTA popup) either stretches past the
edges of the vertical timeline, or appears as a small image floating in the
center of a much larger black canvas.

**Root cause:** The PNG was exported at a different resolution than the video
timeline (e.g. a popup card exported as a tight 1080×420px crop, then dropped
into a 1080×1920px timeline). Video editors handle a resolution mismatch by
either auto-stretching to fill (causing overflow) or centering at native size
(causing the "tiny floating image" look), depending on the per-clip import
settings — neither is desirable.

**Fix:** Always export full-canvas overlays at the exact same resolution as the
target timeline (1080×1920), with the actual visual content (e.g. a popup card)
positioned correctly within that full canvas via CSS `position: absolute`, and
everywhere else left fully transparent (verify with
`img.getpixel((x,y))` showing `(0,0,0,0)` in fully transparent regions, e.g. via
PIL in Python: `Image.open(path).getpixel((10,10))` should be `(0, 0, 0, 0)` for
a properly transparent corner). This way the overlay drops directly onto any
1080×1920 timeline with zero Transform/Zoom adjustments needed.

## General render verification checklist

Before shipping any rendered PNG from this skill, visually check (via the `view`
tool) for all of the following:

- [ ] Blue VS Code status bar sits flush at the very bottom of the canvas
- [ ] Code is visible above AND below the floating Notes window (not just one side)
- [ ] Minimap shows many thin proportional lines, not a handful of thick bars
- [ ] The Notes window's code block text is large enough to read clearly on a
      phone screen (font-size ~26-38px depending on how many lines)
- [ ] No leftover/duplicate closing `</div>` tags — if in doubt, run:
      `python3 -c "import re; c=open('FILE.html').read(); print(len(re.findall(r'<div', c)), len(re.findall(r'</div>', c)))"`
      and confirm the two numbers match
