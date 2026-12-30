# Kenny's dashboard

https://kennyp43.github.io/kenny-personal/

- `index.html` is the design and the code. It loads nothing from other sites.
- `data.js` holds every number, date and event. A refresh rewrites this file only. `updated` must change each time, because the Refresh button compares it.
- `netWorth` in `data.js` keeps one `[date, total]` row per day. Add a row, never rewrite old ones.
- The other `.html` files forward the old page addresses.

Rules for `data.js`: this repository is public, so no customer names, no other people's names, no account numbers and no keys. Leave something empty before guessing it. `health.oura` stays `null` until there is real ring data.
What Kenny ticks, logs or types on the page is saved on that device only.
