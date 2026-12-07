# TicketNow

[Português](README.md) · **English**

Kauã Chaves built this event catalog and simulated ticket cart with HTML, CSS, JavaScript, and Node.js. The project keeps the original visual design and separates the interface, business rules, and API integration.

> **Portfolio demo.** Checkout is a simulation. The site does not reserve, sell, charge for, or issue tickets. It never asks for payment details, a Brazilian tax ID (CPF), a phone number, or an email address.

[Live app and API](https://ticketnow-lilac.vercel.app/) · [Static GitHub Pages demo](https://kaua-chavesvk.github.io/ticketnow-portifolio/) · [Presentation guide](docs/apresentacao.md) · [Tests](https://github.com/kaua-chavesvk/ticketnow-portifolio/actions)

Vercel hosts the app and API. Without a valid `TICKETMASTER_API_KEY`, the server serves sample events. Supply your own key to enable live data. [Deployment instructions](docs/publicacao.md)

## Preview

![Desktop demo with search, categories, and cart](docs/images/ticketnow-desktop.png)

<details>
<summary>Mobile preview</summary>

<img src="docs/images/ticketnow-mobile.png" alt="Mobile search and single-column event list" width="320">

</details>

Both screenshots show demo mode. GitHub Pages labels fictional events as examples.

## Features

- Responsive Portuguese interface with event and venue search and category filters.
- Safe rendering of external data through DOM APIs and `textContent`.
- Quantity limits and cart totals calculated in integer cents.
- Keyboard-accessible dialogs and feedback for empty results and loading failures.
- Optional Node.js integration with input checks, rate limits, caching, and automated tests.

## Project layout

| Path | Purpose |
|---|---|
| `index.html` | Semantic markup and content security policy |
| `public/styles.css` | Visual design and responsive layout |
| `public/app.js` | Search, rendering, and interactions |
| `public/model.js` | Events, URL validation, filters, and cart rules |
| `server.js` | Static files and optional API |
| `api/events.js` | Vercel API entry point |
| `scripts/build.mjs` | Copies public files into `dist/` |
| `vercel.json` | Deployment settings and headers |
| `test/` | Business rule and server tests |
| `docs/` | Presentation guide and screenshots |
| `.github/workflows/` | Automated checks |

## Run locally

Use Node.js 22 or later. The local server runs directly with no external runtime dependencies.

```sh
npm start
```

Open [localhost:3000](http://localhost:3000). Search, combined filters, and the cart work with sample events. Reloading the page or completing the simulation clears the in-memory cart.

```sh
npm run check
npm test
```

The `node:test` suite runs offline without credentials. It covers unknown prices and currencies, filters, cart limits, unsafe URLs, API validation, rate limits, private files, caching, concurrency, and provider failures.

## Optional live catalog

1. Create a key in the [Ticketmaster developer portal](https://developer.ticketmaster.com/).
2. Copy `.env.example` to `.env`. Set `TICKETMASTER_API_KEY` there or in your host’s private environment settings.
3. Run `npm start`. The browser requests `GET /api/events` and the server contacts Ticketmaster.

**Revoke and replace the previously committed key in the provider dashboard.** Copies can remain in Git history and existing clones after removal from the current source.

The API accepts `keyword` (up to 100 characters), `category` (supported categories), and `page` (0–49). It returns normalized fields. BRL amounts appear as starting prices. Other currencies and missing prices display “Preço a consultar” (check with the provider). Live events open the provider in a new tab. Empty results remain empty. On provider failure the UI warns visitors before showing examples.

## Hosting

- **GitHub Pages.** Publish the repository root. Relative paths support `/ticketnow-portifolio/`. The static site uses sample data when the API is unavailable. Keep credentials out of public assets.
- **Vercel.** The deployed function uses the local server’s tested handler. `npm run build` copies HTML and three assets to `dist/`. The function runs separately in Node.js. [Configuration and limits](docs/publicacao.md)
- **Node.js.** Run `npm start` in the root. Set `PORT`, `HOST=0.0.0.0`, and the private key in the host dashboard. Enable HTTPS at the proxy. The server exposes only the HTML and three allowed assets, keeping configuration, Git data, tests, and server code private.

The HTML content security policy also applies to static hosting. Additional Node.js headers, including frame protection, apply when using the server.

## Safeguards and limits

- Rendering uses DOM methods with external scripts and event listeners. External images and links require HTTPS and approved domains. Outgoing links use `noopener noreferrer`.
- The provider endpoint is fixed. Requests reject redirects, time out after seven seconds, and limit responses to 2 MB.
- Each connection address gets 30 searches per minute, subject to a process-wide limit of 200. HTTP 429 includes `Retry-After`. Up to four distinct searches run concurrently. Identical requests share work.
- The in-memory cache holds up to 100 searches for 60 seconds. The app keeps keys and raw provider errors out of browser responses and logs.
- The server ignores `X-Forwarded-For` to prevent spoofing. Visitors behind a proxy can share a limit. For multiple instances or substantial traffic, coordinate quotas at the gateway with shared storage. Local controls offer limited protection against denial of service and provider quota exhaustion.
- Commercial sales would require accounts, persistent storage, inventory, orders, server-side pricing, hosted payment checkout, verified webhooks, and idempotent processing.

## Accessibility

The interface includes semantic navigation, Enter-to-search, labeled fields, `aria-pressed` filters, status messages, native dialogs with Escape and focus management, reduced motion, 44 px touch targets, and layouts down to 320 px. Demo content is labeled.

## References

- [Ticketmaster Discovery API](https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/)
- [Node.js HTTP](https://nodejs.org/api/http.html)
- [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
