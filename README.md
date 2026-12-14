# Ofada Etc. × Àdùn menu

Phone-friendly menu and pay page for the Ofada Etc. × Àdùn stall at GTCO Food & Drink.

The whole site is `index.html`. To change prices or dishes, edit the data near the bottom of that file.

## Settings
Near the bottom of `index.html`, under `settings: fill these two in`:
- `WA`: Chef Eunice's WhatsApp number, country code first (e.g. 2348012345678)
- `SHEET`: the ID of the Google Sheet used as the sold-out switch

## Sold-out switch
In the Google Sheet, type YES in the "Sold out" column next to an item. The menu greys it out within about a minute.
