# BlinkGTK API Reference Manual (Table of Contents)

**Author**: BlinkGTK Project
**Target**: BlinkGTK API version 0.1 (product v1.2 series) / Chromium 154 baseline

[日本語](./00-index-ja.md)

The API reference for embedding BlinkGTK in a GTK4 application.
The Japanese pages are canonical; the English pages follow them.

> The `0.1` in paths and package names is the **API version** (the same
> convention as GTK4's `gtk-4.0`). It is independent of the product version
> (v1.1.0 etc.) and changes only on incompatible API changes.

## Find by what you want to do

| What you want | Page |
|---|---|
| **Find the function by goal (reverse lookup)** | [How do I…?](./howto-index-en.md) |
| Load pages, go back / forward | [Navigation API](./navigation-api-en.md) |
| React to load completion, title changes, ... | [Signals API](./signals-api-en.md) |
| Switch the render path without restarting | [Live Render Path Switching and Handoff Meta](./render-path-handoff-en.md) |
| Read vertical layout metrics (columns, stride, lines) | [Vertical multi-column layout metrics (verticalFlowMetrics)](./vertical-flow-metrics-en.md) |
| Configure JavaScript, images, User-Agent, cookies | [Settings API](./settings-api-en.md) |
| GPU mode and content protection (no-copy etc.) | [Settings API — Modes and policies](./settings-api-en.md) |
| Search within the page, zoom | [Find-in-Page and Zoom](./page-search-zoom-en.md) |
| Create your own URL scheme (`ebook://` etc.) | [Application Integration API](./app-integration-api-en.md) |
| Exchange messages between page JavaScript and C | [Application Integration API](./app-integration-api-en.md) |
| Inject scripts / CSS into every page | [Application Integration API](./app-integration-api-en.md) |
| Provide your own dialogs, file chooser, downloads, auth | [UI Handlers API](./ui-handlers-api-en.md) |
| Add items to the context menu, or replace it with your own | [Context Menu API](./context-menu-api-en.md) |
| Answer permission requests (geolocation, notifications) | [Signals API — permission-request](./signals-api-en.md) |
| Debug with Chrome DevTools | [DevTools API](./devtools-api-en.md) |
| Let screen readers (such as Orca) read pages | [Accessibility API](./accessibility-api-en.md) |
| Switch behaviour with environment variables | [Environment Variables](./environment-variables-en.md) |
| The `BlinkWebView` widget itself | [BlinkWebView](./blink-web-view-en.md) |
| Browse every API in one list | [C API Reference](./c-api-reference-en.md) |

## Pages

| Page | Contents |
|---|---|
| [`01-overview-lifecycle-en.md`](./01-overview-lifecycle-en.md) | Overview and lifecycle (initialisation, main loop, shutdown) |
| [`howto-index-en.md`](./howto-index-en.md) | How do I…? — find the function by goal |
| [`navigation-api-en.md`](./navigation-api-en.md) | Loading URLs / HTML, history, reload |
| [`signals-api-en.md`](./signals-api-en.md) | GObject signals (load-changed / title-changed / permission-request, ...) |
| [`render-path-handoff-en.md`](./render-path-handoff-en.md) | Live render path switching (BlinkShift) and handoff meta |
| [`vertical-flow-metrics-en.md`](./vertical-flow-metrics-en.md) | Vertical multi-column layout metrics (verticalFlowMetrics) |
| [`settings-api-en.md`](./settings-api-en.md) | Runtime settings, GPU mode, content policy |
| [`page-search-zoom-en.md`](./page-search-zoom-en.md) | Find in page, zoom |
| [`app-integration-api-en.md`](./app-integration-api-en.md) | Custom schemes, JS-to-C messaging, script injection |
| [`ui-handlers-api-en.md`](./ui-handlers-api-en.md) | JS dialogs, file chooser, downloads, HTTP auth, certificates |
| [`context-menu-api-en.md`](./context-menu-api-en.md) | Context menu (standard items, the context-menu signal) |
| [`devtools-api-en.md`](./devtools-api-en.md) | Chrome DevTools integration |
| [`accessibility-api-en.md`](./accessibility-api-en.md) | Accessibility (screen readers, AT-SPI) |
| [`environment-variables-en.md`](./environment-variables-en.md) | The canonical list of supported environment variables |
| [`blink-web-view-en.md`](./blink-web-view-en.md) | The `BlinkWebView` widget |
| [`c-api-reference-en.md`](./c-api-reference-en.md) | Every C API in one list |

Every page comes as a Japanese (`-ja.md`) / English (`-en.md`) pair.

## Planned

| Chapter | Status |
|---|---|
| GObject Introspection / language bindings (PyGObject / GJS / Vala) | Planned |
| Versioning and compatibility (SONAME / API version / stability) | Planned |

## About accuracy

This reference is machine-verified:

- Every API mentioned exists in the shipped header and shared library
- Every public API in the header is covered by some page
  (experimental APIs are excluded with a stated reason)
- Every complete code example compiles

## Related

- Installation and dependencies: the bundled `INSTALL.md` and the blinkgtk-dist repository
- Environment variables fall into three classes: supported / escape hatch /
  internal diagnostics. Internal diagnostic variables are unsupported and may
  change without notice.
