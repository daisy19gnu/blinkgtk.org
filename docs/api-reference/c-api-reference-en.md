# BlinkGTK C API Reference

**Author**: BlinkGTK Development Team
**Date**: 2026-03-07
**Target Version**: v1.1.0 and later
**Changelog**: Initial version (input event API added)

---


> **How this page fits in (updated 2026-07-30)**
>
> This page collects the **common policies** (thread safety, NULL guards, memory
> management) and the **complete function index** (generated from the header).
> For how to use each API, with full code examples, see the
> [per-topic pages](./00-index-en.md); to find a function by goal, see
> [How do I…?](./howto-index-en.md). Every API named here is mechanically
> verified to exist in the bundled header and shared library.

## Overview

The BlinkGTK C API is defined in `blink_gtk/blink_gtk.h`.
Following the same design philosophy as WebKitGTK, it provides APIs that can be used directly from C.

Include path setup:

```bash
pkg-config --cflags blinkgtk-0.1
```

```c
#include <blink_gtk/blink_gtk.h>
```

### Thread Safety Policy

Every public BlinkGTK function must be called **from the GTK main thread only**.
Calling one from a worker or background thread is undefined behaviour.
If you need to drive the view from another thread, dispatch to the main thread
with `g_idle_add()`.

```c
/* Calling safely from a worker thread */
static gboolean load_on_main_thread(gpointer data) {
    const char* uri = (const char*)data;
    blink_web_view_load_uri(BLINK_WEB_VIEW(g_web_view), uri);
    return G_SOURCE_REMOVE;
}

/* inside the worker thread */
g_idle_add(load_on_main_thread, "https://example.com");
```

### NULL Guard Policy

Since v1.1.0 every public function checks its arguments with
`g_return_if_fail()` / `g_return_val_if_fail()`. Passing NULL prints a GLib
warning and returns safely — **it does not crash**.

```c
/* What happens when NULL is passed */
blink_web_view_load_uri(BLINK_WEB_VIEW(NULL), "https://example.com");
/* Output: (process:PID): BlinkGTK-CRITICAL **: blink_web_view_load_uri: assertion 'web_view != NULL' failed */
```

Note that this makes mistakes *survivable*, not *invisible*: the call does
nothing, so a missing page or an unchanged setting is the symptom you will see.
Read the warnings on stderr when something silently fails to happen.

---

## Type Definitions

### BlinkWebView

```c
G_DECLARE_FINAL_TYPE(BlinkWebView, blink_web_view, BLINK, WEB_VIEW, GtkWidget)
```

A GObject type derived from GtkWidget. It is the central type in BlinkGTK: a widget that shows web pages with the Blink engine. Cast a `GtkWidget*` with `BLINK_WEB_VIEW()` to use it. It is not an alias (typedef) of `GtkWidget`.

---

### BlinkLoadEvent

```c
typedef enum {
  BLINK_LOAD_STARTED    = 0,  /* load_uri() / load_html() was called */
  BLINK_LOAD_COMMITTED  = 1,  /* the page to display was committed */
  BLINK_LOAD_FINISHED   = 2,  /* the main frame finished loading */
  BLINK_LOAD_REDIRECTED = 3   /* reserved; not emitted by the current version */
} BlinkLoadEvent;
```

Compare values by constant name. Older versions used a different order, so comparing numbers breaks. See the [Signals API](./signals-api-en.md) for when each value is emitted.

---

### BlinkLoadError

```c
typedef enum {
  BLINK_LOAD_ERROR_NETWORK,      /* Network error */
  BLINK_LOAD_ERROR_CANCELLED,    /* Load was cancelled */
  BLINK_LOAD_ERROR_INVALID_URL   /* Invalid URL */
} BlinkLoadError;
```

---

## Initialization and Shutdown API

### blink_gtk_init(&argc, &argv)

```c
gboolean blink_gtk_init(int* argc, char*** argv);
```

Initializes BlinkGTK. Must be called before creating any BlinkGTK widgets.

| Parameter | Type | Description |
|-----------|------|-------------|
| `argc` | `int*` | Address of `argc` from `main()` (may be NULL) |
| `argv` | `char***` | Address of `argv` from `main()` (may be NULL) |

**Returns**: `TRUE` if initialization succeeded, `FALSE` otherwise.

**Thread safety**: Must be called from the main thread only.

**Example**:

```c
int main(int argc, char* argv[]) {
    if (!blink_gtk_init(&argc, &argv)) {
        g_critical("BlinkGTK initialization failed");
        return 1;
    }
    /* ... */
}
```

---

### blink_gtk_init_with_sandbox()

```c
gboolean blink_gtk_init_with_sandbox(int* argc, char*** argv, void* sandbox_info);
```

Performs the same initialization as `blink_gtk_init()` and also hands over the OS sandbox information. Use it to write the same code for Linux and Windows (since 1.2.2).

