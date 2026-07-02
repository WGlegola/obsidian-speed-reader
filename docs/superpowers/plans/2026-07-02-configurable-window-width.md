# Word Display Overhaul Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:subagent-driven-development or superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Pin the ORP to the center marker line, auto-fit each word's font (capped at the user Font size, floored then wrapped, never clipped), and make the modal width configurable.

**Architecture:** A pure DOM-free `fitWordFont()` (`src/services/fontFitter.ts`, vitest-tested) does the math; `SpeedReaderModal` measures word parts via one cached canvas and applies the result. Modal width uses Obsidian's native `--modal-width`/`--modal-max-width` set inline on `modalEl`. Two new settings (`windowWidth`, `windowMaxWidth`).

**Tech Stack:** TypeScript (strict, `noUncheckedIndexedAccess`, target ES6, DOM lib), esbuild, vitest ^4, Obsidian API.

## Global Constraints

- Copy in sentence case (AGENTS.md). Strict TS, no `any`, no unused vars.
- No new runtime deps; bundle into `main.js`. Do not commit `main.js`/`node_modules`.
- Fit math is pure (no DOM/canvas/obsidian imports) so its test runs in the default node env.
- `MIN_WORD_FONT_SIZE = 20`, `FIT_SAFETY = 0.98`, `WORD_LINE_HEIGHT = 1.2` (exported constants, not settings).
- Width defaults 95/780 must reproduce today's `min(95vw, 780px)`. `windowMaxWidth = 0` = no limit (min clamp must be 0).
- Map width as `min(<pct>vw, calc(100vw - 4rem))`; `--modal-max-width` = `<px>px` or `none`.
- Do NOT add a plugin `.modal` width rule — Obsidian core consumes the vars.

---

### Task 1: window-width settings in model + validator (TDD)

**Files:** Modify `src/types.ts`, `src/services/settingsValidator.ts`; Create `tests/settingsValidator.test.ts`

**Interfaces produced:** `SpeedReaderSettings.windowWidth: number`, `.windowMaxWidth: number`; defaults 95/780.

- [ ] **Step 1: Failing test** — `tests/settingsValidator.test.ts` (node env, no jsdom pragma):

```ts
import { describe, it, expect } from 'vitest';
import { validateSettings } from '../src/services/settingsValidator';
import { DEFAULT_SETTINGS } from '../src/types';

describe('validateSettings window width', () => {
	it('defaults when missing', () => {
		const s = validateSettings({});
		expect(s.windowWidth).toBe(95);
		expect(s.windowMaxWidth).toBe(780);
	});
	it('clamps windowWidth to [40,100] and rounds', () => {
		expect(validateSettings({ windowWidth: 10 }).windowWidth).toBe(40);
		expect(validateSettings({ windowWidth: 999 }).windowWidth).toBe(100);
		expect(validateSettings({ windowWidth: 72.6 }).windowWidth).toBe(73);
	});
	it('clamps windowMaxWidth to [0,3000], preserves 0 = no limit', () => {
		expect(validateSettings({ windowMaxWidth: -5 }).windowMaxWidth).toBe(0);
		expect(validateSettings({ windowMaxWidth: 0 }).windowMaxWidth).toBe(0);
		expect(validateSettings({ windowMaxWidth: 99999 }).windowMaxWidth).toBe(3000);
	});
	it('coerces non-numbers to defaults', () => {
		expect(validateSettings({ windowWidth: 'x' as unknown as number }).windowWidth).toBe(95);
	});
});
```

- [ ] **Step 2: Run — expect FAIL** (`windowWidth` missing on type/return). `npx vitest run tests/settingsValidator.test.ts`
- [ ] **Step 3: Implement** — in `src/types.ts` add `windowWidth: number;` and `windowMaxWidth: number;` to the interface right after `fontSize`, and `windowWidth: 95,` / `windowMaxWidth: 780,` to `DEFAULT_SETTINGS` right after `fontSize: 64,`. In `src/services/settingsValidator.ts` add after the `fontSize:` line:

```ts
		windowWidth: clamp(Math.round(toNumber(settings.windowWidth, DEFAULT_SETTINGS.windowWidth)), 40, 100),
		windowMaxWidth: clamp(Math.round(toNumber(settings.windowMaxWidth, DEFAULT_SETTINGS.windowMaxWidth)), 0, 3000),
```

- [ ] **Step 4: Run — expect PASS.**
- [ ] **Step 5: Commit** `feat: add window width settings with validation`

---

### Task 2: pure `fontFitter` (TDD)

