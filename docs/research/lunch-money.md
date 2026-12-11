# What can be exported from Lunch Money through its API?

Research for ticket #6. Researched 2026-12-11 against Lunch Money API **v2.11.2**.

## TL;DR

- **Almost everything except rules can be read** through the v2 REST API (`https://api.lunchmoney.dev/v2`). That covers transactions with splits, groups, notes, tags, payee plus raw `original_name`, `external_id`, Plaid and custom metadata, attachment metadata and file download URLs. It also covers categories and category groups, tags, manual accounts (formerly "assets"), Plaid-synced accounts, manual and synced crypto, monthly balance history, budget settings, budgeted amounts per period (via `/summary`), recurring items, and user/account settings.
- **Rules cannot be exported.** The v2 spec has no rules endpoint, and the v1 docs have none either. Rules show up only indirectly: as `category_rules` / `rules` counts in the 422 "dependents" response when you try to delete a category or tag, as `source: "rule"` on transactions that a split-rule created, and as an `apply_rules` flag on insert. Users have filed a "Rules Endpoints" feature request. I found no rules export in the web app either; the only documented UI export is a CSV of the visible transactions. **Workaround:** recreate rules by hand, or infer candidate rules from the imported history (the mapping from `original_name` to the final `payee`/`category_id`/`tag_ids`). Recurring items expose `transaction_criteria` → `overrides`, which is rule-like data.
- **Auth:** one Bearer token per Lunch Money *budget account*, created in the web app's Developers page. **Rate limit:** 100 requests per minute **per IP**, applied to both `/v1` and `/v2`. A 429 comes with `Retry-After` and `RateLimit-*` headers. **Pagination:** only `GET /transactions` paginates (offset/limit, default 1000, max 2000, `has_more`). Every other list endpoint returns everything in one response.
- **Incremental sync:** `GET /transactions` supports `updated_since` / `created_since` (date or ISO datetime) plus `start_date`/`end_date`. There is **no tombstone or deleted-items feed**, so hard deletes are only detectable by re-listing a date window and diffing.

## Sources and how they were reached

I could not reach the official docs site (`lunchmoney.dev`, `alpha.lunchmoney.dev`) or the support site (`support.lunchmoney.app`) from this research environment, because the network policy blocks those hosts. Instead, I read Lunch Money's **own published npm artifacts**, which are the canonical sources those sites are built from:

- `@lunch-money/v2-api-spec@2.11.2` (npm, published 2026-12-04). Its README calls it "the canonical v2 OpenAPI specification artifact". Its npm maintainers include the Lunch Money founder's and staff accounts. The package contains `lunch-money-api-v2.yaml` and `version-history.md`.
- `@lunch-money/developer-docs@2.11.2` (npm, published 2026-12-10). This is the Markdown content of lunchmoney.dev, including the rate-limiting and pagination guides, the migration guide, the v2 overview, and the v1 reference.

The rules-export and UI-export statements come from **web-search snippets** of support.lunchmoney.app and feedback.lunchmoney.app. I couldn't open those pages directly, so treat those points as lower confidence (marked *[search snippet]*).

## 1. API versions and maturity

- **v2** is at `https://api.lunchmoney.dev/v2`, and "new projects should use v2". It is **not backwards compatible** with v1. A static mock server at `mock.lunchmoney.dev/v2` serves demo data with no token required. (developer-docs `docs/introduction.md`; spec `servers`.)
- **v1** "remains available at `https://api.lunchmoney.dev/v1`". The v1 `/budgets` endpoint "no longer works with the new budgeting feature", and `/v2/summary` replaces it. (introduction.md; version-history v2.8.0.)
- v2 is still evolving and has had **breaking renames** recently. In v2.8.4 (Jan 2026), `is_parent`→`is_split_parent`, `parent_id`→`split_parent_id`, `is_group`→`is_group_parent` and `group_id`→`group_parent_id`. In v2.8.5 (Feb 2026), closing a manual account started requiring `status`. Some search results and the developer site's banner still call parts of v2 "alpha" or a "beta preview". The settings endpoints added in v2.11.1 are explicitly labelled beta. **Pin the spec version and record raw payloads.**

## 2. Transactions

Endpoints: `GET /transactions` (list) and `GET /transactions/{id}` (single). The single-transaction endpoint always includes `plaid_metadata`, `custom_metadata`, `files`, and `children` for split and group parents.

