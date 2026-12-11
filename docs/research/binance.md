# Binance read-only API: what it shows about portfolio and history

Research for ticket #4. Date: 2026-12-11.

**How the sources were reached.** developers.binance.com (the API docs) and binance.com (the support FAQs) were **blocked from the research environment**. So the facts below come from these sources instead:

- Binance's own GitHub repos: `binance-spot-api-docs` (the spot REST docs and changelog, fetched 2026-12-11), `binance-connector-js` (official connectors, last commit 2026-12-11), `binance-api-swagger` and `binance-public-data`.
- The connector sources are generated from Binance's OpenAPI specs. For each endpoint they carry the doc text: path, weight, security type and notes. They are a first-party copy of developers.binance.com.
- Where a fact came only from a web-search summary of a developers.binance.com or binance.com page, it is marked **(search snippet)**. Check those before relying on them.

## TL;DR

- **Balances.** A read-only ("Enable Reading") key can get a full per-wallet balance picture:
  - `GET /sapi/v1/asset/wallet/balance` gives totals for every wallet (Spot, Funding, Earn, margin, futures, ...). Since Aug 2026, `needBalanceDetail=true` also returns per-asset balances in each wallet.
  - Dedicated endpoints give positions for Simple Earn flexible/locked, ETH/SOL staking, On-chain Yields, BFUSD/RWUSD and the Funding wallet.
- **History.** All of it is reachable, but in **short time windows**, so a backfill is a slow crawl:
  - Spot trades must be fetched **per symbol** (`/api/v3/myTrades`). Use `fromId` paging, because time-range queries are limited to 24 h.
  - Deposits and withdrawals: 90-day windows.
  - Convert and Simple Earn subscriptions/redemptions/rewards: 30-day windows.
  - Staking: 3-month windows.
  - Dust log: only the last 100 records, and only after 2020-12-01.
  - Daily snapshots: only the last month.
  - Fiat deposits/withdrawals and card buys: separate `/sapi/v1/fiat/*` endpoints.
- **Prices.** Klines (`/api/v3/klines`, weight 2, up to 1000 candles per call, intervals from `1s` to `1M`) give historical prices for any listed pair. data.binance.vision has bulk archives of the same data, which covers delisted pairs. To value in EUR, use EUR-quoted pairs where they exist, or go through USDT/USDC and an EUR/USDT-type pair.
- **Limits.** `/api/*` endpoints share **6000 weight/min per IP**. Under `/sapi/*`, **each endpoint** has its own limit: 12 000/min per IP or 180 000/min per UID (search snippet). A read-only key needs no IP whitelist. Every other permission (trading, withdrawals) requires one.
- **Gaps.** These cannot be fully rebuilt from the API:
  - Old dust conversions (more than 100 back, or before 2020-12).
  - Trades on symbols that no longer appear in `exchangeInfo` (you cannot list them).
  - Anything outside per-endpoint lookback caps: Pay 18 months, C2C 6 months, universal transfers 6 months.
  - A clean cost-basis "opening position" for an old account.

  The web UI's account-statement / Report Center CSV export, which has a 1-year range per file, is the backstop for these.

## 1. Key permissions and security

- **Permission flags.** `GET /sapi/v1/account/apiRestrictions` (weight 1) returns the key's flags: `ipRestrict`, `enableReading`, `enableWithdrawals`, `enableInternalTransfer`, `enableMargin`, `enableFutures`, `permitsUniversalTransfer`, `enableVanillaOptions`, `enableFixApiTrade`, `enableFixReadOnly`, `enableSpotAndMarginTrading`, `enablePortfolioMarginTrading`. The app can call this at startup and **refuse to run if anything beyond `enableReading` is on** (`clients/wallet/src/rest-api/types/get-api-key-permission-response.ts`).
- **Security types.** Endpoints are `NONE` (public), `TRADE`, `USER_DATA` or `USER_STREAM`. Everything below is `USER_DATA` or `NONE`, so a reading-only key is enough. By default an API key cannot `TRADE` (spot `rest-api.md`, "Request Security").
- **Signing.**
  - Signed requests carry `timestamp` and `signature`.
  - `recvWindow` defaults to 5000 ms; the maximum is 60 000 ms.
  - Supported key types are HMAC, RSA and Ed25519.
  - Timestamps may be given in milliseconds or microseconds.
  - So the server clock must be roughly in sync (NTP).
