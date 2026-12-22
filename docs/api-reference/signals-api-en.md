# BlinkGTK GObject Signals API Reference

**Version**: 1.2.8-build4
**Last updated**: 2026-07-30
**Language**: English |

[日本語](./signals-api-ja.md)

---

## About this page
Reference for the **eight GObject signals** emitted by BlinkWebView: load
state, URL and title changes, new-window requests, messages from page JS,
and permission requests.

This page is written from measurements of the actual engine implementation.
The overall wiring status was checked as of 1.2.0-build2 (2026-08-04); rows added or changed later carry their own version notes.

> **Major correction from earlier editions (before 2026-07-30)**: previous
> editions showed `title-changed` / `uri-changed` callbacks with a string
> argument. **Neither signal has any extra argument.** Code written against
> the old signatures receives `user_data` in the string-argument position —
> a recipe for crashes and memory corruption. The signatures on this page
> match the implementation.

### Signal list (as implemented)

| Signal | Extra arguments | When it fires | Use |
|-----------|-----------|--------------|------|
| `load-changed` | BlinkLoadEvent | Load state changes (see the table below) | Progress display, UI updates |
| `load-failed` | error_code (int), failing_uri (**in this order**) | Only non-committed failures (see below) | Error handling |
| `title-changed` | **none** — read the value with `get_title()` | Title changes | Window title updates |
| `uri-changed` | **none** — read the value with `get_uri()` | URL changes | Address bar updates |
| `new-window-requested` | url | `window.open()` / `target="_blank"` | **Notification** of new-window requests (control them with `decide-navigation`, below) |
| `decide-navigation` | BlinkNavigationDecision* → gboolean | Page-initiated navigations and new windows | **The application decides** where they open (v1.2.3-build2 and later, below) |
| `message-received` | name, data (**two arguments**) | `postMessage` from page JS | JS-to-C bridge ([App Integration API](./app-integration-api-en.md)) |
| `permission-request` | BlinkPermissionRequest* | Page requests a permission | Allow/deny geolocation, notifications, … (default deny; answer inside the handler, or take a reference and answer later, from 1.2.3-build2) |
| `render-path-changed` | path_id, result, gate_ms, seq (**4 arguments**) | Render-path swap completed | Result of `switch_render_path()` (v1.2.0-build9+) |
| `context-menu` | BlinkContextMenu* → gboolean | Just before the context menu is shown | Add items or replace the menu (1.2.8+, [Context Menu API](./context-menu-api-en.md)) |

The property notifications `notify::uri` / `notify::title` /
`notify::is-loading` / `notify::estimated-load-progress` (v1.2.8 and later) also work (when migrating from WebKitGTK, reusing
`notify::uri` / `notify::title` unchanged is the easiest path).

### Three facts to know first
1. **All engine-originated signals arrive on the GTK main thread** (the
   Chromium UI thread is the GTK main loop). You may call GTK APIs from
   handlers. However, the signals that `load_uri()` fires synchronously (see
   below) run on whatever thread called the API — so **call BlinkGTK APIs
   from the main thread**.
2. **`title-changed` / `uri-changed` carry no arguments.** Read the values
   inside the handler with `blink_web_view_get_title()` /
   `blink_web_view_get_uri()`.
3. **Strings returned by getters live in an internal static buffer** and are
   overwritten by the next call to the same getter. `g_strdup()` them if you
   keep them.

### Basic form
```c
static void on_title_changed(BlinkWebView *view, gpointer user_data) {
    GtkWindow *win = GTK_WINDOW(user_data);
    const char *title = blink_web_view_get_title(view);   /* getter, not an argument */
    gtk_window_set_title(win, title ? title : "BlinkGTK");
}

static void on_uri_changed(BlinkWebView *view, gpointer user_data) {
    GtkEditable *entry = GTK_EDITABLE(user_data);
    const char *uri = blink_web_view_get_uri(view);
    gtk_editable_set_text(entry, uri ? uri : "");
}

g_signal_connect(view, "title-changed", G_CALLBACK(on_title_changed), win);
g_signal_connect(view, "uri-changed", G_CALLBACK(on_uri_changed), entry);
```

---

## load-changed
### Signature
```c
void user_function(BlinkWebView* web_view,
                   BlinkLoadEvent load_event,
                   gpointer user_data);
```