**Fields on the transaction object** (spec `transactionObject`):

| Field | Notes |
|---|---|
| `id` | integer, system id |
| `date` | ISO date |
| `amount` | **string**, 4 dp, in `currency`. **Positive = debit (money out), negative = credit (money in).** The sign is fixed in v2 and the user's display setting doesn't affect it. |
| `currency` | lowercase ISO 4217 code (the enum also includes some crypto and metal codes, e.g. `eth`, `xau`) |
| `to_base` | float, `amount` converted to the user's primary currency at response time; read-only |
| `payee` | the *displayed* payee, after user edits, institution cleanup or recurring-item override |
| `original_name` | **raw payee from the source** (bank/Plaid/CSV) before normalization. Restored in v2.8.5 (Feb 2026). "May be null for older transactions." |
| `notes` | nullable string, user notes |
| `category_id` | nullable; IDs only (v2 is "dehydrated", so category names have to be resolved separately) |
| `tag_ids` | integer array |
| `manual_account_id` / `plaid_account_id` | both null means a "Cash Transaction" with no account. Groups have no account. |
| `external_id` | user/API-defined, unique per manual account. Since v2.11.0 it can also be set on Plaid-account transactions. |
| `status` | `reviewed` / `unreviewed` / `delete_pending` (`delete_pending` means the synced account deleted the transaction after the user edited it) |
| `is_pending` | Plaid only; pending transactions are excluded by default (`include_pending`) |
| `recurring_id` | matched recurring item |
| `source` | `api`, `csv`, `manual`, `merge`, `plaid`, `recurring`, `rule` (created by a split rule), `split`, `user` (legacy) |
| `is_split_parent`, `split_parent_id` | split relationships |
| `is_group_parent`, `group_parent_id` | group relationships; a group's amount is the total in the primary currency |
| `children` | only with `include_children=true` (list) or on the single GET |
| `plaid_metadata` | variable-schema JSON, only with `include_metadata=true` |
| `custom_metadata` | variable-schema JSON set via the API, only with `include_metadata=true` |
| `files` | attachment metadata (`id`, `name`, MIME `type`, `size` KB, `notes`, `created_at`), only with `include_files=true`. `GET /transactions/attachments/{file_id}` returns a signed download URL. |
| `created_at`, `updated_at` | ISO timestamps |

**Default visibility traps.** By default, `GET /transactions` hides several kinds of row:

- **split parents**: shows only the children. Use `include_split_parents=true` to include the parents.
- **grouped originals**: shows only the group parent. Use `include_group_children=true` to include the originals.
- **pending** transactions. Use `include_pending=true` or `is_pending`.

The migration guide warns that split children can look like new transactions unless you check `split_parent_id`.

**Filters:**

- `start_date` + `end_date`: must be given together. With neither, you get "the most recent transactions up to `limit`".
- `created_since`, `updated_since`: date or datetime. A bare date means midnight UTC.
- `manual_account_id` / `plaid_account_id`: `0` excludes that account type, and `0`/`0` returns cash transactions.
- `category_id` (`0` = uncategorized; also matches category groups), `tag_id`, `recurring_id`, `status`, `is_group_parent`.

**Pagination.** Offset based: `limit` defaults to 1000, minimum 1, maximum 2000. `has_more` is true while more rows remain; the next page is at `offset += limit`. Filters apply before pagination. Only this endpoint paginates. (Spec; `docs/pagination.md`; in v2.8.3, Dec 2025, the default rose from 100 to 1000 and the maximum became 2000.)

**Removed in v2** (v1 used to return these, now resolve them yourself):

- hydrated names: `category_name`, `category_group_*`, `is_income`, `asset_name`, `plaid_account_name`, `institution_name`, and the other account display fields
- `display_name` / `display_notes`
- the `overrides` object, dropped as "un-implementable"

(Migration guide; version-history v2.7.11.)

## 3. Categories and category groups

`GET /categories`, with `format=nested` (the default) or `format=flattened`, plus an optional `is_group` filter. The category object carries:

- `id`, `name`, `description`
- `is_income`, `exclude_from_budget`, `exclude_from_totals`
- `group_id`, `is_group`, `children` (for groups)
- `archived`, `archived_at`
- `order`, `collapsed`
- `created_at`, `updated_at`

Child categories inherit the income/exclude flags from their group. This is a two-level hierarchy only: a group contains categories.