- **IP restriction.**
  - Since 2023-01-30, a key with **unrestricted IP can only have [Enable Reading]**. Withdrawals require an IP restriction (Binance FAQ 360002502072, search snippet).
  - Some users of unrestricted keys got "inactive key will be deleted" warnings. Per a third-party thread, these were aimed at keys with trading enabled. This is unverified: treat it as a risk and keep the key in regular use. A daily sync does that.
  - If a whitelist is wanted, the app's egress IP is the home or VPS public IP, not a Tailscale address.
- **Rate-limit headers.** Every response carries rate-limit usage headers (`X-MBX-USED-WEIGHT-1M` for `/api`, `X-SAPI-USED-IP-WEIGHT-1M` / `X-SAPI-USED-UID-WEIGHT-1M` for `/sapi`).

## 2. Balances across wallets

| Need | Endpoint | Weight | Notes |
|---|---|---|---|
| Total per wallet, with optional per-asset detail | `GET /sapi/v1/asset/wallet/balance?quoteAsset=…&needBalanceDetail=true` | 60 (IP) | Returns `[ {walletName, activate, balance, assetBalances:[{asset, free, locked, freeze, withdrawing, btcValuation}]} ]`. `needBalanceDetail`/`assetBalances` were **added 2026-08-20** (connector 22.2.0). Wallet names come from the docs example (Spot, Funding, Cross Margin, Isolated Margin, USDⓈ-M / COIN-M Futures, Earn, Options, Trading Bots, Copy Trading). The full list could not be checked against the live page. |
| Spot balances | `GET /api/v3/account?omitZeroBalances=true` | 20 | `free`/`locked` per asset. |
| Spot assets, positive only, with BTC valuation | `POST /sapi/v3/asset/getUserAsset` | 5 | Fields: `free`, `locked`, `freeze`, `withdrawing`, `btcValuation`. |
| Funding wallet | `POST /sapi/v1/asset/get-funding-asset` | 1 | Notes say it covers Binance Pay, Card, Gift Card and Stock Token business assets. |
| Simple Earn summary | `GET /sapi/v1/simple-earn/account` | 150 | `totalAmountInBTC/USDT`, `totalFlexibleAmountIn*`, `totalLockedIn*`. |
| Simple Earn flexible positions | `GET /sapi/v1/simple-earn/flexible/position` | 150 | Paged (`current`, `size`; size default 10, max 100). Fields include `totalAmount`, `cumulativeTotalRewards`, `latestAnnualPercentageRate`, `collateralAmount`, `autoSubscribe`. |
| Simple Earn locked positions | `GET /sapi/v1/simple-earn/locked/position` | 150 | Paged. Locked staking now lives here; the legacy `/sapi/v1/staking/*` family is gone from the current connectors. |
| ETH staking (WBETH) | `GET /sapi/v2/eth-staking/account` | 150 | |
| SOL staking (BNSOL) | `GET /sapi/v1/sol-staking/account` | 150 | |
| On-chain Yields | `GET /sapi/v1/onchain-yields/account`, `…/locked/position` | 50 | |
| Soft staking | `GET /sapi/v1/soft-staking/list` | — | Rewards history is at `…/history/rewardsRecord`. |
| BFUSD / RWUSD | `GET /sapi/v1/bfusd/account`, `GET /sapi/v1/rwusd/account` | — | Newer Earn products in the Simple Earn connector. |
| Margin / futures (if ever used) | `/sapi/v1/margin/account`, `/sapi/v1/margin/isolated/account`; futures through the `fapi`/`dapi` hosts | — | Out of scope unless used. |
| Daily snapshot | `GET /sapi/v1/accountSnapshot?type=SPOT\|MARGIN\|FUTURES` | **2400** | Only the **last month**, at most 30 days per query. Useful for a recent daily balance series. No backfill. |

