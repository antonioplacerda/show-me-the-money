# Price sources: daily stock/ETF closes and EUR FX reference rates

Research for ticket #27, "Which sources give daily historical prices for stocks, ETFs and EUR FX rates?"
Written 2026-12-24.

Context: #12 settled on one daily table, `prices(commodity, quote, date, price, source)`. Crypto already comes from Binance klines and is out of scope here. This note covers the stock/ETF gap (Trading 212 holdings, US and EU listings) and the fiat FX gap (EUR reference rates).

> **How this was researched.** This session's network allowlist blocked direct fetches of every provider host: ecb.europa.eu, data-api.ecb.europa.eu, bportugal.pt, bpstat.bportugal.pt, stooq.com, finance.yahoo.com, alphavantage.co, twelvedata.com, eodhd.com, financialmodelingprep.com, tiingo.com, marketstack.com, finnhub.io, openfigi.com and euronext.com all failed at the proxy or in DNS. Facts were collected through web search instead, which returns indexed text from the official pages.
> Each claim is tagged:
> - **[P]**: from the provider's own page, as indexed by search (primary source, but not read live).
> - **[S]**: from a secondary source (library issue tracker, forum, API directory, blog).
> - **[V]**: needs a live check before building on it.
>
> Re-run the spot checks under "Open questions" once the hosts are allowed.

## TL;DR

- **FX: use the ECB reference rates. They are official, free, keyless and go back to 1999.** Use the SDMX data API, `https://data-api.ecb.europa.eu/service/data/EXR/D.<CCY>.EUR.SP00.A?format=csvdata`, with `startPeriod`/`endPeriod` and `updatedAfter` for incremental syncs. The fallback is the ECB's own `eurofxref-hist.zip` CSV. Banco de Portugal republishes the same ECB rates on BPstat, which gives a second, Portuguese-official host.
- **Stocks/ETFs: no free, official, keyless source covers both US listings and EU UCITS ETFs.** The free tiers of the reputable APIs (Twelve Data, FMP, Tiingo, Finnhub) are US-only or lock daily candles behind a paywall. Free tiers that do cover the EU are tiny: Marketstack allows 100 requests a month and EODHD 20 calls a day with 1 year of history.
- **Recommended stock/ETF primary: the Yahoo Finance v8 `chart` endpoint (unofficial).** It covers US and EU exchanges by ticker suffix, needs no key, returns both raw and adjusted closes, and names the quote currency. It is unofficial, unversioned, rate-limited per IP and for personal use only. That is acceptable for a single-household self-hosted app, but it must sit behind a provider interface.
- **Recommended fallback: EODHD** (official API, worldwide EOD coverage, ISIN search). Use the free key for occasional gap fills, or pay for an EOD plan if Yahoo breaks for good. A manual CSV import is the last resort. Stooq used to be the classic keyless fallback, but since about March 2026 it requires a CAPTCHA-issued API key and blocks scripted clients **[S]**, so it is no longer a good unattended fallback.
- **Identifiers:** Trading 212's API exposes `isin` and its own ticker (for example `AAPL_US_EQ`) **[P]**. Map ISIN to a listing ticker once, with OpenFIGI (free; an optional key raises the limits) **[P]**, then store the provider symbol per commodity. Allow a manual override.
- **Missing days:** store only the days a source actually publishes. Resolve "price on date D" as the latest row on or before D (carry the last close forward), with a staleness limit. The same rule covers FX on TARGET holidays.

## 1. Stocks and ETFs

### What we need

- Daily close for each holding, US listings (NASDAQ/NYSE) and EU listings (Xetra, LSE, Euronext; mostly UCITS ETFs).
- Lookup by ISIN and/or ticker. Trading 212 gives both.
- Enough history to cover the holding period, ideally from first purchase.
- Use that is lawful for a personal, self-hosted, non-redistributing app.
- The quote currency, which may not be EUR (USD, GBP/GBp, EUR).

### Candidate comparison

