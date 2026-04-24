# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Single-file static web app (`index.html`) for collecting burger orders at a dinner party. No build step, no dependencies, no package manager — open the file directly in a browser to run it.

## Development

Open `index.html` in a browser. There is no dev server, build process, or test suite.

## Architecture

Everything lives in `index.html`:

- **CSS** (`<style>`) — CSS custom properties define the color palette (`--gold`, `--cream`, `--red`, `--green`, etc.). Two layout classes drive the two app screens: `.menu-screen` / `.success-screen`.
- **HTML** — Two screens: `#menuScreen` (order form) and `#successScreen` (confirmation). The menu screen is always rendered; the success screen is shown by toggling `.show` / `.hide` classes.
- **JS** (`<script>`) — No framework. Key data structures:
  - `MENU` — static object defining toppings, sides, and drinks (labels + emoji). Edit this to change the menu.
  - `GOOGLE_FORM_CONFIG` — maps to a Google Form's action URL and field entry IDs. Submissions go via `fetch` with `mode: 'no-cors'`.
  - `currentState` — tracks the in-progress order (`toppings: Set`, `sides: Set`, `drink: string|null`).
  - `allOrders` — array of finalized order objects accumulated before the final submit.

## Key flows

- **Add person** (`addOrder`): validates name, pushes to `allOrders`, fires `sendToGoogleForm`, then resets the form.
- **Send all** (`submitAll`): optionally captures the currently-filled form as a final order, then switches to the success screen. No network call is made on this step beyond any already-pending form submissions.
- **Google Form submission** (`sendToGoogleForm`): fire-and-forget `fetch` POST with `no-cors`; errors are silently swallowed by design.

## Changing the menu

Edit the `MENU` constant in the `<script>` block. Each item needs `id`, `label`, `emoji`, and optionally `note`.

## Changing the Google Form target

Update `GOOGLE_FORM_CONFIG.actionUrl` and the `fields` entry IDs. These come from the Google Form's pre-filled URL inspection.
