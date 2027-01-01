# `@ng-pi/base` Reference

Root entry (`@ng-pi/base`) exports `PI_VERSION`, `PI_THEME_CONFIG`, `PiThemeService`, `providePiTheme`, and theme types (`IPiThemeConfig`, `PiThemeMode`, `PiResolvedTheme`, `PiThemePreset`).

## Button (`@ng-pi/base/button`)

- **Class**: `ButtonComponent`
- **Selector**: `button[pi-button], a[pi-button]`
- **Inputs**:
  - `variant`: `'primary' | 'default' | 'dashed' | 'text' | 'link'` (default `'default'`)
  - `size`: `'sm' | 'md' | 'lg'` (default `'md'`; heights: `sm` `32px`, `md` `36px`, `lg` `40px`, strictly capped at max `40px` across densities)
  - `shape`: `'default' | 'circle' | 'round'` (default `'default'`)
  - `danger`, `ghost`, `block`, `loading`, `disabled`: boolean attributes (default `false`)
  - `icon`: `string | undefined`
  - `iconPosition`: `'start' | 'end'` (default `'start'`)

```html
<button pi-button variant="primary" size="md" icon="plus" [loading]="saving()">Save</button>
```

## Icon (`@ng-pi/base/icon`)

- **Provider**: `providePiIcon(config?: IPiIconConfig)` (`spriteUrl`, `spriteUrls`, `baseUrl`, `symbolPrefix`, `defaultSize`)
- **Service**: `IconService`
- **Class**: `IconComponent` (`pi-icon`)
- **Inputs**: `name`, `src`, `size`, `width`, `height`, `color` (default `'currentColor'`), `viewBox`, `rotate`, `label`

## Typography (`@ng-pi/base/typography`)

- **Class**: `TypographyComponent`
- **Selector**: `pi-typography, [pi-typography], [pi-text]`
- **Inputs**: `variant` (`'h1'`–`'h5'`, `'s1'`–`'s3'`, `'b1'`–`'b3'`, `'c1'`–`'c2'`; default `'b2'`), `color` (`'primary' | 'secondary' | 'tertiary' | 'disabled' | 'highlight' | 'success' | 'warning' | 'danger'`), `weight` (`'normal' | 'medium' | 'semibold' | 'bold'`), `underline`, `delete`, `code`, `ellipsis` (`boolean | number`), `copyable` (`boolean | string`), `copyLabel`, `copiedLabel`
- **Outputs**: `copied` (`string`)

## Divider (`@ng-pi/base/divider`)

- **Class**: `DividerComponent` (`pi-divider`)
- **Inputs**: `type` (`'horizontal' | 'vertical'`), `variant` (`'solid' | 'dashed' | 'dotted'`), `orientation` (`'left' | 'center' | 'right'`), `text`, `plain`, `dashed`

## Flex (`@ng-pi/base/flex`)

- **Class**: `FlexComponent` (`pi-flex`)
- **Inputs**: `vertical`, `reverse`, `justify` (`'start' | 'center' | 'end' | 'between' | 'around' | 'evenly'`), `align` (`'start' | 'center' | 'end' | 'stretch' | 'baseline'`), `gap` (`'sm' | 'md' | 'lg' | number`, default `'md'`), `wrap` (`boolean | 'nowrap' | 'wrap' | 'wrap-reverse'`)

## Grid (`@ng-pi/base/grid`)

- `RowComponent` (`pi-row`): `gutter` (`number | readonly [number, number]`), `align` (`'top' | 'middle' | 'bottom' | 'stretch'`), `justify` (`'start' | 'center' | 'end' | 'between' | 'around' | 'evenly'`)
- `ColComponent` (`pi-col`): `span` (default `24`), `offset` (default `0`), `xs`, `sm`, `md`, `lg`, `xl` (`number | IPiColBreakpoint`)

## Layout (`@ng-pi/base/layout`)

- `LayoutComponent` (`pi-layout`): `hasSider` (`boolean | undefined`)
- `HeaderComponent` (`pi-header`): `height` (default `56`)
- `SiderComponent` (`pi-sider`): `width` (default `240`), `collapsedWidth` (default `64`), `collapsed` (`model<boolean>(false)`), `collapsible`, `reverseArrow`, `breakpoint` (`'xs' | 'sm' | 'md' | 'lg' | 'xl'`), `expandAriaLabel`, `collapseAriaLabel`; output `breakpointChange` (`boolean`)
- `ContentComponent` (`pi-content`), `FooterComponent` (`pi-footer`)

## Space (`@ng-pi/base/space`)

- `SpaceComponent` (`pi-space`): `direction` (`'horizontal' | 'vertical'`), `size` (`'sm' | 'md' | 'lg' | number`), `align`, `wrap`, `split` (`string | TemplateRef<unknown>`)
- `SpaceItemDirective` (`ng-template[piSpaceItem]`)
- `SpaceCompactComponent` (`pi-space-compact`): `block`

## Splitter (`@ng-pi/base/splitter`)

- `SplitterComponent` (`pi-splitter`): `layout` (`'horizontal' | 'vertical'`), aria labels; outputs `resizeStart`, `resize`, `resizeEnd` (`readonly number[]`)
- `SplitterPanelComponent` (`pi-splitter-panel`): `size` (`model`), `min`, `max`, `collapsible`, `resizable` (default `true`)

## Loading (`@ng-pi/base/loading`)

- `PiSpinComponent` (`pi-spin`): `loading` (default `true`), `size` (`'sm' | 'md' | 'lg'`), `tip`, `defaultSrLabel`, `overlay`, `icon`, `iconTemplate`
- `PiSkeletonComponent` (`pi-skeleton`): `loading` (default `true`), `rows` (default `3`), `avatar`, `avatarSize`, `title` (default `true`), `active`
- `PiSkeletonAvatar` (`pi-skeleton-avatar`): `size`, `shape` (`'circle' | 'square'`), `active` (default `true`)
- `PiSkeletonButton` (`pi-skeleton-button`): `size`, `block`, `active` (default `true`)
- `PiSkeletonInput` (`pi-skeleton-input`): `size` (default `'lg'`), `block`, `active` (default `true`)
- `PiLoadingBarComponent` (`pi-loading-bar`): `loading` (default `true`), `size`, `tip`

## Result (`@ng-pi/base/result`)

- `ResultComponent` (alias `PiResult`, `pi-result`): `status` (`'info' | 'success' | 'warning' | 'error' | '403' | '404' | '500'`), `size` (`'sm' | 'md'`), `title`, `subTitle`, `icon`
