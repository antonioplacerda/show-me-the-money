# Trading 212: public API vs CSV export

Research for ticket #5 ("What does the Trading 212 API expose for portfolio, orders, dividends and cash?").
Researched 2026-12-11.

> **Source caveat.** `docs.trading212.com`, `helpcentre.trading212.com` and `community.trading212.com` were
> blocked by this research session's network policy. The API facts below come from the **official OpenAPI bundle**
> (`https://docs.trading212.com/_bundle/api.yaml`) as vendored, byte-for-byte, in two public repos. One of them records
> the SHA-256 of the official file and the fetch date (2026-11-08); the file checks out against that hash, and the
> second mirror (updated 2026-11-29) is semantically identical. Help-centre and forum facts come from search-engine
> extracts of those pages, not from reading them, and are marked *(search extract)*. CSV facts come from
> actively maintained open-source parsers; Trading 212 publishes no official CSV column spec.

## TL;DR

- The API is **v0, still labelled beta**, and works **only for Invest and Stocks ISA** accounts (no CFD, no SIPP).
  Live: `https://live.trading212.com/api/v0`; paper/demo: `https://demo.trading212.com/api/v0`. Keys are **per
  account and per environment**.
- **Auth** is HTTP Basic `API_KEY:API_SECRET`, the secret being shown only once. Keys carry **scopes** (`account`,
  `portfolio`, `history:orders`, `history:dividends`, `history:transactions`, `metadata`, `orders:read`,
  `orders:execute`, `pies:read`, `pies:write`), and can optionally be **restricted to IP addresses**. A read-only key
  covers everything this app needs.
- **Portfolio**: account summary (cash available, reserved for orders, in pies; cost basis; current value; realised
  and unrealised P/L) and open positions (quantity, average price, current price in instrument currency, value/cost/P/L/FX
  impact in account currency, ISIN). Pies endpoints are **deprecated** but still work.
- **History**: three paginated feeds (orders with fills, dividends, cash transactions) plus an async **CSV export
  endpoint**. Cursor pagination with `nextPagePath`, max 50 per page; **no documented depth limit**.
- **API gaps** that need the CSV: dividend **withholding tax**; **currency conversions** (the API does not support
  multi-currency, so every value is in the primary account currency); card spending, cashback and "result adjustment"
  rows; per-row FX for cash events. Fees and taxes on trades **are** in the API (fill `walletImpact.taxes`).
- **Rate limits** are per account, burstable, and reported in `x-ratelimit-*` headers. History feeds are **20 req/min**
  in the Nov 2026 spec (they were 6 req/min in June/Oct 2026 snapshots), so limits change: read the headers, don't
  hard-code them.
- **CSV**: one row per event, `Action` column says what it is, columns vary by export and over time. Exports are capped
  at **12 months per file** *(search extract)*. The `ID` column is **not a reliable unique key**: blank on dividends,
  `EOF<digits>` on orders (and reportedly reused across a buy and the sell that closes it), UUIDs on interest.
  Whether `EOF<digits>` equals the API's `order.id` or `fill.id` is **unverified**.

## 1. Auth, account types, live vs demo

| Fact | Detail | Source |
|---|---|---|
| Status | "This API is currently in **beta** and is under active development." Version `v0`. | spec `info` |
| Account types | "enabled and usable only for **Invest and Stocks ISA** account types." | spec `info` |
| Environments | Demo `https://demo.trading212.com/api/v0`, live `https://live.trading212.com/api/v0`. Keys made in live do not work on demo and vice versa. | spec `servers`; trading212-labs skill |
| Auth scheme | HTTP Basic: key as username, secret as password (`Authorization: Basic base64(key:secret)`). The spec still lists a `legacyApiKeyHeader` scheme (raw key in `Authorization`), left over from the older key-only auth. | spec `securitySchemes` |
| Secret | Shown only once, when the key is created; losing it means making a new key. | help centre *(search extract)*; community API thread *(search extract)* |
| Scope per key | One key = one account. Invest and ISA need **separate key pairs**. | trading212-labs skill |
| Scopes | `account`, `portfolio`, `metadata`, `orders:read`, `orders:execute`, `history:orders`, `history:dividends`, `history:transactions`, `pies:read`, `pies:write`. A missing scope returns `403 Scope( x ) missing for API key`; the export endpoints return a generic `403 Missing Permissions`. | spec `responses.403` |
| IP restriction | "you can optionally restrict your API keys to a specific set of IP addresses from within your Trading 212 account settings." | spec `info` |
| Multi-currency | "Multi-currency accounts are not currently supported through the API. Meaning your account, position and result values in the responses will be in the primary account currency." | spec `info` |
| CFD | Not covered by the API. CFD activity can be exported as CSV per a newer help article; an older article says export is unavailable for CFD *(search extracts; conflicting)*. | help centre |

