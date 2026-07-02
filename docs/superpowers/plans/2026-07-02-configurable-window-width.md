# Configurable Reading Window Width Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let users set the speed-reader modal width (as a percentage of the Obsidian window) plus an optional fixed pixel cap, so long words stop wrapping on wide windows.

**Architecture:** Reuse Obsidian's native modal sizing — `effective width = min(--modal-width, --modal-max-width)`. Two new settings (`windowWidth` percent, `windowMaxWidth` px where 0 = no limit) are validated on load and applied as inline CSS variables on the modal element in `onOpen()`, exactly like the existing font-size / ORP-color settings. Defaults (95% / 780px) reproduce today's behavior.

**Tech Stack:** TypeScript, esbuild, Obsidian plugin API. Build via `npm run build` (runs `tsc -noEmit` + esbuild), lint via `npm run lint` (eslint).

## Global Constraints

- Copy in sentence case; use plain, short setting descriptions (AGENTS.md UX rules).
- TypeScript `strict` is on — no `any`, no unused vars.
- No new runtime dependencies; bundle everything into `main.js`.
- Do not commit build artifacts (`main.js`, `node_modules/`).
- No automated tests are added — the project has no validation test suite today and one is explicitly out of scope for this change. Verification is `npm run build` + `npm run lint` + manual check.
- New setting field order must be consistent across `SpeedReaderSettings`, `DEFAULT_SETTINGS`, and `validateSettings` (place both new fields immediately after `fontSize`).

---

### Task 1: Settings data model + validation

**Files:**
- Modify: `src/types.ts` (interface `SpeedReaderSettings`, `DEFAULT_SETTINGS`)
- Modify: `src/services/settingsValidator.ts` (return object in `validateSettings`)

**Interfaces:**
- Consumes: existing `clamp`, `toNumber`, `DEFAULT_SETTINGS`.
- Produces: `SpeedReaderSettings.windowWidth: number` (percent, 40–100), `SpeedReaderSettings.windowMaxWidth: number` (px, 0–3000, 0 = no limit); defaults `windowWidth: 95`, `windowMaxWidth: 780`. Later tasks read these off `settings`.

- [ ] **Step 1: Add the two fields to the `SpeedReaderSettings` interface**

In `src/types.ts`, change the interface so the `fontSize` line is followed by the two new fields:

```ts
export interface SpeedReaderSettings {
	wpm: number;
	chunkSize: number;
	fontSize: number;
	windowWidth: number;
	windowMaxWidth: number;
	orpColor: string;
	showContext: boolean;
	contextWords: number;
	showProgress: boolean;
	showStats: boolean;
	enableMicropause: boolean;
	micropauseIntensity: number;
}
```

- [ ] **Step 2: Add defaults to `DEFAULT_SETTINGS`**

In `src/types.ts`, add the two defaults right after `fontSize: 64,`:

```ts
export const DEFAULT_SETTINGS: SpeedReaderSettings = {
	wpm: 300,
	chunkSize: 1,
	fontSize: 64,
	windowWidth: 95,
	windowMaxWidth: 780,
	orpColor: '',
	showContext: false,
	contextWords: 3,
	showProgress: true,
	showStats: true,
	enableMicropause: true,
	micropauseIntensity: 1.5
};
```

- [ ] **Step 3: Add validation/clamping**

In `src/services/settingsValidator.ts`, add the two lines to the returned object, right after the `fontSize:` line:

```ts
		fontSize: clamp(Math.round(toNumber(settings.fontSize, DEFAULT_SETTINGS.fontSize)), 24, 200),
		windowWidth: clamp(Math.round(toNumber(settings.windowWidth, DEFAULT_SETTINGS.windowWidth)), 40, 100),
		windowMaxWidth: clamp(Math.round(toNumber(settings.windowMaxWidth, DEFAULT_SETTINGS.windowMaxWidth)), 0, 3000),
		orpColor: toString(settings.orpColor, DEFAULT_SETTINGS.orpColor),
```

- [ ] **Step 4: Typecheck**

Run: `npm run build`
Expected: completes with no TypeScript errors and writes `main.js`.

- [ ] **Step 5: Commit**

```bash
git add src/types.ts src/services/settingsValidator.ts
git commit -m "feat: add window width settings with validation"
```

---

### Task 2: Settings UI sliders

**Files:**
- Modify: `src/settings.ts` (`display()`, under the **Display** heading)

**Interfaces:**
- Consumes: `this.addSliderWithInput(containerEl, name, description, min, max, step, value, onChange)`; `this.plugin.settings.windowWidth`, `this.plugin.settings.windowMaxWidth`; `this.plugin.saveSettings()`.
- Produces: two new sliders in the settings tab; no new code symbols.

- [ ] **Step 1: Add the two sliders after the Font size slider**