**Files:** Create `src/services/fontFitter.ts`, `tests/fontFitter.test.ts`

**Interfaces produced:** `fitWordFont(input: FontFitInput): FontFitResult`; `MIN_WORD_FONT_SIZE`, `FIT_SAFETY`, `WORD_LINE_HEIGHT`.

- [ ] **Step 1: Failing test** — `tests/fontFitter.test.ts` transcribing the 14 verified cases (node env). Representative subset (write all 14):

```ts
import { describe, it, expect } from 'vitest';
import { fitWordFont, MIN_WORD_FONT_SIZE } from '../src/services/fontFitter';

const base = (o: Partial<Parameters<typeof fitWordFont>[0]> = {}) => fitWordFont({
	leftWidth: 0, orpWidth: 0, rightWidth: 0, gap: 0, baseFontSize: 64,
	availableWidth: 600, availableHeight: 10000, lineHeight: 1.2,
	minFontSize: MIN_WORD_FONT_SIZE, safety: 1, pinned: true, ...o,
});

describe('fitWordFont', () => {
	it('fits at full size', () => expect(base({ leftWidth: 100, orpWidth: 30, rightWidth: 120 })).toEqual({ fontSize: 64, wrap: false }));
	it('exactly fits at boundary', () => expect(base({ leftWidth: 100, orpWidth: 30, rightWidth: 120, availableWidth: 270 })).toEqual({ fontSize: 64, wrap: false }));
	it('shrinks on width', () => expect(base({ leftWidth: 300, orpWidth: 40, rightWidth: 400 })).toEqual({ fontSize: 45, wrap: false }));
	it('shrinks to just above floor', () => expect(base({ leftWidth: 300, orpWidth: 40, rightWidth: 400, availableWidth: 276 })).toEqual({ fontSize: 21, wrap: false }));
	it('below floor -> wrap', () => expect(base({ leftWidth: 300, orpWidth: 40, rightWidth: 400, availableWidth: 200 })).toEqual({ fontSize: 20, wrap: true }));
	it('asymmetric proves 2*max not sum', () => expect(base({ leftWidth: 200, orpWidth: 16, rightWidth: 10, availableWidth: 300 })).toEqual({ fontSize: 46, wrap: false }));
	it('zero available guard', () => expect(base({ leftWidth: 100, orpWidth: 30, rightWidth: 120, availableWidth: 0 })).toEqual({ fontSize: 20, wrap: true }));
	it('NaN available guard', () => expect(base({ leftWidth: 100, orpWidth: 30, rightWidth: 120, availableWidth: NaN })).toEqual({ fontSize: 20, wrap: true }));
	it('empty word', () => expect(base({ availableWidth: 300 })).toEqual({ fontSize: 64, wrap: false }));
	it('base<=min never upscales', () => expect(base({ leftWidth: 100, orpWidth: 16, rightWidth: 100, baseFontSize: 20, availableWidth: 100, minFontSize: 24 })).toEqual({ fontSize: 20, wrap: true }));
	it('safety margin shrinks boundary word', () => expect(base({ leftWidth: 100, rightWidth: 100, availableWidth: 200, safety: 0.98 })).toEqual({ fontSize: 62, wrap: false }));
	it('height cap binds', () => expect(base({ leftWidth: 10, orpWidth: 20, rightWidth: 10, baseFontSize: 200, availableWidth: 1000, availableHeight: 96 })).toEqual({ fontSize: 80, wrap: false }));
	it('height ignored when zero', () => expect(base({ leftWidth: 10, orpWidth: 20, rightWidth: 10, baseFontSize: 200, availableWidth: 1000, availableHeight: 0 })).toEqual({ fontSize: 200, wrap: false }));
	it('non-pinned group uses straight sum', () => expect(base({ leftWidth: 700, gap: 14, availableWidth: 600, pinned: false })).toEqual({ fontSize: 53, wrap: false }));
});
```

- [ ] **Step 2: Run — expect FAIL** (module missing).
- [ ] **Step 3: Implement** `src/services/fontFitter.ts`:

