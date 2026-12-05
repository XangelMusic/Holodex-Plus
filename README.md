<div align="center">
<img src="src/icons/128.png" alt="Holodex Plus Logo"/>
<h1>Holodex Plus</h1>
<p>Holodex.net Companion Extension for Chrome & Firefox</p>
</div>

## Prerequisites

- **Node.js:** `>= 20.0.0`
- **Package Manager:** **Yarn Classic (`1.22.x`)** *(enforced via `package.json` and `.npmrc` — do not use `npm`)*

```bash
yarn install
```

---

## Local Development

### Chrome / Chromium

```bash
yarn dev          # or yarn dev:chrome
```

1. Open `chrome://extensions` and enable **Developer mode** (top right).
2. Click **Load unpacked** and select this project's `dist_chrome` folder.

Files are watched and automatically rebuilt on change. Depending on what you edit:

- **Popup (`src/pages/popup`):** Close and re-open the extension popup.
- **Options (`src/pages/options`):** Reload the options tab.
- **Content scripts (`src/pages/content`):** Reload the extension in `chrome://extensions`, then refresh the
  YouTube/Holodex tab.
- **Background service worker (`src/pages/background`):** Reload the extension in `chrome://extensions`.

### Firefox

```bash
yarn dev:firefox
```

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on...** and select the `manifest.json` file inside `dist_firefox`.

---

## Production Build

```bash
yarn build          # Builds both Chrome and Firefox bundles
yarn build:chrome   # Builds Chrome extension into dist_chrome/
yarn build:firefox  # Builds Firefox extension into dist_firefox/
```

---

## Debugging & DevTools

### Chrome

- **Popup:** Right-click the extension icon in the toolbar and click **Inspect popup**.
- **Background service worker:** Go to `chrome://extensions` → **Details** → **Inspect views: service worker**.
- **Options:** Go to `chrome://extensions` → **Details** → **Extension options**, then open regular DevTools (`F12`).
- **Content scripts:** Open regular DevTools (`F12`) on the YouTube or Holodex tab.

### Firefox

- Go to `about:debugging#/runtime/this-firefox` and click **Inspect** next to Holodex Plus (covers popup, background,
  and options logs/sources).
- Content script logs appear directly in the target webpage's DevTools console.

---

## Tech Stack

- [Vite 8](https://vite.dev) & [@crxjs/vite-plugin](https://crxjs.dev)
- [React 18](https://react.dev) & [TypeScript](https://typescriptlang.org)
- [Tailwind CSS](https://tailwindcss.com)
- Manifest V3

---

## Credit

- Built by the [HolodexNet](https://github.com) community.
- Bootstrapped from [JohnBra's vite-web-extension](https://github.com) template.