In `src/settings.ts`, immediately after the existing "Font size" `addSliderWithInput(...)` block (the one that ends the font-size `onChange`) and **before** the `new Setting(containerEl).setName('Show context')` block, insert:

```ts
		this.addSliderWithInput(
			containerEl,
			'Reading window width',
			'Width of the reading window as a percentage of the Obsidian window.',
			40,
			100,
			5,
			this.plugin.settings.windowWidth,
			async (value) => {
				this.plugin.settings.windowWidth = value;
				await this.plugin.saveSettings();
			}
		);

		this.addSliderWithInput(
			containerEl,
			'Maximum width',
			'Maximum width in pixels. Set to 0 for no limit.',
			0,
			3000,
			10,
			this.plugin.settings.windowMaxWidth,
			async (value) => {
				this.plugin.settings.windowMaxWidth = value;
				await this.plugin.saveSettings();
			}
		);
```

- [ ] **Step 2: Typecheck + lint**

Run: `npm run build && npm run lint`
Expected: build succeeds; eslint reports no errors for `src/settings.ts`.

- [ ] **Step 3: Commit**

```bash
git add src/settings.ts
git commit -m "feat: add reading window width settings UI"
```

---

### Task 3: Apply width to the modal

**Files:**
- Modify: `src/ui/readerModalView.ts` (`onOpen()`)

**Interfaces:**
- Consumes: `modalEl` (destructured from `this` in `onOpen`), `this.settings.windowWidth`, `this.settings.windowMaxWidth`.
- Produces: inline CSS variables `--modal-width` and `--modal-max-width` set on `modalEl` at open time.

- [ ] **Step 1: Set the modal width variables in `onOpen`**

In `src/ui/readerModalView.ts`, find the start of `onOpen()`:

```ts
		this.ownerDoc = this.containerEl.ownerDocument;
		const { contentEl, modalEl } = this;
		modalEl.addClass('speed-reader-modal');
```

Immediately after the `modalEl.addClass('speed-reader-modal');` line, add:

```ts
		modalEl.style.setProperty('--modal-width', `${this.settings.windowWidth}vw`);
		modalEl.style.setProperty(
			'--modal-max-width',
			this.settings.windowMaxWidth > 0 ? `${this.settings.windowMaxWidth}px` : 'none'
		);
```

- [ ] **Step 2: Typecheck + lint**

Run: `npm run build && npm run lint`
Expected: build succeeds; eslint reports no errors for `src/ui/readerModalView.ts`.

- [ ] **Step 3: Manual verification in Obsidian**

Copy `main.js`, `manifest.json`, `styles.css` into your test vault's `.obsidian/plugins/speed-reader/`, reload Obsidian, and open the speed reader. Confirm:
- Default settings (95% / 780px): reader looks the same as before this change.
- Set **Maximum width** to `0` and **Reading window width** to `100`: reopen the reader; it fills (nearly) the whole window and no horizontal scrollbar appears. If a scrollbar appears, reduce the `vw` mapping (e.g. cap at `98vw`) in the code from Step 1 and rebuild.
- Set **Maximum width** to `1200`: reopen; reader is wider than default but capped.

- [ ] **Step 4: Commit**

```bash
git add src/ui/readerModalView.ts
git commit -m "feat: apply configurable width to speed reader modal"
```

---

### Task 4: Document the setting in the README

**Files:**
- Modify: `README.md` (Features list)

**Interfaces:**
- Consumes: nothing.
- Produces: user-facing docs only.

- [ ] **Step 1: Add a Features bullet**

In `README.md`, in the `## Features` list, add a new bullet immediately after the **Focus mode** bullet (line 27) and before the **Selection support** bullet:

```markdown
- **Adjustable reading window** — Set the reading window width as a percentage of the Obsidian window, with an optional fixed maximum, so long words fit on any screen.
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: document adjustable reading window width"
```

---

## Self-Review

**Spec coverage:**
- Settings data (`windowWidth`, `windowMaxWidth`, defaults 95/780) → Task 1 ✓
- Validation/clamping (40–100, 0–3000) → Task 1 ✓
- Settings UI (two sliders under Display) → Task 2 ✓
- Apply to modal (`--modal-width` / `--modal-max-width`, `none` when cap 0) → Task 3 ✓
- CSS fallback unchanged → no task needed (styles.css already matches defaults) ✓
- README line → Task 4 ✓
- Verification (build, lint, 100%/0 no-scrollbar check) → Task 3 Step 2–3 ✓

**Placeholder scan:** No TBD/TODO; all code shown in full. ✓

**Type consistency:** `windowWidth` and `windowMaxWidth` (numbers) used identically across `SpeedReaderSettings`, `DEFAULT_SETTINGS`, `validateSettings`, `settings.ts`, and `readerModalView.ts`. Field order (after `fontSize`) consistent. ✓