## 4. Tags

`GET /tags` returns:

- `id`, `name`, `description`
- `text_color`, `background_color`
- `archived`, `archived_at`
- `created_at`, `updated_at`

The endpoint has no filters. A transaction refers to its tags by ID (`tag_ids`).

## 5. Notes

There is no separate notes resource. Notes appear in four places:

- transaction `notes`
- attachment `notes`
- budget-period `notes`, in `/summary` occurrences and in the `budgetObject`
- recurring item `description`

## 6. Budgets

- `GET /budgets/settings` returns the period configuration: `budget_period_granularity` (day/week/month/year/twice a month), `quantity`, `anchor_date`, `budget_income_option`, `budget_rollover_left_to_budget`, and display flags.
- There is **no `GET /budgets` list endpoint.** Only `PUT`/`DELETE /budgets` exist for writing. Read budgeted amounts through **`GET /summary?start_date&end_date`**:
  - It returns a row per category with `budgeted`, `available`, `other_activity`, `recurring_activity`, and `recurring_expected`/`remaining`.
  - With `include_occurrences=true`, it returns per-period `budgeted`, `budgeted_amount`, `budgeted_currency` and `notes`.
  - `budgeted` and `available` appear only when the range is **aligned** to the budget periods.
  - Optional extras: `include_totals`, `include_rollover_pool`, `include_past_budget_dates`, `include_exclude_from_budgets`.
- Budget and summary amounts are **positive magnitudes**; income versus expense comes from the category's `is_income` flag. (`docs/amounts-and-balances.md`.)
- The `budgetObject` returned by `PUT /budgets` also shows auto-budget presets (`auto_budget_type`, `rollover_option`, granularity). There is no documented GET that returns those presets for every category.

## 7. Accounts

**Manual accounts** (`GET /manual_accounts`; formerly `/assets` in v1). Fields:

- `id`, `name`, `institution_name`, `display_name`
- `type`: one of cash, credit, cryptocurrency, employee compensation, investment, loan, other liability, other asset, real estate, vehicle
- `subtype`
- `balance` (string), `currency`, `to_base`, `balance_as_of`
- `status` (active/closed), `closed_on`
- `external_id`, `custom_metadata`
- `exclude_from_transactions`, `created_by_name`, timestamps

**Plaid (synced) accounts** (`GET /plaid_accounts`). Fields:

- `id`, `plaid_item_id`, `date_linked`, `linked_by_name`
- `name`, `display_name`, `type`, `subtype`
- `mask`: the last 3–4 digits, which counts as personal data
- `institution_name`
- `status`: active, inactive, closed, deactivated, not found, not supported, relink, syncing, revoked or error
- `allow_transaction_modifications`, `limit`
- `balance`, `currency`, `to_base`, `balance_last_update`
- `import_start_date`, `last_import`, `last_fetch`, `plaid_last_successful_update`

`POST /plaid_accounts/fetch` queues a refresh. It returns 202, and repeat calls within a minute return 425 Too Early. Plaid is US/Canada-centric, so for a Portugal-based user these may simply be absent.

**Balance history** (new in v2.11.0, Jul 2026). `GET /balance_history?start_month=YYYY-MM&end_month=YYYY-MM` returns **monthly** snapshots for every account source: manual, plaid, crypto_manual, crypto_synced, and **deleted accounts**. Each source lists its months, and only months with data appear. A historical entry has `id`, `month`, `balance`, `currency`, `to_base` and `crypto_balance`. When the current month is in range, there is also an ephemeral `current` entry. With no range, the endpoint returns all history. Per-account variants exist.

## 8. Crypto

- `GET /crypto/manual` returns manual crypto balances: `name`, `symbol`, `balance` (18 dp string), `coingecko_id`, `to_base`, `institution_name`, `balance_as_of`, `exchange_rate_as_of`.
- `GET /crypto/synced` returns synced connections: `provider` is one of `kraken`, `coinbase` or `ethereum`. Each connection carries `status`, `last_import` and a `balances[]` array of `symbol`, `balance`, `coingecko_id` and `to_base`.
- `POST /crypto/synced/{id}/refresh` triggers a refresh. Connections themselves can only be created or managed in the web app.
- These endpoints were added in v2.10.0 (Jul 2026). Crypto has balances only, with **no crypto transaction or trade history**.

## 9. Rules