### BlinkLoadEvent values (explicit — note the order)
```c
typedef enum {
    BLINK_LOAD_STARTED    = 0,
    BLINK_LOAD_COMMITTED  = 1,
    BLINK_LOAD_FINISHED   = 2,
    BLINK_LOAD_REDIRECTED = 3   /* reserved — not emitted by the current runtime */
} BlinkLoadEvent;
```

- **`BLINK_LOAD_REDIRECTED` is never emitted today** (reserved for the
  future). Redirect tracking is not available
- The value order differs from past editions. **Always compare by constant
  name** (hard-coded numbers like `if (ev == 3)` will break)

### What each value actually means

| Value | Actual firing condition |
|---|---|
| `STARTED` | Fires synchronously **when you call `blink_web_view_load_uri()` / `load_html()`** — and at no other time. Link clicks, `location.href`, `go_back()`/`go_forward()`/`reload()` and page-initiated navigations do **not** fire it (the biggest incompatibility with WebKitGTK) |
| `COMMITTED` | On navigation commit — **with no frame filtering**: iframes, pushState and fragment moves (same-document) all fire it. Not usable as "we entered a new page" |
| `FINISHED` | **Main-frame onload completion.** Not fired for iframes, for pushState/fragment moves, or when back/forward restores from the back-forward cache |

### Firing patterns by operation (measured)

| Operation | STARTED | COMMITTED | FINISHED | uri-changed |
|---|---|---|---|---|
| `load_uri()` (normal navigation) | ○ | ○ | ○ | ○ (sometimes twice, see below) |
| `load_html()` | ○ | ○ | ○ | — |
| Link click / `location.href` | — | ○ | ○ | ○ |
| pushState / fragment (`#foo`) | — | ○ | — | ○ |
| `go_back()` / `go_forward()` (normal) | — | ○ | ○ | ○ |
| Same, restored from BFCache | — | ○ | — | ○ |
| `reload()` | — | ○ | ○ | — (URL unchanged) |
| iframe load / navigation | — | ○ (per iframe) | — | — |

### What is guaranteed at FINISHED
Right before FINISHED, the engine has finished applying injected stylesheets
([App Integration API](./app-integration-api-en.md)) and the JS message
bridge (`window.blinkgtk`). **Calling `execute_javascript()` from a FINISHED
handler can already use the bridge.**

FINISHED means onload, though — not that dynamically-built content has
finished appearing (a paint-complete notification is not yet provided).

### Stopping a loading spinner correctly
**From 1.2.5, switch it on `notify::is-loading`.** It is notified each time loading starts and
ends, and `blink_web_view_is_loading()` has changed by then. It also arrives for operations
without `STARTED` (back, reload), for responses that do not emit `FINISHED` (HTTP 204 and 205,
opened with `load_uri()` or from a link), and for navigations that turn into downloads (checked in 1.2.8).
Up to 1.2.4 no `FALSE` notification arrived when loading ended.

If you switch it only on `load-changed`, stopping only on `FINISHED` can leave the spinner running forever:

- Non-committed failures (cancellations etc.) → also stop on `load-failed`
- Navigations that turn into downloads, and HTTP 204/205 responses, never reach `FINISHED`.
  They deliver `load-failed` with -3 (aborted) instead (checked in 1.2.8, both with `load_uri()` and
  from a link, and for downloads with or without a download handler). Earlier versions of this page
  described downloads as silent. If you need to support older versions, add a timeout backed by
  `blink_web_view_is_loading()` as a safety net

---

## load-failed
### Signature
```c
void user_function(BlinkWebView* web_view,
                   int error_code,
                   const char* failing_uri,
                   gpointer user_data);
```

**The arguments come in (error_code, failing_uri) order.** A callback in the
reverse order reads a pointer as an integer.

### When it fires (important — counterintuitive)
The only condition is "**a navigation that ended without committing, with a
net error**". Consequences:

