---
name: ng-pi
description: >-
  Use whenever building, styling, or refactoring Angular 22+ UI or signal state
  with @ng-pi/* (6 core UI packages, 11 standalone component packages, and
  @ng-pi/signal), pi-* selectors, or --pi-* design tokens. Do not trigger for
  unrelated Angular Material, NG-ZORRO, or Tailwind-only tasks.
---

# `@ng-pi/*` Angular 22+ UI & Signal Library

`@ng-pi/*` is an Angular 22+ standalone, zoneless-ready UI and signal-state library built on a `4px` design system with semantic `--pi-*` CSS custom properties and signal-based APIs (`input()`, `output()`, `model()`, `signal()`, `computed()`).

Live docs: `https://ng-pi.tfe.id.vn`

## 1. 18-Package Taxonomy & Exact Import Paths

Install exact versions (`-E` / `--save-exact`) only for the packages your app uses:

### Core UI Packages (6) — Secondary Entry Points (`@ng-pi/<pkg>/<component>`)

```bash
npm install -E @ng-pi/base
npm install -E @ng-pi/navigation @ng-pi/data-entry @ng-pi/data-display @ng-pi/feedback
npm install -E @ng-pi/geo libphonenumber-js
```

- **`@ng-pi/base/*`**: `button`, `icon`, `typography`, `divider`, `flex`, `grid`, `layout`, `space`, `splitter`, `loading`, `result`, `overlay`, `a11y`, `theme`, `utils`, `virtual-scroll` (root `@ng-pi/base` exports `providePiTheme`, `PiThemeService`, `PI_VERSION`)
- **`@ng-pi/navigation/*`**: `anchor`, `breadcrumb`, `context-menu`, `dropdown`, `float-button`, `menu`, `page-header`, `tabs`
- **`@ng-pi/data-entry/*`**: `form`, `input`, `textarea`, `input-number`, `currency`, `checkbox`, `radio`, `switch`, `select`, `cascader`, `tree-select`, `autocomplete`, `mention`, `tag-input`, `color-picker`, `date-picker`, `date-range-picker`, `time-picker`, `slider`, `upload`, `steps` (root `@ng-pi/data-entry` also re-exports `PiCurrencyService`, `providePiCurrency`, `PiCurrencyDirective`, `PiCurrencyPipe`)
- **`@ng-pi/data-display/*`**: `avatar`, `badge`, `card`, `carousel`, `collapse`, `descriptions` (also re-exported from `@ng-pi/data-display`), `image`, `pagination`, `popover`, `segmented`, `statistic`, `table`, `tag`, `timeline`, `tooltip`, `tree`, `tree-svg`
- **`@ng-pi/feedback/*`**: `alert`, `drawer`, `message`, `modal`, `notification`, `progress`
- **`@ng-pi/geo/*`**: `address`, `country-select`, `nationality-select`, `phone-input`, `vn-address-converter` (root `@ng-pi/geo` exports `providePiGeo`, `PiGeoDataService`)

### Standalone Component Packages (11) — Root Exports (`@ng-pi/<pkg>`)

```bash
npm install -E @ng-pi/command @ng-pi/editor @ng-pi/otp-input @ng-pi/rate @ng-pi/transfer \
  @ng-pi/qr @ng-pi/calendar @ng-pi/schedule @ng-pi/tour @ng-pi/watermark @ng-pi/calculator
```

- `@ng-pi/command` (`pi-command`, `PiCommandService`)
- `@ng-pi/editor` (`pi-editor`, `sanitizeEditorHtml`)
- `@ng-pi/otp-input` (`pi-otp-input`)
- `@ng-pi/rate` (`pi-rate`)
- `@ng-pi/transfer` (`pi-transfer`)
- `@ng-pi/qr` (`pi-qr`)
- `@ng-pi/calendar` (`pi-calendar`)
- `@ng-pi/schedule` (`pi-schedule`)
- `@ng-pi/tour` (`pi-tour`)
- `@ng-pi/watermark` (`pi-watermark`)
- `@ng-pi/calculator` (`pi-calculator`)

### Reactive Signal Utilities (1) — `@ng-pi/signal`

```bash
npm install -E @ng-pi/signal
```

- **`@ng-pi/signal/array`**: `arraySignal`, `ArraySignal`, `PiArrayAtOptions` (`items`, `length`, `isEmpty`, `at(index, { clone? })` selector supporting negative & `Signal<number>` indices with default `Object.is` reference reads and opt-in `{ clone: true }` draft isolation, `filter`, `find`, `some`, `map`, `slice`, `push`, `unshift`, `pop`, `shift`, `remove`, `updateAt`, `sort`, `clear`, `clone`)
- **`@ng-pi/signal/object`**: `objectSignal`, `ObjectSignal` (`size`, `keys`, `values`, `entries`, `select`, `compute`, `patch`, `setKey`, `updateKey`, `omit`, `reset`, `clone`)

## 2. Stylesheet Setup, Theme & `<pi-icon>` Sprite

In `src/styles.css`, import `@ng-pi/base/styles/theme.css` (design tokens) and `@ng-pi/base/styles/base.css` (base primitives), followed by only the package stylesheets or per-component `.css` files your app uses:

```css
@import "@ng-pi/base/styles/theme.css";
@import "@ng-pi/base/styles/base.css";

/* Per-package CSS (core packages) */
@import "@ng-pi/navigation/styles/navigation.css";
@import "@ng-pi/data-entry/styles/data-entry.css";
@import "@ng-pi/data-display/styles/data-display.css";
@import "@ng-pi/feedback/styles/feedback.css";
@import "@ng-pi/geo/styles/geo.css";

