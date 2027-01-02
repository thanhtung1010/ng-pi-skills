# `@ng-pi/geo` Reference

Requires `@ng-pi/base`, `@ng-pi/data-entry`, and `libphonenumber-js` (lazy-loaded via `import('libphonenumber-js/min')` on focus/input).

## Zero-Config Built-in Lazy Datasets (`PiGeoDataService` & Optional `providePiGeo`)

**No configuration or public JSON asset copying is required.** `@ng-pi/geo` ships all full real datasets inside `@ng-pi/geo/data` and `PiGeoDataService` automatically lazy-loads each dataset via dynamic `import()` into split chunks on demand:

- **249** ISO-3166-1 countries & **243** nationalities (EN/VI labels, alpha-2/alpha-3 codes, dial codes, flags)
- **34** post-2025 Vietnam provinces/cities & **3,321** wards/communes
- **63** legacy Vietnam provinces, **696** districts, & **10,035** legacy-to-2025 address mappings

All 5 components display inline `<pi-select [loading]="...">` spinners while lazy chunks resolve on first render, and keep optional component-level override inputs (`countries`, `nationalities`, `provinces`, `wards`, `oldProvinces`, `mappings`) defaulting to `null` (when `null`, built-in datasets lazy-load automatically; when a non-null array is passed, the consumer's custom array renders instead).

Use `providePiGeo(...)` in `app.config.ts` **only** when overriding the built-in datasets with custom API URLs or async loaders:

```typescript
import { providePiGeo } from '@ng-pi/geo';

// Optional — only needed if replacing built-in lazy datasets with custom endpoints/loaders
export const appConfig = {
  providers: [
    providePiGeo({
      countriesUrl: '/api/geo/countries.json',
      nationalitiesUrl: '/api/geo/nationalities.json',
      vnNewUrl: '/api/geo/vn-new.json',
      vnOldUrl: '/api/geo/vn-old.json',
      vnMappingUrl: '/api/geo/vn-mapping.json',
      // Or custom async loaders: loadCountries, loadNationalities, loadVnNew, loadVnOld, loadVnMapping (or loadVnMappings)
    }),
  ],
};
```

Root `@ng-pi/geo` exports `PI_GEO_CONFIG`, `PiGeoDataService`, `providePiGeo`, `findCountryByCode`, `sortCountriesWithPreferred`, `isoCodeToFlagEmoji`, `convertVnOldToNewAddress`, and types (`PiGeoLocale` `'en' | 'vi'`, `PiGeoStatus` `'default' | 'error' | 'warning'`, `PiCountry`, `PiPhoneValue`, `PiAddressValue`, `PiGeoConfig`, `PiVnProvince`, `PiVnWard`, `PiVnOldProvince`, `PiVnAddressMapping`, `PiVnConvertResult`, etc.). Static dataset constants (`PI_COUNTRIES`, `COUNTRIES`, `PI_PHONE_RULES`, `PHONE_RULES`, `PI_VN_PROVINCES`, `VN_PROVINCES`, `PI_VN_OLD_PROVINCES`, `VN_OLD_PROVINCES`, `PI_VN_ADDRESS_MAPPINGS`, `VN_ADDRESS_MAPPINGS`) are exported from `@ng-pi/geo/data`.

## Country Select (`@ng-pi/geo/country-select`)

- **Class**: `PiCountrySelect` (`pi-country-select`, `ControlValueAccessor` + `FormValueControl`, reuses `<pi-select>` with full host-width dropdown alignment, inline loading spinner, and inherited `40px` / `10px 12px` option rows)
- **Inputs**: `value` (`model<string | null>(null)`), `locale` (`'en' | 'vi'`), `showFlag` (`true`), `showDialCode` (`false`), `preferredCountries` (`['VN', 'SG']`), `countries` (`readonly PiCountry[] | null`, default `null` — lazy-loads all 249 built-in countries), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, merged with internal dataset loading), `disabled`, `clearable`, `status` (`'default' | 'error' | 'warning'`), `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`

## Nationality Select (`@ng-pi/geo/nationality-select`)

- **Class**: `PiNationalitySelect` (`pi-nationality-select`, `ControlValueAccessor` + `FormValueControl`, reuses `<pi-select>` with full host-width dropdown alignment, inline loading spinner, and inherited `40px` / `10px 12px` option rows)
- **Inputs**: `value` (`model<string | null>(null)`), `locale` (`'en' | 'vi'`), `codeField` (`'code' | 'alpha3'`), `showFlag` (`true`), `preferredCountries` (`['VN', 'SG']`), `countries` (`null` default), `nationalities` (`null` default — lazy-loads built-in dataset), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, merged with internal dataset loading), `disabled`, `clearable`, `status` (`'default' | 'error' | 'warning'`), `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`

