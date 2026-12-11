# Enable Banking API for ActivoBank and Revolut

Research for ticket #3. Researched 2026-12-11.

> **How this was researched, and how far to trust it.** This session's network did not allow
> `enablebanking.com`, `api.enablebanking.com`, `developer.revolut.com` or `eur-lex.europa.eu`,
> so those pages could not be opened directly. What we have comes from three places:
> 1. **Read in full:** Enable Banking's official code-samples repo,
>    `github.com/enablebanking/enablebanking-api-samples` (last commit 2026-03-30): Go, Python and
>    JS samples plus the official Postman collection.
> 2. **Search-engine excerpts of first-party pages:** the Enable Banking API reference, FAQ, market
>    pages, changelogs and status pages, Revolut's developer docs, and the EBA Q&A. These are
>    labelled *(excerpt)*. The wording is quoted from the search index, so it is close to the source
>    but was not read on the page itself.
> 3. **Community reports:** GitHub issues in open-source apps that use Enable Banking. These are
>    labelled *(community)* and only describe how banks behave in practice.
>
> Anything marked *(unverified)* should be checked against the live API reference and a real
> `GET /aspsps` response before the design depends on it. That takes one call with the existing app key.

## TL;DR

- **Auth:** the app signs its own RS256 JWT with the application's private key (`kid` = application
  ID, `iss` = `enablebanking.com`, `aud` = `api.enablebanking.com`). The token is sent as `Authorization: Bearer`.
  There are no OAuth client secrets and no refresh tokens.
- **Consent flow:** `POST /auth` (bank, `valid_until`, redirect URL, `psu_type`) → the user does SCA at the bank →
  the redirect returns a `code` → `POST /sessions` returns a `session_id` and the accounts. The consent lasts until
  `valid_until`, which can be at most the bank's `maximum_consent_validity`. That is **usually 180 days**, and it is
  180 days for Revolut. Enable Banking's own default went from 90 to 180 days in Oct 2025.
  **Consents cannot be renewed in place.** To renew, the user does a new `POST /auth` with fresh SCA, which
  creates a new session. Account `uid`s are scoped to a session. Use `identification_hash` to recognise
  the same account across sessions.
- **Data:** `GET /accounts/{uid}/details`, `/balances` and `/transactions` (paged by `continuation_key`,
  filtered by `date_from`/`date_to`/`transaction_status`, with `strategy=default|longest`).
  Transactions carry `entry_reference`, `transaction_id`, amount + `credit_debit_indicator`, `status`
  (BOOK/PDNG/HOLD/SCHD/CNCL/RJCT/OTHR), `booking_date`/`value_date`/`transaction_date`, creditor/debtor
  names and accounts, `remittance_information[]` and `bank_transaction_code`. Which fields are filled depends on the bank.
- **History depth:** full history is often available only for a **short window right after SCA**. For Revolut
  that window is **5 minutes**. After it, many banks return only the **last 90 days**. Fetch with `strategy=longest`
  straight after `POST /sessions`.
- **Rate limits:** PSD2 RTS Art. 36(5) allows **4 unattended (background) fetches per 24 h**. Revolut counts
  them per account, per endpoint and per consent. Requests that carry PSU headers (`Psu-Ip-Address`, `Psu-User-Agent`)
  count as user-present and are not capped. The headers must be truthful, so cron jobs must not send them.
  When the limit is hit, the error is `ASPSP_RATE_LIMIT_EXCEEDED`, and Enable Banking advises retrying after 6 hours.
- **Standing orders / scheduled payments / direct-debit mandates:** **the Enable Banking AIS API does not expose
  them.** No such endpoint was found. Revolut's own Open Banking API has them, but Enable Banking does not pass them through.
  The only forward-looking signal is that a bank *may* return transactions with status `SCHD`. The forecast has to infer
  recurrence from the transaction history.
- **Coverage:** **Revolut** is listed (AIS + PIS, production), registered under **Lithuania (LT)**, with a
  separate **RevolutBusiness** entry. **ActivoBank (PT)** is listed as AIS, production, and recent community
  reports show it working. ActivoBank's `entry_reference` is reported to be stable, but card authorisations
  show up twice: once as an authorisation and again when booked.

---

## 1. Auth model for an existing application

