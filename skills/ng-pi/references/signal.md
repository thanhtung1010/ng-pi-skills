# `@ng-pi/signal` Reference

Signal-first reactive array and object state utilities for Angular 22+ (zoneless-ready, only requires `@angular/core >= 22.0.0`).

```bash
npm install -E @ng-pi/signal
```

## Entry Points

- **Root (`@ng-pi/signal`)**: `PI_SIGNAL_VERSION`, `arraySignal`, `objectSignal`, `ArraySignal`, `PiArrayAtOptions`, `ObjectSignal`
- **Array (`@ng-pi/signal/array`)**: `arraySignal`, `ArraySignal`, `PiArrayAtOptions`
- **Object (`@ng-pi/signal/object`)**: `objectSignal`, `ObjectSignal`

## `arraySignal` (`@ng-pi/signal/array`)

Creates an `ArraySignal<T>` wrapper with immutable mutations and computed query signals:

- **Signals**: `items` (`Signal<T[]>`), `length` (`Signal<number>`), `isEmpty` (`Signal<boolean>`)
- **Mutations**: `set(items)`, `push(...items)`, `unshift(...items)`, `pop()`, `shift()`, `remove(predicate)`, `updateAt(index, newItem)`, `sort(compareFn?)`, `clear()`, `clone()`
- **Derived Signals**:
  - `at(index: number | Signal<number>, options?: PiArrayAtOptions): Signal<T | undefined>` — Selects the item at `Math.trunc(index)` (supporting negative indices like `-1` for the last item, reactive `Signal<number>` inputs, and returning `undefined` when out of bounds or non-finite).
    - **Default (`clone: false`)**: returns the exact item reference so Angular `computed()` preserves `Object.is` memoization when unrelated array items change.
    - **Opt-in (`{ clone: true }`)**: returns a deep/structured clone (`structuredClone` with a safe recursive fallback for plain objects, arrays, `Date`, `Map`, and `Set`) so local form/modal draft edits never mutate the underlying `arraySignal`.
  - `filter(predicate)`, `find(predicate)`, `some(predicate)`, `map(mapper)`, `slice(start?, end?)`

```typescript
import { signal } from '@angular/core';
import { arraySignal } from '@ng-pi/signal/array';

const todos = arraySignal([
    { id: 1, title: 'Learn Signals', done: false, tags: ['angular'] },
    { id: 2, title: 'Build with @ng-pi/signal', done: true, tags: ['state'] },
]);

const completed = todos.filter((item) => item.done);

// 1. Default reference reads (clone: false) — preserves Object.is memoization
const selectedIndex = signal(-1);
const selectedTodo = todos.at(selectedIndex); // exact reference to todos.items()[1]
const firstTodo = todos.at(0);

// 2. Opt-in draft cloning ({ clone: true }) — safe for local form/modal edits
const editableDraft = todos.at(selectedIndex, { clone: true });
const draft = editableDraft();
if (draft) {
    draft.title = 'Local draft';
    draft.tags.push('draft');
}
// todos.items()[1] remains untouched!

todos.push({ id: 3, title: 'Ship safely', done: false, tags: ['release'] });
```

## `objectSignal` (`@ng-pi/signal/object`)

Creates an `ObjectSignal<T>` wrapper with derived property selectors and immutable mutations:

- **Signals**:
  - `value`: `Signal<T>`
  - `keys`: `Signal<(keyof T)[]>`
  - `values`: `Signal<T[keyof T][]>`
  - `entries`: `Signal<[keyof T, T[keyof T]][]>`
  - `size`: `Signal<number>`
- **Derived Selectors**:
  - `select<K extends keyof T>(key: K): Signal<T[K]>`
  - `compute<U>(selector: (value: T) => U): Signal<U>`
- **Mutations**:
  - `set(next: T): void`
  - `patch(partial: Partial<T>): void`
  - `setKey<K extends keyof T>(key: K, val: T[K]): void`
  - `updateKey<K extends keyof T>(key: K, updater: (prev: T[K]) => T[K]): void`
  - `omit<K extends keyof T>(...keys: K[]): void`
  - `reset(): void`
  - `clone(): T`

```typescript
import { objectSignal } from '@ng-pi/signal/object';

const user = objectSignal({ name: 'Ada', role: 'Admin', active: true });
const name = user.select('name');
const summary = user.compute((u) => `${u.name} (${u.role})`);

user.patch({ active: false });
user.updateKey('role', (prev) => `${prev} (Lead)`);
user.omit('active');
user.reset();
```