## 2. Portfolio, cash and pies

**`GET /equity/account/summary`** (scope `account`, 1 req / 5 s) returns:

- `id` (account number), `currency` (primary account currency, ISO 4217), `totalValue`;
- `cash.availableToTrade`, `cash.reservedForOrders`, `cash.inPies` (uninvested cash inside pies);
- `investments.currentValue`, `investments.totalCost` (cost basis of current holdings),
  `investments.realizedProfitLoss` (all-time), `investments.unrealizedProfitLoss`.

There is no interest-accrued or per-currency cash breakdown.

**`GET /equity/positions`** (scope `portfolio`, 1 req / 1 s, optional `?ticker=`) returns an array of:

- `instrument` {`ticker` (e.g. `AAPL_US_EQ`), `isin`, `name`, `currency`};
- `quantity`, `quantityAvailableForTrading`, `quantityInPies`, `createdAt`;
- `averagePricePaid` and `currentPrice`, **in instrument currency**;
- `walletImpact` {`currency`, `currentValue`, `totalCost`, `unrealizedProfitLoss`, `fxImpact`}, **in account
  currency**.

**`GET /equity/metadata/instruments`** (1 req / 50 s) and **`/exchanges`** (1 req / 30 s) give the instrument master
(ticker to ISIN/currency/type) and trading schedules; the data refreshes every 10 minutes.

**Pies** (`/equity/pies`, `/equity/pies/{id}`; tag "Pies (Deprecated)"): "The current state of the Pies API, while still
operational, won't be further supported and updated." `GET /pies` gives per-pie cash, dividend details, goal progress and
result (`priceAvgInvestedValue`, `priceAvgValue`, `priceAvgResult`). For net worth, positions already include shares
held in pies (`quantityInPies`) and the summary includes `cash.inPies`, so the pies endpoints are not needed.

## 3. History

All three feeds share cursor pagination: `limit` (default 20, **max 50**), an opaque `cursor`, and a response
`{items: [...], nextPagePath: "/api/v0/...?...&cursor=..." | null}`. Follow `nextPagePath` verbatim until it is `null`.
Results are newest first (the cursor in the spec example is a millisecond timestamp that decreases). **No depth limit is
documented**, so the feeds appear to go back to account opening. That is unverified.

### 3a. Orders and fills: `GET /equity/history/orders` (scope `history:orders`, optional `ticker`)

Each item is `{order, fill}`:

- `order`: `id` (int64), `ticker`, `instrument`, `type` (MARKET/LIMIT/STOP/STOP_LIMIT), `side` (BUY/SELL),
  `status`, `strategy` (QUANTITY/VALUE), `quantity`, `value`, `filledQuantity`, `filledValue`, `limitPrice`,
  `stopPrice`, `currency`, `createdAt`, `extendedHours`, `initiatedFrom` (API/IOS/ANDROID/WEB/SYSTEM/AUTOINVEST/
  INSTRUMENT_AUTOINVEST).
- `fill`: `id` (int64), `filledAt`, `price`, `quantity`, `tradingMethod` (TOTV/OTC), and `type`, which covers corporate
  actions as well as trades: TRADE, STOCK_SPLIT, STOCK_DISTRIBUTION, FOP, FOP_CORRECTION, CUSTOM_STOCK_DISTRIBUTION,
  EQUITY_RIGHTS, SCRIP_STOCK_DIVIDENDS, STOCK_DIVIDENDS, STOCK_ACQUISITION, CASH_AND_STOCK_ACQUISITION, SPIN_OFF.
- `fill.walletImpact`: `currency`, `fxRate`, `netValue`, `realisedProfitLoss`, and `taxes[]`, each with `name`,
  `quantity`, `currency` and `chargedAt`. Names: COMMISSION_TURNOVER, CURRENCY_CONVERSION_FEE, FINRA_FEE,
  FRENCH_TRANSACTION_TAX, PTM_LEVY, STAMP_DUTY, STAMP_DUTY_RESERVE_TAX, TRANSACTION_FEE.

So trade fees, trade FX rates and realised P/L **are** available from the API.

### 3b. Dividends: `GET /equity/history/dividends` (scope `history:dividends`, optional `ticker`)

