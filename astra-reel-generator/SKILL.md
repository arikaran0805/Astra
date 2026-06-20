---
name: astra-reel-generator
description: Generate "Astra's Challenge" Instagram reel images for the UnlockMemory brand — a VS Code scene with a floating Apple Notes window showing a coding challenge (Python, SQL, or any other language). Trigger on bare "/astra" (show available commands), "/astra add {language}", "/astra create {language}" (e.g. "/astra create python"), "/astra info {language}", "/astra info list" (show every registered language), or plain requests to create/make/build an "Astra reel," "Astra challenge," or coding-challenge Instagram post for UnlockMemory/Astra — even without slash syntax. Also trigger when the user wants to add a new programming language, asks what number/colour/template a language uses, wants to see all languages at once, or wants a caption and hashtags for an Astra reel. Use proactively whenever Astra, UnlockMemory, InterviewUnlocked, or coding interview reels for Instagram come up.
---

# Astra Reel Generator

Generates 1080×1920px (Instagram Reels ratio) background images showing a VS Code desktop scene with a floating, color-themed Apple Notes window containing a coding challenge question — for the `@unlockmemory.official` Instagram brand, hosted by the character **Astra, Guardian of Reason**.

This skill is command-driven. Four commands cover the whole workflow:

- **`/astra`** (bare, no arguments) — show the list of available commands
- **`/astra add {language}`** — register a new programming language with its own color
- **`/astra create {language}`** — generate a new challenge reel for an existing language
- **`/astra info {language}`** — look up a language's name, colour, reel count, and template file
- **`/astra info list`** — show every registered language at once

Plain-language requests ("make a Python reel", "I want a new SQL question", "what colour is SQL", "how many Python reels have I made") should be interpreted as equivalent to these commands — don't require the user to type the slash syntax literally, but follow the exact workflow below either way.

## CRITICAL RULE: the VS Code background never changes

The VS Code portion of every reel (macOS title bar, tab bar, sidebar, the `query.py` pipeline code, status bar) is **permanent set dressing** and must never be edited, replaced, or "improved" — only the Apple Notes window content changes between reels. If a user says "don't touch VS Code," that confirms this rule; if they explicitly ask to change the VS Code area itself, confirm with them first since it's a deliberate departure from the established look.

---

## Command 0: `/astra` (bare, no arguments)

Triggered by: a message that is just `/astra`, or "what can you do", "what commands does Astra have", "help" in the context of this skill.

Respond with a short, scannable list of available commands — read `assets/language_registry.json` first so the example languages mentioned are real, current ones rather than generic placeholders. Format like:

```
Astra Reel Generator — available commands:

/astra add {language}     → register a new language with its own colour
/astra create {language}  → generate a new challenge reel (e.g. /astra create python)
/astra info {language}    → see a language's colour, reel count, and template
/astra info list          → see every registered language at once

Currently tracked: Python (#{N} posted), SQL (#{N} posted)
```

Do not proceed to actually running any other command after this — just show the list and stop, waiting for the user's next message.

---

## Command 1: `/astra add {language}`

Triggered by: `/astra add {language}`, "add a new language", "I want to add JavaScript/Java/etc to the series", or similar.

### Step 1 — Ask for the language name

If not already given, ask: *"What language do you want to add?"*

### Step 2 — Check the registry

Read `assets/language_registry.json`. Look up the language name (case-insensitive, also check common aliases like "JS"/"JavaScript", "Postgres"/"SQL").

**If the language already exists**, do NOT add it again. Instead, respond with its full existing details, formatted like:

```
{Display Name} is already in the series ✅

Colour: {accent_color} ({plain-English colour name})
Challenges posted: #{last_challenge_number}
Theme: {theme}
```

Then stop — do not proceed to color selection or registry writes.

### Step 3 — If genuinely new, suggest colors

Read `color_palette_used` in the registry — these are colors already claimed and must not be reused or closely matched. Read `color_suggestions_for_new_languages` for candidate options.

Pick the **2-3 candidates** from that list that are most visually distinct from every color in `color_palette_used` (favor maximum perceptual difference). If none of the pre-listed suggestions are sufficiently distinct anymore (e.g. the palette is getting crowded after several languages), propose a fresh hex value yourself, reasoning explicitly about hue separation from existing colors.

Important: **the new color's only job is to be visually distinct from existing languages in this series — it does NOT need to match that language's real-world brand color.** If a language's typical brand color would clash with an existing one (e.g. a new language is traditionally orange but SQL already owns amber), deviate from the real-world color and pick something distinct instead. Distinctiveness from the existing palette always wins.

Present the candidates with the `ask_user_input_v0` tool (single_select, 2-4 short labelled options, e.g. "Violet `#7C5CBF`", "Forest green `#2E7D4F`", "Teal `#1690A0`") so the user picks one rather than the skill unilaterally deciding.

### Step 4 — Derive the new theme

