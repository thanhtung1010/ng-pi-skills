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

- **Class**: `PiCountrySelect` (`pi-country-select`, `ControlValueAccessor`)
- **Inputs**: `value` (`model<string | null>(null)`), `locale` (`'en' | 'vi'`), `showFlag` (`true`), `showDialCode` (`false`), `preferredCountries` (`['VN', 'SG']`), `countries`, `disabled`, `clearable`, `status` (`'default' | 'error' | 'warning'`), `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`

## Nationality Select (`@ng-pi/geo/nationality-select`)

- **Class**: `PiNationalitySelect` (`pi-nationality-select`, `ControlValueAccessor`)
- **Inputs**: `value` (`model<string | null>(null)`), `locale` (`'en' | 'vi'`), `codeField` (`'code' | 'alpha3'`), `showFlag` (`true`), `preferredCountries` (`['VN', 'SG']`), `countries`, `nationalities`, `disabled`, `clearable`, `status`, `placeholder`, `searchPlaceholder`, `emptyText`, `clearAriaLabel`

## Phone Input (`@ng-pi/geo/phone-input`)

- **Class**: `PiPhoneInput` (`pi-phone-input`, `ControlValueAccessor`)
- **Inputs**: `defaultCountry` (`'VN'`), `locale` (`'en' | 'vi'`), `preferredCountries` (`['VN', 'SG']`), `countries`, `showFlag` (`true`), `disabled`, `readonly`, `status`, `placeholder`, `searchPlaceholder`, `emptyText`, `countryButtonAriaLabel`
- **Outputs**: `phoneMetaChange` (`PiPhoneValue`: `{ e164, nationalNumber, internationalNumber, country, dialCode, isValid, isPossible }`), `countryChange` (`string`)

## Address (`@ng-pi/geo/address`)

- **Class**: `PiAddress` (`pi-address`, `ControlValueAccessor` with `PiAddressValue`)
- **Inputs**: `defaultCountry` (`'VN'`), `locale` (`'en' | 'vi'`), `showCountry` (`true`), `showAddressLine2` (`true`), `preferredCountries` (`['VN', 'SG']`), `countries`, `disabled`, `readonly`, `status`, plus customizable labels/placeholders (`countryLabel`, `provinceLabel`, `wardLabel`, `streetLabel`, `addressLine1Label`, `addressLine2Label`, `cityLabel`, `stateLabel`, `postalCodeLabel`, `searchPlaceholder`, `emptyText`, `loadingText`)
- **Outputs**: `countryChange` (`string`), `formattedAddressChange` (`string`)

## VN Address Converter (`@ng-pi/geo/vn-address-converter`)

- **Class**: `PiVnAddressConverter` (`pi-vn-address-converter`)
- Converts legacy Vietnam 3-tier addresses (Province -> District -> Ward) to the new 2-tier administrative units (Province -> Ward).
- **Inputs**: `disabled`, `showStreet` (`true`), `showApplyButton` (`true`), customizable labels/placeholders
- **Outputs**: `converted` (`PiVnConvertResult`), `applied` (`PiAddressValue`)
