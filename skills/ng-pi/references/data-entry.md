# `@ng-pi/data-entry` Reference

All form controls implement both `ControlValueAccessor` (compatible with `ReactiveFormsModule` and `FormsModule`) and Angular Signal Forms (`[formField]` via `FormValueControl` / `FormCheckboxControl`), using signal `model()` / `input()` and unified locked `sm` (`32px`), `md` (`40px`, default — exact `height: 40px; min-height: 40px; max-height: 40px; box-sizing: border-box;` on single-line controls, with `height: auto; min-height: 40px;` only when multi-value `select[multiple]` / `tree-select[multiple]` / `tag-input` wraps), `lg` (`44px`) heights via `--pi-control-height-*` tokens.

## Form & Form Field (`@ng-pi/data-entry/form`)

- `PiForm` (`pi-form`): `layout` (`'vertical' | 'horizontal'`), `labelWidth` (`'140px'`); outputs `submitted`, `resetForm`.
- `PiFormFieldComponent` (alias `PiFormField`, `pi-form-field`):
  - Auto-wires unique `controlId` to `<label [for]>`, `aria-describedby` (error/hint IDs), and `aria-invalid` onto the projected control, and propagates `.pi-form-field--invalid` styling automatically.
  - **Inputs**: `label`, `required` (`boolean | undefined`, auto-detected from `Validators.required`), `hint`, `error`, `errorMessages` (`Partial<IPiFormErrorMessages>`), `forId`
  - **Slot directives**: `[piLabel]` (`PiFormFieldLabelDirective`), `[piHint]` (`PiFormFieldHintDirective`), `[piError]` (`PiFormFieldErrorDirective`), `[piFormFieldControl]` (`PiFormFieldControlDirective`)

## Input (`@ng-pi/data-entry/input`)

- **Class**: `InputComponent` (`pi-input`, `ControlValueAccessor` + `FormValueControl<string>`)
- **Inputs**: `value` (`model<string>('')`), `type` (`'text' | 'password' | 'email' | 'number' | 'search' | 'tel' | 'url'`), `placeholder`, `size` (`'sm' | 'md' | 'lg'`), `variant` (`'outlined' | 'filled' | 'borderless'`), `status` (`'' | 'error' | 'warning'`), `disabled`, `readonly`, `invalid`, `touched`, `required`, `allowClear`, `passwordToggle` (`true`), `showCount`, `maxLength`, `name`, `inputId`, `autocomplete`, `ariaLabel`, `prefixIcon`, `suffixIcon`, `addonBefore`, `addonAfter`
- **Outputs**: `cleared`, `touch`

## Textarea (`@ng-pi/data-entry/textarea`)

- **Class**: `PiTextareaComponent` (`pi-textarea`, `ControlValueAccessor`)
- **Inputs**: `value` (`model<string>('')`), `placeholder`, `rows` (`4`), `disabled`, `readonly`, `invalid`, `maxLength`, `showCount`, `autoSize`, `resize` (`'none' | 'vertical' | 'both'`), `status` (`'default' | 'error'`), `inputId`, `ariaLabel`

> **Note**: Rich Text Editor (`pi-editor`) moved to its own standalone package `@ng-pi/editor` in v2 (see [standalone-packages.md](./standalone-packages.md)).

## Input Number & Separator (`@ng-pi/data-entry/input-number`)

- `PiInputNumber` (`pi-input-number`, `ControlValueAccessor`):
  - **Inputs**: `value` (`model<number | null>(null)`), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `min`, `max`, `step` (`1`), `precision`, `disabled`, `readonly`, `invalid`, `status` (`'default' | 'error'`), `placeholder`, `prefix`, `suffix`, `controlsMode` (`'stacked' | 'split' | 'none'`), `separator` (`boolean | string`), `decimalSeparator` (`'.'`), `name`, `inputId`, aria labels
  - **Outputs**: `touch`
- `PiNumberSeparatorDirective` (`input[piNumberSeparator]`, `ControlValueAccessor`): `piNumberSeparator` (`string | boolean`, default `','`), `decimalSeparator` (`'.'`)
- `PiNumberSeparatorPipe` (`piNumberSeparator`) + utils (`formatNumberWithSeparator`, `stripNumberSeparator`, `sanitizeNumericText`)