| Parameter | Type | Description |
|-----------|------|-------------|
| `argc` | `int*` | As in `blink_gtk_init()` |
| `argv` | `char***` | As in `blink_gtk_init()` |
| `sandbox_info` | `void*` | On Windows, the value returned by `blink_gtk_sandbox_init()`. On Linux, `NULL` |

**Returns**: `TRUE` if initialization succeeded, `FALSE` otherwise

| Platform | Support |
|---|---|
| Linux | Supported (since 1.2.2). Pass `NULL` as `sandbox_info`. The sandbox is handled inside the library, and the call behaves exactly like `blink_gtk_init()` |
| Windows | Supported. Pass the value from `blink_gtk_sandbox_init()`. That function comes from the static library `blinkgtk_sandbox` in the devel ZIP and is linked into the application's executable (see the BlinkGTK for Windows documentation) |
| macOS | In preparation |

`blink_gtk_sandbox_init()` is not in the Linux library; calling it on Linux fails to link. In code shared between the platforms, guard it with `#ifdef G_OS_WIN32`.

```c
#ifdef G_OS_WIN32
    void* sandbox = blink_gtk_sandbox_init();
#else
    void* sandbox = NULL;
#endif
    if (!blink_gtk_init_with_sandbox(&argc, &argv, sandbox)) {
        return 1;
    }
```

---

### blink_gtk_run_main_loop()

```c
int blink_gtk_run_main_loop(void);
```

Starts the Chromium main loop. Blocks until `blink_gtk_quit_main_loop()` is called.

**Returns**: Exit code (normally 0).

**Note**: Uses Chromium's `base::RunLoop` rather than GTK's `g_application_run()`.

---

### blink_gtk_quit_main_loop()

```c
void blink_gtk_quit_main_loop(void);
```

Quits the main loop started by `blink_gtk_run_main_loop()`.

---

### blink_gtk_shutdown()

```c
void blink_gtk_shutdown(void);
```

Shuts down BlinkGTK. Call when the application is closing.

It returns after the child processes have exited. With 1.2.8 we checked that calling it after `blink_gtk_application_run()` returns (the window was closed) leaves no process behind, including child processes.

### blink_gtk_is_sandboxed()

```c
int blink_gtk_is_sandboxed(void);
```

Returns whether the Chromium sandbox is **actually active** (`1` = active,
`0` = not). This is **measured**, not the value you asked for.

**Check this before loading untrusted content.** When it is `0`, a compromised
renderer cannot be contained at the process boundary. If you open remote pages,
or documents supplied by the user, `0` should lead to a decision — refuse to
load, or warn.

It is `0` mainly when:

- `--no-sandbox` was passed at startup (or `BLINKGTK_NO_SANDBOX=1`)
- the environment does not permit user namespaces (some containers). The engine
  then adds `--no-sandbox` itself so that it can still start

**Called before `blink_gtk_init()` it returns `0`**, because the answer is not
known yet. The determination happens inside `blink_gtk_init()`.

```c
if (!blink_gtk_init(&argc, &argv)) { return 1; }

if (!blink_gtk_is_sandboxed()) {
    g_warning("The sandbox is not active; do not open untrusted content");
    /* decide here whether to open remote URLs at all */
}
```

Since: 1.2.0

---

## BlinkWebView Constructor API

### blink_web_view_new()

```c
BlinkWebView* blink_web_view_new(void);
```

Creates a new BlinkWebView widget.

**Returns**: A new BlinkWebView widget (caller owns the reference).

**Returns NULL if**: `blink_gtk_init(&argc, &argv)` was not called, or initialization failed.

**Example**:

```c
BlinkWebView* web_view = BLINK_WEB_VIEW(blink_web_view_new());
if (!web_view) {
    g_critical("Failed to create BlinkWebView");
    blink_gtk_shutdown();
    return 1;
}
g_object_ref_sink(web_view);  /* Convert floating reference to owned reference */
```

---

## Navigation API

### blink_web_view_load_uri()

```c
void blink_web_view_load_uri(BlinkWebView* web_view, const char* uri);
```

Requests loading of the specified URI in the BlinkWebView.

| Parameter | Type | Description |
|-----------|------|-------------|
| `web_view` | `BlinkWebView*` | The target BlinkWebView |
| `uri` | `const char*` | URI string to load |

**Supported URI schemes**:
- `https://` / `http://` — Standard web pages
- `file://` — Local files

**Loading inline HTML**:

To display inline HTML, use `blink_web_view_load_html()` instead of data: URLs
(data:URL to load_html() migration).

```c
blink_web_view_load_uri(BLINK_WEB_VIEW(web_view), "https://www.google.com");

/* data:URL to load_html() migration — use load_html() for inline HTML */
blink_web_view_load_html(BLINK_WEB_VIEW(web_view),
    "<!DOCTYPE html><html><body style='margin:0'>"
    "<div style='display:block;background:#0000ff;width:800px;height:200px'>BLUE</div>"
    "</body></html>", NULL);
```