| Case | load-failed | What actually happens |
|---|---|---|
| Cancelled by the user or by a newer navigation | **○ (most frequent)** | `error_code = -3` (ERR_ABORTED). **Fires during perfectly normal use** — an unconditional error dialog will spam the user |
| DNS failure / connection refused (e.g. -105, -102) | **— (usually)** | Chromium **commits an error page**, so you get COMMITTED + FINISHED and the built-in error page is shown |
| HTTP 404 / 500 | — | Normal commit (not a net error). COMMITTED + FINISHED |
| Subresource failures (images, CSS, fetch) | — | Not navigations |
| Aborted iframe navigation | ○ | `failing_uri` is the **iframe's URL** — guard by comparing against the main page URL |
| Turned into a download | ○ | `error_code = -3`; no `FINISHED`. Same with or without a download handler (checked in 1.2.8) |
| HTTP 204 / 205 | ○ | `error_code = -3`; no `FINISHED`. Same with `load_uri()` and from a link (204 with `load_uri()` checked in 1.2.5; the rest in 1.2.8) |

### The real type of error_code
Values are raw negative **Chromium net error codes** (-3, -105, …). The
header's `BlinkLoadError` enum (`BLINK_LOAD_ERROR_NETWORK` etc.) is unused
by the current runtime — **treat the argument as an int in C**.

| Value | Constant (reference) | Meaning |
|---|---|---|
| -3 | `net::ERR_ABORTED` | Aborted (most frequent; occurs in normal use) |
| -7 | `net::ERR_TIMED_OUT` | Timeout |
| -105 | `net::ERR_NAME_NOT_RESOLVED` | DNS failure (usually commits an error page instead of firing load-failed) |