| Source | US | EU / UCITS | History | ISIN lookup | Key / free limits | Terms for personal use | Stability | Adjusted? |
|---|---|---|---|---|---|---|---|---|
| **Yahoo Finance `v8/finance/chart`** | Yes | Yes, by suffix (`.DE` Xetra, `.L` LSE, `.AS` Amsterdam, `.PA` Paris, `.MI` Milan) [S][V] | Decades for large US names; EU ETFs from listing | No official ISIN endpoint; the unofficial search endpoint sometimes matches ISINs [V] | No key. Limits unpublished; 429 per IP; keep below about 2 req/s [S] | Personal use only; Yahoo's official API closed in 2017 [S] | Unofficial, reverse-engineered; the chart endpoint needs no cookie/crumb, `quoteSummary` does [S] | Both: `close` (split-adjusted, not dividend-adjusted) and `indicators.adjclose` (splits and dividends) [P: Yahoo help SLN28256 on adj close; S: client code] |
| **Stooq CSV** (`stooq.com/q/d/l/?s=...&i=d`) | Yes (`.us`) | Partial (`.de`, `.uk`, ...) [V] | Long | No | **Since about March 2026 needs an `apikey` issued through an on-site CAPTCHA; there are reports of JS/proof-of-work bot checks and an undocumented daily quota ("Exceeded the daily hits limit", not HTTP 429)** [S] | No public API terms found | Scraping-grade; recently hardened against bots | Adjusted [V] |
| **Alpha Vantage** | Yes | Some international symbols (`.LON`, `.DEX`, ...) [S][V] | 20+ years (`outputsize=full`) | Symbol search only | Free key, **25 requests/day** [P]. `TIME_SERIES_DAILY_ADJUSTED` is premium [S] | Free tier allowed for personal use [V] | Official API | Unadjusted on the free tier; adjusted is premium [S] |
| **Twelve Data** | Yes | **Not on free Basic**: Basic covers US markets only; Europe starts at paid Grow [P/S] | Long | ISIN filter on symbol search (paid?) [V] | Free key, 8 credits/min, **800/day** [P] | Basic is "for evaluating the API only, not licensed for commercial use" [P] | Official API | Raw plus a separate adjustment parameter [V] |
| **EODHD** | Yes | Yes, 60+ exchanges, including XETRA, LSE, AS, PA [P] | Decades on paid plans; **free plan = 1 year** [P] | Yes: search API accepts ISIN [V] | Free key, **20 calls/day**, resets at midnight GMT [P]. Paid "EOD All World" plan for full coverage [P] | Free tier is for personal use; commercial use needs a business plan [S] | Official API | Both `close` and `adjusted_close` [V] |
| **Financial Modeling Prep** | Yes | Free tier is US-only, with many endpoints limited to a sample symbol list; UK/CA on Premium [P] | 5+ years (plan-dependent) | Yes, ISIN search [V] | Free key, **250 calls/day** [P] | Personal-use pricing page exists [P] | Official API | Both [V] |
| **Tiingo** | Yes (US equities/ETFs, back to 1962) [S] | No meaningful EU coverage [S] | Long | No | Free key: **50 req/hour, 1,000 req/day** [P] | Free for personal use [V] | Official API | Both (`close`, `adjClose`) [S] |
| **Marketstack** | Yes | Yes ("70+" or "2,700+" exchanges, depending on the page) [P/S] | **12 months on free** [P] | No | Free key, **100 requests/month** [P] | Paid plans for real use | Official API | Both [V] |
| **Finnhub** | Quotes yes | — | — | ISIN profile lookup | Free key, 60 calls/min, but **stock candles (daily history) are premium**; a free key gets "You don't have access to this resource" [S] | — | Official API | n/a on free |
| **Exchange feeds** (Deutsche Börse Data Shop / A7, Euronext) | — | Exchange-own data | Long | Yes | Paid; licences are non-transferable and non-sublicensable [P: DB Marketplace GTC] | Licensed products, overkill for one household | Official | Raw |
| **OpenFIGI** (mapping only) | — | — | — | **Yes: ISIN to FIGI, ticker and `exchCode`** | Free. No key: 25 mapping req/min, 5 jobs/request. With a free key: 25 req per 6 s, 100 jobs/request; key goes in the `X-OPENFIGI-APIKEY` header [P] | Free | Official API (Bloomberg) | n/a |

### Notes

