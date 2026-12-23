# Example Prompts for `@ng-pi/*`

Use these prompts with your AI coding agent once the `ng-pi` skill is installed.

## 1. Reactive Form with Validation

> Build a standalone Angular 22+ user registration form component using `@ng-pi/data-entry` (`pi-form`, `pi-form-field`, `pi-input`, `pi-select`, `pi-date-picker`, `pi-checkbox`, `pi-switch`) and `@ng-pi/base/button`. Include `ReactiveFormsModule` validation (`required`, `email`, `minLength`), vertical layout, and a submit handler that shows a `PiMessageService` success toast from `@ng-pi/feedback/message`.

## 2. Sortable & Paginated Data Table

> Create a standalone Angular 22+ users management view using `@ng-pi/data-display/table` (`pi-table`), `@ng-pi/data-display/tag` (`pi-tag`), `@ng-pi/data-display/avatar` (`pi-avatar`), and `@ng-pi/feedback/drawer` (`pi-drawer`). Enable row selection, multi-column sorting, and pagination, and open a right-side `pi-drawer` when a user clicks "Edit".

## 3. App Shell Layout with Dark Mode & SVG Sprite

> Scaffold a zoneless Angular 22+ admin dashboard shell using `@ng-pi/base/layout` (`pi-layout`, `pi-header`, `pi-sider`, `pi-content`, `pi-footer`), `@ng-pi/navigation/menu` (`pi-menu`), `@ng-pi/navigation/breadcrumb` (`pi-breadcrumb`), `providePiIcon({ spriteUrl: '/assets/svg/sprite.svg', preload: true })`, and `PiThemeService` from `@ng-pi/base`. Make the sidebar collapsible at the `md` breakpoint and add a header button (`button[pi-button]`) to toggle between `'light'` and `'dark'` modes.

## 4. International & Vietnam Geo Address Form

> Build a shipping & contact form using `@ng-pi/geo` (`pi-country-select`, `pi-nationality-select`, `pi-phone-input`, `pi-address`, `pi-vn-address-converter`) configured with `providePiGeo({ countriesUrl: '/geo/countries.json', vnNewUrl: '/assets/geo/vn-new-2tier.json' })`. Default to `'VN'` with `['VN', 'SG']` preferred countries, bind `ReactiveFormsModule` controls, and display the formatted address and E.164 phone metadata.

## 5. Standalone Widgets & `@ng-pi/signal` State

> Build an Angular 22+ task & settings panel using `@ng-pi/signal/array` (`arraySignal`) for the task list, `@ng-pi/signal/object` (`objectSignal`) for user preferences (`select`, `patch`, `updateKey`, `reset`), `@ng-pi/command` (`pi-command` with `⌘K`), `@ng-pi/editor` (`pi-editor`), and `@ng-pi/rate` (`pi-rate`). Import each standalone package's `.css` file in `src/styles.css`.
