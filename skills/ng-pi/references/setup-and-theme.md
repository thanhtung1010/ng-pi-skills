# Setup, Theme & Design Tokens

## Package Matrix (18 Packages, Angular 22+)

Always install exact versions (`npm install -E`):

### Core UI Packages (6)

| Package | Peer Dependencies (`>=22.0.0`) | Install Command |
| --- | --- | --- |
| `@ng-pi/base` | `@angular/core`, `@angular/common` (`rxjs` optional) | `npm install -E @ng-pi/base` |
| `@ng-pi/navigation` | `@ng-pi/base`, `@angular/aria` | `npm install -E @ng-pi/base @ng-pi/navigation` |
| `@ng-pi/data-entry` | `@ng-pi/base`, `@angular/forms`, `@angular/aria` | `npm install -E @ng-pi/base @ng-pi/data-entry` |
| `@ng-pi/data-display` | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms`, `@angular/aria` | `npm install -E @ng-pi/base @ng-pi/data-entry @ng-pi/data-display` |
| `@ng-pi/feedback` | `@ng-pi/base` | `npm install -E @ng-pi/base @ng-pi/feedback` |
| `@ng-pi/geo` | `@ng-pi/base`, `@ng-pi/data-entry`, `libphonenumber-js` | `npm install -E @ng-pi/base @ng-pi/data-entry @ng-pi/geo libphonenumber-js` |

### Standalone Component Packages (11) & `@ng-pi/signal`

| Package | Peer Dependencies (`>=22.0.0`) | CSS Export |
| --- | --- | --- |
| `@ng-pi/command` | `@ng-pi/base` | `@ng-pi/command/command.css` |
| `@ng-pi/editor` | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms`, `@angular/aria` | `@ng-pi/editor/editor.css` |
| `@ng-pi/otp-input` | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms` | `@ng-pi/otp-input/otp-input.css` |
| `@ng-pi/rate` | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms` | `@ng-pi/rate/rate.css` |
| `@ng-pi/transfer` | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms` | `@ng-pi/transfer/transfer.css` |
| `@ng-pi/qr` | `@ng-pi/base` | `@ng-pi/qr/qr.css` |
| `@ng-pi/calendar` | `@ng-pi/base` | `@ng-pi/calendar/calendar.css` |
| `@ng-pi/schedule` | `@ng-pi/base` | `@ng-pi/schedule/schedule.css` |
| `@ng-pi/tour` | `@ng-pi/base` | `@ng-pi/tour/tour.css` |
| `@ng-pi/watermark` | `@ng-pi/base` | `@ng-pi/watermark/watermark.css` |
| `@ng-pi/calculator` | `@ng-pi/base`, `@ng-pi/data-display`, `@ng-pi/data-entry`, `@ng-pi/feedback` | `@ng-pi/calculator/calculator.css` |
| `@ng-pi/signal` | `@angular/core` (`>=22.0.0`) | — (headless state utilities) |

## Stylesheet Import Order

In `src/styles.css`, import `@ng-pi/base/styles/theme.css` (design tokens) and `@ng-pi/base/styles/base.css` (base primitives) first, followed by only the package stylesheets or individual per-component CSS files your app uses:

```css
@import "@ng-pi/base/styles/theme.css";
@import "@ng-pi/base/styles/base.css";

/* Core package bundles */
@import "@ng-pi/navigation/styles/navigation.css";
@import "@ng-pi/data-entry/styles/data-entry.css";
@import "@ng-pi/data-display/styles/data-display.css";
@import "@ng-pi/feedback/styles/feedback.css";
@import "@ng-pi/geo/styles/geo.css";

/* Or per-component / standalone CSS */
@import "@ng-pi/data-entry/input.css";
@import "@ng-pi/editor/editor.css";
@import "@ng-pi/command/command.css";
```

## `<pi-icon>` SVG Sprite Configuration

Configure `providePiIcon()` in `app.config.ts` so `<pi-icon name="..." />` resolves symbols from your SVG sprite:

```typescript
import { providePiIcon } from '@ng-pi/base/icon';

export const appConfig = {
  providers: [
    providePiIcon({
      spriteUrl: '/assets/svg/sprite.svg', // default: '/assets/svg/sprite.svg'
      spriteUrls: ['/assets/svg/sprite.svg'], // optional multiple sprites
      symbolPrefix: '', // optional symbol ID prefix
      defaultSize: 16,
      preload: true, // injects <link rel="preload" as="fetch" crossorigin="anonymous">
    }),
  ],
};
```

### Tailwind CSS v4 Bridge (Docs / Host Apps)

```css
@import "tailwindcss";
@import "@ng-pi/base/styles/theme.css";
@import "@ng-pi/base/styles/base.css";

@custom-variant dark (&:where([data-theme="dark"], [data-theme="dark"] *));

@theme inline {
  --color-pi-primary: var(--pi-primary);
  --font-pi-sans: var(--pi-font-sans);
  /* Do NOT re-declare --spacing, --font-sans, or --font-mono here (avoids CSS var cycles) */
}
```

## Theme & Dark Mode (`providePiTheme` / `PiThemeService`)

```typescript
import { providePiTheme } from '@ng-pi/base';