Once a color is chosen, derive a new themed Notes template following the exact substitution pattern in `references/theme_swap_guide.md` (take `template_amber.html` as the structural base, swap every mapped color to tints/shades of the new accent color). Save as `assets/template_{colorname}.html`.

### Step 5 — Register it

Add a new entry to `assets/language_registry.json` under `languages`, matching the shape of existing entries exactly:

```json
"newlang": {
  "display_name": "NewLang",
  "accent_color": "#HEXVALUE",
  "secondary_color": "#HEXVALUE",
  "comment_syntax": "//",
  "theme": "descriptive_name",
  "template_base": "template_{colorname}.html",
  "last_challenge_number": 0,
  "used_questions": []
}
```

Also append the new accent color to `color_palette_used`.

Confirm to the user: *"{Display Name} added — accent colour {hex}. Ready whenever you want to run `/astra create {language}`."*

---

## Command 2: `/astra create {language}`

Triggered by: `/astra create python`, `/astra create sql`, "make a new Python reel", "I want a SQL question", etc.

### Step 1 — Resolve the language

Look up the language in `assets/language_registry.json`. If it doesn't exist yet, tell the user and suggest running `/astra add {language}` first — do not silently invent a color or theme here; language registration only happens via Command 1.

### Step 2 — Offer three difficulty-tiered question options, with a user-supplied option

Generate **three candidate questions** for that language, at three difficulty tiers:

1. **Simple** — a short, single-concept gotcha (1-2 lines), approachable even for newer learners
2. **Tricky** — a more layered gotcha requiring 2-3 lines of reasoning, the kind that splits a comment section
3. **Mind-bending** — a genuinely hard, multi-step or compound gotcha that even experienced developers might get wrong

For each candidate, give the actual code snippet AND a one-line annotation comment explaining *why* it's tricky (this is for the user's benefit when choosing — it is NOT shown in the final rendered image). Example format:

```
1. SIMPLE
   print(bool("0"))
   → "0" is a non-empty string, so this is truthy — trips up people expecting it to mirror Python's falsy 0.

2. TRICKY
   a = [1, 2]; b = a; b.append(3)
   print(a)
   → b is a reference, not a copy — a changes too. Catches people who think variables always copy on assignment.

3. MIND-BENDING
   print([x for x in range(3)] == [0, 1, 2] == list(range(3)))
   → chained comparisons aren't pairwise the way most people read them — but here it actually works out true. Ask if they can explain why, not just guess the output.
```

Check `used_questions` for that language in the registry first, and avoid generating something too similar to a question already used.

Present these via `ask_user_input_v0` as a single_select with the three tier labels, PLUS a fourth option: **"I'll write my own"**.

### Step 3 — Handle the user's choice