Note: older docs and community knowledge say flexible-Earn holdings show up as `LD`-prefixed assets in some spot views. This was not confirmed in current sources. Rely on the Earn endpoints, not on that convention.

## 3. History (for the ledger and cost basis)

| Event type | Endpoint | Weight | Window / depth / paging |
|---|---|---|---|
| Spot trades | `GET /api/v3/myTrades` | 20 (5 with `orderId`, since 2025-04) | **`symbol` is required.** `startTime`–`endTime` ≤ 24 h. `fromId` paging, ≥ id; start at `fromId=0` to walk the full history; `limit` up to 1000. Fields: `price`, `qty`, `quoteQty`, `commission`, `commissionAsset`, `time`, `isBuyer`, `isMaker`. |
| Orders | `GET /api/v3/allOrders` | 20 | Per symbol, 24 h time window. Not needed for the ledger: trades are enough. |
| Convert | `GET /sapi/v1/convert/tradeFlow` | 3000 (UID) | `startTime` and `endTime` both required, at most 30 days apart. `limit` default 100, max 1000. |
| Dust → BNB | `GET /sapi/v1/asset/dribblet` | 1 | **Only the last 100 records, and only after 2020-12-01.** Has a `targetAsset` field since a 2026 schema change. |
| Crypto deposits | `GET /sapi/v1/capital/deposit/hisrec` | 1 | Window < 90 days; walk backwards. `offset`/`limit` paging. `includeSource=true` adds the source address. |
| Crypto withdrawals | `GET /sapi/v1/capital/withdraw/history` | 18 000 (UID), 10 req/s | Window < 90 days. `offset`/`limit` paging. `network` may be missing on old records. |
| Fiat deposits/withdrawals | `GET /sapi/v1/fiat/orders?transactionType=0\|1` | **45 000 (UID)** | Default is the last 30 days. `page`/`rows` paging; rows default 100, max 500. |
| Fiat card / bank buys and sells | `GET /sapi/v1/fiat/payments?transactionType=0\|1` | 1 | Default 30 days. `paymentMethod` is returned for buys. |
| Internal transfers between wallets | `GET /sapi/v1/asset/transfer?type=…` | 1 | **Only the last 6 months.** Default 7 days. Needs one `type` per direction (e.g. `MAIN_FUNDING`). |
| Asset dividends / airdrops / distributions | `GET /sapi/v1/asset/assetDividend` | 10 | At most 180 days per query. `limit` default 20, max 500. Records carry `enInfo`, e.g. "BHFT distribution". |
| Simple Earn flexible: subscriptions, redemptions, rewards | `GET /sapi/v1/simple-earn/flexible/history/{subscriptionRecord,redemptionRecord,rewardsRecord}` | 150 each | **≤ 30 days per query.** Paged (`current`/`size`). Rewards `type` = `BONUS`/`REALTIME`/`REWARDS`/`ALL`. |
| Simple Earn locked: subscriptions, redemptions, rewards | `GET /sapi/v1/simple-earn/locked/history/{subscriptionRecord,redemptionRecord,rewardsRecord}` | 150 each | ≤ 30 days per query. Paged. |
| ETH / SOL staking, WBETH / BNSOL rewards, wrap / unwrap | `/sapi/v1/eth-staking/eth/history/*`, `/sapi/v1/sol-staking/sol/history/*` | 150 | ≤ 3 months per query. |
| On-chain Yields, soft staking rewards | `/sapi/v1/onchain-yields/locked/history/*`, `/sapi/v1/soft-staking/history/rewardsRecord` | 50 | ≤ 3 months per query (soft staking). |
| Binance Pay | `GET /sapi/v1/pay/transactions` | 3000 (UID) | ≤ 90 days per query. **Only the last 18 months.** |
| P2P (C2C) | `GET /sapi/v1/c2c/orderMatch/listUserOrderHistory` | 1 | ≤ 30 days per query. **Only the last 6 months.** |
| Trade fees | `GET /sapi/v1/asset/tradeFee` | 1 | Current fees only. Actual fees per fill come from `myTrades.commission`. |

