# ng-pi Agent Skills

Official Agent Skill repository for [`@ng-pi/*`](https://github.com/thanhtung1010/ng-pi) — an Angular 22+ standalone, zoneless-ready UI and signal-state library (18 packages) built on a strict `4px` design system with CSS custom property tokens (`--pi-*`), signal-based inputs/outputs, and zero-Tailwind native nested CSS.

Live documentation: [https://ng-pi.tfe.id.vn](https://ng-pi.tfe.id.vn)

## Quick Install

Install the skill with the [Agent Skills CLI](https://skills.sh):

```bash
npx skills add thanhtung1010/ng-pi-skills
```

### Manual Installation

Copy `skills/ng-pi/` into your agent's skill directory:

| Agent / Tool | Destination Path |
| --- | --- |
| Antigravity / Gemini CLI | `.agents/skills/ng-pi/` (workspace) or `~/.agents/skills/ng-pi/` (global) |
| Claude Code | `.claude/skills/ng-pi/` (workspace) or `~/.claude/skills/ng-pi/` (global) |
| Cursor | `.cursor/skills/ng-pi/` (workspace) or `~/.cursor/skills/ng-pi/` (global) |

## Packages Covered (18)

### Core UI Packages (6)

| Package | Description | Peer Dependencies |
| --- | --- | --- |
| `@ng-pi/base` | Core theme (`--pi-*`), a11y, overlay, layout, flex, grid, space, splitter, divider, typography, icon, button, loading, result, virtual-scroll | `@angular/core`, `@angular/common` (`>=22.0.0`) |
| `@ng-pi/navigation` | Anchor, breadcrumb, context-menu, dropdown, float-button, menu, page-header, tabs | `@ng-pi/base`, `@angular/aria`, `@angular/core`, `@angular/common` |
| `@ng-pi/data-entry` | Form, form-field, input, textarea, input-number, currency, checkbox, radio, switch, select, cascader, tree-select, autocomplete, mention, tag-input, color-picker, date-picker, date-range-picker, time-picker, slider, upload, steps | `@ng-pi/base`, `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/aria` |
| `@ng-pi/data-display` | Avatar, badge, card, carousel, collapse, descriptions, image, pagination, popover, segmented, statistic, table, tag, timeline, tooltip, tree, tree-svg | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/aria` |
| `@ng-pi/feedback` | Alert, drawer, modal, message, notification, progress | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/geo` | Country select, nationality select, phone input, address, Vietnam 3-tier to 2-tier address converter | `@ng-pi/base`, `@ng-pi/data-entry`, `libphonenumber-js`, `@angular/aria`, `@angular/forms` |

### Standalone Component Packages (11)

| Package | Description | Peer Dependencies |
| --- | --- | --- |
| `@ng-pi/command` | Command palette (`⌘K`) component & `PiCommandService` | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/editor` | Rich text editor (HTML/JSON output, built-in HTML sanitizer) | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/aria`, `@angular/forms` |
| `@ng-pi/otp-input` | One-time passcode (OTP) input component | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms` |
| `@ng-pi/rate` | Star / custom icon rating input component | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms` |
| `@ng-pi/transfer` | Dual-list transfer selector component | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms` |
| `@ng-pi/qr` | Zero-dependency ISO/IEC 18004 QR Code component | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/calendar` | Full-size calendar display component | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/schedule` | Day/week/month schedule and event timeline component | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/tour` | Guided step-by-step product tour overlay component | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/watermark` | Tiled watermark overlay component | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/calculator` | Arbitrary-precision BigInt Pi calculator component | `@ng-pi/base`, `@ng-pi/data-display`, `@ng-pi/data-entry`, `@ng-pi/feedback` |

### Reactive Signal Utilities (1)

| Package | Description | Peer Dependencies |
| --- | --- | --- |
| `@ng-pi/signal` | Signal-first reactive `arraySignal` (`@ng-pi/signal/array`) and `objectSignal` (`@ng-pi/signal/object`) state utilities | `@angular/core` (`>=22.0.0`) |

## Repository Structure

```text
ng-pi-skills/
├── README.md
├── LICENSE
└── skills/
    └── ng-pi/
        ├── SKILL.md
        ├── example-prompts/
        │   └── quickstart.md
        └── references/
            ├── setup-and-theme.md
            ├── base.md
            ├── navigation.md
            ├── data-entry.md
            ├── data-display.md
            ├── feedback.md
            ├── geo.md
            ├── standalone-packages.md
            └── signal.md
```

## License

MIT — see [LICENSE](./LICENSE).