## Currency (`@ng-pi/data-entry/currency` & `@ng-pi/data-entry`)

SSR-safe, `Intl.NumberFormat`-backed currency formatting, parsing, and input masking with built-in presets (`VND`, `USD`, `EUR`, `JPY`, `KRW`), bounded formatter caching, and IME composition safety.

- **`providePiCurrency(config: PiCurrencyConfig)`**: App-wide default currency/locale provider (e.g. `{ currency: 'VND', locale: 'vi-VN' }` or `{ currency: 'USD', locale: 'en-US' }`).
- **`PiCurrencyService`**: Injectable root service exposing `config` signal, `configure(config)`, `format(value, overrides?)`, and `parse(raw, overrides?)`.
- **`PiCurrencyDirective`** (`input[piCurrency], pi-input[piCurrency]`, `ControlValueAccessor`):
  - Keeps form control values as clean `number | null` while formatting the DOM input with locale separators and optional currency symbols, preserving caret position across thousand separators.
  - **Inputs**: `currency` (`'VND' | 'USD' | 'EUR' | 'JPY' | 'KRW' | string`), `locale`, `precision` (`0` for `VND`/`JPY`/`KRW`, `2` for `USD`/`EUR`), `formatOn` (`'input' | 'blur'`, default `'input'`), `min`, `max`, `allowNegative` (`true`), `showSymbol` (`true`).
- **`PiCurrencyPipe`** (`piCurrency`, pure): `{{ amount | piCurrency:'VND' }}` or compact `{{ amount | piCurrency:'USD':true }}`.
- **Utilities & Constants**: `formatCurrencyValue(value, config?)`, `parseCurrencyValue(raw, config?)`, `PI_CURRENCY_PRESETS`, `PI_CURRENCY_DEFAULT_PRECISION`, `PI_CURRENCY_LOCALE_SEPARATORS`.

```typescript
// app.config.ts
import { providePiCurrency } from '@ng-pi/data-entry/currency';

export const appConfig = {
  providers: [providePiCurrency({ currency: 'VND', locale: 'vi-VN' })],
};

// component template
// <pi-input piCurrency currency="VND" [min]="10000" [max]="5000000" [formControl]="amountCtrl" />
// <input type="text" piCurrency currency="USD" formatOn="blur" [formControl]="usdCtrl" />
// <span>{{ 12500000 | piCurrency:'VND':true }}</span>
```

## Checkbox (`@ng-pi/data-entry/checkbox`)

- `PiCheckbox` (`pi-checkbox`, `ControlValueAccessor`): `checked` (`model<boolean>(false)`), `value`, `indeterminate`, `disabled`, `invalid`, `touched`, `status` (`'' | 'error'`), `size` (`'sm' | 'md'`), `description`, `name`, `inputId`, `ariaLabel`; output `touch`
- `PiCheckboxGroup` (`pi-checkbox-group`, `ControlValueAccessor`): `value` (`model<ReadonlyArray<string | number>>([])`), `direction` (`'horizontal' | 'vertical'`), `size`, `disabled`

## Radio (`@ng-pi/data-entry/radio`)

- `PiRadioGroup` (`pi-radio-group`, `ControlValueAccessor`): `value` (`model<string | number | null>(null)`), `direction` (`'horizontal' | 'vertical'`), `optionType` (`'default' | 'button'`), `buttonStyle` (`'solid' | 'outline'`), `disabled`, `animated` (`true`), `name`
- `PiRadio` (`pi-radio`): `value`, `checked` (`model<boolean>(false)`), `disabled`, `description`, `name`, `inputId`, `ariaLabel`

## Switch (`@ng-pi/data-entry/switch`)

- **Class**: `PiSwitch` (`pi-switch`, `ControlValueAccessor`)
- **Inputs**: `checked` (`model<boolean>(false)`), `size` (`'sm' | 'md'`), `disabled`, `loading`, `checkedLabel`, `uncheckedLabel`, `icon`, `activeIcon`, `inactiveIcon`, `description`, `inputId`, `ariaLabel`; output `touch`

## Select (`@ng-pi/data-entry/select`)

