---
stage: accepted
start-date: 2026-12-01T00:00:00.000Z
release-date: # In format YYYY-MM-DDT00:00:00.000Z
release-versions:
teams: # delete teams that aren't relevant
  - framework
  - learning
  - typescript
prs:
  accepted: https://github.com/emberjs/rfcs/pull/1267
project-link:
suite:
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
suite: Leave as is
-->

# Lazy Route Definitions

## Summary

This RFC adds a `lazy` option to `this.route` and `this.mount` in the router map: a function, usually an `import()`, that loads a route subtree or a mounted engine the first time a transition needs it. The router map itself stays eager, so URLs resolve before any code loads. A mount can take its engine's route map as a value, through `routes`. While code downloads, the router exposes a pending state, and classic routes enter their `loading` substates. Rendering a link never triggers a load, and `RouterService#preload` lets an app start one early.

```js
import blogRoutes from 'blog/routes';

Router.map(function () {
  this.route('admin', { lazy: () => import('./admin-modules.js') }, function () {
    this.route('users');
  });
  this.mount('blog', { routes: blogRoutes, lazy: () => import('blog') });
});
```

## Motivation

Ember's router can already wait for a route definition that resolves asynchronously: router_js, the routing library inside Ember, allows `getRoute` to return a promise, and it waits on routes that resolve across an engine boundary. But there's no public way to declare such a route.

Under Embroider, route splitting and lazy engines work through `@embroider/router`. It subclasses `EmberRouter` and overrides private API:

- **`_routerMicrolib.getRoute`:** replaced so it can return a promise while a chunk downloads.
- **`_getQPMeta`:** overridden because building query params for a `<LinkTo>` looks up the target route, which would download it just to render the link. Ember's own doc comment says `_getQPMeta` "will be overridden to allow support for lazy routes".
- **`_engineInfoByRoute`:** read to map a mount point back to its engine.

It finds the code to load through globals that the build writes, `globalThis._embroiderRouteBundles_` and `_embroiderEngineBundles_`. Engines declare themselves lazy in their `package.json`. So whether something loads lazily is decided by build metadata, not by the application. Anything else that wants to load an engine, such as test helpers or a prefetch, has to read the same globals. The host finds each engine's route map through a module naming convention, so the mount site names neither the engine's code nor its routes.

