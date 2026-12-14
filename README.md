# Live Data Dashboard Starter — one-file live dashboard with honest freshness labels and keep-last-good caching. No build step, no API key.

A minimal, production-minded starter for dashboards that show real numbers:
every widget carries a freshness label, a failed fetch never overwrites the
last good value, and missing data says so instead of showing a made-up number.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

The two sample widgets use public, key-free data (weather + daily exchange
rates) so the page works immediately. Replace them with your own sources.

## The rules this starter enforces

- **Honest freshness** — each widget is labelled `Trực tiếp` (live, ≤2 min old),
  `Trễ` (delayed), `Theo ngày` (daily) or `Chưa có số` (no data yet), computed
  from the data's own timestamp. Delayed data is never dressed up as live.
- **Keep-last-good** — a successful fetch is cached in `localStorage` with its
  original timestamp. If a later fetch fails, the cached value stays on screen
  with its original time and a "keeping last good value" note.
- **No invented numbers** — before the first successful fetch a widget shows
  `—` and `Chưa có số`. There are no placeholder values anywhere.
- **Readable everywhere** — light/dark themes, responsive grid for phone and
  desktop, tabular numbers so values don't jitter.

## Add your own widget

Add an entry to the `WIDGETS` array in `index.html`:

```js
{
  id: "my-widget", title: "My metric",
  async fetch() {
    const r = await fetch("https://your-data-source.example/api");
    if (!r.ok) throw new Error(r.status);
    const d = await r.json();
    return { asOf: new Date(d.timestamp), rows: [["Label", d.value]] };
    // add `daily: true` for once-a-day data
  }
}
```

Freshness labelling, caching and error handling come for free.

## Topics

dashboard · live-data · starter · html · css · javascript · vietnam

Built by [Sepxo Labs](https://sepxolabs.com/), a small studio in Vietnam
building live-data products. MIT licensed — fork it and ship your own board.