- **Class**: `PiSelect` (`pi-select`, `ControlValueAccessor` + `FormValueControl`)
- **Inputs**: `options` (`readonly IPiSelectOption[]` with optional `group`, `searchText`, `data`), `value` (`model`), `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`, `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `multiple`, `searchable`, `clearable`, `loading`, `panelMinWidth`, `panelAnchor` (`HTMLElement | null`, aligns dropdown panel width & position to an outer wrapper such as `PiPhoneInput`), `ariaLabel`, `filterFn`, `optionTemplate`, `valueTemplate`, `tagTemplate`, `status`, `disabled`, `invalid`
- **Outputs**: `searchChange`, `touch`
- Dropdown panels match `100%` of the anchor/trigger width (`box-sizing: border-box`) and render roomy option rows (`min-height: 40px`, `padding: 10px 12px`).

## Date Picker (`@ng-pi/data-entry/date-picker`)

- **Class**: `PiDatePicker` (`pi-date-picker`, `ControlValueAccessor` + `FormValueControl`)
- **Emitted Format**: Emits full ISO 8601 Date-Time strings with local timezone offset (`YYYY-MM-DDTHH:mm:ss±HH:mm`, e.g., `2027-01-02T00:00:00+07:00`) by default (`valueFormat="iso"`), or calendar date-only `YYYY-MM-DD` when `valueFormat="date"`. Accepts both full ISO 8601 (`+07:00`, `Z`) and `YYYY-MM-DD` across `value`, `minDate`, `maxDate`, `presets`, and manual typing while keeping visible input display readable (`YYYY-MM-DD` or custom `format`).
- **Inputs**: `mode` (`'single' | 'range'`), `value` (`model`), `valueFormat` (`'iso' | 'date'`, default `'iso'`), `placeholder` (default `'YYYY-MM-DD'`), `format` (`'YYYY-MM-DD'`), `allowInput` (`true`), `minDate`, `maxDate`, `disabledDate`, `presets` (`readonly IPiDatePreset[]`), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `status`, `invalid`, `disabled`, `weekdays`, `months`, aria labels

## Time Picker (`@ng-pi/data-entry/time-picker`)

- **Class**: `PiTimePicker` (`pi-time-picker`, `ControlValueAccessor` + `FormValueControl`)
- **Emitted Format**: Emits full ISO 8601 Date-Time strings with local timezone offset (`YYYY-MM-DDTHH:mm:ss±HH:mm`, e.g., `2027-01-02T09:30:00+07:00`) by default (`valueFormat="iso"`), or `YYYY-MM-DD` when `valueFormat="date"`. Accepts full ISO 8601 (`+07:00`, `Z`), `YYYY-MM-DD`, and `HH:mm[:ss]` inputs while displaying readable `HH:mm:ss` (or 12-hour `hh:mm:ss AM/PM`).
- **Inputs**: `value` (`model<string | null>(null)`), `valueFormat` (`'iso' | 'date'`, default `'iso'`), `placeholder` (default `'HH:mm'`), `use12Hours`, `allowInput` (`true`), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `status`, `invalid`, `disabled`, `nowText`, `okText`, `toggleAriaLabel`

## Upload (`@ng-pi/data-entry/upload`)

- **Class**: `PiUpload` (`upload, pi-upload`, `ControlValueAccessor` + `FormValueControl`)
- **Inputs**: `files` (`model`), `value` (`model`), `mode` (`'button' | 'dropzone'`), `accept`, `multiple`, `maxSize`, `maxCount`, `status`, `invalid`, `disabled`, `directory`, `listType` (`'text' | 'picture' | 'picture-card'`), `showUploadList` (`true`), `beforeUpload`, `customRequest`, text/aria labels
- **Outputs**: `preview`, `remove`, `fileRemove` (`IPiUploadFile`), `touch`

## Slider (`@ng-pi/data-entry/slider`)

- **Class**: `PiSlider` (`pi-slider`, `ControlValueAccessor` + `FormValueControl`)
- **Inputs**: `value` (`model<number | readonly [number, number]>(0)`), `min` (`0`), `max` (`100`), `step` (`1`), `range` (`false`), `marks` (`readonly IPiSliderMark[]`), `showTooltip` (`true`), `status`, `invalid`, `disabled`, `required`
- **Outputs**: `touch`

## Autocomplete (`@ng-pi/data-entry/autocomplete`)

- **Class**: `PiAutocomplete` (`pi-autocomplete`, `ControlValueAccessor` + `FormValueControl`)
- **Inputs**: `value` (`model<string>('')`), `options` (`readonly (string | IPiAutocompleteOption)[]`), `filterOptions` (`true`), `loading`, `clearable`, `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `status`, `invalid`, `disabled`, `optionTemplate`
- **Outputs**: `searchChange`, `optionSelected`, `touch`