```ts
export const MIN_WORD_FONT_SIZE = 20;
export const FIT_SAFETY = 0.98;
export const WORD_LINE_HEIGHT = 1.2;

export interface FontFitInput {
	leftWidth: number;
	orpWidth: number;
	rightWidth: number;
	gap: number;
	baseFontSize: number;
	availableWidth: number;
	availableHeight: number;
	lineHeight: number;
	minFontSize: number;
	safety: number;
	pinned: boolean;
}

export interface FontFitResult {
	fontSize: number;
	wrap: boolean;
}

function safeWidth(n: number): number {
	return Number.isFinite(n) && n > 0 ? n : 0;
}

export function fitWordFont(input: FontFitInput): FontFitResult {
	const floor = Math.min(input.minFontSize, input.baseFontSize);

	if (!Number.isFinite(input.availableWidth) || input.availableWidth <= 0) {
		return { fontSize: floor, wrap: true };
	}

	const left = safeWidth(input.leftWidth);
	const orp = safeWidth(input.orpWidth);
	const right = safeWidth(input.rightWidth);
	const gap = safeWidth(input.gap);

	const neededAtBase = input.pinned
		? 2 * Math.max(left, right) + orp + gap
		: left + orp + right + gap;

	const usableW = input.availableWidth * (input.safety > 0 ? input.safety : 1);
	const widthSize = neededAtBase > 0 ? input.baseFontSize * (usableW / neededAtBase) : input.baseFontSize;

	if (widthSize < floor) {
		return { fontSize: floor, wrap: true };
	}

	const heightSize = Number.isFinite(input.availableHeight) && input.availableHeight > 0 && input.lineHeight > 0
		? input.availableHeight / input.lineHeight
		: Infinity;

	let size = Math.floor(Math.min(input.baseFontSize, widthSize, heightSize));
	if (size < floor) size = floor;
	return { fontSize: size, wrap: false };
}
```

- [ ] **Step 4: Run — expect all 14 PASS.**
- [ ] **Step 5: Commit** `feat: add pure word font-fit calculator`

---

### Task 3: add vitest `test` script

**Files:** Modify `package.json`

- [ ] **Step 1:** add to `scripts`: `"test": "vitest run"` (and `"test:watch": "vitest"`).
- [ ] **Step 2: Run** `npm test` — all suites green.
- [ ] **Step 3: Commit** `chore: add test script`

---

### Task 4: CSS — ORP pinning, wrap fallback, cleanup

**Files:** Modify `styles.css`

- [ ] **Step 1:** In `.speed-reader-left` / `.speed-reader-right`, replace `min-width: calc(var(--speed-reader-font-size, 4rem) * 1.5);` with `min-width: 0;` and add `overflow-wrap: anywhere; word-break: break-word;`.
- [ ] **Step 2:** After `.speed-reader-word-unit`, add:

```css
.speed-reader-word.is-pinned { width: 100%; flex-wrap: nowrap; gap: 0; }
.speed-reader-word.is-pinned .speed-reader-word-unit { display: flex; width: 100%; min-width: 0; align-items: baseline; }
.speed-reader-word.is-pinned .speed-reader-left { flex: 1 1 0; min-width: 0; white-space: nowrap; }
.speed-reader-word.is-pinned .speed-reader-orp { flex: 0 0 auto; }
.speed-reader-word.is-pinned .speed-reader-right { flex: 1 1 0; min-width: 0; white-space: nowrap; }

.speed-reader-word.is-wrapping { width: 100%; flex-wrap: wrap; }
.speed-reader-word.is-wrapping .speed-reader-word-unit { display: block; max-width: 100%; text-align: center; }
.speed-reader-word.is-wrapping .speed-reader-left,
.speed-reader-word.is-wrapping .speed-reader-orp,
.speed-reader-word.is-wrapping .speed-reader-right { display: inline; overflow-wrap: anywhere; word-break: break-word; }
```