Fields: `ticker`, `instrument`, `quantity`, `grossAmountPerShare` (instrument currency), `amount` (account currency),
`amountInEuro`, `currency`, `tickerCurrency`, `paidOn`, `reference` (string), and `type` (60+ values: ORDINARY,
BONUS, INTEREST, RETURN_OF_CAPITAL, CAPITAL_GAINS_DISTRIBUTION, many US 1042-S categories and their
`*_MANUFACTURED_PAYMENT` variants).

**Missing:** withholding tax and the FX rate applied. The spec does not say whether `amount` is net or gross. If net,
withholding has to be backed out of `grossAmountPerShare × quantity × unknown FX`, which is not reliable. The CSV
has an explicit `Withholding tax` column. Forum users have asked for withholding and FX data on dividends; staff said it
is on the backlog *(search extract)*.

### 3c. Cash transactions: `GET /equity/history/transactions` (scope `history:transactions`)

"Fetch superficial information about movements to and from your account". Fields: `type`, `amount` (transaction
currency), `currency`, `dateTime`, `reference` ("ID"). `type` is one of **WITHDRAW, DEPOSIT, FEE, TRANSFER,
INTEREST_ON_FREE_CASH, LENDING_INTEREST**.

- Interest on cash and share-lending interest **are** here.
- **Not** here: currency conversions, card debits/credits/refunds, spending cashback, result adjustments (for example a
  withholding-tax refund on interest), deposit fees.
- The spec has a `time` query parameter ("Retrieve transactions starting from the specified time") and a string
  cursor. The trading212-labs skill says the first request must not include `time` or a cursor, and that transactions
  "cannot be filtered by time". The two disagree.
- Forum reports mention pagination errors on later pages of this feed *(search extract, undated)*.

### 3d. CSV export via API: `POST /equity/history/exports` then `GET /equity/history/exports`

- Request body: `{timeFrom, timeTo, dataIncluded: {includeOrders, includeDividends, includeTransactions,
  includeInterest}}`, which returns `{reportId}`. 1 request per 30 s.
- Poll `GET /equity/history/exports` (1 request per minute), which lists every report with its `status`
  (Queued/Processing/Running/Canceled/Failed/Finished) and, once finished, a `downloadLink` (an S3-style pre-signed URL,
  per the labs example).
- The spec states no maximum range. The app's own export is capped at 12 months per file *(search extract)*; assume
  the same until tested.
- This means the CSV backfill can be **fully automated with the same API key**; no manual download is needed.

## 4. Rate limits

"All rate limits are applied on a per-account basis, regardless of which API key is used or which IP address the request
originates from." Limits are burstable (for example, 50 requests in the first 5 s of a minute, then wait for reset).
Each response carries `x-ratelimit-limit`, `x-ratelimit-period` (s), `x-ratelimit-remaining`, `x-ratelimit-reset`
(unix ts) and `x-ratelimit-used`. Exceeding a limit returns `429 Limited: N / period`.

| Endpoint | Nov 2026 spec | Earlier spec snapshots (Jun / Oct 2026) |
|---|---|---|
| account/summary | 1 / 5 s | 1 / 5 s |
| positions | 1 / 1 s | 1 / 1 s |
| orders (pending) list | 1 / 5 s | 1 / 5 s |
| order by id | 1 / 1 s | 1 / 1 s |
| history/orders | **20 / min** | 6 / min |
| history/dividends | **20 / min** | 6 / min |
| history/transactions | **20 / min** | 6 / min |
| history/exports POST | 1 / 30 s | 1 / 30 s |
| history/exports GET | 1 / min | 1 / min |
| metadata/instruments | 1 / 50 s | 1 / 50 s |
| metadata/exchanges | 1 / 30 s | 1 / 30 s |
| pies GET all | 1 / 30 s | 1 / 30 s |

The trading212-labs skill (Dec 2026) lists 50 req/min for dividends and transactions, which disagrees with the spec
again. At 20/min × 50 items, a 5,000-row history takes about 5 minutes per feed; that is fine for a nightly sync.
Other functional limits: at most 50 pending orders per ticker (not relevant here).

## 5. CSV export format (fallback and backfill)

There is **no official column spec**. The facts below come from the cgt-calc parser (updated 2026-12-07), its test fixtures,
and the GhostfolioSidekick parser.

- **Shape**: one CSV per export, one row per event, header row first. **Columns depend on the activity in the range and
  on the export's age**; a parser must look up columns by header name, never by position.
