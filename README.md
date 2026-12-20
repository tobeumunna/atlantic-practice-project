# 🌊 Ask Atlantic

**🔗 [Open the live app](https://tobeumunna.github.io/atlantic-practice-project/)**

A chat assistant for **Atlantic Coast Tours**, a (practice) tour company on Ireland's Wild Atlantic Way. Customers ask questions in plain English about tours, prices, dates and places left. Every answer is based on the live tour catalogue, which is fetched fresh for each question.

The whole app is one file, `index.html`, with no build step or dependencies.

## Features

- **Live tour catalogue:** reads a Google Sheet (exported as CSV) and shows each tour as a card with price, location, date and a "places left" badge (*Only 3 left*, *Sold out*).
- **At-a-glance stats:** number of tours, lowest price and total places left.
- **Chat assistant:** sends the question, the live CSV and today's date to an AI backend, and shows the reply with formatting (bold, lists and tables).
- **Handles harder questions:** group and budget totals (for example 4 × €45 = €180), comparisons, "close to selling out", short itineraries and follow-up questions that use the earlier conversation.
- **Data checks:** before asking the assistant, the browser profiles the data (min, max, median and totals) and flags values that look wrong, like blank or negative prices, slots above capacity, extreme outliers or duplicate tours. The assistant is told to point these out rather than trust them.
- **Suggestion chips** for common questions, plus a **New chat** button.
- **Original scene:** an animated SVG of the Atlantic coast at dusk, with sea cliffs, a lighthouse with a sweeping beam, waves, stars and seabirds.
- Responsive layout (side panel + chat on desktop, stacked on mobile) that respects *reduced motion*.

## How it works

```
Google Sheet (CSV) ──► browser parses + profiles the data ──► AI backend (/chat) ──► answer in the chat
```

1. **Catalogue:** `CSV_URL` points to a Google Sheet exported as CSV. The app detects the columns from their headers (name, price, slots/places left, capacity, date, location, duration), so the sheet layout can vary.
2. **Assistant:** `BRAIN_URL` points to the River Watch Cloudflare Worker relay. The page sends `{ messages }` (system prompt first) and the Worker adds the Groq key, which is stored only as an encrypted Cloudflare secret, never in this repository or the page. The Worker only accepts requests from this site. The system prompt tells it to answer only from the live data, quote exact prices in euro, never invent tours or availability and never promise a booking.

Both URLs are set at the top of the `<script>` in `index.html`.

## Run it

Use the [live app](https://tobeumunna.github.io/atlantic-practice-project/), or open `index.html` in a modern browser. For the live data to load:

- the Google Sheet must be shared as **Anyone with the link can view**, and
- the River Watch relay at `BRAIN_URL` must be online. It only accepts requests from tobeumunna.github.io, so the chat won't work from a file opened locally.

If either is unavailable, the status pill shows **Catalogue offline** and the chat shows a clear error message.

## Tech

Plain HTML, CSS and vanilla JavaScript: the Fetch API, a small CSV parser, a safe mini Markdown renderer and inline SVG.