## Steps (`@ng-pi/data-entry/steps`)

- `StepsComponent` (`pi-steps`): `current` (`model<number>(0)`), `direction` (`'horizontal' | 'vertical'`), `size` (`'sm' | 'md'`), `status` (`'wait' | 'process' | 'finish' | 'error'`), `clickable`, `animated` (`true`), `steps` (`ReadonlyArray<IStepItem>`)
- `StepComponent` (`pi-step`): `title`, `description`, `icon`, `status`, `disabled`, `stepIndex`, `lastStep`, `form` (`AbstractControl | null`)

## Additional Data Entry Components

- **Cascader** (`@ng-pi/data-entry/cascader`, `PiCascader`, `pi-cascader`): `searchable`, `changeOnSelect`, `clearable` (`true`), `disabled`, `invalid`, `touched`, `required`
- **Tree Select** (`@ng-pi/data-entry/tree-select`, `PiTreeSelect`, `pi-tree-select`): `multiple`, `checkable`, `checkStrictly`, `allowSelectParent` (`false`; parent click toggles expand/collapse by default), `searchable`, `clearable` (`true`), `defaultExpandAll`, `disabled`, `invalid`, `touched`, `required`
- **Date Range Picker** (`@ng-pi/data-entry/date-range-picker`, `PiDateRangePicker`, `pi-date-range-picker`): Emits full ISO 8601 Date-Time strings with local timezone offset (`YYYY-MM-DDTHH:mm:ss±HH:mm`, e.g., `2027-01-02T00:00:00+07:00`) by default (`valueFormat="iso"`), or calendar `YYYY-MM-DD` when `valueFormat="date"`, while keeping visible inputs readable as `YYYY-MM-DD` and accepting both full ISO 8601 (`+07:00`, `Z`) and `YYYY-MM-DD` for `value`, `minDate`, `maxDate`, `presets`, and manual typing (`editable` default `true`, set `[editable]="false"` for readonly select-only without mobile keyboard popup), `<pi-icon name="arrow-right" />` separator (`separatorIcon` default `'arrow-right'`, backward-compatible optional `separator` text override), decoupled left/right calendar month/year navigation, auto-close when range completion finishes (stays open after first date) and immediate outside-click dismissal, single horizontal row across breakpoints (`2` calendar icons `>= 768px`, `1` leading left-side calendar icon `< 768px`); inputs `value`, `valueFormat` (`'iso' | 'date'`, default `'iso'`), `startPlaceholder` (`'YYYY-MM-DD'`), `endPlaceholder` (`'YYYY-MM-DD'`), `editable` (`true`), `separatorIcon` (`'arrow-right'`), `separator` (`null`), `size`, `status`, `clearable` (`true`), `minDate`, `maxDate`, `disabledDate`, `presets`, `disabled`, `invalid`, `touched`, `required`
- **Mention** (`@ng-pi/data-entry/mention`, `PiMention`, `pi-mention` + `ng-template[piMentionOption]`): `multiline` (`true`), `rows` (`3`), `loading`, `disabled`, `readonly`, `invalid`, `touched`, `required`
- **Tag Input** (`@ng-pi/data-entry/tag-input`, `PiTagInput`, `pi-tag-input`): `addOnBlur` (`true`), `allowDuplicates`, `clearable`, `disabled`, `readonly`, `invalid`, `touched`, `required`
- **Color Picker** (`@ng-pi/data-entry/color-picker`, `PiColorPicker`, `pi-color-picker`): `showText` (`true`), `clearable`, `disabled`, `invalid`, `touched`, `required`