- **Columns seen** (superset): `Action`, `Time` or `Time (UTC)`, `ISIN`, `Ticker`, `Name`, `Notes`, `ID`,
  `No. of shares`, `Price / share`, `Currency (Price / share)`, `Exchange rate`, `Result` and `Currency (Result)`,
  `Total` and `Currency (Total)`, `Withholding tax` and `Currency (Withholding tax)`, `Charge amount`, `Deposit fee`,
  `Transaction fee`, `Finra fee`, `Stamp duty`, `Stamp duty reserve tax`, `French transaction tax`,
  `Currency conversion fee` (each with a `Currency (...)` partner), `Currency conversion from amount` and
  `Currency conversion to amount` (with currencies), `Merchant name`, `Merchant category`.
  Older exports put the account currency in the header instead (`Result (GBP)`, `Total (GBP)`, `Charge amount (GBP)`;
  for an EUR account presumably `(EUR)`).
- **Time**: older exports have `Time` with seconds; newer ones have `Time (UTC)` with milliseconds. Both are UTC.
- **`Action` values** seen in parsers: `Market buy|sell`, `Limit buy|sell`, `Stop buy|sell`, `Stop limit buy|sell`,
  `Dividend (<type>)` (e.g. `Dividend (Ordinary)`, `Dividend (Dividends paid by us corporations)`,
  `Dividend (Interest)`, `Dividend (Tax exempted)`), `Dividend adjustment`, `Deposit`, `Withdrawal`,
  `Interest on cash`, `Lending interest`, `Currency conversion`, `Card debit`, `Card credit`, `Card refund`,
  `Spending cashback`, `Result adjustment`, `Stock split open` / `Stock split close`, `Stock distribution`,
  `Custom stock distribution`, `Transfer in` / `Transfer out`, `Spin off`, `Equity rights`, `ADR Fee`.
  New labels appear over time, so an unknown `Action` must be quarantined, not dropped.
- **Currencies**: every amount column has a currency partner. `Total` is in account currency; `Price / share` is in
  instrument currency, linked by `Exchange rate`. Currency conversion rows put the pair in `Notes`
  (e.g. `"0.01 GBP -> 0.01 EUR"`) and newer exports also in the `Currency conversion from/to amount` columns.
- **`ID` column and dedup**:
  - Orders: `EOF<digits>` (e.g. `EOF1022055909`).
  - Dividends: **blank**.
  - Interest on cash, result adjustments, withdrawals: UUIDs.
  - Deposits: an ID, repeated in `Notes` as `Transaction ID: ...`.
  - cgt-calc's maintainers say that **"Trading 212 reuses one ID across a buy and the sell that closes it"** and that
    "its exports have changed columns more than once, so neither the id nor the raw cells identify a transaction across
    exports". cgt-calc therefore dedups overlapping exports **by content** (action, UTC instant, ISIN, quantity,
    amounts), keeping the highest per-file multiplicity.
  - GhostfolioSidekick synthesises an ID for blank rows from `Action_ISIN_date_Total_Currency`.
- **API to CSV correlation**: the API has `order.id`/`fill.id` (int64), dividend `reference` and transaction
  `reference` (strings). **No source states how these relate to the CSV `ID`.** It is plausible that `EOF<digits>`
  carries `order.id` or `fill.id`, and that deposit/interest UUIDs equal transaction `reference`. This needs a check
  against one real export.

## Implications for the design

- **Connector scope**: the Trading 212 connector covers Invest and Stocks ISA, live only (demo is for tests). Configure one
  key pair per sub-account, read-only scopes (`account`, `portfolio`, `history:*`, `metadata`, plus export permission).
  Never request `orders:execute`. Key secrets are a credential to store encrypted. If the household egress IP is
  static, the user can IP-lock the key.
- **Sync strategy**: nightly incremental pulls of the three history feeds, walking `nextPagePath` from newest until
  reaching an already-stored id. Throttle on `x-ratelimit-remaining`/`reset`, not on constants. Positions and summary
  give valuation snapshots for M2 net worth.
- **Ledger mapping from the API**: buys and sells map to a fill (instrument-currency price × qty, account-currency
  `netValue`, `fxRate`, fees in `taxes[]`). Corporate actions arrive as fill types. Deposits, withdrawals, fees and
  interest come from transactions. Dividends map to `amount` in account currency.
- **CSV is needed** for: dividend withholding tax (likely required for Portuguese tax reporting of foreign dividends),
  currency conversions between sub-wallets, card/cashback rows, result adjustments, and CFD accounts. Two ways to get it:
  - automated: `POST /history/exports` in ≤12-month windows, poll, download; at 1 req/30 s it takes minutes;
  - manual upload into the generic CSV importer.

  The automated route makes "CSV" a second feed of the same connector rather than a separate import.