- **UCITS ETFs are the deciding constraint.** Every free official API except EODHD and Marketstack is effectively US-only for daily history, and those two cap history (1 year) or volume (100 requests/month). Yahoo is the only free source with deep EU history.
- **Pick one listing per holding.** A UCITS ETF trades on several venues (for example Xetra in EUR, LSE in USD or GBp, Amsterdam in EUR) under different tickers. Use the listing Trading 212 actually trades, or failing that, a EUR listing. Trading 212's instrument metadata carries `isin`, `ticker` and the instrument currency [P]. Its rate limits are tight: about 1 request per 30–50 s on metadata, and sources disagree [P].
- **Currency of quote.** Yahoo returns `meta.currency`. LSE lines are often quoted in **GBp (pence)**, and finance tools commonly divide by 100. There are reports that the tag is wrong for some tickers [S]. Store the quote currency per commodity explicitly and normalise GBp to GBP at ingest.
- **Adjusted vs unadjusted.** For valuing holdings (units × price), use the **raw close**. Yahoo's `close` is already split-adjusted, so units must be split-adjusted the same way, or splits must be recorded as events. Dividend-adjusted closes (`adjclose`) are for total-return charts and should not be used for valuation or cost basis. Option: keep `close` in `prices`, and keep `adjclose` in a separate column or table only if return charts are wanted later.
- **Delisted tickers.** Yahoo generally drops history for delisted symbols [S][V]. EODHD markets delisted-ticker data [V]. Because we persist daily prices locally, history survives a later delisting as long as the job ran while the symbol was live. This is an argument for backfilling at the moment a holding is added.

## 2. EUR FX reference rates

### ECB euro foreign exchange reference rates

- **What they are:** daily reference rates of the euro against about 30 currencies, published **every working day at around 16:00 CET**, except on **TARGET closing days** [P]. On those days no rows exist; nothing is carried forward. The rates are "for information purposes only", and using them for transactions is discouraged [P].
- **Quotation:** units of foreign currency per 1 EUR (for example EUR/USD = 1.08 means 1 EUR = 1.08 USD).
- **SDMX data API (preferred):**
  - Daily series key: `EXR.D.<CCY>.EUR.SP00.A`. The parts are frequency D, currency, base EUR, type SP00 (reference rate) and variation A [P].
  - Example: `https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A?format=csvdata&startPeriod=2026-01-01&endPeriod=2026-12-31` [P].
  - Formats: `format=csvdata` or `format=jsondata`; SDMX-ML through the `Accept` header [P]. CSV always includes `TIME_PERIOD` and `OBS_VALUE` [P].
  - `detail=dataonly` drops attributes. `updatedAfter=<ISO 8601, percent-encoded>` returns only changed observations, which the ECB recommends for keeping a local database in sync [P].
  - Several currencies in one call: `D.USD+GBP+CHF.EUR.SP00.A` (standard SDMX key syntax) [V].
  - No key, free.
- **Flat files (fallback):** `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml` (today), `eurofxref-hist-90d.xml`, and `eurofxref-hist.zip`. The zip holds `eurofxref-hist.csv`, one row per date with one column per currency; `N/A` marks currencies not quoted on a date [S].
- **History depth:** from the euro's launch in January 1999 (first fixing 1999-01-04) [S][V]. Some currencies start later or stop early. For example, the RUB rate has been suspended since 2022-03-01 [P].
- **Data quality caveat:** between 2018-11-28 and 2019-01-24 some historical **PDFs** had wrong rates. CSV, XML and HTML were correct [P].
- **Reuse terms:** publicly available ESCB statistics may be reused **free of charge** provided the source is quoted and the data (including metadata) is not modified. Continuity is not guaranteed [P: ECB usage policy].

### Banco de Portugal

- BdP's daily exchange-rate series contain **the ECB euro reference rates**, plus rates against the Macau pataca (MOP) and Cape Verde escudo (CVE) that BdP sets itself [P: BdP methodology note "dm-cambiais"]. So it republishes the same numbers.
- Machine access is the **BPstat API** at `https://bpstat.bportugal.pt/data/v1/`, with endpoints for domains, datasets, series and observations [P]. Series IDs must be discovered through the API; the guide does not list them [P]. Daily FX is updated every business day per the BPstat release calendar [P].
- Useful as an **independent fallback host** and as the source the Portuguese tax authority points to. It adds nothing over the ECB for EUR crosses, except MOP and CVE.

### Tax rule (Portugal, IRS)

- **CIRS art. 23** sets that amounts in a currency without legal tender in Portugal are converted at the **official exchange rate ("cotação oficial") of the currency**, with sub-rules by situation [P: Portal das Finanças, CIRS art. 23].
- A binding ruling (PIV 29553) says the official rates "can be obtained from the Banco de Portugal website" and applies art. 23 to capital-gains conversion [P]. Since BdP's series are the ECB reference rates, **storing ECB rates satisfies the tax conversion need**.
- Details still to pin down: which date applies (acquisition date for cost, disposal date for proceeds), and what to do when that date has no fixing. The common practice is the last preceding published rate [V]. See Open questions.

## 3. Recommendation

### Stocks/ETFs