**History depth.** The connector notes give the **window size** but, for most endpoints, no **maximum lookback**. Exceptions: Pay (18 months), C2C (6 months), universal transfers (6 months), dust (100 records, after 2020-12-01) and snapshots (1 month). How far back deposits, Earn and convert go is **not stated** and must be found by probing a real account.

**Finding which symbols to query.** `myTrades` is per symbol and there is no "all trades" endpoint. The app must build its candidate symbols from assets ever held:

1. Current balances, deposits, withdrawals, convert and dust records give a set of assets.
2. Cross that set with `exchangeInfo` symbols to get candidate pairs.
3. Call `myTrades` with `fromId=0` on each candidate.

A brute-force pass over every symbol (several thousand × weight 20, against 6000/min) takes tens of minutes. That is acceptable for a one-off backfill. **Delisted symbols** are not in `exchangeInfo`, so they cannot be found this way.

## 4. Prices (EUR valuation)

- **Current prices.**
  - `GET /api/v3/ticker/price`: weight 2 for one symbol, 4 for a list or all symbols.
  - `GET /api/v3/avgPrice`.
  - `/sapi/v1/asset/wallet/balance` takes `quoteAsset` to value a whole wallet. Which quote assets it accepts was not documented in the sources reached; BTC/USDT-style values are certain, EUR is not.
- **Historical prices.**
  - `GET /api/v3/klines` and `uiKlines`: weight 2, `limit` up to 1000.
  - Intervals: `1s 1m 3m 5m 15m 30m 1h 2h 4h 6h 8h 12h 1d 3d 1w 1M`.
  - `timeZone` shifts how intervals are bucketed, but `startTime`/`endTime` are always UTC.
  - Daily closes for one pair over 5 years take about 2 calls.
- **Bulk and delisted pairs.** https://data.binance.vision has daily and monthly zip archives of the same `/api/v3/klines` data for all symbols, each with a SHA-256 `.CHECKSUM` file. New daily files appear the next day. This is the source for **delisted pairs** and cheap backfill. It is public data, no key needed.
- **EUR route.** EUR-quoted spot pairs (e.g. `BTCEUR`) and an EUR/stablecoin pair exist on Binance but were **not checked live** (`exchangeInfo` was not fetched). Plan for a fallback: asset → USDT (or USDC) → EUR, using an EUR/USD rate from the app's own FX source (e.g. ECB).

## 5. Rate limits

- **`/api/*` (spot).**
  - `exchangeInfo.rateLimits` gives `REQUEST_WEIGHT` 6000 per minute, plus ORDERS limits that are irrelevant here.
  - Limits are **per IP**, not per key.
  - A 429 means back off and respect `Retry-After`. Repeated 429s lead to a **418 IP ban that grows from 2 minutes to 3 days**.
- **`/sapi/*` (wallet, Earn, convert, fiat).**
  - Each endpoint is marked IP-limited or UID-limited.
  - **Each endpoint has its own independent** 12 000/min (IP) or 180 000/min (UID) budget (search snippet of the developers.binance.com "General Info" page).
  - Breaking `/sapi` limits returns 429. Per the snippet, the 418 ban does not apply there.
  - Examples: withdraw history 18 000 UID weight gives about 10 calls/min. Fiat orders 45 000 UID weight gives **about 4 calls/min**. Earn history at weight 150 gives about 80 calls/min per endpoint.