- **Raw records**: store API JSON and CSV rows as separate raw-record kinds. Do not use the CSV `ID` as a unique key.
  Dedup CSV-vs-CSV by content hash (action, UTC instant at second precision, ISIN, quantity, total, currency). Match
  CSV-vs-API by (`EOF` digits = order/fill id if verified, else instrument + instant + quantity), and dividends by
  (ISIN, paid date, amount).
- **Multi-currency**: API values are in the primary account currency only, and FX conversions are invisible to the API.
  If the account holds multiple currency wallets, cash balances per currency can only be rebuilt from the CSV.
- **Commodities**: identify instruments by ISIN (present in both API and CSV); keep the T212 `ticker` (`AAPL_US_EQ`) as
  an alias.
- **Fixtures**: record API payloads against the **demo** environment for integration tests (no real data). CSV fixtures
  must be synthetic, as in cgt-calc.

## Open questions / unknowns

1. Does CSV `ID` = `EOF` + API `order.id` or `fill.id`? Do deposit/interest UUIDs equal API transaction `reference`?
   Verify with one real export plus API pull.
2. Is dividend `amount` net or gross of withholding? Is `reference` stable and unique?
3. Real history depth of the API feeds: back to account opening, or capped?
4. Max `timeFrom..timeTo` range for `POST /history/exports` (the app enforces 12 months); how long `downloadLink` stays
   valid.
5. Does the `time` parameter on `/history/transactions` filter, or is it only a pagination artifact (spec vs labs skill
   disagree)?
6. Actual current rate limits (6, 20 or 50 /min for history across sources); check the headers live.
7. How does a multi-currency account (e.g. EUR primary plus a USD wallet) show up in positions and transactions? The spec
   says primary currency only.
8. API Terms of use (`https://www.trading212.com/legal-documentation/API-Terms_EN.pdf`): not read (host blocked).
   Check for personal-use or storage restrictions before shipping.
9. Help-centre pages on API keys and CSV export were only seen as search extracts; re-read them when the host is
   reachable.

## Sources

- Official OpenAPI bundle, `https://docs.trading212.com/_bundle/api.yaml` (also `.../_bundle/api.json?download`), as
  vendored in:
  - https://github.com/Kkkermit/Trading212.js/blob/ca3cf5b08992/openapi/trading212.json (provenance and SHA-256 in
    `openapi/SOURCE.md`, fetched 2026-11-08; hash verified);
  - https://github.com/RohanAnandPandit/trading212-mcp-server/blob/6215c7c9c0d5/docs/api.json (2026-11-29,
    semantically identical);
  - older snapshots for rate-limit history:
    https://github.com/samueljochem/trading212-sdk/blob/c0aa0d033a97/openapi.json (2026-06) and
    https://github.com/lmammino/t212/blob/026ec7eb2855/openapi/trading212.yaml (2026-10).
- Official API docs (rendered): https://docs.trading212.com/api *(blocked here; content checked via the bundle above)*.
- Trading 212 Labs agent skill (GitHub org `trading212-labs`, appears first-party but not verified):
  https://github.com/trading212-labs/agent-skills/blob/48164c8c00b6/plugins/trading212-api/skills/trading212-api/SKILL.md
- Help centre, API key: https://helpcentre.trading212.com/hc/en-us/articles/14584770928157-Trading-212-API-key
  *(search extract)*
- Help centre, CSV export: https://helpcentre.trading212.com/hc/en-us/articles/360016898917-Can-I-export-the-trading-data-from-my-account
  and CFD export: https://helpcentre.trading212.com/hc/en-us/articles/36243765206301-How-to-export-the-trading-data-from-my-CFD-account
  *(search extracts)*
- Community, API update thread: https://community.trading212.com/t/trading-212-api-update/87988 *(search extract)*
- Community, dividend withholding/FX requests: https://community.trading212.com/t/dividend-statement-foreign-tax-paid/1342
  *(search extract)*
- API terms: https://www.trading212.com/legal-documentation/API-Terms_EN.pdf *(not read)*
- cgt-calc Trading 212 CSV parser and fixtures:
  https://github.com/cgt-calc/capital-gains-calculator/blob/7c8dfced6392/cgt_calc/parsers/trading212.py
- GhostfolioSidekick Trading 212 parser:
  https://github.com/VibeNL/GhostfolioSidekick/blob/1e4b2059c455/Parsers/Trading212/Trading212Parser.cs
