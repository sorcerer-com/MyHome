---
name: vue-js-spa
description: >-
  Use this skill when building or modifying frontend pages, Vue components,
  charts, API client calls, or WebSocket refresh handlers in UI/.
---

# Vue 3 SPA Frontend (Zero-Build Static UI)

MyHome's frontend in `UI/` is a **no-build static SPA** served directly by ASP.NET Core (`PhysicalFileProvider` in [Program.cs](file:///home/hristo/dev/MyHome/Program.cs)). Do **not** introduce `.vue` SFCs, npm/Vite/webpack toolchains, or `src/router/index.js` — everything runs directly in the browser via global scripts loaded in [UI/index.html](file:///home/hristo/dev/MyHome/UI/index.html).

## Libraries & Global Files

Loaded in [UI/index.html](file:///home/hristo/dev/MyHome/UI/index.html):
- **Vue 3 & Vue Router 4**: `UI/external/vue.global.prod.js`, `UI/external/vue-router.global.prod.js` (hash history `createWebHashHistory()`).
- **Styling & Icons**: `UI/external/w3.css`, `UI/external/material-icons.css`, custom styles in `UI/style.css`.
- **Utilities & Charts**: `jquery.min.js`, `chart.umd.min.js`, `chartjs-plugin-zoom.min.js`, `moment.min.js`, `chartjs-adapter-moment.min.js`, `RecordRTC.js`, and Monaco Editor (CDN).
- **App Core**:
  - [UI/apis.js](file:///home/hristo/dev/MyHome/UI/apis.js): jQuery AJAX wrappers (`$.postJsonBody`, `$.postFormData`, `getRooms`, `setDevice`, `callDevice`, `getSystem`, `setAction`, etc.).
  - [UI/scripts.js](file:///home/hristo/dev/MyHome/UI/scripts.js): `setComponent()`, `filterObjectBySettings()`, `createLineChart()`, `setChartData()`, `accumulateData()`, `dateToString()`, `debounce()`, `retry()`.
  - [UI/websocket.js](file:///home/hristo/dev/MyHome/UI/websocket.js): connects to `/ws/refresh`, sends `"ping"` every 3s, invokes `window.ws.refreshHandlers` on `"refresh"`.
  - [UI/index.js](file:///home/hristo/dev/MyHome/UI/index.js): creates `window.vue`, defines routes (`/`, `/map`, `/config`, `/actions`, `/assistant`), and mounts `#vue-content` once components finish loading.

## Adding a Component or Page

1. Create paired files under `UI/components/` (or `UI/components/drivers/`, `UI/components/generic/`) or `UI/pages/`:
   - `myFeatureComponent.html` (plain HTML template; use W3.CSS classes and Material Icons).
   - `myFeatureComponent.js` registering the component via `setComponent("my-feature", { ... })`.
     `setComponent` automatically fetches the sibling `.html` file (`<scriptSrc>.html`) via `$.get` and registers it on `window.vue.component(name, component)`.
2. Add `<script src="./components/myFeatureComponent.js"></script>` in [UI/index.html](file:///home/hristo/dev/MyHome/UI/index.html) **before** `<script src="./index.js"></script>`.
3. If adding a page, register its route in `routes` inside [UI/index.js](file:///home/hristo/dev/MyHome/UI/index.js) using `window.vue._context.components["my-page"]` and add a `<router-link>` in `UI/index.html`.
4. To react to live backend updates, register a callback with `window.ws?.addRefreshHandlers(this.refreshData)` in `mounted` and clean it up with `window.ws?.removeRefreshHandlers(this.refreshData)` in `unmounted` (falling back to polling when WebSocket is not `OPEN`).
5. When editing `[UiProperty]` objects, use `<object-editor>` and `filterObjectBySettings(obj, true)` so only `setting: true` properties are sent back to `setRoom`/`setDevice`/`setConfig`/`setSystem`.

## Verification

- Verify the `<script>` tag is placed before `index.js` in `UI/index.html` and the `.js`/`.html` basenames match exactly.
- Check browser console for template 404s or missing component registration, and verify `StaticFileOptions` caching (`max-age=86400` in `Program.cs` — hard-refresh during local testing).
