# Reader (`/mini-translator/`)

The actual reading experience. Loads when the user clicks any article
card on the magazine.

## Files

- `index.html` — the entire reader as a single-file SPA (~250KB,
  ~5000 lines). Inline `<style>` block, inline `<script>` block,
  no external bundles.

## What you can do without a backend

Open `index.html` in a browser. You'll see:

- The header chrome (toolbar at the top with language + size + settings)
- The default English sample text (built into the SPA)
- Click any word → the smart explanation panel slides up (will fail
  to fetch translation — needs an API key)

## What requires an API key

The reader uses **OpenRouter** (a proxy to Claude / Gemini / GPT /
etc.) for the smart word-tap explanations. Without a key:

- Word-tap → loading spinner forever, eventually a 401 error toast
- Translation → may fall back to MyMemory / Google Translate (free
  tiers, no key needed) for some pairs

To get a key:
1. Sign up at https://openrouter.ai
2. Generate an API key in their dashboard
3. Open the reader, click ⚙ (settings)
4. Paste your key into "OpenRouter API key"
5. Save

The key is stored in browser localStorage, never sent anywhere except
to api.openrouter.ai.

**Note:** the constant `DEFAULT_OPENROUTER_KEY` at line ~3139 was
redacted before this handoff (replaced with `""`). The original
project had a hardcoded key for development; that's been removed for
security. Don't add a new hardcoded key — use the settings panel.

## Architecture (so you know what you're editing)

The single-file structure:

```
<head>
  Google Fonts preconnect + stylesheet
  <style> ~1500 lines of CSS </style>
</head>
<body>
  Role banner (admin artifact, ignore)
  Lucide icon defs (SVG sprites)
  Toolbar (header chrome)
  Reader area (where the article text renders, word-by-word tappable)
  Smart explanation panel (slide-out from right)
  Settings modal
  Library bar
  Toast notifications
  <script> ~3500 lines of JS </script>
</body>
```

## Key interaction surfaces (where design wins matter most)

### 1. Toolbar
Top of screen. Language selector, font size A−/A+, settings ⚙,
library bar trigger. Currently a flat row; getting crowded on mobile.

### 2. Reader text
The body text. Every word is wrapped in `<span class="word">`. On tap,
the smart panel opens. **No visual hint that words are tappable** —
deliberate (Plan 7B removed the dashed underline). Could you find a
better hint?

### 3. Smart explanation panel
Slides in from the right (desktop) or up from the bottom (mobile).
Contains:
- Word + part of speech
- Translation in target language
- Pitfall warnings (false friends, etc.)
- Example sentence
- Pronunciation
- Related words

The panel can get crowded. A "minimal" mode toggle could help.

### 4. Phrase mode
Drag-select multiple words → one combined translation. Discovery is
poor (no affordance). Long-press as trigger?

### 5. Settings modal
API key fields for every provider (OpenRouter, OpenAI, Anthropic,
DeepL, LibreTranslate). Intimidating for a typical learner.
Recommended default: hide everything behind one toggle, surface only
OpenRouter (the recommended path).

## Editing CSS

The `<style>` block at the top is the entire CSS. It's organized by
section comments (`/* Header */`, `/* Toolbar */`, etc.). You can
extract it into an external file if that's easier (`<link rel="stylesheet" href="reader.css">`)
— just remember to inline it back when sending changes upstream.

## Editing JS

If you want to redesign interactions (not just visuals), the JS
sections are clearly delineated by comment markers like
`---------- Smart-panel ----------`. The architecture is procedural
(no framework); easy to follow function-by-function.

## Things to check while designing

1. **Mobile portrait** — primary target; resize your browser to test
2. **Long words** — the word-span layout breaks for very long
   compound words (e.g., German); check Slovak / German fixtures
3. **Right-to-left** — Arabic / Hebrew render with `dir="auto"`; check
   they look right
4. **Smart panel overflow** — for languages with long translations,
   the panel scrolls. Could it be more compact?
5. **Loading states** — when the OpenRouter call is in flight, the
   smart panel shows a generic spinner. Better feedback?
