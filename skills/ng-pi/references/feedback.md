# `@ng-pi/feedback` Reference

## Alert (`@ng-pi/feedback/alert`)

- **Class**: `AlertComponent` (`pi-alert`)
- **Inputs**: `type` (`'info' | 'success' | 'warning' | 'error'`), `title`, `description`, `showIcon`, `icon`, `closable`, `closeText`, `closeAriaLabel`, `banner`
- **Outputs**: `closed` (`void`)

## Drawer (`@ng-pi/feedback/drawer`)

- **Class**: `PiDrawer` (`pi-drawer`) + directives `[piDrawerHeader]` (`PiDrawerHeaderDirective`), `[piDrawerFooter]` (`PiDrawerFooterDirective`)
- **Imperative Service**: `PiDrawerService` (`providedIn: 'root'`) — `open<T, D, R>(componentOrTemplate, config?)` returning `PiDrawerRef<R>` (`close(result?)`, `afterClosed`, `closed`, `result`); inject `PI_DRAWER_DATA` for `config.data`.
- **Inputs**: `open` (`model<boolean>(false)`), `title`, `placement` (`'left' | 'right'`, default `'right'`), `width` (`'400px'`), `closable` (`true`), `maskClosable` (`true`), `headerTemplate`, `contentTemplate`, `footerTemplate`, `defaultAriaLabel`, `closeAriaLabel`
- **Outputs**: `closed` (`void`)

## Modal (`@ng-pi/feedback/modal`)

- **Class**: `PiModal` (`pi-modal`) + directives `[piModalHeader]` (`PiModalHeaderDirective`), `[piModalFooter]` (`PiModalFooterDirective`)
- **Imperative Service**: `PiModalService` (`providedIn: 'root'`) — `open<T, D, R>(componentOrTemplate, config?)` and `confirm(config)` (supports `danger`, `okText`, `cancelText`, async `onOk`) returning `PiModalRef<R>` (`close(result?)`, `afterClosed`, `closed`, `result`); inject `PI_MODAL_DATA` for `config.data`.
- **Inputs**: `open` (`model<boolean>(false)`), `title`, `width` (`'480px'`), `centered` (`true`), `closable` (`true`), `maskClosable` (`true`), `danger` (`false`), `showFooter` (`true`), `confirmText` (`'Confirm'`), `cancelText` (`'Cancel'`), `hint`, `headerTemplate`, `contentTemplate`, `footerTemplate`, aria labels
- **Outputs**: `confirmed` (`void`), `cancelled` (`void`)

## Message (`@ng-pi/feedback/message`)

- **Service**: `PiMessageService` (`providedIn: 'root'`)
  - Signal: `messages` (readonly `IPiMessageItem[]`)
  - Methods: `info(content, argsOrDuration?)`, `success(...)`, `warning(...)`, `error(...)`, `loading(...)`, `open(type, content, argsOrDuration?, fallbackDuration?)`, `remove(id, reason?)`, `clear()`
  - Returns `Promise<PiToastCloseReason>` (`'timeout' | 'manual'`)
  - `IPiMessageArgs`: `{ duration?: number; placement?: PiToastPlacement; closable?: boolean }`
- **Container**: `PiMessageContainer` (`pi-message-container`) — mount once in root app shell.

## Notification (`@ng-pi/feedback/notification`)

- **Service**: `PiNotificationService` (`providedIn: 'root'`)
  - Signal: `notifications` (readonly `IPiNotificationItem[]`)
  - Methods: `info(title, description?, argsOrDuration?)`, `success(...)`, `warning(...)`, `error(...)`, `open(options, args?)`, `remove(id, reason?)`, `clear()`
  - `IPiNotificationOptions`: `title`, `description?`, `type?`, `duration?`, `durationMs?`, `placement?` (default `'top-right'`), `closable?` (default `true`)
- **Container**: `PiNotificationContainer` (`pi-notification-container`) — mount once in root app shell.

## Progress (`@ng-pi/feedback/progress`)

- **Class**: `ProgressComponent` (alias `PiProgress`, `pi-progress`)
- **Inputs**: `type` (`'line' | 'circle'`), `percent` (`number`, default `0`), `status` (`'default' | 'success' | 'warning' | 'error'`), `size` (`'sm' | 'md'`), `showInfo` (`true`), `labelPosition` (`'outside' | 'inside'`)