/* Or per-component CSS (e.g. core or standalone packages) */
@import "@ng-pi/data-entry/input.css";
@import "@ng-pi/editor/editor.css";
@import "@ng-pi/command/command.css";
```

Configure theme + dark mode (`[data-theme="dark"]` & `[data-theme-preset="modern" | "pixel"]`) and `<pi-icon>` SVG sprite in `app.config.ts`:

```typescript
import { ApplicationConfig } from '@angular/core';
import { providePiTheme } from '@ng-pi/base';
import { providePiIcon } from '@ng-pi/base/icon';

export const appConfig: ApplicationConfig = {
  providers: [
    providePiTheme({ defaultTheme: 'system', defaultPreset: 'modern' }),
    providePiIcon({
      spriteUrl: '/assets/svg/sprite.svg',
      preload: true,
    }),
  ],
};
```

## 3. Angular 22+ Conventions & Common Pitfalls

- **Standalone by default**: Import components/directives directly into `imports: [...]`. Never use `NgModule`s or add `standalone: true` (default in Angular 19+/22+).
- **Signals & Zoneless**: Use `inject()`, `signal()`, `computed()`, `input()`, `output()`, `model()`, and `ChangeDetectionStrategy.OnPush`. All `@ng-pi/*` packages are zoneless-ready.
- **Control flow & templates**: Use `@if`, `@for` (with `track`), and `@switch`. Keep `.ts` and `.html` separate; avoid function/getter calls in templates (use `computed()`).
- **Forms**: All `@ng-pi` form controls implement both Angular Signal Forms (`[formField]` via `FormValueControl` / `FormCheckboxControl`) and `ControlValueAccessor` (Reactive/Template Forms). `PiFormFieldComponent` auto-wires `<label for>`, `aria-describedby`, and `aria-invalid`.
- **Common pitfalls**:
  - Always install with `npm install -E` (`--save-exact`) to keep `@ng-pi/*` versions aligned.
  - Import `@ng-pi/editor` from its own package (`@ng-pi/editor`), **not** `@ng-pi/data-entry/editor` (v1 path).
  - Never hardcode hex/px overrides; theme via `--pi-*` CSS tokens in `theme.css`.
  - Ensure your SVG sprite is served at `spriteUrl` (default `/assets/svg/sprite.svg`) when using `<pi-icon name="..." />`.

## 4. Reference Guide

Load only the reference file(s) needed for the current task:

| Reference | Contents |
| --- | --- |
| [setup-and-theme.md](./references/setup-and-theme.md) | 18-package matrix, CSS imports, `<pi-icon>` sprite config, Tailwind v4 bridge, `--pi-*` tokens, dark mode, `4px` sizing & typography scale |
| [base.md](./references/base.md) | `PiThemeService`, `providePiTheme`, `providePiIcon`, `pi-icon`, `pi-button`, `pi-typography`, `pi-divider`, `pi-flex`, `pi-row`/`pi-col`, `pi-layout`, `pi-space`, `pi-splitter`, `pi-spin`/`pi-skeleton`/`pi-loading-bar`, `pi-result` |
| [navigation.md](./references/navigation.md) | `pi-anchor`, `pi-breadcrumb`, `pi-context-menu`/`[piContextMenu]`, `pi-dropdown`, `pi-float-button`, `pi-menu`, `pi-page-header`, `pi-tabs` |
| [data-entry.md](./references/data-entry.md) | `pi-form`/`pi-form-field`, `pi-input`, `pi-textarea`, `pi-input-number`, `piNumberSeparator`, `pi-checkbox`, `pi-radio`, `pi-switch`, `pi-select`, `pi-cascader`, `pi-tree-select`, `pi-date-picker`, `pi-date-range-picker`, `pi-time-picker`, `pi-upload`, `pi-slider`, `pi-autocomplete`, `pi-mention`, `pi-tag-input`, `pi-color-picker`, `pi-steps` |
| [data-display.md](./references/data-display.md) | `pi-avatar`, `pi-badge`, `pi-card`, `pi-carousel`, `pi-collapse`, `pi-descriptions`, `pi-image`, `pi-pagination`, `pi-popover`, `pi-segmented`, `pi-statistic`, `pi-table`, `pi-tag`, `pi-timeline`, `pi-tooltip`/`[piTooltip]`, `pi-tree`, `pi-tree-svg` |
| [feedback.md](./references/feedback.md) | `pi-alert`, `pi-drawer`/`PiDrawerService`, `pi-modal`/`PiModalService`, `PiMessageService`/`pi-message-container`, `PiNotificationService`/`pi-notification-container`, `pi-progress` |
| [geo.md](./references/geo.md) | `providePiGeo`, `PiGeoDataService`, `pi-address`, `pi-country-select`, `pi-nationality-select`, `pi-phone-input`, `pi-vn-address-converter` |
| [standalone-packages.md](./references/standalone-packages.md) | All 11 standalone packages (`@ng-pi/command`, `editor`, `otp-input`, `rate`, `transfer`, `qr`, `calendar`, `schedule`, `tour`, `watermark`, `calculator`) |
| [signal.md](./references/signal.md) | `@ng-pi/signal`, `@ng-pi/signal/array` (`arraySignal`, `ArraySignal`), and `@ng-pi/signal/object` (`objectSignal`, `ObjectSignal`) |
| [quickstart.md](./example-prompts/quickstart.md) | Copy-pasteable example prompts for Angular 22+ forms, tables, layouts, geo, standalone widgets, and `@ng-pi/signal` |