- [ ] **Step 3:** In `@media (max-width: 600px)`, remove the `--speed-reader-font-size: clamp(...)` line (dead — inline per-word size wins). Keep the rest.
- [ ] **Step 4: Build** `npm run build` (CSS isn't type-checked; confirms nothing else broke).
- [ ] **Step 5: Commit** `feat: pin ORP with equal columns and wrap fallback`

---

### Task 5: settings UI controls

**Files:** Modify `src/settings.ts`

- [ ] **Step 1:** Under the `Display` heading (after the Font size slider), add:

```ts
		this.addSliderWithInput(containerEl, 'Window width', 'Modal width as a percent of the window. Applies on next open.', 40, 100, 5, this.plugin.settings.windowWidth, async (value) => {
			this.plugin.settings.windowWidth = value;
			await this.plugin.saveSettings();
		});

		this.addSliderWithInput(containerEl, 'Window max width', 'Maximum modal width in pixels (0 = no limit). Applies on next open.', 0, 3000, 20, this.plugin.settings.windowMaxWidth, async (value) => {
			this.plugin.settings.windowMaxWidth = value;
			await this.plugin.saveSettings();
		});
```

- [ ] **Step 2: Build + lint.** **Step 3: Commit** `feat: add window width settings UI`

---

### Task 6: modal integration

**Files:** Modify `src/ui/readerModalView.ts`

**Consumes:** `fitWordFont`, `MIN_WORD_FONT_SIZE`, `FIT_SAFETY`, `WORD_LINE_HEIGHT`; `settings.windowWidth/windowMaxWidth/fontSize/chunkSize`; the `.is-pinned`/`.is-wrapping` classes.

- [ ] **Step 1:** Add fields: `measureCtx: CanvasRenderingContext2D | null = null; availableWidth = 0; availableHeight = 0; fontFamily = ''; resizeObserver: ResizeObserver | null = null; resizeScheduled = false; lastMeasuredWidth = -1;`
- [ ] **Step 2:** In `onOpen`, after `modalEl.addClass('speed-reader-modal')`:

```ts
		modalEl.style.setProperty('--modal-width', `min(${this.settings.windowWidth}vw, calc(100vw - 4rem))`);
		modalEl.style.setProperty('--modal-max-width', this.settings.windowMaxWidth > 0 ? `${this.settings.windowMaxWidth}px` : 'none');
```

After `wordContainer` is created and its `--speed-reader-font-size` set: `this.refreshMetrics();`, install `this.resizeObserver = new ResizeObserver(() => this.onContainerResize()); this.resizeObserver.observe(this.wordContainer);`, and `this.ownerDoc.fonts?.ready.then(() => { if (this.contentEl.isConnected) { this.refreshMetrics(); if (this.state) this.render(); } });`

- [ ] **Step 3:** In `onClose`, before existing cleanup: `this.resizeObserver?.disconnect(); this.resizeObserver = null;`
- [ ] **Step 4:** Add helpers `refreshMetrics()`, `onContainerResize()` (rAF-debounced, width-gated), `getMeasureCtx()` (lazy cached canvas), `measurePart(text, weight)` (font `${weight} ${settings.fontSize}px ${fontFamily}`, try `ctx.letterSpacing = ${0.02*fontSize}px`), and `splitWord(word)` → `{before, orp, after}` (same slicing as `renderWordUnit`; refactor `renderWordUnit` to use it) — all per the synthesis measurementFlow.
- [ ] **Step 5:** In `renderWord`, after the `totalWords===0` / finished guards: if `chunkSize === 1 && chunk.length === 1`, measure the single word and call `fitWordFont({... pinned: true, gap: 0 ...})`; set `wordWrapper.style.fontSize`, `toggleClass('is-pinned', !fit.wrap)`, `toggleClass('is-wrapping', fit.wrap)`. Else compute `totalTextWidth` = Σ parts, `totalGap = 7.2 * (chunk.length - 1)`, call `fitWordFont({ leftWidth: totalTextWidth, orpWidth: 0, rightWidth: 0, gap: totalGap, pinned: false, ... })`, set only `fontSize` (no pin/wrap classes). Null-guard `chunk[0]` for `noUncheckedIndexedAccess`.
- [ ] **Step 6: Build + lint.** **Step 7: Commit** `feat: auto-fit word font with pinned ORP in reader modal`

---

### Task 7: verify + docs

**Files:** `README.md`, repo-wide

- [ ] **Step 1:** README Features: add a bullet after Focus mode — `- **Adjustable, always-readable display** — Set the reading window width, and the focus letter stays centered while long words auto-fit (or wrap) so they never get cut off.`
- [ ] **Step 2:** `npm run build && npm run lint && npm test` — all green.
- [ ] **Step 3:** Manual smoke in Obsidian (long/asymmetric words centered on the guide; over-long words wrap; width honored, no scrollbar at 100%).
- [ ] **Step 4: Commit** `docs: document adjustable, always-readable display`

## Self-Review

- Spec §1 pin ORP → Task 4 + Task 6. §2 auto-fit → Task 2 + Task 6. §3 width → Task 1 + Task 5 + Task 6. §4 recompute → Task 6. Tests → Tasks 1,2,3. Docs → Task 7. ✓
- No placeholders; all code shown. Fit test expectations verified against the algorithm. ✓
- Type consistency: `fitWordFont`/`FontFitInput`/`FontFitResult`/constants named identically across Task 2 and Task 6; `windowWidth`/`windowMaxWidth` consistent across Tasks 1/5/6. ✓