- **Not exportable via the API.** The v2.11.2 spec has no `/rules` path. The v1 reference in developer-docs has no rules endpoint; it mentions rules only as `apply_rules` on insert, the `rule` source value, and `category_rules` in category-delete dependents. (Spec path list; `v1/_transactions.md`; `v1/_categories.md`.)
- Indirect traces in v2:
  - `DELETE /categories/{id}` → 422 `dependents.category_rules` (a count).
  - `DELETE /tags/{id}` → 422 `dependents.rules` (a count).
  - `DELETE /manual_accounts/{id}?delete_items=true` "also deletes transactions, rules, and recurring items associated with the account". (version-history v2.8.2.)
  - The `/me/account/settings` flags `auto_create_category_rules` and `auto_create_suggested_transaction_rules` show that the app creates rules automatically.
- A public feature request titled "Rules Endpoints" exists on the developer-API feedback board. Commenters say they reverse-engineer the web app's private browser API with session cookies *[search snippet]*. **That approach is unsupported and would need the user's web session; don't build on it.**
- No UI export of rules was found. The only documented export is "Export to CSV" of the currently visible transactions table, plus a CSV of analytics reports. There is a separate open request for an "Option to export everything" *[search snippet]*.
- **Workarounds:**
  1. Manually re-enter the rules (the Rules page lives under Setup > Rules).
  2. Mine the imported history for candidate rules: group by `original_name` and look at the resulting `payee`, `category_id` and `tag_ids`. This works well because v2 exposes both the raw and the final payee.
  3. Recurring items expose `transaction_criteria` (payee, amount, currency, account, cadence) → `overrides` (payee, notes, category_id). This is machine-readable rule-like data, even though recurring items themselves are out of scope.

## 10. Recurring items (only so they can be ignored)

`GET /recurring_items` takes optional `start_date`/`end_date` and `include_suggested`. Items have `status` `suggested` or `reviewed`, plus `transaction_criteria`, `overrides`, `matches` and `source`.

On transactions, the recurring link shows up in two ways:

- `recurring_id` is non-null.
- A matched recurring item can override `payee`, `notes` and `category_id`. The values the API returns are the overridden ones, and there is no longer a way to see the pre-override values.

Transactions created from the Recurring page have `source: "recurring"`. `status: reviewed` can also be set automatically by "reviewed recurring_item logic".

## 11. Auth, rate limits, other limits

- **Auth:** `Authorization: Bearer <token>`. You create a token on `my.lunchmoney.app/developers`, and it is shown only once and can be revoked. Each token is tied to **one budget account**: a user with several budgets (e.g. personal and business) needs one token per budget. There is no OAuth flow in the docs. (`docs/getting-started.md`.)
- **Rate limit:** 100 requests/minute per **IP**, shared across `/v1` and `/v2`. Every response carries `RateLimit-Limit/Remaining/Reset` and `X-RateLimit-*` headers, and a 429 also includes `Retry-After` (seconds). You can email the developer advocate to request a higher limit. (`docs/rate-limiting.md`.)
- **Plaid fetch:** at most one per minute (425 if sooner).
- **Errors:** 400, 401, 404, 422 (dependents), 429 and 500, all with a standard `{message, errors[]}` body.
- **Volume estimate:** a full history of about 20k transactions takes about 10 pages at `limit=2000`. Reference data is about 10 more calls. A one-shot import fits comfortably inside one minute's budget.

## Implications for the design

1. **Lunch Money connector = one token per Lunch Money budget.** Make the token a per-connector-instance secret, and map each instance to a book (personal or the Lda) at setup.
2. **Store the raw JSON** of each transaction (and of the reference objects) as the raw record. v2 has had breaking field renames within the last year, and `plaid_metadata`/`custom_metadata` have no fixed schema. Record which spec version the payload was fetched under.
3. **Use `original_name` as the raw description and `payee` as the cleaned one.** Both are available and map naturally onto a rule/LLM classification cascade, with `original_name` as the match key. `original_name` may be null on old rows, so fall back to `payee`.
4. **Amounts:** parse `amount` as a decimal string, never a float. **Positive = money out of the account**, so invert it when posting to an asset account. Use `currency` for the posting commodity and ignore `to_base`; the app has its own FX decision.
5. **Splits and groups:**
   - Import split **children** as the postings. The parent is the original bank line, so fetch it with `include_split_parents=true` if dedupe with other connectors (e.g. Enable Banking) needs the bank-level amount.
   - Groups are virtual and have no account. Import the **children** (`include_group_children=true`) and treat the group as a link or annotation, not a transaction.
