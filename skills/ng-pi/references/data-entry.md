# `@ng-pi/data-entry` Reference

All form controls implement `ControlValueAccessor` (compatible with `ReactiveFormsModule` and `FormsModule`) and use signal `model()` / `input()`.

## Form & Form Field (`@ng-pi/data-entry/form`)

- `PiForm` (`pi-form`): `layout` (`'vertical' | 'horizontal'`), `labelWidth` (`'140px'`); outputs `submitted`, `resetForm`.
- `PiFormFieldComponent` (alias `PiFormField`, `pi-form-field`):
  - **Inputs**: `label`, `required` (`boolean | undefined`, auto-detected from `Validators.required`), `hint`, `error`, `errorMessages` (`Partial<IPiFormErrorMessages>`), `forId`
  - **Slot directives**: `[piLabel]` (`PiFormFieldLabelDirective`), `[piHint]` (`PiFormFieldHintDirective`), `[piError]` (`PiFormFieldErrorDirective`), `[piFormFieldControl]` (`PiFormFieldControlDirective`)

## Input (`@ng-pi/data-entry/input`)

- **Class**: `InputComponent` (`pi-input`, `ControlValueAccessor` + `FormValueControl<string>`)
- **Inputs**: `value` (`model<string>('')`), `type` (`'text' | 'password' | 'email' | 'number' | 'search' | 'tel' | 'url'`), `placeholder`, `size` (`'sm' | 'md' | 'lg'`), `variant` (`'outlined' | 'filled' | 'borderless'`), `status` (`'' | 'error' | 'warning'`), `disabled`, `readonly`, `invalid`, `touched`, `required`, `allowClear`, `passwordToggle` (`true`), `showCount`, `maxLength`, `name`, `inputId`, `autocomplete`, `ariaLabel`, `prefixIcon`, `suffixIcon`, `addonBefore`, `addonAfter`
- **Outputs**: `cleared`, `touch`

## Textarea (`@ng-pi/data-entry/textarea`)

- **Class**: `PiTextareaComponent` (`pi-textarea`, `ControlValueAccessor`)
- **Inputs**: `value` (`model<string>('')`), `placeholder`, `rows` (`4`), `disabled`, `readonly`, `invalid`, `maxLength`, `showCount`, `autoSize`, `resize` (`'none' | 'vertical' | 'both'`), `status` (`'default' | 'error'`), `inputId`, `ariaLabel`

## Rich Text Editor (`@ng-pi/data-entry/editor`)

- **Class**: `PiEditorComponent` (`pi-editor`, `ControlValueAccessor`)
- **Inputs**: `value` (`model<string>('')`), `placeholder`, `disabled`, `readonly`, `invalid`, `minHeight` (`'160px'`), `maxHeight`, `status` (`'default' | 'error'`), `ariaLabel`, `sizeOptions` (`IPiEditorTextSizeOption[]`), toolbar labels
- **Utilities**: `sanitizeEditorHtml(html, isBrowser)`, `PI_EDITOR_ALLOWED_TAGS`, `PI_EDITOR_ALLOWED_CLASSES`

## Input Number & Separator (`@ng-pi/data-entry/input-number`)

- `PiInputNumber` (`pi-input-number`, `ControlValueAccessor`):
  - **Inputs**: `value` (`model<number | null>(null)`), `size` (`'sm' | 'md' | 'lg'`, default `'lg'`), `min`, `max`, `step` (`1`), `precision`, `disabled`, `readonly`, `invalid`, `status` (`'default' | 'error'`), `placeholder`, `prefix`, `suffix`, `controlsMode` (`'stacked' | 'split' | 'none'`), `separator` (`boolean | string`), `decimalSeparator` (`'.'`), `name`, `inputId`, aria labels
  - **Outputs**: `touch`
- `PiNumberSeparatorDirective` (`input[piNumberSeparator]`, `ControlValueAccessor`): `piNumberSeparator` (`string | boolean`, default `','`), `decimalSeparator` (`'.'`)
- `PiNumberSeparatorPipe` (`piNumberSeparator`) + utils (`formatNumberWithSeparator`, `stripNumberSeparator`, `sanitizeNumericText`)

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

- **Class**: `PiSelect` (`pi-select`, `ControlValueAccessor`)
- **Inputs**: `options` (`readonly IPiSelectOption[]`), `value` (`model<string | readonly string[] | null>(null)`), `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`, `size` (`'sm' | 'md' | 'lg'`, default `'lg'`), `multiple`, `searchable`, `clearable`, `disabled`, `invalid`

## Date Picker (`@ng-pi/data-entry/date-picker`)

- **Class**: `PiDatePicker` (`pi-date-picker`, `ControlValueAccessor`)
- **Inputs**: `mode` (`'single' | 'range'`), `value` (`model<string | IPiDateRange | null>(null)`), `placeholder`, `format` (`'YYYY-MM-DD'`), `allowInput` (`true`), `size` (`'sm' | 'md' | 'lg'`, default `'lg'`), `disabled`, `weekdays`, `months`, aria labels

## Time Picker (`@ng-pi/data-entry/time-picker`)

- **Class**: `PiTimePicker` (`pi-time-picker`, `ControlValueAccessor`)
- **Inputs**: `value` (`model<string | null>(null)`), `placeholder`, `use12Hours`, `allowInput` (`true`), `size` (`'sm' | 'md' | 'lg'`, default `'lg'`), `disabled`, `nowText`, `okText`, `toggleAriaLabel`

## Upload (`@ng-pi/data-entry/upload`)

- **Class**: `PiUpload` (`upload, pi-upload`, `ControlValueAccessor`)
- **Inputs**: `files` (`model<readonly IPiUploadFile[]>([])`), `mode` (`'button' | 'dropzone'`), `accept`, `multiple`, `maxSize`, `maxCount`, `disabled`, `directory`, `listType` (`'text' | 'picture' | 'picture-card'`), `showUploadList` (`true`), `beforeUpload`, `customRequest`, text/aria labels
- **Outputs**: `preview`, `remove`, `fileRemove` (`IPiUploadFile`)

## Steps (`@ng-pi/data-entry/steps`)

- `StepsComponent` (`pi-steps`): `current` (`model<number>(0)`), `direction` (`'horizontal' | 'vertical'`), `size` (`'sm' | 'md'`), `status` (`'wait' | 'process' | 'finish' | 'error'`), `clickable`, `animated` (`true`), `steps` (`ReadonlyArray<IStepItem>`)
- `StepComponent` (`pi-step`): `title`, `description`, `icon`, `status`, `disabled`, `stepIndex`, `lastStep`, `form` (`AbstractControl | null`)
