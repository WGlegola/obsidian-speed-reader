# Configurable reading window width

**Date:** 2026-07-02
**Status:** Approved

## Problem

The speed-reader modal width is hardcoded in `styles.css`:

```css
.speed-reader-modal {
	--modal-width: 95vw;
	--modal-max-width: 780px;
}
```

Effective width is `min(95vw, 780px)`. On wider Obsidian windows the modal
stops growing at 780px, so long words at large font sizes wrap onto multiple
lines and break the optimal-recognition-point alignment. Users have no way to
widen the reading window.

## Goal

Let users control the reading window width from plugin settings, while still
allowing a fixed, comfortable reading column for those who prefer it (the
current behavior).

## Model

Reuse Obsidian's native modal sizing, which is:

```
effective width = min(--modal-width, --modal-max-width)
```

Expose both as settings:

- `windowWidth` — percentage of the Obsidian window (`--modal-width`, in `vw`).
- `windowMaxWidth` — absolute cap in pixels (`--modal-max-width`). `0` means
  no limit.

So `effective width = min(windowWidth% of window, windowMaxWidth px)`.

This single mechanism covers every case:

| Use case | windowWidth | windowMaxWidth |
| --- | --- | --- |
| Fixed column (today's behavior, **default**) | 95 | 780 |
| Full / responsive width | 100 | 0 |
| Wider but still capped column | 95 | 1200 |

Defaulting to `95` / `780` reproduces the current behavior exactly, so existing
users see no change on upgrade.

## Changes

### 1. Settings data — `src/types.ts`

Add to `SpeedReaderSettings`:

```ts
windowWidth: number;     // percentage of window
windowMaxWidth: number;  // px, 0 = no limit
```

Add to `DEFAULT_SETTINGS`:

```ts
windowWidth: 95,
windowMaxWidth: 780,
```

### 2. Validation — `src/services/settingsValidator.ts`

Add to the returned object:

```ts
windowWidth: clamp(Math.round(toNumber(settings.windowWidth, DEFAULT_SETTINGS.windowWidth)), 40, 100),
windowMaxWidth: clamp(Math.round(toNumber(settings.windowMaxWidth, DEFAULT_SETTINGS.windowMaxWidth)), 0, 3000),
```

The `0` lower bound preserves the "no limit" sentinel. Old stored configs that
lack these keys receive defaults via the existing
`{ ...DEFAULT_SETTINGS, ...raw }` merge.

### 3. Settings UI — `src/settings.ts`

Under the existing **Display** heading, add two sliders via the existing
`addSliderWithInput` helper:

- **Reading window width** — "Width of the reading window as a percentage of
  the Obsidian window." min `40`, max `100`, step `5`.
- **Maximum width** — "Maximum width in pixels. Set to 0 for no limit." min `0`,
  max `3000`, step `10`.

Each `onChange` sets the corresponding setting and calls
`this.plugin.saveSettings()`, matching the other sliders.

### 4. Apply to modal — `src/ui/readerModalView.ts`

In `onOpen()`, alongside where `--speed-reader-font-size` is set, set the width
variables on `modalEl` (which carries the `.speed-reader-modal` class):

```ts
modalEl.style.setProperty('--modal-width', `${this.settings.windowWidth}vw`);
modalEl.style.setProperty(
	'--modal-max-width',
	this.settings.windowMaxWidth > 0 ? `${this.settings.windowMaxWidth}px` : 'none'
);
```

`max-width: none` removes the cap so the percentage fully governs. Inline
styles always win over the CSS fallback.

Applies on next modal open, consistent with how font size and ORP color are
handled today (no live resize of an already-open modal).

### 5. CSS — `styles.css`

No change. The existing `--modal-width: 95vw; --modal-max-width: 780px;`
remains as a fallback and already matches the new defaults.

### 6. README

Add a one-line mention of the new **Display** settings (reading window width
and maximum width).

## Verification

- `npm run build` succeeds (typecheck + bundle).
- `npm run lint` passes.
- Manual: with width `100%` / max `0`, confirm no horizontal scrollbar appears
  on a wide window; if Obsidian's modal margins cause slight overflow, trim the
  `vw` mapping slightly.
- Manual: default install (95% / 780px) looks identical to the previous
  release.

## Out of scope

- Live resizing of an already-open modal.
- Automated tests (the project has no validation test suite today; not adding
  one for this change).
- Height / font-size interactions beyond the width fix.