**Note**: With `blink_web_view_load_html()`, plain HTML can be passed directly without
data: URL encoding (e.g., `%23`). CSS color values like `#ffe` work as-is.
Always include DOCTYPE. Without it, the browser enters quirks mode and div elements are treated as inline elements (measured).

---

### blink_web_view_go_back()

```c
void blink_web_view_go_back(BlinkWebView* web_view);
```

Loads the previous history item.

---

### blink_web_view_go_forward()

```c
void blink_web_view_go_forward(BlinkWebView* web_view);
```

Loads the next history item.

---

### blink_web_view_reload()

```c
void blink_web_view_reload(BlinkWebView* web_view);
```

Reloads the current page.

---

### blink_web_view_stop()

```c
void blink_web_view_stop(BlinkWebView* web_view);
```

Stops any ongoing load operation.

---

### blink_web_view_can_go_back()

```c
gboolean blink_web_view_can_go_back(BlinkWebView* web_view);
```

**Returns**: `TRUE` if there is a previous history item.

---

### blink_web_view_can_go_forward()

```c
gboolean blink_web_view_can_go_forward(BlinkWebView* web_view);
```

**Returns**: `TRUE` if there is a next history item.

---

### blink_web_view_load_html()

```c
void blink_web_view_load_html(BlinkWebView* web_view,
                              const char* html,
                              const char* base_uri);
```

**Since 1.0.0** — loads an HTML string directly. Compatible with WebKitGTK's
`webkit_web_view_load_html()`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `web_view` | `BlinkWebView*` | Target view |
| `html` | `const char*` | HTML string to load |
| `base_uri` | `const char*` | Base URI used to resolve relative URLs (may be NULL) |

When `base_uri` is NULL, `about:blank` is used as the base URI, which means
relative paths (images, stylesheets) will not resolve. Pass a real base URI when
your HTML refers to other files.

```c
/* Basic use */
blink_web_view_load_html(BLINK_WEB_VIEW(web_view),
    "<!DOCTYPE html><html><body><h1>Hello</h1></body></html>",
    NULL);

/* With a base URI so that relative image paths resolve */
blink_web_view_load_html(BLINK_WEB_VIEW(web_view),
    "<img src=\"cover.png\">",
    "file:///home/user/book/");
```

---

## Content Information API

### blink_web_view_get_uri()

```c
const char* blink_web_view_get_uri(BlinkWebView* web_view);
```

**Returns**: The current active URI (no transfer, may be NULL).

---

### blink_web_view_get_title()

```c
const char* blink_web_view_get_title(BlinkWebView* web_view);
```

**Returns**: The current page title (no transfer, may be NULL).

---

### blink_web_view_get_estimated_load_progress()

```c
gdouble blink_web_view_get_estimated_load_progress(BlinkWebView* web_view);
```

**Returns**: Load progress from 0.0 to 1.0 (1.0 = complete).

The same value is available as the read-only property `estimated-load-progress`, and
`notify::estimated-load-progress` arrives each time it changes (v1.2.8 and later; up to v1.2.7 the
property was not registered and no notification arrived).

```c
static void on_progress(GObject* view, GParamSpec* pspec, gpointer user_data) {
    g_print("progress %.0f%%\n", 100.0 * blink_web_view_get_estimated_load_progress(BLINK_WEB_VIEW(view)));
}
g_signal_connect(view, "notify::estimated-load-progress", G_CALLBACK(on_progress), NULL);
```

---

### blink_web_view_is_loading()

```c
gboolean blink_web_view_is_loading(BlinkWebView* web_view);
```

**Returns**: `TRUE` if currently loading content.

---

## WebPreferences Getter API

Each setter has a matching getter. They read back the value currently in effect,
which is useful when your UI has to reflect state it did not set itself.

```c
gboolean     blink_web_view_get_javascript_enabled(BlinkWebView* web_view);
gboolean     blink_web_view_get_images_enabled(BlinkWebView* web_view);
gboolean     blink_web_view_get_local_storage_enabled(BlinkWebView* web_view);
int          blink_web_view_get_default_font_size(BlinkWebView* web_view);
const char*  blink_web_view_get_default_encoding(BlinkWebView* web_view);
```

| Function | Returns | Default |
|----------|---------|---------|
| `blink_web_view_get_javascript_enabled()` | `TRUE` if JavaScript runs | `TRUE` |
| `blink_web_view_get_images_enabled()` | `TRUE` if images load | `TRUE` |
| `blink_web_view_get_local_storage_enabled()` | `TRUE` if localStorage is available | `TRUE` |
| `blink_web_view_get_default_font_size()` | Default font size in px | `16` |
| `blink_web_view_get_default_encoding()` | Default character encoding | `"UTF-8"` |

