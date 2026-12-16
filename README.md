# Telegram Stars & Premium prices by country

Open dataset of what **Telegram Stars** and **Telegram Premium** actually cost in the App Store of 36 countries,
converted to US dollars, plus the official **Fragment** price list (USD and TON). Updated weekly. Last update: **2026-12-16**.

Interactive calculator with today's rates: **[Telegram Stars to USD](https://cryptodcacalc.com/telegram-stars-to-usd/)** ·
[Telegram Premium price by country](https://cryptodcacalc.com/telegram-premium-price/) · [Stars to TON](https://cryptodcacalc.com/telegram-stars-to-ton/)

## Files

| file | what |
|---|---|
| `appstore_prices.csv` | one row per country × product: local price as shown by Apple, ISO currency, parsed number, USD at the day's rate, USD per 1,000 Stars |
| `fragment_stars.csv` | Fragment Stars packs: price in USD and TON |
| `prices.json` | the same data in one JSON file |

## Cheapest countries for 1,000 Telegram Stars (App Store, 2026-12-16)

| # | country | ≈ USD per 1,000 Stars | note |
|---|---|---|---|
| 1 | Turkey | $19.50 |  |
| 2 | Philippines | $19.95 |  |
| 3 | United States | $19.99 |  |
| 4 | Indonesia | $20.34 |  |
| 5 | Canada | $20.45 |  |
| 6 | Myanmar | $20.99 |  |
| 7 | Thailand | $21.11 |  |
| 8 | United Arab Emirates | $21.24 |  |
| 9 | Egypt | $21.56 |  |
| 10 | Cambodia | $21.90 | from the 100-Star pack |

Most expensive:

| country | ≈ USD per 1,000 Stars |
|---|---|
| Colombia | $30.31 |
| Nigeria | $25.23 |
| Russia | $25.10 |

For comparison: 1,000 Stars cost **$15.00** on Fragment (paid in TON) and **$19.99** in the US App Store.
Regional prices differ a lot because Apple sets them per country; the price depends on the country of your Apple ID,
not on your IP address. Creators receive a fixed rate when they withdraw Stars, independent of what the buyer paid —
see [how much Telegram Stars are worth](https://cryptodcacalc.com/telegram-stars-to-usd/).

## Method

- App Store: public pages `apps.apple.com/<country>/app/telegram-messenger/id686449807` — the "In-App Purchases" list.
  Apple shows only the top purchases per country, so some packs are missing.
- Exchange rates: [open.er-api.com](https://open.er-api.com) daily rates (Tue, 15 Dec 2026).
- Fragment: public page [fragment.com/stars/buy](https://fragment.com/stars/buy).
- Prices include local taxes as shown by Apple. Numbers are informational, not financial advice.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — please link to [cryptodcacalc.com](https://cryptodcacalc.com/) if you reuse it.
