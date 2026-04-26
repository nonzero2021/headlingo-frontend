# Headlingo — Consumer Frontend (Designer Handoff)

This repo contains the **two consumer-facing surfaces** of Headlingo —
the language-learning reader app — packaged for design review.

The full product has an admin / operator console too, but those
surfaces are not in scope for design work and are not included here.

## What's in here

```
.
├── README.md            ← this file
├── design-brief.md      ← what to look at, where to focus
├── magazine/            ← the public-facing reading list (route: /)
│   ├── index.html        ← statically rendered, drop in a browser to view
│   ├── magazine.css      ← all the styling, edit freely
│   └── README.md         ← what's static vs dynamic on this page
└── reader/              ← the reader UI (route: /mini-translator/)
    ├── index.html        ← single-file SPA, drop in a browser to view
    └── README.md         ← interactions + customization points
```

## How to view

Just open the HTML files in a browser:

```
open magazine/index.html      # macOS
xdg-open magazine/index.html  # Linux
start magazine/index.html     # Windows
```

Both pages render fully without any backend / build step. **No
`npm install`, no Node.js**, just open and view.

### Caveats when viewing locally

- **Magazine card thumbnails**: the cards reference Guardian/BBC/etc.
  CDN images via absolute https:// URLs. They should load fine over
  the public internet from a `file://` origin in most browsers. If
  they don't, your browser is being strict — try Chrome.
- **Magazine card links**: every card links to
  `/mini-translator/?article=…`. Without the backend running, those
  URLs 404. Card visuals + interactivity (sort, filter, hero) work
  regardless.
- **Reader (mini-translator)**: opens with a default English sample
  text. Word-tap explanation requires an OpenRouter API key (see
  reader/README.md). The visual layout / typography / icons / chrome
  all work without one.

## Tech stack (just so you know)

- **Magazine** is server-rendered HTML from Node/TypeScript. The HTML
  here is the actual output of that renderer, captured statically.
  CSS is plain CSS (no preprocessor, no framework).
- **Reader** is a single-file vanilla JS SPA (~250KB). No framework.
  Inline `<style>` block, inline `<script>` block.

Both surfaces use a **light, magazine-style theme** distinct from the
admin's dark theme. The font is Jost (Google Fonts).

## Design system tokens (quick reference)

```
Colors:
  Background:       #FAF4E3 (warm cream)
  Card surface:     #FFFFFF
  Text primary:     #2B2B2B
  Text secondary:   #6B6B6B
  Brand green:      #2AB97B  ← used for CTAs and accents
  Brand green (dark): #1F8E5C
  Border / divider: #E2D9C1

Type:
  Family:           Jost, ui-sans-serif
  Weights used:     400, 500, 600

Radii:
  Cards:            14px
  Pills/chips:      999px (full)
  Inputs:           8px

Role banner (top of viewport, sticky):
  📖 READER → green (#2ea043) on white
```

## What the designer should do

See `design-brief.md` for the open problems and where attention is
welcome.

## How to send changes back

Open a PR with your CSS changes (or a doc describing the desired
changes if HTML-altering). The user will port your CSS edits into the
live system manually — the magazine.css here corresponds 1:1 with the
`LIGHT_CSS` constant in the live server.

## License

Internal handoff. All rights reserved by the project owner.
