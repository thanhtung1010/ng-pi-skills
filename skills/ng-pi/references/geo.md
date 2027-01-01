# `@ng-pi/geo` Reference

Requires `@ng-pi/base`, `@ng-pi/data-entry`, and `libphonenumber-js` (lazy-loaded via `import('libphonenumber-js/min')` on focus/input).

## Setup (`providePiGeo` & `PiGeoDataService`)

Configure lazy-loaded country, nationality, and Vietnam administrative datasets in `app.config.ts`:

```typescript
import { providePiGeo } from '@ng-pi/geo';

export const appConfig = {
  providers: [
    providePiGeo({
      countriesUrl: '/geo/countries.json',
      nationalitiesUrl: '/geo/nationalities.json',
      vnNewUrl: '/assets/geo/vn-new-2tier.json',
      vnOldUrl: '/assets/geo/vn-old-3tier.json',
      vnMappingUrl: '/assets/geo/vn-3to2-mapping.json',
      // Or custom async loaders: loadCountries, loadNationalities, loadVnNew, loadVnOld, loadVnMappings
    }),
  ],
};
```

Root `@ng-pi/geo` also exports `PI_GEO_CONFIG`, `PiGeoDataService`, `PI_COUNTRIES`, `findCountryByCode`, `sortCountriesWithPreferred`, and types (`PiGeoLocale` `'en' | 'vi'`, `PiGeoStatus` `'default' | 'error' | 'warning'`, `PiCountry`, `PiPhoneValue`, `PiAddressValue`, `PiGeoConfig`, `PiVnConvertResult`, etc.). Sample Vietnam datasets (`PI_VN_NEW_SAMPLE`, `PI_VN_OLD_SAMPLE`, `PI_VN_MAPPING_SAMPLE`) are exported from `@ng-pi/geo/samples`.

## Country Select (`@ng-pi/geo/country-select`)

- **Class**: `PiCountrySelect` (`pi-country-select`, `ControlValueAccessor` + `FormValueControl`, reuses `<pi-select>` with full host-width dropdown alignment, inline loading spinner, and inherited `40px` / `10px 12px` option rows)
- **Inputs**: `value` (`model<string | null>(null)`), `locale` (`'en' | 'vi'`), `showFlag` (`true`), `showDialCode` (`false`), `preferredCountries` (`['VN', 'SG']`), `countries`, `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, merged with internal dataset loading), `disabled`, `clearable`, `status` (`'default' | 'error' | 'warning'`), `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`

## Nationality Select (`@ng-pi/geo/nationality-select`)

- **Class**: `PiNationalitySelect` (`pi-nationality-select`, `ControlValueAccessor` + `FormValueControl`, reuses `<pi-select>` with full host-width dropdown alignment, inline loading spinner, and inherited `40px` / `10px 12px` option rows)
- **Inputs**: `value` (`model<string | null>(null)`), `locale` (`'en' | 'vi'`), `codeField` (`'code' | 'alpha3'`), `showFlag` (`true`), `preferredCountries` (`['VN', 'SG']`), `countries`, `nationalities`, `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, merged with internal dataset loading), `disabled`, `clearable`, `status`, `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`

## Phone Input (`@ng-pi/geo/phone-input`)

- **Class**: `PiPhoneInput` (`pi-phone-input`, `ControlValueAccessor` + `FormValueControl`, reuses `<pi-select [panelAnchor]="wrapperRef">` so the country dropdown matches `100%` of the full `<pi-phone-input>` field width from left edge to right edge)
- **Inputs**: `value` (`model<string>('')`), `defaultCountry` (`'VN'`), `locale` (`'en' | 'vi'`), `preferredCountries` (`['VN', 'SG']`), `countries`, `showFlag` (`true`), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, merged with internal dataset loading), `disabled`, `readonly`, `status`, `placeholder`, `searchPlaceholder`, `emptyText`, `countryButtonAriaLabel`
- **Outputs**: `phoneMetaChange` (`PiPhoneValue`: `{ e164, nationalNumber, internationalNumber, country, dialCode, isValid, isPossible }`), `countryChange` (`string`), `touch`

## Address (`@ng-pi/geo/address`)

- **Class**: `PiAddress` (`pi-address`, `ControlValueAccessor` with `PiAddressValue`)
- **Inputs**: `defaultCountry` (`'VN'`), `locale` (`'en' | 'vi'`), `showCountry` (`true`), `showAddressLine2` (`true`), `preferredCountries` (`['VN', 'SG']`), `countries`, `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, propagated into internal `<pi-country-select>` and `<pi-select>` inputs alongside async dataset loading), `disabled`, `readonly`, `status`, plus customizable labels/placeholders (`countryLabel`, `provinceLabel`, `wardLabel`, `streetLabel`, `addressLine1Label`, `addressLine2Label`, `cityLabel`, `stateLabel`, `postalCodeLabel`, `searchPlaceholder`, `emptyText`, `loadingText`)
- **Outputs**: `countryChange` (`string`), `formattedAddressChange` (`string`)

## VN Address Converter (`@ng-pi/geo/vn-address-converter`)

- **Class**: `PiVnAddressConverter` (`pi-vn-address-converter`)
- Side-by-side shared horizontal row-grid converter (`>= 768px`) mapping legacy Vietnam 3-tier addresses (Province, District, Ward, Street) on the left to readonly Post-2025 2-tier administrative units (Province aligned to Row 1, merged Ward vertically centered across Rows 2–3, Street aligned to Row 4, formatted summary + Copy aligned to Row 5 alongside the `Convert` button bar) with center mapping arrows (`Province → Province`, `District + Ward ⊐→ Ward`, `Street → Street`; stacks with downward `↓` indicators below `768px`).
- **Convert & Loading Flow**: All legacy `<pi-select>` controls render immediately with inline loading spinners while async Vietnam datasets resolve (`loading()` merged with internal dataset loading). The left-column `Convert` button (`"Convert"` / `"Chuyển đổi"`) is enabled once at least `oldProvinceCode` and `oldDistrictCode` are selected; clicking `Convert` runs a brief smooth loading transition (button spinner + `@ng-pi/base` fade overlay on the result panel) before revealing the converted readonly result.
- **Inputs / Models**: `oldProvinceCode` (`model<string | null>`), `oldDistrictCode` (`model<string | null>`), `oldWardCode` (`model<string | null>`), `street` (`model<string>`), `showDefaultResult` (`false`; when `false`, right readonly fields stay empty until `Convert` is clicked; when `true`, pre-populated selections convert on initial load), `loading` (`false`, merged with internal dataset loading), `disabled`, `showStreet` (`true`), `showApplyButton` (`true`), customizable labels/placeholders (`sourceTitle`, `resultTitle`, `oldProvinceLabel`, `oldDistrictLabel`, `oldWardLabel`, `newProvinceLabel`, `newWardLabel`, `streetLabel`, `applyButtonText` defaulting to `'Convert'`, etc.)
- **Outputs**: `converted` (`PiVnConvertResult`), `applied` (`PiAddressValue`)