- **Daily sync cost.** A daily incremental sync is cheap. A full backfill must be throttled per endpoint. Example: 5 years of Earn rewards in 30-day windows is about 60 calls per endpoint, roughly 1 minute. Fiat orders over 5 years in 30-day windows is about 60 calls, roughly 15 minutes.

## 6. What the API cannot rebuild, and the statement export

Cannot be rebuilt, or not reliably:

- Dust conversions beyond the last 100, or before 2020-12-01.
- Universal transfers older than 6 months. These matter less, because internal transfers do not change total holdings.
- Pay history older than 18 months; C2C older than 6 months.
- Trades on delisted symbols. They are hard to find, unless the symbol is already known from other records; then `myTrades` on it may still work, which is untested.
- Daily balances older than 1 month: no snapshot backfill.
- Retired products (old "Savings" / "Locked Staking" / "Launchpool" records from before Simple Earn) may not appear in today's endpoints.

**The export.** Binance's web UI has account statements: Wallet → Transaction History → "Generate all statements", and the Report Center (Transaction Record, Distribution Record, Fiat, Auto-Convert, ...).

- What can be confirmed (search snippets of Binance FAQs plus third-party guides):
  - About **one year per generated file**; older periods go through the Report Center.
  - Results can take hours.
  - Some exports have **monthly quotas** (5 per month cited for spot trade history).
- The column layout (the commonly cited `UTC_Time, Account, Operation, Coin, Change, Remark` format) **could not be confirmed** from a primary source.
- Conclusion: the CSV export should be supported as a **one-time import for history before the API window**, and the API used for ongoing sync.

## Implications for the design

1. **Key setup check.** Ask for a reading-only key. At startup, call `/sapi/v1/account/apiRestrictions` and **refuse to run if anything but `enableReading` is true**. An IP whitelist is optional for reading-only keys. If used, it must be the public egress IP, not Tailscale.
2. **Balance sync.** One call to `/sapi/v1/asset/wallet/balance?needBalanceDetail=true` gives every wallet's per-asset balances. Use the Earn and staking position endpoints for detail: APR, locked terms, accrued rewards. Map each Binance wallet to a sub-account in the ledger, e.g. `Assets:Crypto:Binance:Spot`, `…:Earn:Flexible`, `…:Earn:Locked`, `…:Staking:ETH`.
3. **Ledger events.** Each history endpoint becomes a double-entry pattern:
   - trade: two legs plus a fee in `commissionAsset`;
   - convert: two legs, fee built into the rate;
   - dust: many small assets to BNB, plus a service charge;
   - deposit / withdrawal: transfer to or from an external account, plus a network fee;
   - fiat deposit / withdrawal / card buy: EUR bank ↔ Binance;
   - Earn subscribe / redeem: transfer Spot/Funding ↔ Earn, no gain;
   - Earn / staking / dividend rewards: **income** valued at the time received.
   - Store Binance's IDs (tradeId, orderId, tranId, txId, purchaseId) as source references so a re-sync never creates duplicates.
4. **Sync engine.** Needs a per-endpoint cursor. A `(endpoint, symbol/asset, last_time or last_id)` table works, together with window walking (24 h, 30 days, 90 days, 3 months) and per-endpoint rate limits that read the `X-SAPI-USED-*` headers. A slow backfill, run once, followed by a daily incremental sync.
5. **Cost basis.** Cost basis is computed in the app (FIFO or weighted average, per the tax decision) from trades, converts, dust, fiat buys and rewards. Each non-EUR leg needs an EUR price at the event time. Use klines (1m or 1h close) or the data.binance.vision archives, with a USDT→EUR fallback. Cache prices locally.
6. **Statement CSV import.** Plan a one-time importer for Binance statement CSVs to fill history before the API window (old dust, old Earn, delisted symbols, opening balances). Also consider an "opening balance as of date X" journal entry as the simplest fallback.
7. **Reconciliation.** After each sync, compare the ledger-derived balance per asset per wallet with `/sapi/v1/asset/wallet/balance`. Flag differences for manual review instead of auto-correcting.