6. **Transfers are not modelled** as linked pairs in the API. The only hints are category flags (`exclude_from_totals`) and groups. The double-entry importer needs its own transfer matching.
7. **Categories become income/expense accounts.** There are two levels: group → category. `is_income`, `exclude_from_*` and `archived` are available. Tags map directly.
8. **Ongoing sync:**
   - Poll `GET /transactions?updated_since=<last high-water mark>&include_pending=false`, paginating on `has_more`.
   - Also run a periodic full re-list of a trailing window (e.g. 60–90 days) to detect **hard deletes**, because the API has no tombstones.
   - Treat `status=delete_pending` as a review-queue item.
   - Keep the request rate under 100/min/IP. The Tailscale node's egress IP is shared with anything else on that host that calls Lunch Money.
9. **Rules cannot be migrated automatically.** The rules decision ticket should plan for (a) manual re-creation and/or (b) a "suggest rules from history" feature that mines `original_name` → category/tag/payee from the imported data. This could be offered as an LLM-optional step. Recurring items' `criteria → overrides` could seed rule suggestions even though recurring items are out of scope.
10. **Net-worth milestone:** `/balance_history` gives monthly balance history for every account, including deleted ones. That can seed historical balance assertions. Manual account `type` (vehicle, real estate, etc.) maps to the manual-asset valuation ticket.
11. **Crypto from Lunch Money is balances only.** If Binance is connected directly, Lunch Money crypto should be skipped or used only to cross-check, to avoid double counting.
12. **Out of scope per the map:**
    - Attachments: they *are* exportable (signed URLs), but skip them.
    - Recurring items: read `recurring_id` only to know what to ignore or flag.

## Open questions / unknowns

- **Hard-delete detection:** the docs don't say whether deleted transactions ever reappear with a status or flag. The assumption that they simply vanish needs checking against a real account or the mock server.
- **Order of `GET /transactions` results** with offset pagination isn't documented. If rows change mid-pagination, offset pages could skip or duplicate rows, so dedupe by `id`.
- **How far back `updated_since` reaches,** and whether `updated_at` changes on tag/category edits made through the UI. Probably yes, but not verified.
- **Whether `original_name` is populated for CSV/manual imports** done long ago ("may be null for older transactions").
- **Auto-budget presets for every category:** the presets (`auto_budget_type`, rollover) have no list endpoint. They can probably be ignored, since budgets are not a stated feature of the app.
- **The rules feature request's status, and any UI rules export,** were seen only via search snippets. I couldn't open feedback.lunchmoney.app or support.lunchmoney.app to confirm.
- **Whether a token can be scoped read-only:** the docs describe no scopes, so assume full read/write and never call mutating endpoints.
- **v1 longevity:** no sunset date is published. Use v2 only.

## Sources

Primary (Lunch Money first-party artifacts, read from npm because the docs sites were blocked):
- `@lunch-money/v2-api-spec` 2.11.2: https://www.npmjs.com/package/@lunch-money/v2-api-spec (`lunch-money-api-v2.yaml`, `version-history.md`, `README.md`)
- `@lunch-money/developer-docs` 2.11.2: https://www.npmjs.com/package/@lunch-money/developer-docs (`docs/introduction.md`, `docs/getting-started.md`, `docs/rate-limiting.md`, `docs/pagination.md`, `docs/amounts-and-balances.md`, `v2/docs/migration-guide.md`, `v2/docs/intro-to-v2.md`, `v1/_transactions.md`, `v1/_categories.md`, `v1/_changelog.md`)
- Rendered versions of the same content (not reachable from here): https://lunchmoney.dev/ , https://alpha.lunchmoney.dev/v2/docs , https://lunchmoney.dev/v2/migration-guide , https://lunchmoney.dev/rate-limits , https://lunchmoney.dev/pagination

Secondary (web-search snippets only; pages not opened):
- Rules Endpoints feature request: https://feedback.lunchmoney.app/developer-api/p/rules-endpoints
- Option to export everything: https://feedback.lunchmoney.app/general-feature-request/p/option-to-export-everything
- Rules help page: https://support.lunchmoney.app/setup/rules
- Exporting transactions (CSV): https://support.lunchmoney.app/finances/transactions/other-features