Nothing tells the user that code is downloading. Ember schedules the `loading` event when a route starts entering. With the Route Manager API ([RFC 1169](https://github.com/emberjs/rfcs/pull/1169)) in Ember 7.5, that happens in the classic route manager's `willEnter`. A route whose code hasn't arrived has no manager yet, so no event fires. When a user clicks a link into a lazy engine, the page doesn't change until the download finishes.

[embroider#2873](https://github.com/embroider-build/embroider/pull/2873) proposes a fix through two more private hooks: it wraps `_routerMicrolib.triggerEvent`, and it listens to backburner's `begin` event while a chunk is pending. Its scenario tests cover:

- aborted and redirected transitions;
- query-param-only transitions;
- two chunks pending at once;
- error templates.

Any Ember release can break these overrides. #2873 already had to follow 7.5 moving the route instance to `routeInfo.bucket.route`. RFC 1169 makes the route side of routing public, and its amendment [#1230](https://github.com/emberjs/rfcs/pull/1230) is open. How the router finds and loads a route's definition is still private. During the discussion of RFC 1169, the [question came up](https://github.com/emberjs/rfcs/pull/1169#discussion_r2859880221) whether async route creation belongs to a router manager. This RFC proposes the smallest public API for that piece. It doesn't define a broader router manager.

The expected outcome:

- route splitting and lazy engines work on public API;
- users see feedback while a route's code downloads;
- applications and test helpers can load or preload a route without reading build output;
- `@embroider/router`'s overrides aren't needed on Ember versions that ship this.

## Detailed design

### Terms

- **Lazy route:** a route whose code loads the first time it's needed. That's a route with a `lazy` option, or any descendant of one that doesn't declare its own.
- **Route loader:** the function passed as `lazy`.
- **Loaded:** a route whose loader has resolved and whose modules are registered. Routes without a loader count as loaded.
- **Nearest loaded ancestor:** in a transition, the deepest route above a pending route that has loaded.
- **Chunk:** the file a bundler emits for an `import()`.

### API

```ts
// Router map DSL
interface RouteOptions {
  path?: string;
  resetNamespace?: boolean;
  lazy?: () => Promise<{ default: Record<string, unknown> }>;
}

interface MountOptions {
  path?: string;
  as?: string;
  resetNamespace?: boolean;
  /** The engine's route map. Without it, the router looks up `route-map:<name>` as it does today. */
  routes?: (this: DSL) => void;
  lazy?: () => Promise<{ default: typeof Engine }>;
}

// @ember/routing/route-info
interface RouteInfo {
  // ...existing properties
  /** False while this route's code is loading. Always true for routes without a loader. */
  readonly isLoaded: boolean;
}

// @ember/routing/router-service
class RouterService {
  // ...existing members
  /** True while the active transition waits on a route loader. Tracked. */
  readonly isLoadingRoutes: boolean;
  /** Loads the code for `routeName` and its lazy ancestors without transitioning. */
  preload(routeName: string): Promise<void>;
}

// @ember/routing
class RouteLoadError extends Error {
  readonly routeName: string;
  readonly cause: unknown;
}

// Resolver contract
interface Resolver {
  // ...existing members
  addModules?(modules: Record<string, unknown>): void;
}
```

### Lazy route subtrees

A route's loader resolves to `{ default: modules }`: a module map keyed the way the owner's resolver expects. The owner is the application, or the engine instance the route belongs to. The router passes the map to that resolver's `addModules`, then looks the route up as usual. For the strict resolver ([RFC 1132](https://github.com/emberjs/rfcs/pull/1132)), the map has the same shape as the application's `modules`:

```js
// app/admin-modules.js: keys are relative to this file, so it sits next to app.js
export default import.meta.glob(
  './{routes,controllers,templates}/admin{.*,/**/*}',
  { eager: true },
);
```

A hand-written map works just as well:

```js
// app/admin-modules.js
import AdminRoute from './routes/admin.js';
import AdminTemplate from './templates/admin.gjs';
import UsersRoute from './routes/admin/users.js';

export default {
  './routes/admin': AdminRoute,
  './templates/admin': AdminTemplate,
  './routes/admin/users': UsersRoute,
};
```

- **The main `modules` must leave the subtree out.** The application's own `modules` must not also include these files, for example through a negated glob pattern (`'!./routes/admin{.*,/**/*}'`). If it does include them, the bundler puts them in the main chunk and nothing is split. The router then finds them already registered.
- **Missing modules fall back as usual.** A route the map leaves out behaves as it does today: Ember generates a default route for it.
- **Generated substates belong to the subtree.** The `admin_loading` and `admin_error` routes the DSL generates beside `admin` are part of the subtree, so they can't render while `admin`'s own chunk is pending.
- **Earlier misses are cleared.** The container caches failed lookups. `addModules` alone doesn't invalidate them, so the router clears cached misses for the keys it adds.

Any resolver that implements `addModules` supports lazy route subtrees:

- Ember's strict resolver already does.
- So does ember-resolver configured with `Resolver.withModules()`. Its keys carry the application's module prefix, for example `my-app/routes/admin`.
- ember-resolver's default mode looks modules up in the global AMD registry and has no `addModules`. Applications using it keep `@embroider/router`.
- A route loader on an owner whose resolver lacks `addModules` fails with an assertion.

### Lazy engines

An engine's loader resolves to `{ default: EngineClass }`. The router registers it as `engine:<name>` on the root owner, which is where it already looks engines up when it instantiates a mount; registering also clears any cached miss. The engine's own `modules` carry its routes, components and services.

The host still needs the engine's route map up front, so that URLs into the engine resolve before its code loads. The `routes` option passes it as a value, usually a static import of the engine's route map module, as in the summary. Only the engine itself is lazy.

- **The route map lands in the host's main chunk,** along with everything its module imports. An engine's route map module should import nothing from the engine's own code, only the route maps or mount options of engines it mounts. A static import of the engine's entry module anywhere in the host undoes the split.
- **Nested engines.** An engine mounted inside a lazy engine is declared in the outer engine's route map, with its own `routes` and `lazy`. The outer route map imports the inner one, so the host doesn't list nested route maps, and both chunks can download at once.
- **Without `routes`,** the router looks the route map up as it does for eager engines today: the host lists it in its `modules` under `./route-maps/<name>`, and nested route maps resolve from the root owner, so the host lists those too. A mount with neither gets only its `application` route, as today.
- **Eager mounts** can pass `routes` too. It doesn't depend on `lazy`.

The options are plain values, so an engine package can export them. With `export default { routes, lazy: () => import('./engine.js') }` in a `mount.js` module, the host writes `this.mount('blog', blog)`, or spreads it to add `path` or `as`. The name stays an argument: the router registers the loaded class as `engine:<name>`, and unless `as` is given, the name is also the route namespace and the default path.

The bundler sees the `import()` and splits the chunk itself. For routed engines, this replaces the build-written bundle globals and the `lazy-engine` package metadata. Routeless engines rendered with `{{mount}}` aren't covered (see Unresolved questions).

### Loading behaviour

- **When loads start.** Every loader in the target route hierarchy starts when the transition starts. Ember's router already asks for every route's definition up front, so a chunk downloads while its ancestors' model hooks run.
- **Waiting.** A lazy route's own hooks wait for its code. That's inherent for classic routes, whose `model()` lives in the chunk. Route managers that load data separately from their component can avoid it (see Alternatives).
- **Sharing.** Concurrent transitions share one load. An aborted transition doesn't cancel it. If the owner is destroyed before the load finishes, the result is dropped.
- **Memoization.** The router memoizes each loader's promise and resolved module per loader function, and registers the result per owner. The code is the same for every application instance, and the platform caches the module anyway. So a route whose code has already loaded, in this instance or an earlier one (a previous test, a previous FastBoot visit), registers synchronously, without waiting a tick and without a pending state flashing. Application state stays per owner.

### Pending state

While a route in the active transition is not yet loaded, its `RouteInfo#isLoaded` is `false` and `RouterService#isLoadingRoutes` is `true`. An application can show a global progress indicator from that, with no `loading` templates. This state doesn't depend on any route manager.

The classic route manager maps it to the existing `loading` event, fired from the nearest loaded ancestor. `loading` templates, `loading` substates and `actions.loading` then behave as they do for a slow model hook. A transition gets at most one `loading` event per route, so a route that has already fired one for a slow model doesn't fire a second.

If the nearest loaded ancestor isn't a classic route, its manager can show its own pending UI from `isLoaded`, and no classic event fires. That matches today, where Ember's `loading` and `error` dispatch do nothing for non-classic routes.

There's no built-in delay before the pending state applies. That matches model hooks today.

### Errors

If a loader rejects, the router rejects the transition with a `RouteLoadError` that carries the route name and the original error as `cause`.

- **Error substates.** The error goes through the nearest loaded ancestor's error handling, which is how Ember already dispatches for routes whose definition hasn't resolved. The lazy route's own `error` template lives in the chunk that failed, so it can't be used.
- **Stale chunks.** The distinct type lets an application tell a missing chunk after a deploy from a model error, and reload. Vite's `vite:preloadError` event exists for the same reason.
- **Retry.** The rejected promise isn't memoized, so the next transition calls the loader again. A browser may cache a failed module fetch, so a retry of the same URL isn't guaranteed to succeed.

### Paths that don't load

Some router paths look a route up without transitioning to it. They don't call loaders:

- **Query param metadata.** A route that hasn't loaded contributes none, as with `@embroider/router` today. As a consequence, links into it can't drop default query param values or apply sticky ones until it loads, so their `href` can change at that point.
- **`RouterService#recognize`.** For a route that hasn't loaded, it returns a `RouteInfo` built from the route map: its name, params and query params, with `isLoaded` false and no `metadata`. `recognizeAndLoad` resolves models, so it loads code first.
- **`RouteInfo#metadata`.** It's `undefined` until the route loads.

### Preloading

`RouterService#preload(routeName)` takes a route name as it appears in the router map; for an engine, that's its mount name, including `as`. It calls the loaders for that route and its lazy ancestors, and resolves once their modules are registered. It rejects with `RouteLoadError` if a loader fails.

When to preload is up to the application: on idle, when a `<LinkTo>` is hovered (it knows its route), or when a link enters the viewport. TanStack Router and SvelteKit build their preload strategies on top of a primitive like this.

### Ecosystem implications

- **Ember Engines:**
  - `this.mount(name, { routes, lazy })` replaces lazy-engine build metadata for routed engines, and `routes` makes the route map naming convention optional.
  - Test helpers can call `preload` or the loader instead of reading build output.
  - Classic-build lazy engines (ember-engines with ember-asset-loader) are unaffected.
- **Embroider:**
  - `@embroider/router` stays for Ember versions without this feature, and for applications on ember-resolver's default mode.
  - Embroider can deprecate its route and engine bundle globals once applications declare loaders.
  - Embroider's `splitAtRoutes` build option could generate loaders and module maps instead of globals.
- **Addons:**
  - Addons that build links, such as `ember-link`, go through the router's query param and URL paths. Those paths don't load code, so these addons need no changes.
  - `@ember/test-helpers`' `visit` waits for transitions, which now include loads.
- **Deprecations:** none in Ember. `@embroider/router`'s private overrides become unnecessary on supporting versions.
- **Server-side rendering:** FastBoot runs loaders like any `import()`. A page that boots straight into a lazy route loads the application and then the chunk, unless the build preloads it (see Unresolved questions).
- **Ember Inspector:** the route tree can show which routes are lazy and whether they've loaded.
- **Lint rules:** none needed.
- **Blueprints:** none needed. A route generator could offer `--lazy` later.
- **IDE support and TypeScript:** the `lazy` and `routes` options are typed, so TypeScript checks what a loader resolves to. `RouteInfo`, `RouterService` and `RouteLoadError` gain the members above.

## How we teach this

This extends two existing ideas rather than adding a new one. Routes are already declared in the router map, and `loading` substates already cover slow model hooks. A lazy route is a route map entry with a loader, and its download is another reason for a `loading` substate.

It belongs in an advanced section of the routing guides, next to loading and error substates. The tutorial and the introductory guides don't change. The new guide page covers:

- declaring a loader, with the `admin` example above;
- what the loaded module exports, and keeping those files out of the main `modules`;
- the pending state, both through `loading` templates and through `RouterService#isLoadingRoutes`;
- handling `RouteLoadError`, including reloading after a deploy;
- preloading.

The engines documentation shows `this.mount(name, { routes, lazy })` in place of build configuration. API documentation covers:

- the `lazy` option on `route` and `mount`, and `routes` on `mount`;
- `RouteInfo#isLoaded`, `RouterService#isLoadingRoutes` and `RouterService#preload`;
- `RouteLoadError`;
- the optional `addModules` on the resolver contract.

Applications on `@embroider/router` keep working. To migrate, an application declares its loaders in the router map, along with `routes` for its engines, then drops the router subclass once its Ember version ships this.

## Drawbacks

- **More router API:** two DSL options, two properties, a method and an error class, in an area that RFC 1169 and its amendment are still settling.
- **Loaders and module maps are written by hand.** Embroider's `splitAtRoutes` is one line of build configuration. Here each split needs a loader and a module map. `import.meta.glob` keeps the map short, but it can drift from the route map, and a file that's also in the main `modules` silently undoes the split.
- **Classic routes still wait.** A lazy classic route's model hook can't start until its code arrives. The design guarantees the download starts with the transition, but it doesn't remove that wait.
- **Link URLs can change once a route loads.** Until then, links into it ignore its query param defaults and sticky values. With FastBoot, a server render that loaded the route can emit a different `href` from the one the client renders before loading.
- **Two mechanisms coexist during migration.** `@embroider/router` stays for older Ember versions and for ember-resolver's default mode.
- **A new resolver method.** Custom resolvers need `addModules` to support lazy route subtrees.

## Alternatives

**Do nothing.** Route splitting and lazy engines stay on `@embroider/router`'s private overrides, and every router change in Ember risks breaking them. Users get no pending state while code downloads, unless #2873 lands on the same private API.

**Lazy markers in the resolver's `modules`.** An application would declare `'./routes/admin': lazy(() => import(...))` among its modules.

- The container caches whatever a name resolves to, so the marker would be cached as the route.
- A child route the marker doesn't key would get a generated default route that stays registered.
- The router would have to check for markers before every lookup anyway.

Declaring loaders on the route map avoids all three, and it's what other routers do.

**Only lazy components through the Route Manager API.** RFC 1169's `getInvokable` is already async, so a route manager can load its component while `enter` loads data. That avoids the wait between code and data, and it's the right approach for new route managers. TanStack Router recommends a similar split between a route's critical and non-critical parts. But it doesn't cover classic routes, controllers or engines, because `createRoute` is synchronous and needs the class. The two complement each other:

- lazy definitions, from this RFC, for whole routes and engines;
- lazy components, from RFC 1169, for loading code and data in parallel.

**Discovering routes during navigation** (React Router's `patchRoutesOnNavigation`). Not needed: an eager route map is small, and it keeps `recognize` and links working before any code loads.

**A loader as the only argument,** as in `this.mount('blog', () => import('blog'))`.

- If the router took the route map from the loaded engine, it couldn't build or recognize URLs into the engine until the loader resolves. That's route discovery during navigation again.
- If the route map still comes from the resolver, the function is shorthand for `{ lazy }`. But a function as the second argument to `this.route` is its DSL callback, so it would mean different things on `route` and `mount`.

An engine package that exports its mount options gets almost the same call site, `this.mount('blog', blog)`.

**Prior art:**

- **Vue Router:** lazy route components, `component: () => import(...)`.
- **Angular:** `loadComponent` and `loadChildren`, with preloading strategies.
- **React Router:** `lazy` on route objects, including per-property lazy loading.
- **TanStack Router:**
  - code splitting into critical and non-critical route parts;
  - `pendingComponent`, `pendingMs` and `pendingMinMs`;
  - preloading on intent.
- **SvelteKit:** `data-sveltekit-preload-code`.

All of them declare the loader on the route and keep URL matching independent of code loading.

## Unresolved questions

- **Pending state API:**
  - Are `RouteInfo#isLoaded` and `RouterService#isLoadingRoutes` the right names and places?
  - Should `Transition` expose the same information?
- **Delay:** should the pending state support a delay, like TanStack Router's `pendingMs`? If so, it should apply to slow model hooks as well.
- **`settled()`:** should it wait for `preload()`? ember-source has no test-waiter dependency, and a preload isn't a transition.
- **Routeless engines:** should `{{mount}}` accept a lazy engine, and how should it render while the engine loads?
- **Eager engines by value:** should `this.mount` also take an eager engine's class, so that no mount needs `engine:<name>` in the resolver's `modules`?
- **First load:** should builds emit a manifest from route to chunk, so a page that boots straight into a lazy route can `modulepreload` it instead of loading the application first? That's tooling, but this API should make it possible.
- **Template-tag routes:** the loaded module map is the resolver's shape. Should a loader eventually be able to return route definitions directly?
- **HMR:** replacing a lazy route's modules after it has loaded isn't covered.
