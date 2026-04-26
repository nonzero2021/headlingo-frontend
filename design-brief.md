# Design brief

## What Headlingo is

A reading app for language learners. Each article in the library has
been processed through a pipeline (clean → anonymize → rephrase → 10
CEFR-graded levels) so a learner can read at their own level — A1
beginner through C1 advanced.

The two surfaces in this handoff:
1. **Magazine** (`/`) — discovery / browse / continue-reading
2. **Reader** (`/mini-translator/`) — the actual reading experience

The admin / operator console is separate and not in scope.

## Audience

- **Primary**: language learners (adults), reading at any CEFR level
- **Reading frequency**: probably daily, 5-30 minutes per session
- **Devices**: mostly mobile, some desktop (no specific data)
- **Languages**: UI is currently English-only; reader content can be
  any language

## Constraints

- **No build step**: pure HTML + CSS + vanilla JS. Designer changes
  to CSS port directly back into the live system.
- **One web font** (Jost, currently). Adding more is fine but stay
  light — slow networks matter for daily readers.
- **Server-side rendering** for magazine — interactive states need
  to be expressible in CSS or vanilla JS, not React/Vue.

## Open design questions

### Magazine

1. **Hero card** — currently the most-recent article with a thumbnail
   becomes the hero. JS swaps it to a "Continue reading" hero if
   localStorage has a `lastRead` entry. Is this the right entry-point
   pattern? Other options:
   - Daily editor's pick (pinned)
   - "Today's reading" suggestion based on user's last level
   - Multi-card carousel
2. **Card design** — every card has source-tag, date, optional
   thumbnail, title, optional byline, level chips. Heavy with info
   density. Could lean more visual?
3. **Filtering** — there are pills for source filter + CEFR level
   chips + topic chips. Three filter dimensions; might be too many
   for a learner to grok. Recommend a single dominant axis?
4. **Empty state** — when no articles published, shows "No articles
   yet." with a "✍ Paste an article to seed the library" link.
   Probably an admin-leaning copy; how should the consumer experience
   this differently?
5. **Continue-reading affordance** — currently a small `data-progress`
   bar at the bottom of cards user has started. Visible enough?

### Reader (mini-translator)

1. **Header chrome** — toolbar at top with: language selector, font
   size A-/A+, settings, library bar. Quite a lot. Worth grouping?
2. **Word-tap UX** — every word is tappable (cursor:pointer). On tap,
   a "smart explanation" panel slides up from the right with
   context-aware translation/pitfall info. Currently no visual hint
   that words ARE tappable (Plan 7B explicitly removed the dashed
   underline that used to indicate this). Is there a better hint?
3. **Smart explanation panel** — slide-out panel on the right (desktop)
   or bottom (mobile). Contains the explanation, a pitfall warning,
   and various subsections. The panel can get crowded. Worth a
   minimal/dense mode toggle?
4. **Phrase-mode** — user can drag/select multiple words for a phrase
   translation. Discovery is poor (no visible affordance). Is
   long-press a better trigger?
5. **Settings modal** — currently lists every API provider's key
   field. For a learner, this is intimidating. Better default state?

### Cross-surface

1. **Role banner at top** (`📖 READER — what your users see`, green) —
   that's an admin-only artifact (see `static-banner` note in
   reader/README.md). Designer should ignore it. It won't appear
   when a real consumer opens the app.

## Things NOT to change

- Brand color (#2AB97B — the green) — locked in
- "Magazine"/"Reader" naming — locked in
- Routes (URLs) — backend depends on them
- Light, magazine-style theme — distinct from admin's dark theme by
  design (Plan 10)

## Things very welcome to change

- All other CSS
- Card layout / hierarchy / metadata placement
- Empty states / error states
- Mobile breakpoints (currently a hard 600px cutoff in places)
- Typography scale + line-height
- Color palette beyond the brand green
- Iconography (currently a mix of emoji + Lucide SVGs in the reader)
- Microcopy (button labels, hints, placeholders)
- Animations / transitions

## Deliverable format

Either:
- **PR against this repo** with the CSS/HTML changes
- **Markdown doc** describing the changes desired (the user will
  implement)
- **Figma frames** showing target layouts

Whatever's easiest for you. PRs preferred for CSS-only changes.
