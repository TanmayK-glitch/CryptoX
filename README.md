# CryptoX

CryptoX is a cryptocurrency market dashboard for viewing prices, comparing 24-hour changes, and exploring 10 days of price history. Market data comes from the CoinGecko Demo API.

[Open the CryptoX demo](https://crypto-x-kohl.vercel.app/)

## What you can do

- **Browse the market.** The home page shows the top 10 coins by market cap, with price and 24-hour change. The desktop table also shows market cap.
- **Search by coin name.** Search covers the top 100 coins fetched from CoinGecko and shows up to 10 matches.
- **Switch currencies.** View prices, market statistics, and historical charts in USD, INR, or EUR. The app starts in USD.
- **Explore a coin.** Select a coin to see its rank, current price, market cap, 24-hour high and low, and an interactive 10-day price chart. Use **Refresh** to request a fresh snapshot.

## Run locally

Use Node.js 22.12 or newer and npm. [Vite 7 compatibility](https://v7.vite.dev/guide/)

1. Clone the repository and install the locked dependencies.

   ```bash
   git clone https://github.com/TanmayK-glitch/CryptoX.git
   cd CryptoX
   npm ci
   ```

2. Create a CoinGecko Demo API key and add it to a `.env.local` file in the project root. [CoinGecko Demo API authentication](https://docs.coingecko.com/demo/reference/authentication)

   ```dotenv
   COINGECKO_API_KEY=your_demo_api_key
   ```

   Use the variable name exactly as shown to keep the key server-side. Git ignores `.env.local`.

3. Start the frontend and Vercel Functions locally, then open the URL printed by the CLI. The `--local` flag lets you start without linking a Vercel project. [Vercel CLI documentation](https://vercel.com/docs/cli/dev#local)

   ```bash
   npx vercel dev --local
   ```

   Open the home page, select a coin, and switch currencies to check the market list, details, and chart.

### npm scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start Vite. The built-in proxy serves the market list and coin details, but its chart rewrite fails when the request includes query parameters. Use `npx vercel dev --local` for charts. |
| `npm run build` | Build the frontend into `dist/`. |
| `npm run preview` | Preview the built frontend with Vite. |
| `npm run lint` | Run ESLint across the project. |

## How it works

React 19 and React Router 7 render the dashboard and coin pages. Vite builds the app, Tailwind CSS 4 handles styling, and Recharts renders price history.

The browser calls same-origin `/api` endpoints. The Vercel Functions in `api/` forward those requests to CoinGecko and attach the Demo key using the `x-cg-demo-api-key` header. The key stays out of the browser bundle.

| CryptoX endpoint | CoinGecko endpoint | Used for |
| --- | --- | --- |
| `GET /api/coins` | `/coins/markets` | Market list and search data |
| `GET /api/coin/:id` | `/coins/{id}` | Coin details and market statistics |
| `GET /api/coin/:id/chart` | `/coins/{id}/market_chart` | Historical prices in the selected currency |

The app fetches snapshots on demand and reuses successful responses from an in-memory cache for up to 60 seconds. Client requests run through a shared queue that spaces them out and retries an HTTP 429 once. If CoinGecko still rate-limits a request, wait briefly before retrying.

### Project layout

| Path | Responsibility |
| --- | --- |
| [`api/`](api/) | Vercel Functions that proxy CoinGecko requests |
| [`src/Pages/`](src/Pages/) | Dashboard at `/` and coin details at `/coin/:coinId` |
| [`src/Components/`](src/Components/) | Navigation, footer, and price chart |
| [`src/Context/CoinContext.jsx`](src/Context/CoinContext.jsx) | Selected currency and market list state |
| [`src/utils/throttledFetch.js`](src/utils/throttledFetch.js) | Client request queue and retry logic |
| [`vite.config.js`](vite.config.js) | Frontend build and Vite proxy configuration |

## Deploy to Vercel

Import the repository using the **Vite** framework preset. Add `COINGECKO_API_KEY` under **Settings → Environment Variables** for the environments you deploy to, then deploy. Vercel serves the frontend build and the functions in `api/`. [Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite) · [Vercel environment variables](https://vercel.com/docs/environment-variables)

The current demo returns a 404 on direct visits to coin URLs. Open the demo home page and select a coin from the list. To support direct visits and refreshes on a new deployment, add a rewrite from `/coin/:coinId` to `/index.html`. [Vercel rewrites](https://vercel.com/docs/routing/rewrites)
