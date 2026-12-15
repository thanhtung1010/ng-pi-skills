# ng-pi Agent Skills

Official Agent Skill repository for [`@ng-pi/*`](https://github.com/thanhtung1010/ng-pi) — an Angular 21+ standalone UI component library built on a strict `4px` design system with CSS custom property tokens (`--pi-*`), signal-based inputs/outputs, and zero-Tailwind native nested CSS.

Live documentation: [https://pi.tfe.id.vn](https://pi.tfe.id.vn)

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

## Packages Covered

| Package | Description | Peer Dependencies |
| --- | --- | --- |
| `@ng-pi/base` | Core theme (`--pi-*`), overlay, layout, flex, grid, space, splitter, divider, typography, icon, button, loading, result | `@angular/core`, `@angular/common`, `rxjs` |
| `@ng-pi/navigation` | Anchor, breadcrumb, dropdown, float-button, menu, page-header, tabs | `@ng-pi/base`, `@angular/aria`, `@angular/core`, `@angular/common` |
| `@ng-pi/data-entry` | Form, form-field, input, textarea, editor, input-number, checkbox, radio, switch, select, date-picker, time-picker, upload, steps | `@ng-pi/base`, `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/aria` |
| `@ng-pi/data-display` | Avatar, badge, card, collapse, descriptions, pagination, popover, segmented, table, tag, timeline, tooltip, tree, tree-svg | `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/aria` |
| `@ng-pi/feedback` | Alert, drawer, modal, message, notification, progress | `@ng-pi/base`, `@angular/core`, `@angular/common` |
| `@ng-pi/geo` | Country select, nationality select, phone input, address, Vietnam 3-tier to 2-tier address converter | `@ng-pi/base`, `@ng-pi/data-entry`, `google-libphonenumber`, `@angular/aria`, `@angular/forms` |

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
            └── geo.md
```

## License

MIT — see [LICENSE](./LICENSE).