Full list: [Chromium net_error_list.h](https://source.chromium.org/chromium/chromium/src/+/main:net/base/net_error_list.h).

### Implementation pattern
```c
static void on_load_failed(BlinkWebView *view, int error_code,
                           const char *failing_uri, gpointer user_data) {
    if (error_code == -3)   /* ERR_ABORTED: byproduct of normal use; ignore */
        return;
    const char *current = blink_web_view_get_uri(view);
    if (current && failing_uri && strcmp(current, failing_uri) != 0)
        return;             /* failure of something other than the shown page */
    g_message("load failed: %d %s", error_code, failing_uri);
}
```

---

## uri-changed / title-changed
### Signature (no extra arguments for either)
```c
void user_function(BlinkWebView* web_view, gpointer user_data);
```

Read the values inside the handler with `blink_web_view_get_uri()` /
`blink_web_view_get_title()`.

### uri-changed behavior details

| Aspect | Behavior |
|---|---|
| Firing points | ① synchronously inside `load_uri()`, ② on navigation commit. Not fired mid-redirect |
| **Can fire twice for one navigation** | ① records the string you passed, ② compares against the normalized URL, so differences like `"http://example.com"` vs `"http://example.com/"` produce two emissions. Deduplicate on your side if you maintain your own history |
| `get_uri()` at point ① | Returns the **not-yet-committed URL**. If the navigation then fails, that value was never actually shown |
| Rollback on abort | None. The failed URL lingers in your address bar; re-read `get_uri()` from `load-failed` to restore it |
| `load_html()` | Does not fire it |

### title-changed behavior details

| Aspect | Behavior |
|---|---|
| Firing condition | When the page sets `<title>` or changes `document.title` (main frame only) |
| Pages without `<title>` | **No emission** (silence — not an empty string) |
| History back/forward | If the history entry already carries the same title, **it may not fire**. For tab UIs, also listen to `notify::title` |
| Value shaping | Leading/trailing whitespace is already trimmed |
| `get_title()` return | **Never empty** — for untitled pages it returns a prettified URL. Code that detects "no title" via empty string won't work |

---

## new-window-requested
### Signature
```c
void user_function(BlinkWebView* web_view,
                   const char* url,
                   gpointer user_data);
```

### This is a notification — control it with decide-navigation
It tells you that `window.open()` or `<a target="_blank">` happened; **this
signal cannot block it or open it elsewhere** (no return value). To control it,
use [`decide-navigation`](#decide-navigation-v123-build2-and-later) 
(v1.2.3-build2 and later). When a `decide-navigation` handler decides, this signal is not emitted. The current engine
is single-window: **by the time the signal fires it has already started
navigating this same WebView to the target URL.**

- **Do not call `load_uri(url)` from the handler** — the engine has already
  started the same navigation; you would double-navigate. Use this signal
  for logging or for showing your own "open in new tab?" UI
- If you must divert to a different URL, defer with `g_idle_add()` (for
  `target="_blank"`-style requests the engine's own navigation wins over a
  synchronous call)
- Whether it was a popup, requested size, and user-gesture information are
  not currently passed
- **Some "open in new tab" paths (e.g. middle click) never fire this signal
  at all** (they open in the same view)
- What page JS sees from `window.open()`: normally a window that is
  immediately `closed === true`; with `noopener`, `null`. Connecting a
  handler changes none of this

---

## decide-navigation (v1.2.3-build2 and later)

The application decides where page-initiated navigations and new windows open:
open external links in a book with the system browser, open `target="_blank"` in
another view, or stop navigation to an unexpected site.

```c
static gboolean on_decide(BlinkWebView *view, BlinkNavigationDecision *d, gpointer user_data) {
    const char *uri = blink_navigation_decision_get_uri(d);
    if (blink_navigation_decision_get_decision_type(d) == BLINK_NAVIGATION_DECISION_NEW_WINDOW) {
        GtkWidget *nv = blink_navigation_decision_create_view(d);  /* keeps the opener */
        GtkWidget *win = gtk_window_new();
        gtk_window_set_child(GTK_WINDOW(win), nv);
        gtk_window_present(GTK_WINDOW(win));
        return TRUE;
    }
    if (!g_str_has_prefix(uri, "https://example.org/")) {
        blink_navigation_decision_open_external(d);  /* outside the book: system browser */
        return TRUE;
    }
    return FALSE;  /* keep the default */
}
g_signal_connect(view, "decide-navigation", G_CALLBACK(on_decide), NULL);
```

### What is reported

- Navigations **started by the page** in the main frame: links, form submissions, script
  navigations (`blink_navigation_decision_get_decision_type()` returns
  `BLINK_NAVIGATION_DECISION_NAVIGATION`)
- New windows: `window.open()`, `target="_blank"` and similar (`BLINK_NAVIGATION_DECISION_NEW_WINDOW`)
- **Not reported**: navigations started by the application with `blink_web_view_load_uri()`,
  subframe (iframe) navigations, and redirects

### Answers (exactly one, once)

| Function | What happens |
|---|---|
| `blink_navigation_decision_use()` | Open in the current view (same as the default) |
| `blink_navigation_decision_ignore()` | Do not open it |
| `blink_navigation_decision_open_external()` | Open with the desktop's default handler (such as the system browser); the view stays. Only `http`, `https` and `mailto`; anything else is only stopped |
| `blink_navigation_decision_open_in_view(d, other)` | Load the URI in another view prepared by the application. For a new window, the page's `window.open()` result becomes a closed window and `window.opener` is not set |
| `blink_navigation_decision_create_view(d)` | New windows only. Returns a new view that takes over the page created for the new window. The `window.open()` result and `window.opener` stay connected. Uses the same profile |

- **Answering later**: take a reference with `blink_navigation_decision_ref()`, return `TRUE`,
  and call `blink_navigation_decision_unref()` after answering. A navigation in the same view
  waits until the answer
- **No handler, or `FALSE`**: the default. Navigations in the same view proceed; a new window
  opens in the current view and emits `new-window-requested` (as up to v1.2.3-build1)
- **`TRUE` returned and the decision dropped without an answer**: navigations in the same view
  proceed; a new window is not opened

### Information

- `blink_navigation_decision_get_uri()`: the destination
- `blink_navigation_decision_get_disposition()`: how the page asked to open it (current view /
  new tab / popup / new window)
- `blink_navigation_decision_is_user_gesture()`: whether a user action started it
- `blink_navigation_decision_get_initiator_origin()`: origin of the page that started it, or `NULL`

### What has been verified

An automated test verifies the following (software path).

- With no handler, the behaviour is the same as up to v1.2.3-build1
- `ignore` stops both a new window and a link in the same view
- `create_view` creates a new view, and `window.opener.postMessage()` from the opened page
  arrives. The new view shows the content (checked on the pixels GTK draws)
- `open_external` answered later (after 500 ms) hands the URI to the default handler and the
  view does not move

The same test also runs on the EGL path (`BLINKGTK_GPU_MODE=egl`, checked with 1.2.8). The view from
`create_view` gets its own drawing surface, and the opened page's image is placed on it. On this path
the page is drawn outside GTK, so the check reads the engine's log instead of the pixels GTK draws.

---

## message-received
Receives `window.blinkgtk.postMessage()` from page JS. **Two arguments:
(name, data)** — channel name and Base64 data. Full semantics (encodings,
multi-subscriber behavior, relation to the C-API handler) are documented in
the [App Integration API](./app-integration-api-en.md).

---

## Permission requests (permission-request)
Receives permission requests such as geolocation and notifications.

```c
static gboolean on_permission(BlinkWebView *view,
                              BlinkPermissionRequest *req,
                              gpointer user_data) {
    const char *kind = blink_permission_request_get_type_name(req);
    if (g_strcmp0(kind, "notifications") == 0)
        blink_permission_request_allow(req);   /* allow notifications only */
    else
        blink_permission_request_deny(req);
    return TRUE;   /* handled */
}

g_signal_connect(view, "permission-request", G_CALLBACK(on_permission), NULL);
```

### Semantics
- The handler answers with **exactly one** of `blink_permission_request_allow()` or `blink_permission_request_deny()`. Later calls have no effect
- **To answer right away**: call allow / deny inside the handler and return `TRUE`. The `BlinkPermissionRequest` becomes invalid when the handler returns
- **To answer later (1.2.3-build2 and later)**: take a reference with `blink_permission_request_ref()` and return `TRUE`; get the reader's answer (for example from a dialog), call allow / deny, then `blink_permission_request_unref()`. An undecided request is denied when the last reference is dropped, when its view is destroyed, or when the main frame navigates to another page
- Returning `TRUE` without a reference and without answering counts as denial (as up to 1.2.3-build1)
- If no handler returns `TRUE`, the request is denied (deny-by-default)
- **You can see who is asking (1.2.3-build2 and later)**: `blink_permission_request_get_origin()` returns the origin of the requesting frame (such as `"https://example.org"`), and `blink_permission_request_get_embedding_origin()` the origin of the top-level page. When several kinds are requested at once, `blink_permission_request_get_type_names()` returns all of them (`get_type_name()` returns only the first)
- **Answers can be remembered (1.2.3-build2 and later)**: call `blink_permission_request_set_remember(req, TRUE)` before allow / deny, and the answer is remembered for that kind, requesting origin and top-level origin; later requests get the same answer without the signal. `navigator.permissions.query()` also reports remembered answers. They are written to the view's profile directory (`BlinkGTK Permissions.json`) and survive a restart, including for the default, unnamed profile. Off-the-record profiles keep them in memory only
- Remembered answers can be read, set and cleared with `blink_web_view_get_permission_state()` / `blink_web_view_set_permission_state()` / `blink_web_view_clear_permission_states()`
- `blink_permission_request_get_type_name()` returns the kind: one of the 38 names listed below, or `"unknown"`. **Do not allow everything without looking at the kind.**
- This signal is C-only for now (the argument is a raw pointer, so language bindings cannot use it)

```c
/* Answering later (1.2.3-build2 and later) */
static void on_answer(gboolean allow, gpointer data) {
    BlinkPermissionRequest *req = data;
    blink_permission_request_set_remember(req, TRUE);   /* do not ask again */
    if (allow) blink_permission_request_allow(req);
    else       blink_permission_request_deny(req);
    blink_permission_request_unref(req);
}

static gboolean on_permission(BlinkWebView *view, BlinkPermissionRequest *req,
                              gpointer user_data) {
    if (g_strcmp0(blink_permission_request_get_type_name(req), "screen-wake-lock") != 0) {
        blink_permission_request_deny(req);
        return TRUE;
    }
    blink_permission_request_ref(req);
    ask_reader(blink_permission_request_get_origin(req), on_answer, req);  /* show a dialog */
    return TRUE;
}
```

#### List of request kinds (v1.2.2-build6 and later)

What a reading application actually uses:

| Name | What it asks for |
|---|---|
| `"screen-wake-lock"` | Keep the screen on while reading |
| `"system-wake-lock"` | Keep the device from suspending |
| `"local-fonts"` | Read the list of fonts installed on the device |
| `"persistent-storage"` | Keep bookmarks and annotations from being evicted |
| `"automatic-fullscreen"` | Enter fullscreen without a user gesture |
| `"pointer-lock"` / `"keyboard-lock"` | Take over page-turning input |
| `"storage-access"` | Read another origin's storage (up to 1.2.7 there was also `"top-level-storage-access"`; Chromium 159 removed that kind, so it is no longer listed from 1.2.8) |

Network:

| Name | What it asks for |
|---|---|
| `"local-network-access"` | Connect to a local or loopback address |
| `"local-network"` | Connect to a local address |
| `"loopback-network"` | Connect to loopback (127.0.0.1 and so on) |
| `"background-fetch"` | Start a transfer that outlives the page |
| `"background-sync"` / `"periodic-background-sync"` | Sync later / periodically |
| `"payment-handler"` | Handle payments |

Input and devices:

| Name | What it asks for |
|---|---|
| `"geolocation"` / `"geolocation-approximate"` | Location / coarse location |
| `"notifications"` | Show notifications |
| `"audio-capture"` / `"video-capture"` | Microphone / camera |
| `"camera-pan-tilt-zoom"` | Move and zoom the camera |
| `"display-capture"` | Capture the screen |
| `"captured-surface-control"` | Control the captured surface |
| `"speaker-selection"` | Choose the output speaker |
| `"midi"` | MIDI devices |
| `"sensors"` | Accelerometer, orientation and similar sensors |
| `"nfc"` | NFC |
| `"smart-card"` | Smart cards |
| `"web-printing"` | Printing |
| `"clipboard"` | Read and write the clipboard |
| `"idle-detection"` | Know whether the user stepped away |
| `"window-management"` | Screen layout and window placement |
| `"vr"` / `"ar"` / `"hand-tracking"` | WebXR |
| `"protected-media-identifier"` | Identifier for protected playback |
| `"web-app-installation"` | Install as an application |

**`"unknown"` is returned only when Chromium gained a kind that BlinkGTK has
not caught up with yet.** An automated test run before each release detects that state.

#### Camera and microphone (v1.2.3-build2 and later)

When a page calls `getUserMedia({audio: true, video: true})`, `permission-request` is emitted
once and `blink_permission_request_get_type_names()` returns both `"audio-capture"` and
`"video-capture"`. Allowing it makes the tracks usable; denying it gives the page a
`NotAllowedError`. A remembered decision is applied without emitting the signal.

- The device used is the one whose ID the page asked for, or otherwise the first device found
- Up to v1.2.3-build1 this path did not exist and the page always got `NotSupportedError`
- When no camera or microphone exists, `permission-request` is not emitted and the page gets
  `NotFoundError` (checked in 1.2.8 with the camera and sound devices hidden from the process)
- The rest was checked with fake devices (`--use-fake-device-for-media-stream`), not with real
  cameras and microphones

### Separate profile and cache per view (v1.2.2-build6 and later)

Views created with `blink_web_view_new()` **share one profile and cache within a
process**. Opening the same URL in several views serves all but the first from
that shared cache, so the server sees a single request.

Use `blink_web_view_new_with_profile()` to separate them.

```c
GtkWidget *a = blink_web_view_new_with_profile("tab1");
GtkWidget *b = blink_web_view_new_with_profile("tab2");
```

- The same name means the same profile; different names are separate
- Storage lives under `profiles/<name>` inside the process profile directory
- Names may contain **letters, digits, `-` and `_` only**; anything else returns `NULL`
- Separated: HTTP cache, cookies, localStorage, IndexedDB
- **Not separated**: the renderer process pool and anything else the process shares
- The directory is created on first use and **kept** after `blink_gtk_shutdown()`.
  Use a fresh name, or remove the directory, when a run must start cold
- What `blink_gtk_get_profile_path()` reports does **not** change
- **The HTTP cache lives inside that profile** (`profiles/<name>/Cache`).
  Views from `blink_web_view_new()` keep an in-memory cache
- **The cache survives `blink_gtk_shutdown()`.** The next run starts warm.
  Remove the profile directory first when a run must start cold

---

### API
```c
const char* blink_permission_request_get_type_name(BlinkPermissionRequest* request);
void        blink_permission_request_allow(BlinkPermissionRequest* request);
void        blink_permission_request_deny(BlinkPermissionRequest* request);
```

---

## render-path-changed (v1.2.0-build9+)
Completion notification for a live render-path switch (BlinkShift) requested
with `blink_web_view_switch_render_path()`. The switch is asynchronous; this
signal is the authoritative result (the function's return value only says
whether the request was accepted).

```c
static void on_render_path_changed(BlinkWebView *view,
                                   const char *path_id,   /* "P1" / "P2" */
                                   const char *result,    /* see table */
                                   int gate_ms,           /* time taken, ms */
                                   int seq,               /* this swap's number */
                                   gpointer user_data) {
    g_print("render path -> %s (%s, %d ms, seq=%d)\n",
            path_id, result, gate_ms, seq);
}

g_signal_connect(view, "render-path-changed",
                 G_CALLBACK(on_render_path_changed), NULL);
int seq = blink_web_view_switch_render_path(view, "P2");
if (seq == 0)
    g_warning("switch request was not accepted");
/* seq is assigned synchronously when the request is accepted, and the
 * completion signal carries the same number — so records taken before and
 * after a swap can be keyed to the exact swap they describe. Matching by
 * time proximity is unreliable when swaps run back to back. */
```

### Meaning of result

| Value | Meaning | What your app should do |
|---|---|---|
| `"ok"` | The new path renders stably | Success. `get_render_path()` now returns the new path |
| `"rollback"` | The new path failed the render gate; **the previous path was restored** | The screen is intact. The switch did not take effect |
| `"fail"` | The previous path could not be restored either | Treat as an error |

### Notes
- A request is accepted only after the first frame has been delivered, and
  only for supported path ids ("P1" / "P2"). On acceptance the function
  returns this swap's sequence number (>= 1); if rejected it returns 0 and
  no signal is emitted
- `gate_ms` measures from the request to the completion of the resume gate
  (render verification). Measured values are a few hundred ms — this feature
  exists to replace the 2-3 second process-restart approach
- The current path is available via `blink_web_view_get_render_path()`
  (updated only when result is `"ok"`)

---

## Emission order
Guaranteed by the implementation:

- Inside `load_uri()`: **uri-changed → load-changed(STARTED)** (synchronous,
  in this order)
- On commit: **load-changed(COMMITTED) → notify::uri → uri-changed**
- At onload: injected CSS / JS bridge applied → **load-changed(FINISHED)** →
  `notify::is-loading`

Not guaranteed:

- **The order of title-changed relative to load-changed is undefined.**
  title-changed after FINISHED is perfectly normal (including dynamic title
  changes)

---

## Lifecycle and threading
- Engine-originated signals all arrive on the GTK main thread; handlers may
  call GTK APIs directly
- **Call BlinkGTK APIs from the main thread.** Signals fired synchronously
  by `load_uri()` etc. run on the calling thread (there is no thread check)
- Signals can still arrive while `blink_gtk_shutdown()` is in progress; at
  that point `get_uri()` / `get_title()` **return NULL**, so handlers must
  tolerate NULL (all examples on this page do)
- Getter strings live in a static buffer; `g_strdup()` anything you keep
- The GPU-mode `BlinkWebViewEgl` widget currently emits none of these
  signals (standard `BlinkWebView` only)

---

## Practical pattern: updating browser UI
```c
#include <blink_gtk/blink_gtk.h>
#include <gtk/gtk.h>
#include <string.h>

typedef struct {
    GtkWidget *window;
    GtkWidget *url_entry;
    GtkWidget *spinner;
    guint      spinner_timeout;
} BrowserUI;

static gboolean stop_spinner_fallback(gpointer data) {
    BrowserUI *ui = data;
    gtk_widget_set_visible(ui->spinner, FALSE);
    ui->spinner_timeout = 0;
    return G_SOURCE_REMOVE;
}

static void on_load_changed(BlinkWebView *view, BlinkLoadEvent ev,
                            gpointer user_data) {
    BrowserUI *ui = user_data;
    if (ev == BLINK_LOAD_STARTED) {
        gtk_widget_set_visible(ui->spinner, TRUE);
        /* safety net in case no end notification arrives */
        if (ui->spinner_timeout)
            g_source_remove(ui->spinner_timeout);
        ui->spinner_timeout =
            g_timeout_add_seconds(30, stop_spinner_fallback, ui);
    } else if (ev == BLINK_LOAD_FINISHED) {
        gtk_widget_set_visible(ui->spinner, FALSE);
        if (ui->spinner_timeout) {
            g_source_remove(ui->spinner_timeout);
            ui->spinner_timeout = 0;
        }
    }
}

static void on_load_failed(BlinkWebView *view, int error_code,
                           const char *failing_uri, gpointer user_data) {
    BrowserUI *ui = user_data;
    gtk_widget_set_visible(ui->spinner, FALSE);
    if (error_code == -3)
        return;   /* ERR_ABORTED: byproduct of normal use */
    g_message("load failed: %d %s", error_code,
              failing_uri ? failing_uri : "");
}

static void on_uri_changed(BlinkWebView *view, gpointer user_data) {
    BrowserUI *ui = user_data;
    const char *uri = blink_web_view_get_uri(view);
    gtk_editable_set_text(GTK_EDITABLE(ui->url_entry), uri ? uri : "");
}

static void on_title_changed(BlinkWebView *view, gpointer user_data) {
    BrowserUI *ui = user_data;
    const char *title = blink_web_view_get_title(view);
    char *t = g_strdup_printf("%s - MyBrowser",
                              (title && *title) ? title : "(untitled)");
    gtk_window_set_title(GTK_WINDOW(ui->window), t);
    g_free(t);
}

static void setup_signals(BlinkWebView *view, BrowserUI *ui) {
    g_signal_connect(view, "load-changed", G_CALLBACK(on_load_changed), ui);
    g_signal_connect(view, "load-failed", G_CALLBACK(on_load_failed), ui);
    g_signal_connect(view, "uri-changed", G_CALLBACK(on_uri_changed), ui);
    g_signal_connect(view, "title-changed", G_CALLBACK(on_title_changed), ui);
}
```

---

## Migrating from WebKitGTK

| WebKitGTK | BlinkGTK | Notes |
|---|---|---|
| `load-changed` (STARTED) | `load-changed` (STARTED) | **Incompatible**: BlinkGTK's STARTED only fires when you call `load_uri()`/`load_html()` — never for link clicks. Don't key your spinner start on STARTED alone |
| `load-changed` (REDIRECTED) | — | Never fires in BlinkGTK |
| `load-changed` (COMMITTED / FINISHED) | Same names | COMMITTED additionally fires for iframes / same-document navigations |
| `load-failed` | `load-failed` | Different arguments (int + uri instead of GError; error_code comes first). Narrower firing conditions (see the table on this page) |
| `notify::title` / `notify::uri` | **Work as-is** | The easiest migration path. The dedicated signals (title-changed / uri-changed) carry no arguments — that's the only trap |
| `create` (new window) | `decide-navigation` + `blink_navigation_decision_create_view()` | v1.2.3-build2 and later: returns a new view and keeps `window.opener`. Earlier versions only notify (`new-window-requested`) |
| `decide-policy` (NAVIGATION_ACTION / NEW_WINDOW_ACTION) | `decide-navigation` | v1.2.3-build2 and later. Answers: use / ignore / open_external / open_in_view / create_view |
| `permission-request` | `permission-request` | Answer inside the handler, or take a reference with `blink_permission_request_ref()` and answer later (from 1.2.3-build2; usable like WebKitGTK's deferred answer) |

---

## Known limitations

| Item | Status |
|---|---|
| Redirect detection | Not possible (`BLINK_LOAD_REDIRECTED` is reserved) |
| Detecting page-initiated navigation start | Not possible (STARTED fires only on API calls) |
| Controlling new-window requests | Possible since v1.2.3-build2 with `decide-navigation`. Not possible before that (notification only; always opens in the same view) |
| load-failed for committed failures (DNS etc.) | Does not fire (the built-in error page is shown instead) |
| Paint-complete notification | Not provided (FINISHED means onload) |
| permission-request from language bindings | Not possible (raw-pointer argument) |

## Related
- JS↔C messaging, injection, custom schemes: [App Integration API](./app-integration-api-en.md)
- Dialogs, file chooser, certificate errors: [UI Handlers API](./ui-handlers-api-en.md)
- Navigation operations (`go_back` etc.): [Navigation API](./navigation-api-en.md)

## Changelog

| Version | Changes |
|---|---|
| v1.2.8 (2026-12-22) | Rewritten from measurements. A navigation that turns into a download does not stay silent: `load-failed` delivers -3. The same holds for HTTP 205 and for 204 from a link. `notify::is-loading` arrives in these cases too. The view from `create_view` shows content on the EGL path as well |
| v1.1.0 (2026-07-30) | Complete revision based on measured engine behavior. **Corrected the title-changed / uri-changed signatures (no arguments — the old signatures caused crashes)**. Documented that BLINK_LOAD_REDIRECTED never fires, that STARTED fires only on API calls, the real load-failed conditions (non-committed failures only / -3 most frequent), the per-operation firing table, emission ordering, the silent cases (downloads, 204) with spinner countermeasures, and that new-window-requested is notification-only |
| v1.1.0 (before 2026-07-29) | Older editions |