The string returned by `blink_web_view_get_default_encoding()` is owned by the
view — do not free it, and copy it if you need it to outlive the next setter call.

```c
if (!blink_web_view_get_javascript_enabled(BLINK_WEB_VIEW(view))) {
    g_print("JavaScript is off for this view\n");
}
```

---

## Screenshot API

### blink_web_view_capture_screenshot()

```c
gboolean blink_web_view_capture_screenshot(BlinkWebView* web_view,
                                           const char* filename);
```

Captures the current rendering frame and saves it as a PNG file.

| Parameter | Type | Description |
|-----------|------|-------------|
| `web_view` | `BlinkWebView*` | The target BlinkWebView |
| `filename` | `const char*` | File path to save (`.png` extension recommended) |

**Returns**: `TRUE` if capture was initiated successfully.

**Note**: This is asynchronous. The file may not be written immediately.

**Recommended timing**: Wait at least 30 seconds after navigation before capturing.
Renderer initialization takes approximately 25 seconds (measured).

**Example**:

```c
/* Take screenshot 30 seconds after navigation */
static gboolean take_screenshot(gpointer data) {
    BlinkWebView* view = (BlinkWebView*)data;
    blink_web_view_capture_screenshot(BLINK_WEB_VIEW(view), "/tmp/blinkgtk_screenshot.png");
    return G_SOURCE_REMOVE;
}
g_timeout_add_seconds(30, take_screenshot, web_view);
```

---

### blink_web_view_capture_screenshot_async()

```c
typedef void (*BlinkScreenshotCallback)(gboolean success,
                                        const char* filename,
                                        gpointer user_data);

void blink_web_view_capture_screenshot_async(BlinkWebView* web_view,
                                             const char* filename,
                                             BlinkScreenshotCallback callback,
                                             gpointer user_data);
```

**Since 1.0.0** — the asynchronous form of
`blink_web_view_capture_screenshot()`. The callback runs on the GTK main thread
when the capture finishes.

| Parameter | Type | Description |
|-----------|------|-------------|
| `web_view` | `BlinkWebView*` | Target view |
| `filename` | `const char*` | Destination path (`.png` recommended) |
| `callback` | `BlinkScreenshotCallback` | Called on completion |
| `user_data` | `gpointer` | Passed through to the callback |

The callback receives `success = FALSE` when the capture failed; `filename` is
still the path you asked for, so you can report it. Use the asynchronous form
when you do not want to block the main loop while the frame is captured.

---

## Testing and Debugging API

### blink_web_view_inject_test_input()

```c
void blink_web_view_inject_test_input(BlinkWebView* web_view,
                                      double mouse_x,
                                      double mouse_y);
```

**Since 1.0.0** — Injects test input events directly into the Renderer.

Sends a mouse click (left button Down/Up) and keyboard event ('A' Down/Up)
to the Renderer via `ForwardMouseEvent()` / `ForwardKeyboardEvent()`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `web_view` | `BlinkWebView*` | The target BlinkWebView |
| `mouse_x` | `double` | X coordinate for mouse click (pixels) |
| `mouse_y` | `double` | Y coordinate for mouse click (pixels) |

**Note**: This API is for debugging and testing only. It bypasses the GTK gesture
event pipeline to test Chromium's input routing directly.

**Example**:

```c
/* Test input 10 seconds after page load */
static gboolean test_input(gpointer data) {
    BlinkWebView* view = (BlinkWebView*)data;
    /* Send mouse click at (400, 100) + key 'A' */
    blink_web_view_inject_test_input(BLINK_WEB_VIEW(view), 400.0, 100.0);
    return G_SOURCE_REMOVE;
}
g_timeout_add_seconds(10, test_input, web_view);
```

### blink_gtk_trace_mark()

```c
void blink_gtk_trace_mark(const char* name);
```

**Since v1.2.3** — Puts a marker in the trace. Call it at both ends of the part you want
to measure (for example "load finished" to "idle") so the trace can be cut at those times.