- If they pick one of the three generated options: proceed to generation with that question.
- If they pick "I'll write my own": ask them to paste their code snippet directly, and use that verbatim (still verify it's syntactically sane for the target language, but don't alter their question's intent).

### Step 4 — Generate the HTML

Copy the language's `template_base` (from the registry) to a working file, e.g. `/home/claude/{language}_challenge_{n}.html`, where `{n}` is `last_challenge_number + 1`.

Within that copy, edit ONLY the content inside the Apple Notes `<div class="notes-window">` block:

1. Series label: `Astra's {Display Name} Challenge #{N}`
2. Question heading text (match phrasing convention: "What does this print?" for most languages, "What does this return?" reads more naturally for SQL — use judgement per language)
3. The code block — syntax-highlight the new question using the color conventions in the "Syntax highlighting reference" section below

### Step 5 — Render to PNG

```bash
cat > /home/claude/render_temp.js << 'EOF'
const { chromium } = require('playwright');
const path = require('path');
(async () => {
  const browser = await chromium.launch({
    executablePath: '/opt/pw-browsers/chromium-1194/chrome-linux/chrome',
    args: ['--no-sandbox', '--disable-setuid-sandbox']
  });
  const page = await browser.newPage();
  await page.setViewportSize({ width: 1080, height: 1920 });
  await page.goto('file://' + path.resolve('/home/claude/{language}_challenge_{n}.html'), { waitUntil: 'networkidle', timeout: 20000 });
  await page.waitForTimeout(2500);
  await page.screenshot({ path: '/home/claude/{language}_challenge_{n}.png', fullPage: false, clip: { x: 0, y: 0, width: 1080, height: 1920 } });
  await browser.close();
  console.log('Done!');
})();
EOF
node /home/claude/render_temp.js
```

**Before shipping**, visually verify via the `view` tool against the checklist in `references/known_pitfalls.md` (status bar at bottom, code visible above/below Notes, minimap looks like thin proportional lines not chunky bars). Fix root causes from that file if something looks wrong — don't re-derive fixes from scratch.

### Step 6 — Copy to outputs and present

```bash
cp /home/claude/{language}_challenge_{n}.png /mnt/user-data/outputs/astras_{language}_challenge_{n}.png
```

Use `present_files` to share it.

### Step 7 — Update the registry

After the image is generated (or after the user confirms they're happy with it, your judgement on timing), update `assets/language_registry.json`:
- Increment `last_challenge_number` for that language
- Append the question's short description to `used_questions`

If the user explicitly says a question was skipped/shelved/not actually posted, log it in `used_questions` with a `(SHELVED - not yet posted)` note and do NOT increment the counter.

### Step 8 — Offer caption and hashtags

Ask if the user wants a caption + hashtag set for this challenge (don't generate unprompted — it's a nice-to-have, not automatic). If yes, follow the established voice:

- Open with a short, punchy hook related to the question's surprise factor — don't reveal the answer
- 1-2 lines building intrigue
- "Comment your answer below 👇" / "No running it. Reason it out first."
- "Follow @unlockmemory.official for the explanation."
- "— Astra's {Language} Challenge #{N} | #InterviewUnlocked"

Hashtags: mix of `#InterviewUnlocked`, `#{Language}Interview`, `#Learn{Language}`, `#{Language}Tips`, generic coding/career tags (`#CodingInterview`, `#TechInterview`, `#100DaysOfCode`, `#DevLife`, `#CodeEveryDay`, `#SoftwareEngineering`), and `#unlockmemory`. Aim for ~18-20 tags total. Tell the user to drop hashtags in the first comment rather than the caption itself.

---

## Command 3: `/astra info {language}`

Triggered by: `/astra info python`, `/astra info sql`, "what colour is Python", "how many SQL reels have I made", "what template does Python use", or similar lookup questions about a specific language.

This command has two modes: looking up **one specific language**, or — when `{language}` is literally the word `list` (i.e. `/astra info list`) — listing **every registered language at once**.

### Mode A — `/astra info list`

Triggered by: `/astra info list`, "show me all languages", "what languages do you have", "list every language in the series", or similar requests for the full set rather than one specific language.

Read `assets/language_registry.json` and list every entry under `languages`, one per line, in this format:

```
Astra's Challenge series — all languages:

{Display Name}   {accent_color} ({plain-English colour name})   #{last_challenge_number} posted
{Display Name}   {accent_color} ({plain-English colour name})   #{last_challenge_number} posted
...
```

Keep each language to one line — name, colour, reel count. Don't expand into the full four-line format from Mode B for every entry; that's reserved for single-language lookups where there's room to be more detailed. If there's only one language registered, still use this same list format rather than redirecting to Mode B.

### Mode B — `/astra info {specific language}`

#### Step 1 — Look up the language

Read `assets/language_registry.json`. Match the language name case-insensitively, checking common aliases (e.g. "JS" → JavaScript, "Postgres" → SQL) the same way Command 1 does.

#### Step 2 — Respond, or say it doesn't exist yet

**If found**, respond with exactly these four details, nothing more:

```
{Display Name}

Colour: {accent_color} (plain-English colour name)
Reels created: #{last_challenge_number}
Template: {template_base}
```

Keep it to just those four lines — name, colour, reel count, template. Don't add the full `used_questions` list or other registry internals unless the user specifically asks for more detail.

**If not found**, say so plainly and suggest `/astra add {language}` to register it — do not invent placeholder details for a language that isn't registered.

---

## Syntax highlighting reference

Reuse these exact VS Code Dark+ hex values for any question's code block, regardless of language, so visual consistency holds across the whole series:

| Token type | Color |
|---|---|
| Keywords (`def`, `class`, `for`, `SELECT`, `WHERE`, language-specific control keywords) | `#c586c0` (general) or the language's own `accent_color` from the registry for language-specific keywords (e.g. SQL keywords use `#E97627`) |
| Built-in functions (`print`, `len`, `COUNT`) | `#dcdcaa` |
| Strings | `#ce9178` |
| Numbers | `#b5cea8` |
| Comments | `#6a9955` (italic) |
| Variable names | `#9cdcfe` |
| Module/class/table names | `#4fc1ff` or `#4ec9b0` |
| Plain punctuation/operators | `#d4d4d4` |
| Booleans/None/True/False/NULL | `#569cd6` |

For a brand-new language, map its keywords sensibly onto this same palette using your own knowledge of that language's syntax — the goal is internal consistency with the existing look, not matching any specific external editor theme exactly.

## Tracking challenge numbers

Each language has its own independent counter (Python #1, #2, #3... and SQL #1, #2, #3... are tracked separately, never merged into one shared sequence). This is intentional — it makes the color-coding system doubly clear and lets each language's series grow independently.

## Reference files

- `references/theme_swap_guide.md` — exact hex color mappings used to derive the blue Python theme from the amber SQL theme; follow this same pattern for any new language's theme
- `references/known_pitfalls.md` — specific layout bugs encountered while building this template (status bar nesting bug, minimap stretching, video-editor canvas-size mismatch) and how they were fixed; read this before debugging any rendering issue rather than re-discovering them from scratch
