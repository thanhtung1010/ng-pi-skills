# Standalone Component Packages (10)

All 10 standalone packages export directly from their root package (`@ng-pi/<pkg>`) and ship their own stylesheet (`@ng-pi/<pkg>/<pkg>.css` or `@ng-pi/<pkg>/styles/<pkg>.css`). Install with `npm install -E`.

## 1. Command Palette (`@ng-pi/command`)

- **Exports**: `PiCommand` (alias `PiCommandComponent`), `PiCommandService`
- **Selector**: `pi-command`
- **CSS**: `@import "@ng-pi/command/command.css";`
- **Peer Deps**: `@ng-pi/base`
- **Inputs**: `useService` (`false`), `globalShortcut` (`true`, `⌘K` / `Ctrl+K`), `closeOnSelect` (`true`), `clearOnClose` (`true`)

## 2. Rich Text Editor (`@ng-pi/editor`)

- **Exports**: `PiEditorComponent`, `sanitizeEditorHtml`, `buildEditorJson`
- **Selector**: `pi-editor` (`ControlValueAccessor` + `FormValueControl<PI_EDITOR_VALUE>`)
- **CSS**: `@import "@ng-pi/editor/editor.css";`
- **Peer Deps**: `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms`, `@angular/aria`
- **Inputs**: `disabled`, `readonly`, `invalid`, `touched`, `required`, HTML/JSON output & built-in HTML sanitizer

## 3. OTP Input (`@ng-pi/otp-input`)

- **Exports**: `PiOtpInput`
- **Selector**: `pi-otp-input` (`ControlValueAccessor` + `FormValueControl<string>`)
- **CSS**: `@import "@ng-pi/otp-input/otp-input.css";`
- **Peer Deps**: `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms`
- **Inputs**: `length` (`6`), `mask` (`false`), `disabled`, `readonly`, `invalid`, `touched`, `required`

## 4. Rate (`@ng-pi/rate`)

- **Exports**: `PiRate`
- **Selector**: `pi-rate` (`ControlValueAccessor` + `FormValueControl<number>`)
- **CSS**: `@import "@ng-pi/rate/rate.css";`
- **Peer Deps**: `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms`
- **Inputs**: `count` (`5`), `allowHalf` (`false`), `allowClear` (`true`), `showTooltipLabel` (`false`), `disabled`, `readonly`, `invalid`, `touched`, `required`

## 5. Transfer (`@ng-pi/transfer`)

- **Exports**: `PiTransfer`, `PiTransferItemDirective` (`ng-template[piTransferItem]`)
- **Selector**: `pi-transfer` (`ControlValueAccessor` + `FormValueControl<readonly string[]>`)
- **CSS**: `@import "@ng-pi/transfer/transfer.css";`
- **Peer Deps**: `@ng-pi/base`, `@ng-pi/data-entry`, `@angular/forms`
- **Inputs**: `showSearch` (`false`), `showSelectAll` (`true`), `oneWay` (`false`), `disabled`, `invalid`, `touched`, `required`

## 6. QR Code (`@ng-pi/qr`)

- **Exports**: `PiQrComponent` (zero-dependency ISO/IEC 18004 QR encoder)
- **Selector**: `pi-qr`
- **CSS**: `@import "@ng-pi/qr/qr.css";`
- **Peer Deps**: `@ng-pi/base`
- **Inputs**: `value` (required `string`), `size` (`160`), `iconSize` (`36`), `bordered` (`true`)

## 7. Schedule (`@ng-pi/schedule`)

- **Exports**: `PiSchedule`, `PiScheduleEventTemplate` (`ng-template[piScheduleEvent]`), `PI_DATE_VALUE_FORMAT`, `PiDateValueFormat`, `PiScheduleDateInput`
- **Selector**: `pi-schedule`
- **CSS**: `@import "@ng-pi/schedule/schedule.css";`
- **Peer Deps**: `@ng-pi/base`
- **Emitted Format**: Emits full ISO 8601 Date-Time strings with local timezone offset (`YYYY-MM-DDTHH:mm:ss±HH:mm`, e.g., `2027-01-02T09:00:00+07:00`) on `date`, `slotClick`, and `rangeChange` by default (`valueFormat="iso"`), or calendar `YYYY-MM-DD` when `valueFormat="date"`. Accepts `Date`, full ISO 8601 (`+07:00`, `Z`), and `YYYY-MM-DD` on `date` and event `start`/`end`.
- **Inputs**: `events`, `view` (`model`, default `'week'`), `date` (`model<Date | string>`), `valueFormat` (`'iso' | 'date'`, default `'iso'`), `startHour` (`7`), `endHour` (`21`), `slotDuration` (`60`), `firstDayOfWeek` (`1`), `showCurrentTime` (`true`), `height` (`'640px'`)

## 8. Tour (`@ng-pi/tour`)

- **Exports**: `PiTour`
- **Selector**: `pi-tour`
- **CSS**: `@import "@ng-pi/tour/tour.css";`
- **Peer Deps**: `@ng-pi/base`
- **Inputs**: `mask` (`true`), `closable` (`true`), `maskClosable` (`false`), `keyboard` (`true`), `spotlightPadding` (`8`)

## 10. Watermark (`@ng-pi/watermark`)

- **Exports**: `PiWatermark`
- **Selector**: `pi-watermark`
- **CSS**: `@import "@ng-pi/watermark/watermark.css";`
- **Peer Deps**: `@ng-pi/base`
- **Inputs**: `width` (`120`), `height` (`64`), `rotate` (`-22`), `zIndex` (`9`), `opacity` (`0.18`), `antiTamper` (`true`)

## 11. Pi Calculator (`@ng-pi/calculator`)

- **Exports**: `PiCalculator` (alias `PiCalculatorComponent`), `PiCalcWorkerClient`, `computePiSync`, `buildPiDisplaySegments`, `formatPiGrouped`, `sanitizePiDecimals`, `searchPiFractionalDigits`
- **Selector**: `pi-calculator`
- **CSS**: `@import "@ng-pi/calculator/calculator.css";`
- **Peer Deps**: `@ng-pi/base`, `@ng-pi/data-display`, `@ng-pi/data-entry`, `@ng-pi/feedback`
