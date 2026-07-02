# Word display overhaul: configurable width, pinned ORP, auto-fit font

**Date:** 2026-07-02
**Status:** Approved (supersedes the original width-only spec)

## Problem

Two related defects in the RSVP word display, plus a feature request:

1. **Long words don't fit.** A word is rendered as `left`/`orp`/`right` spans with no
   `word-break`, on a non-wrapping line, inside `overflow: hidden` ancestors — so a word
   wider than the pane is **clipped** at both ends. The modal is also capped at
   `min(95vw, 780px)`, so on windows wider than ~820px the reading column stops growing at
   780px and wastes horizontal space.
2. **The focus (ORP) letter drifts off the center marker line.** The layout only
   *approximates* centering: `left`/`right` spans have `min-width: 1.5×font` (≈96px at
   64px) and the whole word is centered. This keeps the ORP on the guide only while both
   sides fit within ~96px; for longer words one side grows and the ORP slides off the line.
3. **Request:** make the reading window width configurable.

Verified root cause (two verification passes): both #1 and #2 stem from one under-built
word-display component. On genuinely narrow windows (<~820px) more width barely helps
(95vw already binds); the real levers there are font size and wrapping.

## Design

A single overhaul with four parts:

### 1. Pin the ORP to the marker line

For a single-word chunk, make `left`/`right` **equal flex columns** (`flex: 1 1 0`) with the
`orp` as `flex: 0 0 auto` between them. Equal columns force the ORP glyph to the horizontal
center — dead on the 50% guide — for any word length. The old `min-width: 1.5×font` hack is
removed (`min-width: 0`).

### 2. Per-word auto-fit font, capped at the user's Font size

Each word renders at `min(userFontSize, fitForThatWord)`:

- Words that fit at the user's Font size render at full size — so normal reading looks
  **constant** (no jitter), especially once the window is widened.
- A word too wide to fit shrinks **individually** (only that word), never a session-wide
  shrink. Widths are measured with **canvas `measureText`** *before* painting, so there is
  no flicker.
- Shrinking stops at a **floor** (`MIN_WORD_FONT_SIZE = 20px`, just below the Font-size
  setting's own minimum of 24 so a shrink band always exists). A word that would need to go
  below the floor **wraps** to another line instead — never clipped.
- **Width is the only fit axis.** The modal is content-sized (it grows vertically to fit),
  so height is not constrained. (`fitWordFont` supports an optional shrink-only height cap —
  used by tests — but the modal passes `availableHeight: 0` to disable it, since capping
  against the content-sized container would circularly limit large fonts.)

Multi-word chunks (`chunkSize > 1`) keep the existing centered-group flow but gain one
**uniform** auto-fit size for the whole chunk (straight-sum width constraint).

The fit math is a **pure, DOM-free function** `fitWordFont()` in
`src/services/fontFitter.ts`, unit-tested with vitest (node env, no canvas). All canvas
measurement stays in the modal and passes numbers to it.

### 3. Configurable modal width

Two settings, applied inline on `modalEl` as Obsidian's own custom properties:

- `windowWidth` — percent of window, default **95**, clamp **40–100**.
- `windowMaxWidth` — px cap, default **780**, clamp **0–3000**, **0 = no limit**.

Effective width = `min(windowWidth% of window, windowMaxWidth px)` — Obsidian's native
`min(--modal-width, --modal-max-width)`. The percentage is mapped safely as
`min(<pct>vw, calc(100vw - 4rem))` so 100% never causes a horizontal scrollbar (Obsidian's
`.modal-container` has 64px padding and `vw` includes the scrollbar). `--modal-max-width` is
`<px>px`, or `none` when 0. Defaults 95/780 reproduce today's behavior exactly.

### 4. Recompute triggers

Metrics (available width, font family) are read once in `onOpen` after the width vars are
set, refreshed on `document.fonts.ready` (one cheap recompute once the theme font loads),
and on a **ResizeObserver** (rAF-debounced, width-change-gated — catches pane/leaf resizes,
not just window). Recompute only changes sizes for words that don't fit; fitting words are
unaffected, so it stays constant for normal reading.

## Key constants (exported from `fontFitter.ts`)

- `MIN_WORD_FONT_SIZE = 20`
- `FIT_SAFETY = 0.98` (absorbs `clientWidth` integer-rounding + measure/paint drift; round down)
- `WORD_LINE_HEIGHT = 1.2`

## Out of scope

- Grapheme/RTL/emoji-correct ORP slicing (`orpIndex` is a UTF-16 index today; changing
  slicing without changing ORP calculation would desync — deferred as a separate fix).
- Fixing the pre-existing dead accent-border selector `.speed-reader-modal .modal`.
- Live re-apply of width settings to an already-open modal (applies on next open).

## Verification

- `npm run build` (tsc + esbuild) passes; `npm run lint` passes.
- `npm test` (new `vitest run` script): existing suites + new `fontFitter` (14 cases) and
  `settingsValidator` tests green.
- Manual in Obsidian: long/asymmetric words keep the ORP on the guide; over-long words wrap
  (never clip); width honors settings with no horizontal scrollbar at 100%.
