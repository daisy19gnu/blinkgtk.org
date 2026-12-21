# BlinkGTK Context Menu API Reference

**Version**: 1.2.8-build4
**Last updated**: 2026-11-27
**Language**: English |

[日本語](./context-menu-api-ja.md)

---

## About this page

This page describes the menu shown when you right-click in a `BlinkWebView` (the context menu).
Without any code in the application, the standard items for the place you clicked are shown.
With the `context-menu` signal, the application can add, remove or reorder items, or replace the menu with its own.

**The signal and functions are available from 1.2.8.**

## Standard items

The items depend on where you right-click. Items that cannot be used (for example "Back" when there is no history) are shown greyed out.

| Where you right-click | Items |
|---|---|
| On a link | Copy Link Address / Back, Forward, Reload / Select All |
| On an image | Copy Image, Copy Image Address / Back, Forward, Reload / Select All |
| In an editable field | Undo, Redo / Cut, Copy, Paste, Delete / Select All |
| Anywhere else | Back, Forward, Reload / Select All ("Copy" comes first when text is selected) |

- The labels follow the language settings such as `LANG` (Japanese and English)
- The look follows the GTK theme (light or dark, colours, fonts)
- The content policy ([Settings API](./settings-api-en.md)) is respected

| Content policy | Effect on the menu |
|---|---|
| `BLINK_CONTENT_POLICY_NO_CONTEXT_MENU` | No menu is shown, and the `context-menu` signal is not emitted |
| `BLINK_CONTENT_POLICY_NO_COPY` | Cut, Copy, Copy Link Address, Copy Image and Copy Image Address are not shown |
| `BLINK_CONTENT_POLICY_NO_PASTE` | Paste is not shown |
| `BLINK_CONTENT_POLICY_NO_IMAGE_SAVE` | Copy Image and Copy Image Address are not shown |
| `BLINK_CONTENT_POLICY_NO_SELECTION` | Select All is not shown |

## Changing the menu

The `context-menu` signal is emitted just before the menu is shown.
If you change the `GMenu` returned by `blink_context_menu_get_menu()`, the changed menu is shown.

```c
static gboolean
on_context_menu (BlinkWebView *view, BlinkContextMenu *menu, gpointer user_data)
{
  /* On a link, add "Open in New Window" at the top */
  if (blink_context_menu_get_context (menu) & BLINK_CONTEXT_MENU_CONTEXT_LINK) {
    GMenu *section = g_menu_new ();
    g_menu_append (section, "Open in New Window", "win.open-link-in-new-window");
    g_menu_prepend_section (blink_context_menu_get_menu (menu), NULL,
                            G_MENU_MODEL (section));
    g_object_unref (section);
  }
  return FALSE;  /* BlinkGTK shows the menu */
}

/* After creating the BlinkWebView */
g_signal_connect (view, "context-menu", G_CALLBACK (on_context_menu), NULL);
```

- Items can use the application's own actions (`win.…` or `app.…`). The menu is shown in the window that contains the `BlinkWebView`, so actions registered on that window or the application are found
- `win.open-link-in-new-window` in the example is an action the application provides. Get the link address in the handler with `blink_context_menu_get_link_uri()`
- `menu` (`BlinkContextMenu`) is valid only inside the signal handler. Copy any value you need later while you are in the handler

### Replacing the menu with your own

If the handler returns `TRUE`, BlinkGTK does not show its menu. Use this when the application shows its own menu.

```c
static gboolean
on_context_menu (BlinkWebView *view, BlinkContextMenu *menu, gpointer user_data)
{
  int x, y;
  blink_context_menu_get_position (menu, &x, &y);
  show_my_own_menu (GTK_WIDGET (view), x, y);  /* show the application's menu at (x, y) */
  return TRUE;  /* BlinkGTK does not show its menu */
}
```

### Actions of the standard items

The standard items use the actions below. You can find items by these names when you rearrange them in a `context-menu` handler. The actions exist only inside this menu and cannot be called from outside it (for example from a toolbar button).

| Action | What it does |
|---|---|
| `blink.back` / `blink.forward` / `blink.reload` | Back, forward, reload |
| `blink.undo` / `blink.redo` | Undo and redo in an editable field |
| `blink.cut` / `blink.copy` / `blink.paste` / `blink.delete` | Cut, copy, paste, delete |
| `blink.select-all` | Select all |
| `blink.copy-link` | Copy the link address to the clipboard |
| `blink.copy-image` / `blink.copy-image-address` | Copy the image or its address to the clipboard |

## Signal

### `context-menu`

```c
gboolean (*context_menu) (BlinkWebView     *web_view,
                          BlinkContextMenu *menu,
                          gpointer          user_data);
```

Emitted just before the context menu is shown.

- Return value: `TRUE` = the application takes over (BlinkGTK does not show its menu). `FALSE` = BlinkGTK shows the (possibly changed) menu
- With several handlers, emission stops at the first one that returns `TRUE`
- Not emitted when `BLINK_CONTENT_POLICY_NO_CONTEXT_MENU` is set

## Functions

### `blink_context_menu_get_menu()`

```c
GMenu *blink_context_menu_get_menu (BlinkContextMenu *menu);
```

Returns the menu that will be shown. The standard items are in sections, one per group between separators. BlinkGTK owns the returned menu; do not free it.

### `blink_context_menu_get_context()`

```c
BlinkContextMenuContext blink_context_menu_get_context (BlinkContextMenu *menu);
```

Returns where the right-click happened, as a combination of these flags.

| Flag | Meaning |
|---|---|
| `BLINK_CONTEXT_MENU_CONTEXT_DOCUMENT` | Always set |
| `BLINK_CONTEXT_MENU_CONTEXT_LINK` | On a link |
| `BLINK_CONTEXT_MENU_CONTEXT_IMAGE` | On an image |
| `BLINK_CONTEXT_MENU_CONTEXT_EDITABLE` | In an editable field |
| `BLINK_CONTEXT_MENU_CONTEXT_SELECTION` | Text is selected |

### `blink_context_menu_get_link_uri()`

```c
const char *blink_context_menu_get_link_uri (BlinkContextMenu *menu);
```

Returns the address of the link, or `NULL` when not on a link.

### `blink_context_menu_get_image_uri()`

```c
const char *blink_context_menu_get_image_uri (BlinkContextMenu *menu);
```

Returns the address of the image, or `NULL` when not on an image.

### `blink_context_menu_get_selected_text()`

```c
const char *blink_context_menu_get_selected_text (BlinkContextMenu *menu);
```

Returns the selected text (UTF-8), or `NULL` when nothing is selected.

### `blink_context_menu_get_position()`

```c
void blink_context_menu_get_position (BlinkContextMenu *menu, int *x, int *y);
```

Gets where the right-click happened, in the coordinates of the `BlinkWebView`. Pass `NULL` for a value you do not need.

## Moving from WebKitGTK

| WebKitGTK | BlinkGTK |
|---|---|
| `WebKitWebView::context-menu` signal | `BlinkWebView::context-menu` signal (returning `TRUE` stops the default menu, the same as WebKitGTK) |
| `WebKitContextMenu` and `WebKitContextMenuItem` | `GMenu` (standard GTK). Items are given as actions |
| `WebKitHitTestResult` (link, image, editable field) | `blink_context_menu_get_context()`, `get_link_uri()`, `get_image_uri()` |
| The standard behaviour of `WebKitContextMenuAction` | Actions such as `blink.copy` (table above) |

## Related pages

- [Signals API](./signals-api-en.md) — other signals
- [Settings API](./settings-api-en.md) — content policy
- [C API reference](./c-api-reference-en.md) — list of all APIs
