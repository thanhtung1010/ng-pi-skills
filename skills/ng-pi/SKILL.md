---
name: ng-pi
description: >-
  Use whenever building, styling, or refactoring Angular UI with @ng-pi/base,
  @ng-pi/navigation, @ng-pi/data-entry, @ng-pi/data-display, @ng-pi/feedback,
  or @ng-pi/geo, or working with pi-* selectors and --pi-* design tokens.
  Do not trigger for unrelated Angular Material, NG-ZORRO, or Tailwind-only tasks.
---

# @ng-pi/* Angular UI Library

`@ng-pi/*` is an Angular 21+ standalone UI library built on a `4px` design system with semantic `--pi-*` CSS custom properties, signal-based APIs, and secondary entry points per component (e.g. `@ng-pi/base/button`, `@ng-pi/data-entry/input`).

Live docs: `https://pi.tfe.id.vn`

## 1. Installation

Always install exact versions (`-E` / `--save-exact`):

```bash
npm install -E @ng-pi/base
# Add only the packages your app uses (RxJS is optional in @ng-pi/base):
npm install -E @ng-pi/navigation @ng-pi/data-entry @ng-pi/data-display @ng-pi/feedback
npm install -E @ng-pi/geo libphonenumber-js
```

## 2. Stylesheet Imports & Dark Mode

Import `theme.css`, `base.css`, and only the category stylesheets (or per-component CSS files like `@ng-pi/data-entry/input.css`) your app uses in `src/styles.css`:

```css
@import "@ng-pi/base/styles/theme.css";
@import "@ng-pi/base/styles/base.css";
@import "@ng-pi/navigation/styles/navigation.css";
@import "@ng-pi/data-entry/styles/data-entry.css";
@import "@ng-pi/data-display/styles/data-display.css";
@import "@ng-pi/feedback/styles/feedback.css";
@import "@ng-pi/geo/styles/geo.css";
```

Toggle dark mode and theme presets via `providePiTheme()` + `PiThemeService` (sets `[data-theme="dark"]` and `[data-theme-preset="modern" | "pixel"]` on `:root`):

```typescript
import { providePiTheme } from '@ng-pi/base';

export const appConfig = {
  providers: [providePiTheme({ defaultTheme: 'system', defaultPreset: 'modern' })],
};
```

## 3. Angular 21+ & Library Conventions

- **Standalone by default**: Import components/directives from secondary entry points (`@ng-pi/<pkg>/<component>`); never use `NgModule` or `standalone: true`.
- **Signals & DI**: Use `inject()`, `signal()`, `computed()`, `input()`, `output()`, `model()`, and `ChangeDetectionStrategy.OnPush`.
- **Control flow**: Use `@if`, `@for` (with `track`), and `@switch` — never `*ngIf` or `*ngFor`.
- **Templates**: Keep `.ts` and `.html` separate; avoid function/getter calls in templates (use `computed()`).
- **Selectors & Tokens**: Components use `pi-*` selectors (`button[pi-button]`, `pi-input`, `pi-table`, etc.). Override styling via `--pi-*` tokens (or unprefixed `--primary`, `--spacing`, `--radius-md` overrides), never hardcoded hex/px values.
- **Sizing & Forms**: `4px` scale (`sm` 32px, `md` 36px, `lg` 40px; default `'md'`). All `@ng-pi` form controls implement both Angular Signal Forms (`[formField]` via `FormValueControl` / `FormCheckboxControl`) and `ControlValueAccessor` (Reactive/Template Forms), and `PiFormFieldComponent` auto-wires `<label for>`, `aria-describedby`, and `aria-invalid`.

## 4. Reference Guide

Load only the reference file(s) needed for the current task:

| Reference | Contents |
| --- | --- |
| [setup-and-theme.md](./references/setup-and-theme.md) | Package matrix, CSS imports, Tailwind v4 bridge, `--pi-*` tokens, dark mode, `4px` sizing & typography scale |
| [base.md](./references/base.md) | `PiThemeService`, `providePiTheme`, `providePiIcon`, `pi-icon`, `pi-button`, `pi-typography`, `pi-divider`, `pi-flex`, `pi-row`/`pi-col`, `pi-layout`, `pi-space`, `pi-splitter`, `pi-spin`/`pi-skeleton`/`pi-loading-bar`, `pi-result` |
| [navigation.md](./references/navigation.md) | `pi-anchor`, `pi-breadcrumb`, `pi-dropdown`, `pi-float-button`, `pi-menu`, `pi-page-header`, `pi-tabs` |
| [data-entry.md](./references/data-entry.md) | `pi-form`/`pi-form-field`, `pi-input`, `pi-textarea`, `pi-editor`, `pi-input-number`, `piNumberSeparator`, `pi-checkbox`, `pi-radio`, `pi-switch`, `pi-select`, `pi-date-picker`, `pi-time-picker`, `pi-upload`, `pi-slider`, `pi-autocomplete`, `pi-steps` |
| [data-display.md](./references/data-display.md) | `pi-avatar`, `pi-badge`, `pi-card`, `pi-collapse`, `pi-descriptions`, `pi-pagination`, `pi-popover`, `pi-segmented`, `pi-statistic`, `pi-table`, `pi-tag`, `pi-timeline`, `pi-tooltip`/`[piTooltip]`, `pi-tree`, `pi-tree-svg` |
| [feedback.md](./references/feedback.md) | `pi-alert`, `pi-drawer`/`PiDrawerService`, `pi-modal`/`PiModalService`, `PiMessageService`/`pi-message-container`, `PiNotificationService`/`pi-notification-container`, `pi-progress` |
| [geo.md](./references/geo.md) | `providePiGeo`, `PiGeoDataService`, `pi-address`, `pi-country-select`, `pi-nationality-select`, `pi-phone-input`, `pi-vn-address-converter` |
| [quickstart.md](./example-prompts/quickstart.md) | Copy-pasteable example prompts for scaffolding forms, tables, layouts, and geo inputs |