export const appConfig = {
  providers: [
    providePiTheme({
      defaultMode: 'system', // 'light' | 'dark' | 'system' (alias: defaultTheme)
      defaultPreset: 'modern', // 'modern' | 'pixel'
      storageKey: 'pi-theme',
      presetStorageKey: 'pi-theme-preset',
    }),
  ],
};
```

`PiThemeService` exposes signals (`mode`, `preset`, `density`, `primaryColor`, `radius`, `resolvedTheme`, `isDark`) and methods (`setTheme(mode)`, `toggle()`, `setPreset(preset)`, `setDensity(density)`, `setPrimaryColor(hex)`, `setRadius(px)`, `updateTheme(update)`, `resetCustomTokens()`), setting `data-theme="light" | "dark"`, `data-theme-preset="modern" | "pixel"`, and `data-density="compact" | "comfortable"` on `document.documentElement`.

Interactive docs tools:
- **Theme Studio** (`https://ng-pi.tfe.id.vn/docs/theme-studio` and slide-over drawer): Switch `Modern`/`Pixel` presets, adjust `compact`/`default`/`comfortable` density, customize primary & surface colors and border radius live, and copy generated `--pi-*` CSS custom properties.
- **Page Blocks** (`https://ng-pi.tfe.id.vn/docs/blocks`): Copy-paste multi-component Angular 22 templates for `Auth`, `Admin CRUD Table` (`[serverSide]="true"`, `[trackBy]`, `(loadMore)`, expandable `<pi-descriptions>` rows), and `Settings`.

## 4px Sizing & Control Heights

- `--pi-spacing`: `4px` (overridable via `--spacing`)
- Control heights:
  - `--pi-control-sm`: `32px`
  - `--pi-control-md`: `36px`
  - `--pi-control-lg`: `40px`
  - `--pi-input-height`: `40px`
- Border radius: `--pi-radius-sm` (`6px`), `--pi-radius-md` (`8px`), `--pi-radius-lg` (`10px`), `--pi-radius-xl` (`14px`).

## 4px-Grid Typography Scale

| Variant | Size / Line-Height | Weight | Tokens |
| --- | --- | --- | --- |
| `h1` | `64px` / `68px` | `700` | `--pi-h1-size`, `--pi-h1-lh`, `--pi-h1-ls` (`-0.02em`) |
| `h2` | `48px` / `54px` | `700` | `--pi-h2-size`, `--pi-h2-lh`, `--pi-h2-ls` (`-0.02em`) |
| `h3` | `36px` / `44px` | `700` | `--pi-h3-size`, `--pi-h3-lh`, `--pi-h3-ls` (`-0.015em`) |
| `h4` | `28px` / `36px` | `700` | `--pi-h4-size`, `--pi-h4-lh`, `--pi-h4-ls` (`-0.01em`) |
| `h5` | `20px` / `28px` | `600` | `--pi-h5-size`, `--pi-h5-lh`, `--pi-h5-ls` (`-0.01em`) |
| `s1` | `16px` / `24px` | `600` | `--pi-s1-size`, `--pi-s1-lh` |
| `s2` | `14px` / `20px` | `600` | `--pi-s2-size`, `--pi-s2-lh` |
| `s3` | `12px` / `16px` | `600` | `--pi-s3-size`, `--pi-s3-lh` |
| `b1` | `16px` / `24px` | `400` | `--pi-b1-size`, `--pi-b1-lh` |
| `b2` | `14px` / `20px` | `400` | `--pi-b2-size`, `--pi-b2-lh` |
| `b3` | `12px` / `16px` | `400` | `--pi-b3-size`, `--pi-b3-lh` |
| `c1` | `12px` / `16px` | `500` | `--pi-c1-size`, `--pi-c1-lh`, `--pi-c1-ls` (`0.01em`) |
| `c2` | `10px` / `14px` | `400` | `--pi-c2-size`, `--pi-c2-lh`, `--pi-c2-ls` (`0.01em`) |

*(Deprecated aliases `subtitle1`–`subtitle3`, `body1`–`body3`, `caption1`–`caption2` are still supported.)*

## Semantic Color Tokens (`theme.css`)

- **Surfaces**: `--pi-bg`, `--pi-surface`, `--pi-bg-subtle`, `--pi-bg-muted`, `--pi-surface-hover`, `--pi-bg-selected`, `--pi-bg-pressed`, `--pi-bg-disabled`
- **Brand / Sweet**: `--pi-primary`, `--pi-primary-hover`, `--pi-primary-active`, `--pi-primary-subtle`, `--pi-primary-fg`, `--pi-sweet`, `--pi-sweet-hover`, `--pi-sweet-pressed`, `--pi-sweet-border`, `--pi-on-sweet`, `--pi-highlight`
- **Text**: `--pi-text`, `--pi-text-secondary`, `--pi-text-muted`, `--pi-text-disabled`
- **Borders & Tooltip**: `--pi-border`, `--pi-border-strong`, `--pi-border-hover`, `--pi-border-subtle`, `--pi-tooltip-bg`, `--pi-tooltip-fg`
- **Status**: `--pi-success` (`-text`, `-bg`, `-border`), `--pi-warning` (`-text`, `-bg`, `-border`), `--pi-error` (`-hover`, `-active`, `-text`, `-bg`, `-border`), `--pi-info` (`-text`, `-bg`, `-border`)
