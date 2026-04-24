# SMASH — Burger Night

A lightweight, single-page burger order collector for dinner parties. Guests pick their toppings, sides, and drink, and orders are submitted directly to a Google Form.

## Usage

Open `index.html` in any browser — no installation or build step required.

## Features

- Add orders for multiple people before submitting
- Toppings and sides are multi-select; drinks are single-select
- Each order is sent to a Google Form in the background
- Confirmation screen summarises all orders once submitted

## Customising the Menu

Edit the `MENU` constant in the `<script>` block of `index.html`:

```js
const MENU = {
  toppings: [
    { id: 'tomatoes', label: 'Tomatoes', emoji: '🍅' },
    // ...
  ],
  sides: [ ... ],
  drinks: [ ... ]
};
```

## Google Form Integration

Update `GOOGLE_FORM_CONFIG` in `index.html` with your own form's action URL and field entry IDs:

```js
const GOOGLE_FORM_CONFIG = {
  actionUrl: 'https://docs.google.com/forms/d/e/YOUR_FORM_ID/formResponse',
  fields: {
    name:     'entry.XXXXXXX',
    toppings: 'entry.XXXXXXX',
    sides:    'entry.XXXXXXX',
    drink:    'entry.XXXXXXX'
  }
};
```

To find your entry IDs, open your Google Form's pre-filled link and inspect the URL parameters.