## Phone Input (`@ng-pi/geo/phone-input`)

- **Class**: `PiPhoneInput` (`pi-phone-input`, `ControlValueAccessor` + `FormValueControl`, reuses `<pi-select [panelAnchor]="wrapperRef">` so the country dropdown matches `100%` of the full `<pi-phone-input>` field width from left edge to right edge)
- **Inputs**: `value` (`model<string>('')`), `defaultCountry` (`'VN'`), `locale` (`'en' | 'vi'`), `preferredCountries` (`['VN', 'SG']`), `countries` (`readonly PiCountry[] | null`, default `null` — lazy-loads all 249 built-in countries), `showFlag` (`true`), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, merged with internal dataset loading), `disabled`, `readonly`, `status`, `placeholder`, `searchPlaceholder`, `emptyText`, `countryButtonAriaLabel`
- **Outputs**: `phoneMetaChange` (`PiPhoneValue`: `{ e164, nationalNumber, internationalNumber, country, dialCode, isValid, isPossible }`), `countryChange` (`string`), `touch`

## Address (`@ng-pi/geo/address`)

- **Class**: `PiAddress` (`pi-address`, `ControlValueAccessor` + `FormValueControl` with `PiAddressValue`)
- **Inputs**: `defaultCountry` (`'VN'`), `locale` (`'en' | 'vi'`), `showCountry` (`true`), `showAddressLine2` (`true`), `preferredCountries` (`['VN', 'SG']`), `countries` (`null` default), `provinces` (`readonly PiVnProvince[] | null`, default `null` — lazy-loads 34 post-2025 VN provinces / 3,321 wards), `wards` (`readonly PiVnWard[] | null`, default `null`), `size` (`'sm' | 'md' | 'lg'`, default `'md'`), `loading` (`false`, propagated into internal `<pi-country-select>` and `<pi-select>` inputs alongside async dataset loading), `disabled`, `readonly`, `status`, plus customizable labels/placeholders (`countryLabel`, `provinceLabel`, `wardLabel`, `streetLabel`, `addressLine1Label`, `addressLine2Label`, `cityLabel`, `stateLabel`, `postalCodeLabel`, `searchPlaceholder`, `emptyText`, `loadingText`)
- **Outputs**: `countryChange` (`string`), `formattedAddressChange` (`string`)

## VN Address Converter (`@ng-pi/geo/vn-address-converter`)

- **Class**: `PiVnAddressConverter` (`pi-vn-address-converter`)
- Side-by-side shared horizontal row-grid converter (`>= 768px`) mapping legacy Vietnam 3-tier addresses (Province, District, Ward, Street) on the left to readonly Post-2025 2-tier administrative units (Province aligned to Row 1, merged Ward vertically centered across Rows 2–3, Street aligned to Row 4, formatted summary + Copy aligned to Row 5 alongside the `Convert` button bar) with center mapping arrows (`Province → Province`, `District + Ward ⊐→ Ward`, `Street → Street`; stacks with downward `↓` indicators below `768px`).
- **Convert & Loading Flow**: All legacy `<pi-select>` controls render immediately with inline loading spinners while built-in async Vietnam datasets resolve (`loading()` merged with internal dataset loading). The left-column `Convert` button (`"Convert"` / `"Chuyển đổi"`) is enabled once at least `oldProvinceCode` and `oldDistrictCode` are selected; clicking `Convert` runs a brief smooth loading transition (button spinner + `@ng-pi/base` fade overlay on the result panel) before revealing the converted readonly result.
- **Inputs / Models**: `oldProvinceCode` (`model<string | null>`), `oldDistrictCode` (`model<string | null>`), `oldWardCode` (`model<string | null>`), `street` (`model<string>`), `oldProvinces` (`readonly PiVnOldProvince[] | null`, default `null`), `provinces` (`readonly PiVnProvince[] | null`, default `null`), `wards` (`readonly PiVnWard[] | null`, default `null`), `mappings` (`readonly PiVnAddressMapping[] | null`, default `null`), `showDefaultResult` (`false`; when `false`, right readonly fields stay empty until `Convert` is clicked; when `true`, pre-populated selections convert on initial load), `loading` (`false`, merged with internal dataset loading), `disabled`, `showStreet` (`true`), `showApplyButton` (`true`), customizable labels/placeholders (`sourceTitle`, `resultTitle`, `oldProvinceLabel`, `oldDistrictLabel`, `oldWardLabel`, `newProvinceLabel`, `newWardLabel`, `streetLabel`, `applyButtonText` defaulting to `'Convert'`, etc.)
- **Outputs**: `converted` (`PiVnConvertResult`), `applied` (`PiAddressValue`)