## Open questions / unknowns

- Exact maximum lookback for deposit, withdraw, convert, fiat and Simple Earn history. Not stated in the sources reached; probe on a real account.
- Full list of `walletName` values, and whether `quoteAsset=EUR` is accepted by `/sapi/v1/asset/wallet/balance`.
- Which EUR spot pairs are live today. `exchangeInfo` was not checked; api.binance.com was not reached.
- Which Binance legal entity the EU user is on, e.g. a local EU entity rather than binance.com global. The connector has `/sapi/*/localentity/*` travel-rule deposit and withdraw history endpoints for some regions. Confirm the standard `/capital/*` endpoints return full data for the account's region.
- Whether `myTrades` still returns data for delisted symbols.
- Whether history from before Simple Earn (legacy Savings / Staking / Launchpool) is reachable by API at all.
- Statement / Report Center CSV: exact columns, range limit per file, and monthly quota for Binance global. Only secondary sources and other-region FAQs were found.
- Whether unrestricted-IP reading-only keys can be auto-deleted after inactivity. Conflicting reports.
- The SAPI per-endpoint limit figures (12 000 IP / 180 000 UID per minute) come from a search snippet. Confirm on developers.binance.com (Wallet → General Info) when it can be reached.

## Sources

Primary, fetched 2026-12-11:

- Spot REST API docs (limits, security, klines, myTrades, account, ticker): https://github.com/binance/binance-spot-api-docs/blob/master/rest-api.md
- Spot API changelog (myTrades weight change 2025-04-07; microsecond timestamps): https://github.com/binance/binance-spot-api-docs/blob/master/CHANGELOG.md
- Official JS connectors, generated from Binance's OpenAPI specs, with per-endpoint doc text: https://github.com/binance/binance-connector-js
  - Wallet (balances, assets, dust, dividends, transfers, capital deposit/withdraw, API key permissions): `clients/wallet/src/rest-api/modules/{account,asset,capital}-api.ts`; changelog `clients/wallet/CHANGELOG.md` (22.2.0, 2026-08-20: `needBalanceDetail`)
  - Simple Earn (flexible/locked positions and history, BFUSD, RWUSD): `clients/simple-earn/src/rest-api/modules/*.ts`
  - Staking (ETH, SOL, soft staking, On-chain Yields): `clients/staking/src/rest-api/modules/*.ts`
  - Convert: `clients/convert/src/rest-api/modules/trade-api.ts`
  - Fiat: `clients/fiat/src/rest-api/modules/api.ts`
  - Pay: `clients/pay/src/rest-api/modules/api.ts`
  - C2C: `clients/c2c/src/rest-api/modules/*.ts`
- Binance OpenAPI spec (paging defaults: `size` default 10 / max 100, `rows` default 100 / max 500, dividend `limit` max 500, convert `limit` max 1000): https://github.com/binance/binance-api-swagger/blob/master/spot_api.yaml
- Binance public market data archive: https://github.com/binance/binance-public-data and https://data.binance.vision/

From search snippets only (pages not directly reachable from the research environment):

- Wallet General Info (SAPI per-endpoint 12 000 IP / 180 000 UID per minute; 429 on /sapi): https://developers.binance.com/docs/wallet/general-info
- How to Create API Keys on Binance (reading-only for unrestricted IP since 2023-01-30; IP restriction required for withdrawals): https://www.binance.com/en/support/faq/360002502072
- How to Use Binance Account Statements (1-year range; Report Center): https://www.binance.com/au/support/faq/e12bc83ec9ba4e96a076d2b4a4419182
- How to Download Spot Trading Transaction History Statement (export quotas): https://www.binance.com/en-JP/support/faq/detail/e4ff64f2533f4d23a0b3f8f17f510eab
- Third-party report on inactive-key deletion warnings (unverified): https://feedback.cointracker.io/features/p/binance-api-key-whitelisting
