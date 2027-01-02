# `@ng-pi/navigation` Reference

## Anchor (`@ng-pi/navigation/anchor`)

- **Class**: `PiAnchor` (`pi-anchor`)
- **Inputs**: `items` (`readonly IPiAnchorItem[]`), `activeKey` (`model<string>('')`), `offsetTop` (`number`, default `80`), `direction` (`'vertical' | 'horizontal'`), `variant` (`'line' | 'pill' | 'dot'`), `animated` (default `true`), `ariaLabel`
- **Outputs**: `itemClick` (`IPiAnchorItem`)

## Breadcrumb (`@ng-pi/navigation/breadcrumb`)

- `BreadcrumbComponent` (`pi-breadcrumb`):
  - **Inputs**: `items` (`ReadonlyArray<IBreadcrumbItem>`), `separator` (`'/' | 'chevron' | string`), `maxItems`, `ariaLabel`, `expandAriaLabel`
  - **Outputs**: `itemClick` (`IBreadcrumbItem`)
- `BreadcrumbItemComponent` (`pi-breadcrumb-item`):
  - **Inputs**: `label`, `href`, `routerLink`, `icon`, `active`, `disabled`
  - **Outputs**: `itemClick` (`MouseEvent`)

## Context Menu (`@ng-pi/navigation/context-menu`)

- `PiContextMenuDirective` (`[piContextMenu]`):
  - **Inputs**: `piContextMenu` (`readonly IPiContextMenuItem[]`, required), `piContextMenuDisabled` (`boolean`)
- `PiContextMenu` (`pi-context-menu`) & `PiContextMenuService` (programmatic positioning)

## Dropdown (`@ng-pi/navigation/dropdown`)

- **Class**: `PiDropdown` (`pi-dropdown`)
- **Types**: `IPiDropdownItem` (`key`, `label`, `icon?`, `shortcut?`, `disabled?`, `danger?`, `dividerBefore?`, `children?: readonly IPiDropdownItem[]`)
- **Inputs**: `items` (`readonly IPiDropdownItem[]`), `placement` (`PI_OVERLAY_PLACEMENT`, default `'bottom-start'`), `open` (`model<boolean>(false)`)
- **Outputs**: `itemSelect` (`IPiDropdownItem`)
- **Cascading Submenus**:
  - Populate `children` on any `IPiDropdownItem` to nest arbitrary cascading submenu levels with a trailing `chevron-right` icon, `aria-haspopup="menu"`, and `aria-expanded`.
  - Hovering an enabled parent opens its submenu with a `120ms` hover-intent timer (preserving diagonal cursor movement into the child panel); clicking toggles the submenu without closing the root dropdown or emitting `itemSelect`.
  - Disabled parents (`disabled: true` + `children`) render disabled with the trailing chevron visible and ignore hover, click, and keyboard expansion.
  - Submenu panels open beside the parent row (`left: calc(100% + 4px); top: -4px;`), flip left (`right: calc(100% + 4px)`) on viewport overflow, and fall back below on narrow mobile viewports.
  - Supports `ArrowRight` to open and enter a submenu, `ArrowLeft` / `Escape` to close the active submenu level, and `Enter` / click on an enabled leaf item to emit `itemSelect` and close the entire dropdown tree.

## Float Button (`@ng-pi/navigation/float-button`)

- `FloatButtonComponent` (`pi-float-button`):
  - **Inputs**: `icon`, `type` (`'default' | 'primary' | 'sweet'`), `shape` (`'circle' | 'square'`), `size` (`'md' | 'sm'`), `tooltip`, `tooltipAlwaysOpen`, `ariaLabel`, `badge` (`number | boolean`), `backTop` (`boolean | number`), `backTopTarget` (`HTMLElement | null`), `floating`, `disabled`, aria labels
  - **Outputs**: `clicked` (`MouseEvent`)
- `FloatButtonGroupComponent` (`pi-float-button-group`):
  - **Inputs**: `open` (`model<boolean>(false)`), `trigger` (`'click' | 'hover'`), `icon` (`'plus'`), `closeIcon` (`'x'`), `type` (`'primary'`), `shape`, `size`, `tooltip`, `closeTooltip`, `tooltipAlwaysOpen`, `floating`, aria labels

## Menu (`@ng-pi/navigation/menu`)

- **Class**: `PiMenu` (`pi-menu`)
- **Constants & Types**: `PI_MENU_MODES` (`'vertical' | 'horizontal' | 'inline'`), `PI_MENU_ITEM_TYPES` (`'item' | 'group' | 'divider'`), `IPiMenuItem` (`key`, `label`, `type?`, `icon?`, `badge?`, `href?`, `routerLink?`, `disabled?`, `children?`)
- **Inputs**: `items` (`readonly IPiMenuItem[]`), `mode` (`PiMenuMode`, default `'vertical'`), `collapsed` (`boolean`), `selectedKey` (`model<string>('')`), `expandedKeys` (`model<readonly string[]>([])`), `ariaLabel`
- **Outputs**: `itemSelect` (`IPiMenuItem`)
- **Sidebar / Navigation Behavior**:
  - Use `mode="inline"` for collapsible app sidebars with smooth submenu collapse transitions and hierarchical category groups (`type: 'group'`) or visual separators (`type: 'divider'`).
  - Automatically expands any parent submenu whose child matches `selectedKey()`.
  - When `collapsed` is `true`, submenus stay hidden, labels collapse cleanly with `title` tooltips, and clicking a parent emits `itemSelect` so callers can expand the sidebar or navigate.
  - Supports `@angular/aria/menu` in `horizontal` mode and `createRovingKeyManager` keyboard navigation with typeahead across focusable items.

## Page Header (`@ng-pi/navigation/page-header`)

- **Class**: `PageHeaderComponent` (`pi-page-header`)
- **Inputs**: `title`, `subTitle`, `showBack` (`boolean`), `backAriaLabel`, `bordered` (default `true`)
- **Outputs**: `backClick` (`void`)

## Tabs (`@ng-pi/navigation/tabs`)

- `PiTabs` (`pi-tabs`): `activeKey` (`model<string>('')`), `type` (`'line' | 'card'`), `orientation` (`'horizontal' | 'vertical'`), `size` (`'sm' | 'md' | 'lg'`), `animated` (default `true`)
- `PiTabPane` (`pi-tab-pane`): `key` (required), `label` (required), `icon`, `badge`, `disabled`