**Application keys.** You register an application in the Enable Banking Control Panel. If the key is
generated in the browser, the private key downloads as `<application-id>.pem`
([samples README](https://github.com/enablebanking/enablebanking-api-samples)). Each app has a list of allowed
`redirect_urls`. The Python sample reads `app["redirect_urls"][0]` from `GET /application`.

**JWT.** This was read directly in the official samples (`go_example/utils.go`, `python_example/account_information.py`,
Postman pre-request script):

```text
header:  {"alg":"RS256","typ":"JWT","kid":"<application-id>"}
payload: {"iss":"enablebanking.com","aud":"api.enablebanking.com","iat":<now>,"exp":<now+N>}
```

- The Go and Python samples use `exp = iat + 3600`. The Postman collection uses `iat + 300`. The maximum allowed
  lifetime was not confirmed. It is often cited as 24 h *(unverified)*. Minting a short-lived token for each sync run is cheap.
- `aud` must be a plain string. One project got `401 "JWT audience is not valid"` when its library sent an
  array *(community, [kronkoll PR #50](https://github.com/johanpearson/kronkoll/pull/50))*.
- `GET /application` returns the application that matches the JWT's `kid`. It is useful as a health check.
- Base URL: `https://api.enablebanking.com`. Sandbox and production are separate applications on the same API.

**Restricted ("linked accounts") mode.** A production application can be activated without a contract.
You do this by linking your own bank accounts in the Control Panel. The app then shows as "Restricted" but
"Active". In this mode data retrieval is limited to the linked accounts, and it is meant for one's own and
internal use. Community guides describe it as free for personal use
*(excerpt, [Control Panel docs](https://enablebanking.com/docs/api/control-panel/); community,
[Firefly III importer docs](https://docs.firefly-iii.org/tutorials/data-importer/eb/))*. Gotchas:
- A session authorised against an account that was not linked returns **zero accounts**. The API does not say
  whether the app is in restricted mode *(community, picsou-finance #752)*.
- A restricted app accepts only the bank **and country** under which the accounts were linked. Asking for
  Revolut under CZ when it was linked under LT returns `WRONG_ASPSP_PROVIDED`
  *(community, [hearthlog PR #25](https://github.com/hearthlog/hearthlog-module-finance/pull/25))*.

## 2. Session and consent flow, consent lifetime, renewal

Read directly in the official samples and Postman collection:

1. `GET /aspsps` (optional query `country`, `psu_type`, `service`) lists the banks with their capabilities.
2. `POST /auth` with this body:
   ```json
   {"access": {"valid_until": "2027-06-01T00:00:00+00:00"},
    "aspsp": {"name": "<bank name>", "country": "PT"},
    "state": "<random uuid>", "redirect_url": "<registered url>", "psu_type": "personal"}
   ```
   The response contains `url`. The user opens it and does SCA at the bank.
3. The bank redirects to `redirect_url?code=...&state=...`.
4. `POST /sessions` with `{"code": "..."}` returns `session_id` and `accounts[]`. Each account has a `uid`, an
   `identification_hash` and account identifiers.
5. `GET /sessions/{session_id}` returns the stored session (status, accounts, validity).
   `DELETE /sessions/{session_id}` revokes it *(path from community clients; unverified)*.

**Consent lifetime.**
- `valid_until` cannot be later than the bank's `maximum_consent_validity`. `GET /aspsps` returns that value in
  **seconds**, and it is "usually 180 days" *(excerpt, [FAQ](https://enablebanking.com/docs/faq/);
  [changelog Jul 2023](https://enablebanking.com/blog/2023/08/20/changelog-july-2023))*.
- In Oct 2025 Enable Banking moved the default consent validity for its integrations from 90 to 180 days
  *(excerpt, [changelog Oct 2025](https://enablebanking.com/blog/2025/11/05/enable-banking-changelog-october-2025))*.
- `/aspsps` reports 15 552 000 s (180 days) for Revolut *(community, [Sure #2854](https://github.com/we-promise/sure/issues/2854),
  [Actual #9548](https://github.com/actualbudget/actual/issues/9548))*. The value for ActivoBank was not found.
- Under PSD2 the EEA ceiling is 180 days, after the RTS amendment by Delegated Reg. 2022/2360 (applicable from
  25 Jul 2023). The UK ceiling is 90 days. The EUR-Lex text was not reachable.
- Consents can end **early**. Banks revoke them, or the user revokes them in the bank app. Enable Banking then
  returns `401` with error `EXPIRED_SESSION` or `REVOKED_SESSION` (there is also `CLOSED_SESSION`) even though
  `valid_until` has not passed *(community, [casa-specialist-finance #100/#102](https://github.com/bonzanni/casa-specialist-finance/issues/100))*.
  Per the FAQ, branch on the **error code**, not on the HTTP status *(community citing FAQ, freenary PR #340)*.
- Session statuses include `AUTHORIZED`, `EXPIRED` and `REVOKED` *(excerpt, API reference)*.

**Renewal.** No refresh endpoint was found. Renewing means a new `POST /auth`, a new SCA and a new session.
Implications:
- Account `uid` "is valid only until the session to which the account belongs is in the AUTHORIZED status".
  A new session issues new `uid`s *(excerpt, [API reference](https://enablebanking.com/docs/api/reference/))*.
- `identification_hash` is "for matching accounts between multiple sessions" *(excerpt via community)*. It survives
  reauthorisation. Use it, not `uid`, as the stable connector-side account key. Passing the hash to data
  endpoints fails with `422`. Data calls need the `uid` *(community, [Firefly III #12151](https://github.com/firefly-iii/firefly-iii/issues/12151))*.
  Securo says the hash is not guaranteed unique *(community, unverified)*. In May 2026 Enable Banking added a
  second hash, based on the account number alone, for accounts without a currency
  *(excerpt, [changelog May 2026](https://enablebanking.com/blog/2026/06/12/enable-banking-changelog-may-2026))*.
- If dedup ids are built from `uid`, every row without an `entry_reference` is duplicated on reauth
  *(community, securo #2193)*.

## 3. Endpoints: accounts, balances, transactions

| Endpoint | Notes |
|---|---|
| `GET /accounts/{uid}/details` | Account details (name, IBAN, currency, product, etc.) |
| `GET /accounts/{uid}/balances` | List of balances. There is no date parameter, so historical balances "cannot be directly retrieved" *(excerpt)* |
| `GET /accounts/{uid}/transactions` | Query: `date_from`, `date_to`, `continuation_key`, `transaction_status`, `strategy` |
| `GET /accounts/{uid}/transactions/{transaction_id}` | Transaction details *(path from community clients)* |

**Balances.** Each balance has a `balance_type` (ISO 20022 codes) and an amount, and may have a `reference_date`.
The reference lists codes including `CLBD` (ClosingBooked), `ITAV` (InterimAvailable), `XPCD` (Expected),
`ITBD`, `OPBD` and others, 12 in total according to a community PR *(excerpt; community [Sure PR #3739](https://github.com/we-promise/sure/pull/3739))*.
Which types appear depends on the bank, so the design needs its own priority order. Revolut's reported
balance **includes pending card authorisations** *(community, newmancu/sure #314)*.

**Transactions: pagination.** Keep calling with the returned `continuation_key` until it is absent or empty
(official Python sample). Fetch pages in order. With `strategy=longest` a page can be **empty and still have
a continuation key** *(excerpt, FAQ)*.

**Transactions: `strategy`** *(excerpt, [FAQ](https://enablebanking.com/docs/faq/))*:
- `default` (or omitted): the range is used exactly as given. If the bank can't serve it, the response is `422 WRONG_TRANSACTIONS_PERIOD`.
- `longest`: Enable Banking looks for the earliest transaction the bank will return. `date_from` is only a hint and `date_to` is ignored.
  This mode never raises a period error, and it "may use extra ASPSP calls", which count against the daily limit.
  Enable Banking recommends `longest` for the first fetch and `default` for incremental fetches.
  The Postman collection's transactions request is titled "(longest period)".

**History depth.** Per the FAQ, "full history is typically available only for a short period of time after the
initial authorisation … Once this time has elapsed, many ASPSPs restrict access to transaction data to just the
past 90 days". Some banks offer 2–3 years or more. Enable Banking does **not** publish per-bank history depth
*(excerpt)*. For Revolut, full history is available only for **5 minutes** after consent. After that, it is the
last 90 days counted from the request *(excerpt, Revolut Open Banking API docs)*. Some markets support an
extra consent step for history older than 90 days, for example CBI Globe banks in Italy (Oct 2026)
*(excerpt, changelog)*. No such step was found for Portugal.

**Booked vs pending.** You can filter with `transaction_status` (`BOOK`, `PDNG`, …), but not every bank supports
the filter *(community)*. Pending and booked versions of the same purchase usually have **different ids** and
often different descriptions *(community, several projects)*. Enable Banking's own sync guide syncs **only
`BOOK`** rows *(excerpt, [blog 2024-10-29](https://enablebanking.com/blog/2024/10/29/how-to-sync-account-transactions-from-open-banking-apis-without-unique-transaction-ids))*.

## 4. Transaction fields

From the API reference *(excerpt)*, the SDK docs and payment examples in the official Postman collection.
The REST API uses snake_case. Older SDK/TPP docs use camelCase.

| Field | Meaning / caveats |
|---|---|
| `entry_reference` | "Unique transaction identifier provided by ASPSP". It is **not globally unique** (unique per account at best), and some banks re-issue it between fetches. |
| `transaction_id` | Enable Banking id used for detail lookup. It may change on re-fetch, and it is always null at some banks. |
| `transaction_amount` | `{amount, currency}`. The amount is positive; the sign comes from `credit_debit_indicator` (`CRDT`/`DBIT`, required). |
| `status` | `BOOK`, `PDNG`, `HOLD`, `SCHD` (scheduled), `CNCL`, `RJCT`, `OTHR` |
| `booking_date`, `value_date`, `transaction_date` | `transaction_date` is the card-purchase / initiation date. Banks often leave it null or set it equal to the booking date. |
| `creditor`, `debtor` | Party objects (`name`, optional `postal_address`) |
| `creditor_account`, `debtor_account` | `{scheme_name: IBAN/BBAN/…, identification}` |
| `creditor_agent`, `debtor_agent` | BIC / clearing member id, when provided |
| `remittance_information` | `string[]`. It is often empty for card payments, fees and internal transfers. |
| `bank_transaction_code` | `{code, sub_code, description}`, ISO 20022 domain/family/sub-family where the bank provides it |
| `reference_number` | Filled only when the remittance text contains an ISO 11649 or other recognised structured reference |
| `merchant_category_code`, `balance_after_transaction`, `exchange_rate`, `note` | Optional and bank-dependent. They were empty or null on every row in a sample of one bank *(community, BooleT37/finances #187)*. |

**Dedup.** Enable Banking's recommended approach *(excerpt, blog 2024-10-29)*: sync only `BOOK`. Match on
`entry_reference` when it is present. Otherwise match on (booking_date, credit_debit_indicator, amount), with fuzzy
tie-breaking. Community experience adds two things. First, scope `entry_reference` to the account (two accounts
at one bank can share values, [Firefly III #13115](https://github.com/firefly-iii/firefly-iii/issues/13115)). Second,
expect re-issued references at some PT banks (Bankinter PT, Santander Totta PT: securo #612, #995; whisper-money #1058).

## 5. Rate limits

**PSD2 rule.** RTS (EU) 2018/389 Art. 36(5)(b) caps AISP access at **four times in 24 hours** when the PSU is not
actively requesting the data, unless the bank and AISP agree otherwise. The EBA Q&A says the count is per
request. One request may cover both balance and transactions *(excerpt,
[EBA Q&A 2018_4210](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2018_4210))*.

**Enable Banking.** "Many ASPSPs have the limit of 4 times a day for data fetches when no end user is present".
Whether a call counts as background or online "is determined based on absence or presence of so-called PSU
headers". When `ASPSP_RATE_LIMIT_EXCEEDED` is returned for background fetches, "there is no way to avoid limits",
and Enable Banking recommends continuing after **6 hours** *(excerpt, [FAQ](https://enablebanking.com/docs/faq/))*.
- PSU headers include `Psu-Ip-Address` and `Psu-User-Agent`, among others. Each ASPSP entry in `/aspsps` lists the
  headers it requires (`required_psu_headers`, *community*). If a request sends some PSU headers but not all
  the required ones, it fails with `422 PSU_HEADER_NOT_PROVIDED`. Since Jan 2026 the API gateway validates these
  headers, so a missing or malformed one fails immediately *(excerpt,
  [changelog Jan 2026](https://enablebanking.com/blog/2026/02/17/enable-banking-changelog-january-2026))*.
- The headers have to be honest. Send them only when the user is actually present, for example on a "Sync now"
  button press, and forward the real client IP and UA. Background cron jobs must not send them *(community,
  odoo-l10n-se #6)*.
- Some banks surface a missing header as a `429` "rate limit" *(community, securo #1239, moneymatter #738)*.
- Enable Banking does not expose the remaining quota or a reset time *(community, Nid #365)*.
- No Enable Banking-side per-app rate limit was found in the sources.

**Revolut specifics** *(excerpt, Revolut "Usage and limits" / Open Banking API docs)*:
- 4 AIS requests per 24 h, counted **per account, per endpoint, per consent**. So balances and transactions are counted separately.
- Paging through one large result set in quick sequence does not count as extra requests.
- The limit does not apply in the **first 5 minutes after authorisation**, or when the user is present
  (Revolut's `x-fapi-customer-ip-address`, which Enable Banking fills from the PSU headers).
- Revolut also has a global limit of 100 req/s per application.

## 6. Standing orders, scheduled payments, direct-debit mandates

- **The Enable Banking AIS API does not expose them.** The AIS endpoints found are accounts, details,
  balances, transactions and transaction details. The searches turned up no Enable Banking endpoint or FAQ entry for standing
  orders, scheduled payments, direct debits or mandates. The "standing orders" on Enable Banking's site are about
  *initiating* them through PIS (execution rule, end date), not reading them.
- **Revolut's own API has them.** Its Open Banking (UK OBIE-style) API includes `GET /accounts/{id}/standing-orders`,
  `/direct-debits`, `/beneficiaries` and scheduled payments, with `Read*` permissions. A Revolut blog post from Sep 2024
  lists these endpoints under "AIS restrictions" *(excerpt; post body not read)*. Enable Banking gives no way to
  call them.
- **What remains:** transaction `status = SCHD` ("scheduled") is in Enable Banking's status list, so some banks may
  return future-dated scheduled transactions. Whether ActivoBank or Revolut do is unknown. Direct-debit
  collections can sometimes be spotted in booked history via `bank_transaction_code` (e.g. ISO family
  `PMNT/RDDT`) and creditor names, where the bank fills them.
- **Conclusion for the forecast:** forecasting has to infer recurring patterns from booked history. Enable Banking provides
  no structured mandate or standing-order feed.

## 7. Coverage and quirks: ActivoBank and Revolut

### ActivoBank (PT)
- The Enable Banking status page lists **"Activo Bank, Portugal: AISP; Sandbox, Production"** *(excerpt,
  [open-banking-apis](https://enablebanking.com/open-banking-apis?country=PT))*.
- **Possible confusion:** the Oct 2025 changelog lists "Activo Bank" as *removed* because it merged with
  Banco de Sabadell (ES). That is the Spanish brand, not Portuguese ActivoBank (Millennium BCP group)
  *(excerpt)*. Community issues from late 2026 show PT ActivoBank syncing through Enable Banking, so the PT
  connector appears live. Confirm in `GET /aspsps?country=PT`.
- Portugal market notes: most PT banks run PSD2 through **SIBS API Market**. Auth is redirect-based, and consent
  handling varies by bank. For Millennium BCP (ActivoBank's parent), the user approves in the Millennium app
  *(excerpt, [markets/pt](https://enablebanking.com/docs/markets/pt/))*. No ActivoBank-specific section was found.
- Quirks *(community)*:
  - `entry_reference` is reported **stable** across syncs, unlike Bankinter PT and Santander PT (securo #612).
  - **Credit card:** every online purchase shows up first as a pending authorisation with the raw merchant
    name, then 1–2 days later as a booked row with a different description and reference. Importing both
    produces duplicates (securo #2281). The same is suspected for Millennium BCP cards. Ingesting only `BOOK` avoids this.
- Unknown: `maximum_consent_validity`, history depth, which balance types it returns, whether business
  (`psu_type: business`) is supported, and whether `SCHD` rows appear.

### Revolut
- Listed as **Revolut** (personal; AIS + PIS; SEPA; production, restricted sandbox) under **country LT**
  (Revolut Bank UAB). There is a separate **RevolutBusiness** entry for business accounts *(excerpt,
  [open-banking-apis/LT304580906](https://enablebanking.com/open-banking-apis/LT304580906))*. Accounts with
  Portuguese IBANs (Revolut's PT branch onboarding, late 2025) are, as far as we know, still reached through the LT entry. Verify
  this, because a restricted app is tied to the country under which it was linked.
- SCA happens in the Revolut app (or PIN/approval/SMS). **Credit card accounts appear only when consent is
  given in the Revolut mobile app, not in the web flow** *(excerpt, [markets/lt](https://enablebanking.com/docs/markets/lt/))*.
- Consent: 180 days. Full history only in the **first 5 minutes** after consent, then the last 90 days. Up to 4
  unattended calls per account, per endpoint, per 24 h.
- Statuses are only Booked or Pending, and pending items last hours to days. The balance includes pending card authorisations.
- Pending and booked versions have different ids *(community)*.

## Implications for the design

1. **Connector auth is self-contained.** Keep the app's `.pem` and application ID as secrets and mint a JWT
   (≤1 h) for each run. There are no refresh tokens. Check `GET /application` at startup.
2. **Model a "bank connection" with a `valid_until` date.** Store `session_id`, `valid_until`, status and the bank
   (`name` + `country` + `psu_type`). Show expiry warnings well before day 180 (e.g. 7–14 days ahead). Treat
   `EXPIRED_SESSION`/`REVOKED_SESSION`/`CLOSED_SESSION` as "needs reconnect" whatever `valid_until` says.
3. **Renewal is a new SCA from the UI.** The reconnect flow has to come back to the app's redirect URL. That URL must
   be registered in the Enable Banking app and reachable from the phone that does SCA. With tsnet-only exposure,
   the redirect is a browser navigation on the tailnet device, so a tailnet URL should work. This is worth confirming
   in the deployment ticket.
4. **Key accounts by `identification_hash`, not `uid`.** On reauth, map the new `uid`s to existing ledger
   accounts by hash and keep `uid` as per-session data. Never derive transaction dedup ids from `uid`.
5. **First fetch must happen right after `POST /sessions`.** Run `strategy=longest` straight away in the same request
   flow (Revolut: within 5 minutes), while the user is still present. Store raw records. Later fetches use
   `strategy=default` with `date_from` = last booked date minus an overlap of about 7–10 days.
6. **Background budget: about 4 fetches a day per account.** At Revolut, balances and transactions are budgeted
   separately. A schedule of every 6–8 h leaves room for a user-triggered "Sync now". User-triggered syncs forward
   the real `Psu-Ip-Address`/`Psu-User-Agent`. Cron syncs send no PSU headers. On `ASPSP_RATE_LIMIT_EXCEEDED`,
   back off 6 h. `strategy=longest` costs extra calls, so use it only on connect.
7. **Ingest `BOOK` only into the ledger.** Optionally keep `PDNG`/`HOLD` as non-posting "pending" raw records for
   UI and forecast. They must never become postings, because ids differ and ActivoBank cards would double-count.
   Drop `CNCL`/`RJCT`.
8. **Dedup key per account:** `entry_reference` when present, then a content fingerprint (booking_date, sign, amount,
   currency, counterparty/remittance) as fallback and as a check for banks that re-issue references. Raw-record
   immutability plus this key also allows re-keying.
9. **Balances:** pick by bank-specific priority (`CLBD` for the ledger reconciliation check, `ITAV`/`XPCD` for
   "available"). Revolut's figure includes pending holds, so reconcile against booked postings using `CLBD` where
   it exists. There are no historical balances, so net-worth history must come from our ledger or daily snapshots.
10. **The forecast gets no standing-order or mandate data.** It must detect recurrence from booked history
    (counterparty + amount + cadence, `bank_transaction_code` for direct debits). `SCHD` rows are a bonus if a bank
    sends them.
11. **Restricted mode:** every account to sync (personal and the Lda's) must be linked in the Control Panel under the
    exact bank and country used by the app (Revolut = LT, RevolutBusiness for the Lda). Read the ToS
    "restriction of use" clause to confirm that the Lda's own accounts count as own use.

## Open questions / unknowns

- Values from a live `GET /aspsps?country=PT` and `?country=LT` for ActivoBank, Revolut and RevolutBusiness:
  `maximum_consent_validity`, `required_psu_headers`, `psu_types`, auth methods. One call with the existing key settles this.
- Whether ActivoBank supports `psu_type: business` (if the Lda banks there).
- History depth and post-SCA window for ActivoBank via SIBS.
- Whether ActivoBank or Revolut ever return `SCHD` rows, and which balance types each returns.
- Maximum JWT lifetime (often cited as 24 h; not confirmed here).
- Exact Enable Banking-side API rate limits (none found).
- Whether Revolut PT-IBAN accounts are served under the LT entry or a new PT entry.
- Whether Enable Banking's restricted mode ToS covers a self-hosted app syncing a single-member company's accounts.
- The pages below marked *(excerpt)* should be re-read directly once `enablebanking.com` and `developer.revolut.com`
  are allowed in the session network.

## Sources

Read directly:
- Enable Banking official samples and Postman collection: https://github.com/enablebanking/enablebanking-api-samples (commit 2026-03-30)

First-party, via search excerpts (not opened directly; host blocked in this session):
- Enable Banking API reference: https://enablebanking.com/docs/api/reference/
- Enable Banking quick start: https://enablebanking.com/docs/api/quick-start/
- Enable Banking FAQ: https://enablebanking.com/docs/faq/
- Enable Banking Control Panel: https://enablebanking.com/docs/api/control-panel/
- Market specifics Portugal: https://enablebanking.com/docs/markets/pt/
- Market specifics Lithuania (Revolut): https://enablebanking.com/docs/markets/lt/
- Integration status, PT: https://enablebanking.com/open-banking-apis?country=PT
- Integration status, Revolut: https://enablebanking.com/open-banking-apis/LT304580906
- Changelogs: Jul 2023 https://enablebanking.com/blog/2023/08/20/changelog-july-2023 ;
  Oct 2025 https://enablebanking.com/blog/2025/11/05/enable-banking-changelog-october-2025 ;
  Jan 2026 https://enablebanking.com/blog/2026/02/17/enable-banking-changelog-january-2026 ;
  May 2026 https://enablebanking.com/blog/2026/06/12/enable-banking-changelog-may-2026
- Sync without unique ids (blog, 2024-10-29): https://enablebanking.com/blog/2024/10/29/how-to-sync-account-transactions-from-open-banking-apis-without-unique-transaction-ids
- Revolut usage and limits: https://developer.revolut.com/docs/guides/build-banking-apps/usage-and-limits
- Revolut Open Banking API: https://developer.revolut.com/docs/api/open-banking
- Revolut AIS restrictions post (Sep 2024): https://developer.revolut.com/blog/2024-09-16-open-banking-ais-restrictions
- EBA Q&A 2018_4210 (RTS Art. 36(5)): https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2018_4210
- RTS 2018/389 consolidated: https://eur-lex.europa.eu/eli/reg_del/2018/389/2023-07-25/eng

Community reports (behaviour in practice):
- https://github.com/firefly-iii/firefly-iii/issues/13115 , https://github.com/firefly-iii/firefly-iii/issues/12151
- https://github.com/securo-finance/securo/issues/2281 (ActivoBank card duplicates), https://github.com/securo-finance/securo/issues/612 , https://github.com/securo-finance/securo/issues/995 , https://github.com/securo-finance/securo/issues/1239 , https://github.com/securo-finance/securo/issues/2193
- https://github.com/we-promise/sure/issues/2854 , https://github.com/we-promise/sure/issues/5044 , https://github.com/we-promise/sure/pull/3739
- https://github.com/actualbudget/actual/issues/9548
- https://github.com/bonzanni/casa-specialist-finance/issues/100
- https://github.com/hearthlog/hearthlog-module-finance/pull/25
- https://github.com/molnkontakt/odoo-l10n-se/issues/6
- https://github.com/BooleT37/finances/issues/187
- https://github.com/RomanSpies/BankingSync
- https://github.com/johanpearson/kronkoll/pull/50
