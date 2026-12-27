# Architecture

High-level module map, runtime boundaries, and security invariants for `chrome-open-in-app`.

## System Overview

```mermaid
flowchart LR
  Popup["Popup UI (popup/)"] --> SW["MV3 Service Worker (background.js + background/)"]
  Shortcut["Keyboard Shortcut (Alt+Shift+P)"] --> SW
  SW --> Match["Pure Matching Core (utils/matcher.js, utils/window-matcher.js)"]
  SW --> ChromeAPI["chrome.tabs / chrome.windows / chrome.storage"]
  SW --> Host["Go Native Messaging Host (host/)"]
  Host --> OS["Installed PWA Discovery & Launch"]
```

## Layout & Key Entry Points

| Path | Role | Key Entry Points |
|---|---|---|
| `manifest.json` | Manifest V3 extension declaration (`tabs`, `storage`, `contextMenus`, `management`, `nativeMessaging`). | `manifest.json` |
| `background.js`, `background/` | Ephemeral MV3 service worker handling shortcuts, context menus, badge updates, PWA caching, and throttled tab detachment. | `background.js`, `background/` |
| `utils/` | Pure, browser-free domain normalization, URL protocol filtering, tab matching, and window/app grouping logic. | `utils/matcher.js`, `utils/window-matcher.js` |
| `popup/` | Extension popup UI constructed via safe DOM helpers (`document.createElement` + `textContent`) and modular stylesheets (`layout.css`, `tabs.css`, `settings.css` imported via `popup.css`). | `popup/popup.html`, `popup/popup.js`, `popup/dom.js`, `popup/tab-list.js`, `popup/settings-view.js`, `popup/popup.css` |
| `host/` | Go native messaging host (`com.kleinbem.open_in_app`) enumerating and launching installed desktop PWAs. | `host/pwa.go` |
| `scripts/` | Extension packaging (`scripts/package.py`), static/manifest checks (`scripts/check.mjs`), and native host installer (`scripts/host/install.sh`). | `scripts/check.mjs`, `scripts/package.py`, `scripts/host/install.sh` |
| `tests/` | Node 22 native unit and security test suite (`npm test`). | `tests/matcher.test.js` |

## Invariants

1. **Ephemeral MV3 service worker:** Persistent state lives exclusively in `chrome.storage.sync` / `chrome.storage.local`, never in module-level memory.
2. **DOM XSS immunity:** `popup/` never uses `innerHTML` or `eval()`; all dynamic nodes are created via `document.createElement` and `textContent`.
3. **Strict URL protocol allowlist:** Only `http:` and `https:` URLs are matched or detached; `javascript:`, `data:`, `file:`, and `chrome:` URLs are rejected.
4. **State-preserving tab moves:** Tabs detach via `chrome.windows.create({ tabId })` rather than reopening URLs so page state is preserved.
5. **Chrome Web Store sync:** `CHROMEWEBSTORE.md` permissions justifications stay synchronized with `manifest.json`.
