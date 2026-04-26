# Magazine (`/`)

The public-facing reading list. The first thing a learner sees.

## Files

- `index.html` — statically rendered with real library content
  captured at handoff time
- `magazine.css` — all the styling (~7.8KB)

## What's static (visible here) vs dynamic (server-rendered live)

### Static — what you see in `index.html`

- Header (📖 READER banner — admin-only artifact, ignore for consumer
  design — see note below)
- Magazine head (`Read` title)
- **Hero card** (the big featured story at the top)
- All article **cards** in the grid (with thumbnails, titles, source
  tags, dates, level chips, topic chips)
- Empty state (only shown when 0 cards)
- Footer

### Dynamic — what the live server adds (you don't see here)

- **"Continue reading" hero** — JS swaps the static hero out if
  `localStorage.lastRead` exists, replacing the title with the
  in-progress article + a progress bar
- **Filter pills** (CEFR level, topic, source) — JS hides cards
  matching the filter
- **Sort** (newest / oldest) — JS reorders cards
- **Search** — JS filters by typed query
- **Bookmark icon** on each card — JS toggles localStorage state +
  visual fill
- **Reading progress bar** under cards user has started — JS reads
  localStorage progress + sets card width

For your design review, the static HTML is enough — interactive states
can be designed in Figma / docs.

## Note on the role banner

Every page in this handoff has a green sticky banner at the top
that says `📖 READER — what your users see`. **That's an
admin-only artifact** from Plan 10 (operator vs consumer
disambiguation). Real consumers don't see it. You can:

- Ignore it for design review
- Or strip it from `index.html` if it bothers you (search for
  `class="role-banner"` and delete the div)

## Editing CSS

`magazine.css` is hand-written, single-file, no preprocessor. Edit
freely. The selectors map roughly to:

- `.mag-head` — page header
- `.mag-nav` — top-right admin link
- `.mag-hero` — featured card
- `.mag-grid` — the cards grid container
- `.mag-card` — individual story card
- `.mag-card .thumb`, `.title`, `.byline`, `.meta`, `.cefr-badge`,
  `.topic-chip`, `.read-mark`, `.bookmark-mark`, `.progress` —
  card sub-elements
- `.mag-empty` — empty-state placeholder
- `.mag-footer` — bottom footer
- `.mag-card.hidden`, `.mag-section.hidden` — filter result states

## Things to check while designing

1. **Empty state** — currently buried under static content; make sure
   you can see it by setting `display: none` on `.mag-grid` + `.mag-hero`
2. **No-thumbnail cards** — some cards lack thumbnails; the layout
   needs to handle that gracefully
3. **Long titles** — some real titles are 100+ chars; check overflow
4. **Mobile** — there's a `@media (max-width: 600px)` block but it's
   minimal. Audit + improve.
5. **Dark mode** — currently none. Worth considering.
