# BlinkGTK Accessibility API Reference

**Version**: 1.2.8-build4
**Last updated**: 2026-11-26
**Language**: English |

[日本語](./accessibility-api-ja.md)

---

## About this page

These functions let screen readers (such as Orca) read the contents of web pages.
BlinkGTK exposes the structure of the page (headings, paragraphs, links, buttons and so on) on AT-SPI.
Assistive technologies read it for speech or braille output.

**Available from 1.2.8.**

### When it is on without any call

It is on without the application doing anything when either of these holds:

- A screen reader is running (including one started after the application)
- The environment variable `BLINKGTK_A11Y=1` is set ([environment variables](./environment-variables-en.md))

It is not always on by default, because building the accessibility information has a cost on every page.

### When to use these functions

- Your application has a setting such as "Enable accessibility"
- You want the page structure on AT-SPI whether or not a screen reader is running (for example, when a tool that tests assistive technology reads it)
- You want to show in your application whether accessibility is currently on

## Example

```c
/* Can be called before or after blink_gtk_init() */
blink_gtk_set_accessibility_enabled(TRUE);

if (!blink_gtk_init(&argc, &argv))
  return 1;

/* ... create the window and the BlinkWebView ... */

/* Is it on now? (whole process) */
if (blink_gtk_get_accessibility_enabled())
  g_print("Accessibility is on\n");

/* For the page being shown */
if (blink_web_view_get_accessibility_enabled(BLINK_WEB_VIEW(view)))
  g_print("Assistive technologies can read this page\n");

/* Withdraw the application's request */
blink_gtk_set_accessibility_enabled(FALSE);
```

## Functions

### `blink_gtk_set_accessibility_enabled()`

```c
void blink_gtk_set_accessibility_enabled(gboolean enabled);
```

With `TRUE`, asks BlinkGTK to build the page structure of every `BlinkWebView` in this process and expose it on AT-SPI, even when no screen reader is running.

- Called before `blink_gtk_init()`, it is on from start-up (same effect as `BLINKGTK_A11Y=1`)
- Called after `blink_gtk_init()`, it takes effect at once on the open pages
- `FALSE` withdraws **only the request made through this function**. It stays on while `BLINKGTK_A11Y=1` is set or a screen reader is running
- Call it from the main (GTK) thread

### `blink_gtk_get_accessibility_enabled()`

```c
gboolean blink_gtk_get_accessibility_enabled(void);
```

Returns whether accessibility is on in this process now, for any reason (this function, `BLINKGTK_A11Y=1`, or a detected screen reader).

Called before `blink_gtk_init()`, it returns whether it will be on at start-up (this function was called with `TRUE`, or `BLINKGTK_A11Y=1` is set).

### `blink_web_view_get_accessibility_enabled()`

```c
gboolean blink_web_view_get_accessibility_enabled(BlinkWebView *web_view);
```

Returns whether the structure of the page shown in `web_view` is being built. It is `FALSE` before the first page is loaded.

## How assistive technologies see it

The page structure appears inside the tree of the application's window (window → page → headings, paragraphs, links, buttons). When a screen reader is running, the page also appears directly under the application.

## What we checked and what we did not

**Checked (2026-11-26, Fedora 45, at-spi2-core 2.62.1, virtual display)**

- Not called: off for both the process and the page (it is not always on)
- `TRUE` before `blink_gtk_init()`: on for both after start-up. Off with `FALSE`, on again with `TRUE`
- `TRUE` after a page has loaded: on at once
- With `TRUE`, the text of the page's heading can be read from AT-SPI even with no screen reader running
- With `BLINKGTK_A11Y=1` set, it stays on after `FALSE`

These checks run automatically before every release.

**Not checked**

- What Orca actually speaks. We checked what is exposed on AT-SPI, not Orca's speech output
- Reading ruby (`<ruby>`) and vertical-writing pages
- Calling `FALSE` after a screen reader or similar has already read the page structure. Chromium may keep the settings that assistive technology used, in which case it can stay on after `FALSE`
