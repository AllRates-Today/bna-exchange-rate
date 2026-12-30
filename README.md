# National Bank of Angola Exchange Rates API — bna-exchange-rate

[![npm version](https://img.shields.io/npm/v/bna-exchange-rate.svg)](https://www.npmjs.com/package/bna-exchange-rate)
[![license](https://img.shields.io/npm/l/bna-exchange-rate.svg)](https://github.com/AllRates-Today/bna-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/bna-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/AOA today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbna%3Fsource%3DUSD%26target%3DAOA&query=%24.rate&label=USD%2FAOA%20official%2C%20National%20Bank%20of%20Angola&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/bna/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbna%3Fsource%3DUSD%26target%3DAOA&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/bna/)

**Official National Bank of Angola (Angola) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers National Bank of Angola itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — National Bank of Angola's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 1999** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number National Bank of Angola itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest National Bank of Angola table](https://allratestoday.com/api/open/central-bank/bna/table.svg)](https://allratestoday.com/central-bank-rates-api/bna/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-30 by National Bank of Angola — 207 rates, first 60 shown. Updated 2026-12-30.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | AOA | buy | 248.57742 |
| AED | AOA | reference | 248.57742 |
| AED | AOA | sell | 248.57742 |
| ALL | AOA | buy | 10.94068 |
| ALL | AOA | reference | 10.94068 |
| ALL | AOA | sell | 10.94068 |
| ARS | AOA | buy | 0.56041 |
| ARS | AOA | reference | 0.56041 |
| ARS | AOA | sell | 0.56041 |
| AUD | AOA | buy | 591.81954 |
| AUD | AOA | reference | 591.81954 |
| AUD | AOA | sell | 591.81954 |
| BGN | AOA | buy | 495.17301 |
| BGN | AOA | reference | 495.17301 |
| BGN | AOA | sell | 495.17301 |
| BMD | AOA | buy | 913 |
| BMD | AOA | reference | 913 |
| BMD | AOA | sell | 913 |
| BOB | AOA | buy | 77.37288 |
| BOB | AOA | reference | 77.37288 |
| BOB | AOA | sell | 77.37288 |
| BRL | AOA | buy | 161.50145 |
| BRL | AOA | reference | 161.50145 |
| BRL | AOA | sell | 161.50145 |
| BSD | AOA | buy | 913 |
| BSD | AOA | reference | 913 |
| BSD | AOA | sell | 913 |
| BWP | AOA | buy | 62.44913 |
| BWP | AOA | reference | 62.44913 |
| BWP | AOA | sell | 62.44913 |
| CAD | AOA | buy | 632.49047 |
| CAD | AOA | reference | 632.49047 |
| CAD | AOA | sell | 632.49047 |
| CDF | AOA | buy | 0.39661 |
| CDF | AOA | reference | 0.39661 |
| CDF | AOA | sell | 0.39661 |
| CHF | AOA | buy | 1051.60101 |
| CHF | AOA | reference | 1051.60101 |
| CHF | AOA | sell | 1051.60101 |
| CNY | AOA | buy | 137.05416 |
| CNY | AOA | reference | 137.05416 |
| CNY | AOA | sell | 137.05416 |
| CRC | AOA | buy | 2.03795 |
| CRC | AOA | reference | 2.03795 |
| CRC | AOA | sell | 2.03795 |
| CUP | AOA | buy | 38.04167 |
| CUP | AOA | reference | 38.04167 |
| CUP | AOA | sell | 38.04167 |
| CVE | AOA | buy | 8.84965 |
| CVE | AOA | reference | 8.84965 |
| CVE | AOA | sell | 8.84965 |
| CZK | AOA | buy | 39.55155 |
| CZK | AOA | reference | 39.55155 |
| CZK | AOA | sell | 39.55155 |
| DKK | AOA | buy | 129.55684 |
| DKK | AOA | reference | 129.55684 |
| DKK | AOA | sell | 129.55684 |
| EEK | AOA | buy | 61.89789 |
| EEK | AOA | reference | 61.89789 |
| EEK | AOA | sell | 61.89789 |

</details>

[Full table on the National Bank of Angola rates page](https://allratestoday.com/central-bank-rates-api/bna/) · Source: [Official rates published by BNA, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/bna/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install bna-exchange-rate
```

```bash
yarn add bna-exchange-rate
```

```bash
pnpm add bna-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/bna-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bna-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'bna-exchange-rate';

const pair = await getRate('USD', 'AOA', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official National Bank of Angola rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'AOA', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'bna',
  name: 'National Bank of Angola',
  rate_date: '2026-11-10',   // National Bank of Angola's own publication date
  source: 'USD',
  target: 'AOA',
  rate: 913,
  rate_type: 'reference',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'bna-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'bna',
  name: 'National Bank of Angola',
  rate_date: '2026-11-10',
  rates: [
    { "base": "USD", "quote": "AOA", "type": "reference", "value": 913 },
    { "base": "USD", "quote": "AOA", "type": "sell", "value": 913 },
    { "base": "USD", "quote": "AOA", "type": "buy", "value": 913 },
    // … the rest of the official table (70 currencies vs AOA)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 1999 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'bna-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'AOA' });
```

**Response:**

```javascript
{
  bank: 'bna',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'bna-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'AOA', from: '2026-01-01', to: '2026-11-10' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'bna',
  source: 'USD',
  target: 'AOA',
  from: '2026-01-01',
  to: '2026-11-10',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-10', rate: 913, rate_type: 'reference', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

National Bank of Angola currently publishes rates covering **70 currencies** against the AOA (as of the latest table):

🇦🇪 `AED` · 🇦🇱 `ALL` · 🇦🇷 `ARS` · 🇦🇺 `AUD` · 🇧🇬 `BGN` · 🇧🇲 `BMD` · 🇧🇴 `BOB` · 🇧🇷 `BRL` · 🇧🇸 `BSD` · 🇧🇼 `BWP` · 🇨🇦 `CAD` · 🇨🇩 `CDF` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇨🇷 `CRC` · 🇨🇺 `CUP` · 🇨🇻 `CVE` · 🇨🇿 `CZK` · 🇩🇰 `DKK` · 🇪🇪 `EEK` · 🇪🇬 `EGP` · 🇪🇹 `ETB` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇭🇰 `HKD` · 🇭🇷 `HRK` · 🇭🇺 `HUF` · 🇮🇩 `IDR` · 🇮🇱 `ILS` · 🇮🇳 `INR` · 🇮🇶 `IQD` · 🇯🇲 `JMD` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇰🇿 `KZT` · 🇱🇧 `LBP` · 🇱🇰 `LKR` · 🇱🇸 `LSL` · 🇲🇦 `MAD` · 🇲🇽 `MXN` · 🇲🇾 `MYR` · 🇲🇿 `MZN` · 🇳🇦 `NAD` · 🇳🇬 `NGN` · 🇳🇴 `NOK` · 🇳🇿 `NZD` · 🇵🇪 `PEN` · 🇵🇰 `PKR` · 🇵🇱 `PLN` · 🇶🇦 `QAR` · 🇷🇴 `RON` · 🇷🇺 `RUB` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇸🇹 `STD` · 🇹🇭 `THB` · 🇹🇹 `TTD` · 🇹🇼 `TWD` · 🇹🇿 `TZS` · 🇺🇦 `UAH` · 🇺🇸 `USD` · 🇻🇪 `VEF` · 🇻🇳 `VND` · `XAF` · `XAU` · 🇿🇦 `ZAR` · 🇿🇲 `ZMK`

## 🏛️ Source

The National Bank of Angola publishes daily reference kwanza rates — mid, buying and selling — for some 60 currencies. As the central bank of one of Africa's largest oil exporters, its reference rate anchors import pricing and repatriation accounting, with history reaching the 1999 kwanza reform.

- Publisher's own page: [Taxas de câmbio](https://www.bna.ao/#/pt/mercados) · [www.bna.ao](https://www.bna.ao)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [National Bank of Angola rates page](https://allratestoday.com/central-bank-rates-api/bna/)
- In the API: usually by **13:25 UTC** (measured over the last 10 publications). Schedule a sync at or after that time and retry hourly until `rate_date` moves; every response carries the same figure as `available_by_utc` — see [when to poll](https://allratestoday.com/docs/#when-to-poll)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- National Bank of Angola quotes **AOA per 1 unit of foreign currency** (e.g. `base: "USD", quote: "AOA"` means AOA per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- Precious-metal codes (`XAU`, `XAG`, `XPT`, `XPD`) are quoted **per troy ounce**.
- `rate_type` tells you which of the central bank's series a row belongs to (`reference` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official National Bank of Angola rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/bna/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('bna')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate bna ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If National Bank of Angola does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via AOA from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by National Bank of Angola |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'bna-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('bna-exchange-rate');

getRate('USD', 'AOA', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 1999 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/bna.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/bna/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [National Bank of Angola rates page](https://allratestoday.com/central-bank-rates-api/bna/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/bna-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/bna-exchange-rate)

## 📜 License

MIT
