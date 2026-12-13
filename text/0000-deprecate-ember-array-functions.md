---
stage: accepted
start-date: 2026-12-12T00:00:00.000Z
release-date:
release-versions:
teams:
  - framework
  - learning
  - typescript
prs:
  accepted: # update this to the PR that you propose your RFC in
project-link:
---

<!---
Directions for above:

stage: Leave as is
start-date: Fill in with today's date, 2032-12-01T00:00:00.000Z
release-date: Leave as is
release-versions: Leave as is
teams: Include only the [team(s)](README.md#relevant-teams) for which this RFC applies
prs:
  accepted: Fill this in with the URL for the Proposal RFC PR
project-link: Leave as is
-->

# Deprecate the remaining functions of `@ember/array`

## Summary

Deprecate `isArray`, `makeArray`, `uniqBy` and `removeAt` from `@ember/array` for removal in Ember 8. [RFC #1114](https://github.com/emberjs/rfcs/pull/1114) deprecated every other export of `@ember/array`. After this RFC, all exports of the package are deprecated, and the package can go away in Ember 8.

## Motivation

RFC #1114 deprecated these exports:

- the default export `EmberArray`, and `MutableArray` and `NativeArray`
- `A`
- `ArrayProxy` from `@ember/array/proxy`
- `MutableArray` from `@ember/array/mutable`

It did not name the four functions that `@ember/array` also exports. In Ember 7.6 these four are the only exports of `@ember/array` that do not give a deprecation:

```js
import { isArray, makeArray, uniqBy, removeAt } from '@ember/array';

// The same makeArray, from its own module
import makeArray from '@ember/array/make';
```

If they stay, `@ember/array` stays in Ember 8 only for four small functions. JavaScript has a native replacement for each of them.

`isArray` is not the same as `Array.isArray`. It returns `true` for Ember arrays, for `ArrayProxy`, and for any object with a numeric `length`, such as `{ length: 0 }`. It has special cases that return `false` for `window` and for a `FileList`. The Ember array and proxy cases go away with RFC #1114. The rest of the behavior is a duck type check that surprises people. For example, `isArray('abc')` is `false`, but `isArray({ length: 3 })` is `true`.

`makeArray` is marked `@private` in the API docs, but apps and addons import it.

`uniqBy` and `removeAt` are not in the API docs. They are the functions behind the `uniqBy` and `removeAt` methods of the Ember array mixins, which RFC #1114 deprecated. Application code can import them, so they need a deprecation before they can go.

## Transition Path

All four functions report one deprecation:

- id: `deprecate-ember-array-functions`
- until: `8.0.0`
- url: `https://deprecations.emberjs.com/id/deprecate-ember-array-functions`

The message names the function, for example: "`isArray` from `@ember/array` is deprecated. Use `Array.isArray` instead."

### `isArray`

Use `Array.isArray`:

```js
// Before
import { isArray } from '@ember/array';

if (isArray(value)) {
  // ...
}

// After
if (Array.isArray(value)) {
  // ...
}
```

If the code must also accept array-like objects, such as `arguments` or a `NodeList`, convert them with `Array.from` first, or check for them directly:

```js
function isArrayLike(value) {
  return (
    Array.isArray(value) ||
    (typeof value === 'object' && value !== null && typeof value.length === 'number')
  );
}
```

### `makeArray`

Write the check inline, or keep a small function in the app:

```js
// Before
import { makeArray } from '@ember/array';

let list = makeArray(value);

// After
function makeArray(value) {
  if (value === null || value === undefined) {
    return [];
  }

  return Array.isArray(value) ? value : [value];
}

let list = makeArray(value);
```

### `uniqBy`

Use a `Set` of the keys that you already saw:

```js
// Before
import { uniqBy } from '@ember/array';

let people = uniqBy(allPeople, 'id');

// After
let seen = new Set();
let people = allPeople.filter((person) => {
  if (seen.has(person.id)) {
    return false;
  }

  seen.add(person.id);
  return true;
});
```

The first item with a key stays, the same as with `uniqBy`.

### `removeAt`

Use `splice`:

```js
// Before
import { removeAt } from '@ember/array';

removeAt(list, 2, 1);

// After
list.splice(2, 1);
```

`removeAt` notified observers and tracked state for Ember arrays. A native array does not do this. If a template reads the array, use `trackedArray` from `@ember/reactive/collections`, whose `splice` updates the template. Or assign a new array to a tracked property:

```js
this.list = this.list.toSpliced(2, 1);
```

### Template truthiness

`{{#if}}` and `{{#unless}}` treat an empty array as falsy. Ember uses the same check as `isArray` for this. This RFC does not change template truthiness. Ember keeps the check as a private function, so templates give no deprecation.

### Ecosystem

- TypeScript: the types of the four functions get `@deprecated`, so editors show them as deprecated.
- Lint: `eslint-plugin-ember` can report imports of deprecated `@ember/array` exports. A codemod can replace `isArray` with `Array.isArray` in most code.
- Addons: addons that import these functions can make the change above in a patch release. The replacements work in all Ember versions.

## How We Teach This

The API docs mark the four functions as deprecated and link to the deprecation guide. The deprecation guide shows the replacements above. If a guide or tutorial uses one of these functions, replace it with the native code above.

There is nothing new to teach. The replacements are plain JavaScript.

## Drawbacks

`isArray` and `makeArray` are old and used in many apps and addons. Each use needs a change. The change is small, and for `isArray` it is a rename in most code.

Code that depends on the duck type behavior of `isArray` can change behavior if it moves to `Array.isArray` without a review. The guide must say this.

## Alternatives

- Keep the four functions in Ember 8. Then `@ember/array` stays as a package for four functions that have native replacements, and `isArray` keeps a definition that refers to Ember arrays, which no longer exist.
- Give each function its own deprecation id. One id gives one guide. The `@ember/utils` deprecation from RFC #334 uses one id for the whole package for the same reason.
- Add the functions to RFC #1114. That RFC is ready for release, and its deprecations ship. A new RFC is clearer than a change to an RFC in that stage.

## Unresolved questions

- `{{#if}}` treats an object with `length: 0` as falsy. With Ember arrays gone, is this still the right rule? This RFC keeps the rule. A separate RFC can look at it.