1. **Primary: Yahoo `v8/finance/chart`**, for example `https://query1.finance.yahoo.com/v8/finance/chart/<SYMBOL>?period1=<unix>&period2=<unix>&interval=1d&events=div,splits`.
   - Store `close`, record `meta.currency`, and normalise GBp.
   - Throttle to about 1 request/s and back off on 429.
   - One request returns the whole range, so a nightly sync is roughly one request per holding.
2. **Fallback: EODHD** (`/api/eod/<TICKER>.<EXCHANGE>`). This is the official path.
   - The free key (20 calls/day, last 12 months) is enough to patch a few missing days.
   - If Yahoo breaks permanently, the paid EOD plan restores deep history worldwide.
   - Its ISIN search can also replace or check OpenFIGI.
3. **Last resort: manual CSV import** (date, close), for broker statements or exchange websites.
4. Not recommended as automated sources:
   - Stooq (CAPTCHA key and bot checks).
   - Twelve Data, FMP and Tiingo free tiers (US-only).
   - Finnhub (candles are paid).
   - Alpha Vantage (25/day, adjusted series is premium). It is fine as an optional US-only fallback.
5. **Identifier mapping:** take ISIN and currency from Trading 212, query OpenFIGI with `idType=ID_ISIN` (filter by `exchCode` or currency), and derive a per-provider symbol (Yahoo `XXXX.DE`, EODHD `XXXX.XETRA`). Persist it in a `commodity → provider symbol` mapping that the user can edit.

### FX

1. **Primary: ECB data API** (`EXR/D.<CCY>.EUR.SP00.A`, CSV). Backfill once from 1999 or the first needed date, then sync nightly after about 16:30 CET with `updatedAfter`.
2. **Fallback: ECB `eurofxref-hist.zip`**. It has the same data, but the static-file path is served separately from the API. **Second fallback: BdP BPstat** series (same numbers, Portuguese-official).
3. Record `source = 'ecb'` (or `'bdp'`). Because the values are identical, either one satisfies the IRS conversion rule.

### Days without a quote

- Write rows only for published days. Do not synthesise weekend or holiday rows into `prices`.
- Lookups use **"last row with date ≤ D"** (carry the last close forward). Set a staleness bound, for example 5 business days for stocks and 4 calendar days for FX (long Easter weekends). When the bound is exceeded, flag the value as stale instead of silently reusing it.
- This also absorbs exchange-specific holidays: a US holiday is not a Xetra holiday, and TARGET days differ from both.

## Implications for the design

- **Provider interface:** `FetchDaily(symbol, from, to) → []{date, close, currency}`, with implementations for yahoo, eodhd, ecb, bdp and csv. `source` in `prices` records which one wrote each row. When sources conflict, prefer the configured primary and never overwrite a row from a higher-priority source.
- **Per-commodity metadata:**
  - ISIN
  - listing/exchange
  - quote currency (plus a GBp to GBP factor)
  - provider symbols
  - first date needed.
- **Quote direction for FX:** the ECB gives CCY per 1 EUR. Pick one convention for `prices(commodity, quote)`, for example `commodity=EUR, quote=USD, price=1.08`, and invert on read, or store `commodity=USD, quote=EUR` as 1/rate. Decide once; mixing directions is a classic bug.
- **Cross conversion:** a USD-quoted ETF valued in EUR needs `close_USD / EURUSD(date)`, both looked up with the same carry-forward rule.
- **Backfill on holding creation:** fetch the full history at the moment a commodity is added, before any delisting can make it unavailable.
- **Scheduling:** run FX after about 16:30 CET; run stocks after the US close (about 22:30 Lisbon time), or simply once overnight.

## Open questions

1. **[V] Live checks once hosts are allowed:**
   - Yahoo: EU suffixes and currencies for a sample UCITS ETF on `.DE`, `.L` and `.AS`, the GBp behaviour, and whether `close` is split-adjusted.
   - EODHD: free-tier scope (any ticker or demo tickers only?) and ISIN search on the free key.
   - ECB: first `TIME_PERIOD` for USD (expected 1999-01-04), and multi-currency key syntax.
   - BdP: series IDs for daily USD/GBP/CHF.
2. **Tax date rule:** for capital gains, confirm with the AT/CIRS text in force (Diário da República) which rate date applies to acquisition and disposal. Confirm whether the ECB reference rate (a mid rate) is acceptable where older art. 23 wording mentions "câmbio de compra". Confirm the rule for no-fixing days (previous day?).
3. **Yahoo terms risk appetite:** is "unofficial endpoint, personal use" acceptable for this project, or should the paid EODHD plan be primary from day one?
4. **Which listing to price a multi-listed ETF on:** the Trading 212 venue, or always a EUR line to avoid an FX hop?
5. **Do we want adjusted closes at all** (total-return charts), or only raw closes for valuation?

