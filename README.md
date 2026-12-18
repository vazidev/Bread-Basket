# Bread Basket

A phone-first shopping list that compares the stores you pick and shows which one gives the lowest total at checkout.

- **List:** add and edit items, with a price and aisle for each store.
- **Compare:** finds the cheapest store, or a split between stores, counting sales tax, membership fees, and driving or delivery cost.
- **In store:** tick items off by aisle, with a running estimate of what you'll pay at checkout.

It is one page, `index.html`, plus its logo and phone icons (`logo.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`) and `manifest.webmanifest`, which lets you add it to your phone's home screen. There is no build step. Netlify can serve it straight from the repository root.

## Where the numbers come from

- **Prices and aisles:** typed in by you, with the date each price was entered.
- **Sales tax:** your combined rate in Settings, with grocery rules for California, Washington and Oregon from their state tax agencies.
- **Driving:** gas price divided by miles per gallon, or the IRS business mileage rate (76 cents a mile from July 1, 2026).

Outside Claude, the list is saved in the phone's browser storage only.
