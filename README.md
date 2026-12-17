# Vue 3 SPA Starter

A small Vue 3 single-page app starter made with Vue CLI. It has the default Vue welcome page, a configured `vue-router` in history mode with an empty route list, and ESLint.

## What is inside

- Vue 3 with Vue CLI 4 (Babel + ESLint plugins)
- `vue-router` set up in `src/router.js` with `createWebHistory()` and an empty `routes` array
- `src/App.vue` and `src/components/HelloWorld.vue` as the first page

## Setup

```bash
npm install
npm run serve     # dev server with hot reload
npm run build     # production build in dist/
npm run lint      # lint and fix files
```

## Add a page

1. Create a component in `src/components/`, for example `AboutPage.vue`.
2. Register a route in `src/router.js`:

```js
import AboutPage from "./components/AboutPage.vue";

const routes = [
  { path: "/about", name: "about", component: AboutPage },
];
```

3. Add `<router-view />` to `src/App.vue` where the page should show.

## Note

`src/main.js` and `src/router.js` import `vue-router`, but `package.json` does not list it yet. Add it:

```bash
npm install vue-router@4
```

## Reference

See the [Vue CLI configuration reference](https://cli.vuejs.org/config/).
