# `@ng-pi/data-display` Reference

## Avatar (`@ng-pi/data-display/avatar`)

- `AvatarComponent` (`pi-avatar`): `src`, `alt`, `text`, `icon`, `size` (`'sm' | 'md' | 'lg' | 'xl'`), `shape` (`'circle' | 'square'`), `tone` (`'default' | 'primary' | 'success' | 'warning' | 'error' | 'info'`)
- `AvatarGroupComponent` (`pi-avatar-group`): `max`, `size`, `overflowCount`

## Badge (`@ng-pi/data-display/badge`)

- `BadgeComponent` (`pi-badge`): `count`, `overflowCount` (`99`), `showZero`, `dot`, `status` (`'default' | 'processing' | 'success' | 'warning' | 'error'`), `text`, `variant` (`'default' | 'primary' | 'subtle'`), `standalone`, `dotAriaLabel`

## Card (`@ng-pi/data-display/card`)

- `PiCard` (`pi-card`) + directives `[piCardExtra]`, `[piCardCover]`, `[piCardFooter]`
- **Inputs**: `title`, `extra`, `bordered` (`true`), `hoverable`, `size` (`'md' | 'sm'`)

## Carousel (`@ng-pi/data-display/carousel`)

- `PiCarousel` (`pi-carousel`) & `PiCarouselSlide` (`pi-carousel-slide`)
- **Inputs**: `autoplay`, `autoplaySpeed` (`4000`), `pauseOnHover` (`true`), `arrows` (`true`), `dots` (`true`), `loop` (`true`), `swipeable` (`true`)

## Collapse (`@ng-pi/data-display/collapse`)

- `PiCollapse` (`pi-collapse`): `activeKeys` (`model<readonly string[]>([])`), `accordion`, `ghost`, `animated` (`true`)
- `PiCollapsePanel` (`pi-collapse-panel`): `key` (required), `header` (required), `extra`, `icon`, `actionsTemplate`, `disabled`

## Descriptions (`@ng-pi/data-display/descriptions`)

- `PiDescriptions` (`pi-descriptions`): `title`, `items` (`readonly IPiDescriptionItem[]`), `bordered`, `column` (`1 | 2 | 3`), `layout` (`'horizontal' | 'vertical'`)

## Image & Lightbox (`@ng-pi/data-display/image`)

- `PiImage` (`pi-image`): `preview` (`true`), `placeholder` (`true`)
- `PiImagePreviewGroup` (`pi-image-preview-group`): `infinite` (`true`)
- `PiImageLightbox` (`pi-image-lightbox`): `infinite` (`true`)

## Pagination (`@ng-pi/data-display/pagination`)

- `PaginationComponent` (`pi-pagination`): `page` (`model<number>(1)`), `pageSize` (`model<number>(20)`), `total` (`0`), `size` (`'sm' | 'md'`), `simple`, `disabled`, `showTotal`, `showSizeChanger`, `pageSizeOptions` (`[10, 20, 50, 100]`), text & aria labels

## Popover (`@ng-pi/data-display/popover`)

- `PiPopover` (`pi-popover`): `title`, `content`, `placement` (`PI_OVERLAY_PLACEMENT`, default `'bottom'`), `actionsTemplate`, `confirm`, `okText`, `cancelText`, `defaultConfirmTitle`, `danger`, `open` (`model<boolean>(false)`); outputs `confirmed`, `cancelled`

## Segmented (`@ng-pi/data-display/segmented`)

- `PiSegmented` (`pi-segmented`): `options` (`readonly IPiSegmentedOption[]`), `value` (`model<string>('')`), `size` (`'sm' | 'md' | 'lg'`), `block`, `disabled`, `animated` (`true`)

## Statistic (`@ng-pi/data-display/statistic`)

- `PiStatistic` (`pi-statistic`): `title`, `value` (`string | number | null`), `prefix`, `suffix`, `precision`, `groupSeparator` (`','`), `loading`

## Table (`@ng-pi/data-display/table`)

- `PiTable` (`pi-table`) + template directives `PiTableCellDirective` (`ng-template[piTableCell]`), `PiTableHeaderDirective` (`ng-template[piTableHeader]`), `PiTableExpandDirective` (`ng-template[piTableExpand]`):
  - **Inputs**: `columns` (`readonly IPiTableColumn[]`: `{ key, title, sortable?, width?, fixed?: 'left' | 'right' }`), `data` (`readonly Record<string, unknown>[]`), `rowKey` (`'id'`), `selectable`, `selectedKeys` (`model<readonly string[]>([])`), `loading`, `serverSide`, `total`, `expandable`, `expandedKeys` (`model<readonly string[]>([])`), `stickyHeader`, `filters` (`model<IPiTableFilterState>({})`), `emptyText`, `totalPrefixText`, `totalSuffixText`, `page` (`model<number>(1)`), `pageSize` (`model<number>(10)`), `showPagination` (`true`), `sort`, `multiSort`, `sortState` (`model<readonly IPiTableSort[]>([])`)
  - **Outputs**: `sortChange` (`readonly IPiTableSort[]`), `paginationChange` (`IPiTablePageEvent`), `filterChange` (`IPiTableFilterState`), `rowClick` (`Record<string, unknown>`)

## Tag (`@ng-pi/data-display/tag`)

- `TagComponent` (`pi-tag`): `variant` (`'default' | 'primary' | 'success' | 'warning' | 'error' | 'info'`), `appearance` (`'subtle' | 'bordered'`), `bordered`, `size` (`'sm' | 'md'`), `icon`, `closable`, `removeAriaLabel`, `checkable`, `disabled`, `checked` (`model<boolean>(false)`); output `closed`

## Timeline (`@ng-pi/data-display/timeline`)

- `PiTimeline` (`pi-timeline`): `items` (`readonly IPiTimelineItem[]`), `animated` (`true`)

## Tooltip (`@ng-pi/data-display/tooltip`)

- `PiTooltip` (`pi-tooltip`): `text`, `placement` (`PI_OVERLAY_PLACEMENT`, default `'top'`)
- `PiTooltipDirective` (`[piTooltip]`): `piTooltip`, `piTooltipPlacement` (`PI_OVERLAY_PLACEMENT`, default `'top'`) — attaches `aria-describedby`, `Escape` dismissal, and hoverable tooltip panel (WCAG 1.4.13) directly to host elements.

## Tree & Tree SVG

- `PiTree` (`@ng-pi/data-display/tree`, `pi-tree`): `nodes` (`readonly IPiTreeNode[]`), `checkable`, `selectable` (`true`), `animated` (`true`), `expandedKeys` (`model`), `checkedKeys` (`model`), `selectedKey` (`model`)
- `PiTreeSvgComponent` (`@ng-pi/data-display/tree-svg`, `pi-tree-svg`): `nodes` (`readonly IPiTreeSvgNode[]`), `nodeWidth` (`180`), `nodeHeight` (`96`), `horizontalGap` (`24`), `verticalGap` (`48`), `orientation` (`'vertical' | 'horizontal'`), `zoomable` (`true`), `pannable` (`true`), `nodeTemplate`, `selectedId` (`model`), outputs `nodeClick`, `nodeHover`