## Sources

All hosts below were **blocked for direct fetch** in this session. Content was read from search-indexed text.

**ECB**
- Euro foreign exchange reference rates (publication time, TARGET days, information-only notice, PDF errata, RUB suspension): https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html
- ECB Data Portal API, data endpoint and parameters: https://data.ecb.europa.eu/help/api/data
- ECB Data Portal API, examples (`csvdata`, `detail=dataonly`, `updatedAfter`): https://data.ecb.europa.eu/help/api/data-examples
- ECB Data Portal API, useful tips (CSV into R, `Accept` header): https://data.ecb.europa.eu/help/api/useful-tips
- EXR daily USD series page: https://data.ecb.europa.eu/data/datasets/EXR/EXR.D.USD.EUR.SP00.A
- Flat files index: https://www.ecb.europa.eu/stats/eurofxref/index.en.html
- ESCB statistics reuse policy: https://www.ecb.europa.eu/stats/ecb_statistics/governance_and_quality_framework/html/usage_policy.en.html
- [S] `eurofxref-hist.zip` usage and contents: https://rdrr.io/cran/bbk/src/R/ecb-euro-rates.R
- [S] `N/A` handling in the CSV: https://gist.github.com/yawaramin/44b741faaba52ccc592a34a6b2d4be36

**Banco de Portugal**
- BPstat API guide: https://bpstat.bportugal.pt/api/media/files/scripts/menu/api.html
- Exchange-rate methodology (ECB reference rates plus MOP/CVE): https://www.bportugal.pt/sites/default/files/dm-cambiais-pt.pdf
- BPstat 2026 release calendar: https://bpstat.bportugal.pt/static/files/Calendario_BPstat_data.html

**Portuguese tax**
- CIRS art. 23 (Portal das Finanças): https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/codigos_tributarios/cirs_rep/Pages/irs23.aspx
- Binding ruling PIV 29553: https://info.portaldasfinancas.gov.pt/pt/informacao_fiscal/informacoes_vinculativas/rendimento/cirs/Documents/PIV_29553.pdf
- [S] OCC practical guide on capital gains: https://occ.pt/sites/default/files/public/2025-05/Guia_Pratico_MAIS-VALIASMd3.pdf

**Stock/ETF providers**
- Yahoo help, "What is the adjusted close?": https://help.yahoo.com/kb/SLN28256.html
- [S] Yahoo chart client code (`adjclose`, events): https://jsr.io/@gadicc/yahoo-finance2/doc/modules/chart
- [S] yfinance issues (429, crumb): https://github.com/ranaroussi/yfinance/issues/2297
- [S] GBp pence handling: https://lists.gnucash.org/pipermail/gnucash-user/2025-March/115763.html and https://forum.portfolio-performance.info/t/yahoo-quoting-in-gbp-rather-than-gbp/21766
- [S] Stooq now requires an API key: https://github.com/pydata/pandas-datareader/issues/1012 and https://opserver.de/ubb7/ubbthreads.php?ubb=showflat&Number=489362
- Alpha Vantage free key and premium: https://www.alphavantage.co/support/ and https://www.alphavantage.co/premium
- [S] Alpha Vantage, daily adjusted is premium: https://docs.coupler.io/sources/category/finance-and-accounting/alpha-vantage/faq
- Twelve Data pricing: https://twelvedata.com/pricing and https://twelvedata.com/pricing-business
- EODHD plans and limits: https://eodhd.com/pricing, https://eodhd.com/help/limits and https://eodhd.com/help/plans
- FMP pricing: https://site.financialmodelingprep.com/api/pricing-md
- Tiingo docs and limits: https://api.tiingo.com/documentation and https://api.tiingo.com/products/iex-api
- Marketstack pricing: https://marketstack.com/pricing and https://marketstack.com/product
- [S] Finnhub candles premium: https://github.com/finnhubio/Finnhub-API/issues/546
- OpenFIGI API docs: https://www.openfigi.com/api/documentation
- Deutsche Börse Data Shop: https://mds.deutsche-boerse.com/mds-en/historical-data/deutsche-boerse-data-shop
- Deutsche Börse Marketplace GTC: https://console.marketplace.deutsche-boerse.com/assets/GTC_Marketplace_v1.1.pdf
- Trading 212 Public API (instruments metadata with `isin`, positions): https://docs.trading212.com/api/instruments-metadata/instruments.md and https://docs.trading212.com/api/positions/getpositions.md
