// Copyright 2026 BlinkGTK Project
// SPDX-License-Identifier: BSD-3-Clause
//
// Type definitions for window.blinkgtk, the object BlinkGTK provides to page
// JavaScript for messaging with the native (C) application.
// Checked against BlinkGTK 1.2.8.
//
// Usage: add this file to your TypeScript project (for example with
// "files" or "include" in tsconfig.json, or `/// <reference path="blinkgtk.d.ts" />`).
//
// window.blinkgtk exists only inside a BlinkGTK view. In an ordinary browser it
// is undefined, so check for it before use if the page also runs elsewhere.

export {};

/** Data accepted by {@link BlinkGtkBridge.postMessage}. */
export type BlinkGtkMessageData =
  | string
  | ArrayBuffer
  | null
  | undefined
  | number
  | boolean
  | object;

/** Receives a message sent from C with blink_web_view_send_message_to_page(). */
export type BlinkGtkMessageHandler = (data: string) => void;

export interface BlinkGtkBridge {
  /**
   * Sends a message to the native application. It arrives at the callback
   * registered with blink_web_view_register_message_handler() for `name`.
   *
   * - `name` must not be empty and must not contain `:`.
   * - A string is sent as UTF-8. An ArrayBuffer is sent as its bytes.
   *   null and undefined are sent as empty data.
   * - Other values are sent as JSON. In BlinkGTK 1.2.8 and earlier a value
   *   whose JSON contains characters outside Latin-1 (Japanese, for example)
   *   throws InvalidCharacterError; fixed in the next version. To support
   *   1.2.8, convert such values with JSON.stringify() and send the string.
   * - The C callback receives the data Base64-encoded.
   */
  postMessage(name: string, data?: BlinkGtkMessageData): void;

  /**
   * Registers the handler for messages sent from C with
   * blink_web_view_send_message_to_page(). The data arrives as a string,
   * exactly as C passed it (not Base64).
   *
   * - One handler per name: registering again replaces the previous handler.
   * - Handlers are lost when the page navigates (the window object is
   *   recreated). Register them again on each page.
   * - In BlinkGTK 1.2.8 and earlier a message whose data contains a line
   *   break is not delivered (the page reports a SyntaxError); fixed in the
   *   next version. To support 1.2.8, send data without line breaks.
   */
  addMessageHandler(name: string, handler: BlinkGtkMessageHandler): void;
}

declare global {
  interface Window {
    /** Provided by BlinkGTK before the page's own scripts run (1.2.3-build2 or later). */
    readonly blinkgtk?: BlinkGtkBridge;
  }
}