- The category is `blink.user_timing` (the same place as the web's `performance.mark()`).
  Add the category at startup to capture it
- **The event is named `name`**, and the argument `name` carries the same string. If the
  trace configuration hides dynamic event names, the event is named `blink_gtk_trace_mark`
  and the name appears only in the argument `name`
- The name is copied; the caller does not need to keep it
- Without the category the call does nothing. Calling it before `blink_gtk_init()` does not
  crash, but nothing is recorded

**Example**:

```c
/* Start with: --trace-startup=toplevel,blink.user_timing
 *             --trace-startup-format=json --trace-startup-file=/tmp/t.json */
blink_gtk_trace_mark("workload_ready");
/* ... the part to measure ... */
blink_gtk_trace_mark("idle_static_ready");
```

### blink_gtk_set_update_check()

```c
void blink_gtk_set_update_check(gboolean enabled);
```

**Since v1.2.4** — Tells you in two log lines, English and Japanese, when a newer
version has been released. **Off by default.** BlinkGTK is embedded in other
products, so it only checks when the application asks for it.

- **Call it before `blink_gtk_init()`.** Calling it later has no effect
- When on, it reads the release list of the distribution repository (GitHub API)
  once, 5 seconds after startup. Attachments are not downloaded. It checks at
  most once a day
- When the network is unavailable it says nothing and does not delay startup
- If the user has set `BLINKGTK_UPDATE_CHECK=0`, nothing is checked even when this
  function turns it on (the user setting wins). See the
  [environment variable reference](./environment-variables-en.md)

**Example**:

```c
blink_gtk_set_update_check(TRUE);   /* before blink_gtk_init() */
blink_gtk_init(&argc, &argv);
/* Log example:
 * [BlinkGTK update] A newer version is available: ... */
```

### blink_gtk_has_typesetting_feature()

```c
gboolean blink_gtk_has_typesetting_feature(const char* name);
```

**Since v1.2.4** — Returns whether a typesetting feature is built into this library.
`CSS.supports()` and computed values may report the property even in versions that only
accept it without the layout behaviour, so use this function to tell whether the
typesetting is actually there.

- **Can be called before `blink_gtk_init()`**
- The name it knows today is `"hanging-punctuation:allow-end"` (hanging of the
  ideographic full stop and comma at the line end; enabled by default)
- Returns `FALSE` for unknown names, an empty string and `NULL`
- It answers whether the typesetting is built in; it does not reflect whether the user
  disabled it with `--disable-blink-features=CSSHangingPunctuation`
- The same name keeps working after the implementation switches to upstream Chromium

**Example**:

```c
if (blink_gtk_has_typesetting_feature("hanging-punctuation:allow-end")) {
  /* apply hanging-punctuation: allow-end to the text */
}
```

---

## Deprecated API

These still work, but **do not use them in new code**. They produce a warning at compile time.

### blink_web_view_load_url()

Use `blink_web_view_load_uri()` instead. It is marked `G_DEPRECATED_FOR(blink_web_view_load_uri)`.

### blink_web_view_get_url()

Use `blink_web_view_get_uri()` instead. It is marked `G_DEPRECATED_FOR(blink_web_view_get_uri)`.
The caller frees the return value with `g_free()` (the return value of `get_uri()` is not freed).

Existing code does not need to be rewritten in a hurry. If a removal is ever planned, it will be
announced in the release notes beforehand.

## Complete Sample Program

```c
#include <blink_gtk/blink_gtk.h>
#include <gtk/gtk.h>
#include <stdio.h>

static BlinkWebView* g_web_view = NULL;

static gboolean quit_timer(gpointer data) {
    printf("Auto-quit after 45 seconds\n");
    blink_gtk_quit_main_loop();
    return G_SOURCE_REMOVE;
}

static gboolean screenshot_timer(gpointer data) {
    if (g_web_view) {
        blink_web_view_capture_screenshot(BLINK_WEB_VIEW(g_web_view), "/tmp/blinkgtk.png");
        printf("Screenshot captured\n");
    }
    return G_SOURCE_REMOVE;
}

int main(int argc, char* argv[]) {
    /* Initialize */
    if (!blink_gtk_init(&argc, &argv)) {
        fprintf(stderr, "Failed to initialize BlinkGTK\n");
        return 1;
    }

    /* Create BlinkWebView */
    g_web_view = BLINK_WEB_VIEW(blink_web_view_new());
    if (!g_web_view) {
        fprintf(stderr, "Failed to create BlinkWebView\n");
        blink_gtk_shutdown();
        return 1;
    }
    g_object_ref_sink(g_web_view);

    /* data:URL to load_html() migration — load inline HTML */
    blink_web_view_load_html(BLINK_WEB_VIEW(g_web_view),
        "<!DOCTYPE html><html>"
        "<body style='background:#00ff00'>Hello BlinkGTK</body></html>", NULL);

    /* Set timers */
    g_timeout_add_seconds(30, screenshot_timer, NULL);  /* Screenshot after 30s */
    g_timeout_add_seconds(45, quit_timer, NULL);         /* Quit after 45s */

    /* Run main loop */
    int status = blink_gtk_run_main_loop();

    /* Cleanup */
    if (g_web_view) {
        g_object_unref(g_web_view);
        g_web_view = NULL;
    }
    blink_gtk_shutdown();

    return status;
}
```

---

## Signals

`BlinkWebView` emits GObject signals for load state, title and URI changes,
new-window requests and messages from page JavaScript.
They are documented in full in [Signals API](./signals-api-en.md) — including the exact
handler signature for each one, which is easy to get wrong
(`title-changed` does **not** pass the title; read it with
`blink_web_view_get_title()`).

## Environment Variables

Rendering path, GPU mode and diagnostics are selected with environment
variables rather than API calls, so that they can be changed without
rebuilding the application. See
[Environment Variables](./environment-variables-en.md) for the supported list.

---

## Related Documentation

- [blink-web-view-en.md](./blink-web-view-en.md) - BlinkWebView widget details
- [navigation-api-en.md](./navigation-api-en.md) - Navigation API details
- [signals-api-en.md](./signals-api-en.md) - Signal reference

---

*This document is created and maintained by the BlinkGTK Development Team.*

---

### blink_gtk_set_gpu_mode()

```c
void blink_gtk_set_gpu_mode(BlinkGpuMode mode);
```

Chooses the rendering path. **Call it before `blink_gtk_init()`.**

The path is fixed inside `blink_gtk_init()`: the flags handed to the GPU process
— and therefore whether dmabuf can be produced at all — are decided there, so the
path **cannot be changed afterwards**. A call made after initialization only
prints a warning and leaves the path as it is.

This is equivalent to setting `BLINKGTK_GPU_MODE` before startup.

```c
blink_gtk_set_gpu_mode(BLINK_GPU_MODE_EGL);   /* before init */
if (!blink_gtk_init(&argc, &argv)) { return 1; }

/* read back the path actually in effect */
BlinkGpuMode m = blink_web_view_get_gpu_mode(view);
```

**`blink_web_view_new_with_gpu_mode()` cannot select the path**, because it is
necessarily called after initialization (up to v1.2.2-build4 it silently rendered
through another path). A warning is printed when the request cannot take effect.
The startup log line `描画経路=<mode>` also shows which path is in use.

## Profile (data directory) API

### blink_gtk_get_profile_path()

```c
const char* blink_gtk_get_profile_path(void);
```

Returns the profile directory the engine **actually adopted**, as an absolute path.

The directory is decided in this order; the first one that resolves wins.

| Order | Source |
|---|---|
| 1 | `--user-data-dir=DIR` (command line) |
| 2 | `BLINKGTK_PROFILE_DIR` (environment) |
| 3 | `~/.blink_gtk` (default) |

Relative paths are rejected: if the directory depended on the working directory
at run time, separate profiles could silently end up shared.

Called before `blink_gtk_init()` it returns an empty string. The engine owns the
returned string — **do not free it**.

**Use it together with `blink_gtk_get_profile_source()`.** On its own it does not
tell you whether your setting took effect.

### blink_gtk_get_profile_source()

```c
const char* blink_gtk_get_profile_source(void);
```

Returns **what decided** the directory.

| Value | Meaning |
|---|---|
| `"--user-data-dir"` | the command-line option took effect |
| `"BLINKGTK_PROFILE_DIR"` | the environment variable took effect |
| `"default"` | neither was given; the default was used |
| `"default(fallback)"` | **a setting was given but unusable; the default was used** |
| `"unknown"` | called before `blink_gtk_init()` |

**Do not overlook `"default(fallback)"`.** You intended separate profiles but are
sharing the default one. It happens when the requested directory cannot be created
(no permission, missing parent directory, and so on).

```c
if (!blink_gtk_init(&argc, &argv)) { return 1; }

const char* path = blink_gtk_get_profile_path();
const char* src  = blink_gtk_get_profile_source();
g_message("profile: %s (%s)", path, src);

if (g_str_equal(src, "default(fallback)")) {
    g_warning("the requested profile directory was unusable; sharing the default");
}
```

## Cookie API

Three functions that exist in the shipped header `blink_gtk.h` (mechanically
verified as of 2026-07-28).

### blink_web_view_get_cookies()

```c
typedef void (*BlinkCookieCallback)(const char* cookies, gpointer user_data);

void blink_web_view_get_cookies(BlinkWebView* web_view,
                                const char* url,
                                BlinkCookieCallback callback,
                                gpointer user_data);
```

Asynchronously retrieves the cookies for a URL. The callback receives a string in
`"a=1; b=2"` form.

### blink_web_view_set_cookie()

```c
typedef void (*BlinkSetCookieCallback)(gboolean success, gpointer user_data);

void blink_web_view_set_cookie(BlinkWebView* web_view,
                               const char* url,
                               const char* cookie_line,
                               BlinkSetCookieCallback callback,
                               gpointer user_data);
```

`cookie_line` uses the same syntax as the `Set-Cookie` header, for example
`"session=abc123; Path=/; Max-Age=3600"`.

The cookie is validated before being stored. **If the line cannot be parsed, or
the cookie store rejects it, the callback receives `FALSE`.** `callback` may be
`NULL`.

```c
static void on_set(gboolean success, gpointer user_data) {
    g_print("cookie: %s\n", success ? "OK" : "rejected");
}

blink_web_view_set_cookie(BLINK_WEB_VIEW(web_view),
                          "https://example.com",
                          "session=abc123; Path=/; Max-Age=3600",
                          on_set, NULL);
```

### blink_web_view_delete_all_cookies()

```c
void blink_web_view_delete_all_cookies(BlinkWebView* web_view);
```

Deletes all cookies in the browser context.

---


<!-- FUNCTION-INDEX:BEGIN -->
<!-- generated from the header; do not edit by hand -->
## Complete function index

The complete list of public functions in `blink_gtk.h` (163 functions, generated from the header). Functions with a
dedicated page are linked; ones explained here are marked "this page".

| Function | Details |
|---|---|
| `blink_web_view_get_type()` | [blink-web-view-en.md](./blink-web-view-en.md) |
| `blink_web_view_new_container()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_load_event_get_type()` | internal / experimental |
| `blink_load_error_get_type()` | internal / experimental |
| `blink_gpu_mode_get_type()` | internal / experimental |
| `blink_gtk_init()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_sandbox_init()` | internal / experimental |
| `blink_gtk_init_with_sandbox()` | internal / experimental |
| `blink_gtk_run_main_loop()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_quit_main_loop()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_application_run()` | this page |
| `blink_gtk_shutdown()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_set_devtools_locale()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_get_devtools_locale()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_set_icu_data_path()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_set_resources_path()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_new()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_new_with_profile()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_set_gpu_mode()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_new_with_gpu_mode()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_get_gpu_mode()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_load_uri()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_attach_to_external_surface()` | internal / experimental |
| `blink_web_view_load_html()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_set_gl_widget()` | internal / experimental |
| `blink_web_view_get_uri()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_get_title()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_go_back()` | [navigation-api-en.md](./navigation-api-en.md) |
| `blink_web_view_go_forward()` | [navigation-api-en.md](./navigation-api-en.md) |
| `blink_web_view_reload()` | [navigation-api-en.md](./navigation-api-en.md) |
| `blink_web_view_stop()` | [navigation-api-en.md](./navigation-api-en.md) |
| `blink_web_view_can_go_back()` | [navigation-api-en.md](./navigation-api-en.md) |
| `blink_web_view_can_go_forward()` | [navigation-api-en.md](./navigation-api-en.md) |
| `blink_web_view_get_estimated_load_progress()` | this page |
| `blink_web_view_is_loading()` | [blink-web-view-en.md](./blink-web-view-en.md) |
| `blink_web_view_capture_screenshot()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_capture_screenshot_async()` | [environment-variables-en.md](./environment-variables-en.md) |
| `blink_web_view_inject_test_input()` | this page |
| `blink_content_policy_get_type()` | internal / experimental |
| `blink_web_view_set_content_policy()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_content_policy()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_execute_javascript()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_web_view_set_canvas_size()` | this page |
| `blink_web_view_set_zoom_level()` | [blink-web-view-en.md](./blink-web-view-en.md) |
| `blink_web_view_get_zoom_level()` | [page-search-zoom-en.md](./page-search-zoom-en.md) |
| `blink_web_view_set_javascript_dialog_handler()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_set_file_chooser_handler()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_file_chooser_response()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_gtk_register_scheme()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_web_view_set_download_handler()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_download_get_type()` | internal / experimental |
| `blink_download_get_uri()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_download_get_destination()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_download_get_received_bytes()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_download_get_total_bytes()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_download_get_state()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_download_get_error_message()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_download_cancel()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_set_certificate_error_handler()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_set_javascript_enabled()` | [navigation-api-en.md](./navigation-api-en.md) |
| `blink_web_view_set_images_enabled()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_set_local_storage_enabled()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_set_default_font_size()` | [page-search-zoom-en.md](./page-search-zoom-en.md) |
| `blink_web_view_set_default_encoding()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_javascript_enabled()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_images_enabled()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_local_storage_enabled()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_default_font_size()` | this page |
| `blink_web_view_get_default_encoding()` | this page |
| `blink_web_view_set_font_family()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_font_family()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_set_minimum_font_size()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_minimum_font_size()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_find_in_page()` | [page-search-zoom-en.md](./page-search-zoom-en.md) |
| `blink_web_view_stop_finding()` | [page-search-zoom-en.md](./page-search-zoom-en.md) |
| `blink_web_view_get_cookies()` | this page |
| `blink_web_view_delete_all_cookies()` | this page |
| `blink_permission_request_get_type_name()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_allow()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_deny()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_get_origin()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_get_embedding_origin()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_get_type_names()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_ref()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_unref()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_permission_request_set_remember()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_web_view_get_permission_state()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_web_view_set_permission_state()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_web_view_clear_permission_states()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_get_decision_type()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_get_uri()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_get_disposition()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_is_user_gesture()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_get_initiator_origin()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_use()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_ignore()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_open_external()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_open_in_view()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_create_view()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_ref()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_navigation_decision_unref()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_web_view_set_cookie()` | this page |
| `blink_web_view_set_user_agent()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_get_user_agent()` | [settings-api-en.md](./settings-api-en.md) |
| `blink_web_view_set_auth_handler()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_auth_response()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_auth_is_retry()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_register_custom_scheme()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_web_view_register_custom_scheme_full()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_inject_user_script()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_web_view_inject_user_stylesheet()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_presentation_policy_get_type()` | internal / experimental |
| `blink_web_view_set_presentation_policy()` | this page |
| `blink_web_view_remove_all_user_scripts()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_web_view_print_to_pdf()` | this page |
| `blink_pdf_options_get_type()` | internal / experimental |
| `blink_pdf_options_new()` | this page |
| `blink_pdf_options_free()` | this page |
| `blink_pdf_options_set_landscape()` | this page |
| `blink_pdf_options_set_print_background()` | this page |
| `blink_pdf_options_set_paper_size()` | this page |
| `blink_pdf_options_set_margins()` | this page |
| `blink_pdf_options_set_page_ranges()` | this page |
| `blink_pdf_options_set_prefer_css_page_size()` | this page |
| `blink_web_view_print_to_pdf_with_options()` | this page |
| `blink_web_view_set_fullscreen_handler()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_exit_fullscreen()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_is_fullscreen()` | [ui-handlers-api-en.md](./ui-handlers-api-en.md) |
| `blink_web_view_open_devtools()` | [devtools-api-en.md](./devtools-api-en.md) |
| `blink_web_view_close_devtools()` | [devtools-api-en.md](./devtools-api-en.md) |
| `blink_web_view_get_devtools_url()` | [devtools-api-en.md](./devtools-api-en.md) |
| `blink_web_view_queue_draw()` | internal / experimental |
| `blink_web_view_set_frame_data()` | internal / experimental |
| `blink_web_view_register_message_handler()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_web_view_unregister_message_handler()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_web_view_send_message_to_page()` | [app-integration-api-en.md](./app-integration-api-en.md) |
| `blink_gtk_get_version()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_get_chromium_version()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_get_build()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_get_version_full()` | [01-overview-lifecycle-en.md](./01-overview-lifecycle-en.md) |
| `blink_gtk_set_update_check()` | [environment-variables-en.md](./environment-variables-en.md) |
| `blink_gtk_has_typesetting_feature()` | this page |
| `blink_gtk_get_profile_path()` | [signals-api-en.md](./signals-api-en.md) |
| `blink_gtk_get_profile_source()` | this page |
| `blink_gtk_get_im_module()` | [environment-variables-en.md](./environment-variables-en.md) |
| `blink_gtk_trace_mark()` | this page |
| `blink_gtk_is_sandboxed()` | [environment-variables-en.md](./environment-variables-en.md) |
| `blink_web_view_switch_render_path()` | [render-path-handoff-en.md](./render-path-handoff-en.md) |
| `blink_web_view_get_render_path()` | [render-path-handoff-en.md](./render-path-handoff-en.md) |
| `blink_web_view_export_handoff_meta()` | [render-path-handoff-en.md](./render-path-handoff-en.md) |
| `blink_web_view_import_handoff_meta()` | [render-path-handoff-en.md](./render-path-handoff-en.md) |
| `blink_handoff_meta_serialize()` | [render-path-handoff-en.md](./render-path-handoff-en.md) |
| `blink_handoff_meta_deserialize()` | [render-path-handoff-en.md](./render-path-handoff-en.md) |
| `blink_handoff_meta_free()` | [render-path-handoff-en.md](./render-path-handoff-en.md) |
| `blink_gtk_set_accessibility_enabled()` | [accessibility-api-en.md](./accessibility-api-en.md) |
| `blink_gtk_get_accessibility_enabled()` | [accessibility-api-en.md](./accessibility-api-en.md) |
| `blink_web_view_get_accessibility_enabled()` | [accessibility-api-en.md](./accessibility-api-en.md) |
| `blink_context_menu_get_menu()` | [context-menu-api-en.md](./context-menu-api-en.md) |
| `blink_context_menu_get_context()` | [context-menu-api-en.md](./context-menu-api-en.md) |
| `blink_context_menu_get_link_uri()` | [context-menu-api-en.md](./context-menu-api-en.md) |
| `blink_context_menu_get_image_uri()` | [context-menu-api-en.md](./context-menu-api-en.md) |
| `blink_context_menu_get_selected_text()` | [context-menu-api-en.md](./context-menu-api-en.md) |
| `blink_context_menu_get_position()` | [context-menu-api-en.md](./context-menu-api-en.md) |
<!-- FUNCTION-INDEX:END -->
