# Todoist: managing app-owned tasks and detecting completion without public webhooks

Research for ticket #7. Researched 2026-12-11.

> **Source access caveat.** This session's network blocked `developer.todoist.com`,
> `todoist.com` and `groups.google.com`, so I could not read the official API reference or
> the deprecation announcements directly. Instead, most facts below come from Doist's own
> **official SDKs**, read at their current `HEAD`:
> [`Doist/todoist-sdk-typescript`](https://github.com/Doist/todoist-sdk-typescript) (commit
> `49fb380`, 2026-12-09) and [`Doist/todoist-api-python`](https://github.com/Doist/todoist-api-python)
> (commit `3b7b8fb`, 2026-12-08). These are first-party code that wraps the live API, and their
> JSDoc links back to `developer.todoist.com/api/v1`. When a fact comes only from a secondary
> source (search snippets quoting the docs), the text says so. Re-check those facts against
> <https://developer.todoist.com/api/v1/> before relying on them.

## TL;DR

- Use the **unified Todoist API v1** at `https://api.todoist.com/api/v1/`. The old REST v2 and
  Sync v9 APIs are shut down. A task's lifecycle is plain REST: `POST /tasks` (create),
  `POST /tasks/{id}` (update content, description or due date), `POST /tasks/{id}/close`,
  `POST /tasks/{id}/reopen` and `DELETE /tasks/{id}`.
- **Webhooks won't work for a tailnet-only app.** They are configured on a registered Todoist
  app with a public `callbackUrl` that Todoist's servers POST to. Without public ingress
  (such as Tailscale Funnel), the app has to **poll**.
- **Recommended way to detect completion:** incremental sync, `POST /sync` with the stored
  `sync_token` and `resource_types=["items"]`. One request returns every task changed since the
  last call, carrying `checked`, `completed_at` and `is_deleted`. It costs one request per poll
  however many tasks the app owns. Polling every 1-5 minutes uses roughly 3-15 requests per
  15 minutes, against a reported limit of 1000 partial syncs per 15 minutes per user.
  - Fallback: `GET /tasks?ids=...` (absent means closed or deleted), or
    `GET /tasks/completed/by_completion_date` filtered by project.
- **Linking:** Todoist tasks have **no custom fields or external-ID field**. Make the app's DB
  the source of truth: store the Todoist task ID (an opaque string) on the app record. Put a
  deep link back to the app in the task `description` (Markdown), and scope app-owned tasks
  with a **dedicated project** and/or a **label**.
- **Auth:** for a single-user, self-hosted app, use a **personal API token** sent as
  `Authorization: Bearer <token>`. OAuth needs a registered app and redirect URI, and is only
  worth it if webhooks are ever wanted.
- **Idempotency is weak on the API side.** Whether `X-Request-Id` deduplicates requests is
  inconsistently documented, so don't rely on it. Use an app-side outbox: persist the intent
  before the call, then store the returned ID. Recurring Todoist tasks don't "complete" when
  closed; they reschedule. So the app should create **non-recurring tasks, one per occurrence**.

## 1. Current API surface for create / update / close / reopen

### API version and base URL

- The SDK pins `API_VERSION = 'v1'` with base `https://api.todoist.com/api/v1/`. It notes that
  the version isn't configurable "to ensure compatibility between the API and the client"
  ([endpoints.ts](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/consts/endpoints.ts)).
- The SDK README now points reference docs at `https://todoist.com/api/v1/docs`, and the
  migration guide at `https://todoist.com/api/v1/docs#tag/Migrating-from-v9`
  ([README](https://github.com/Doist/todoist-sdk-typescript/blob/main/README.md)).
  `developer.todoist.com/api/v1/` is the older address of the same reference.
- **Old APIs are gone.** Doist announced v1 as the merge of REST and Sync into one "Todoist
  API". A thread titled "Final Shutdown of Sync API v9 and REST API v2" was posted on the
  official todoist-api Google Group around 2025-12-03. Third parties report a migration
  deadline of **2026-02-10**. *(From search snippets only; the group was unreachable.)*
  The Python SDK moved to API v1 in **3.0.0 (2025-04-11)**
  ([CHANGELOG](https://github.com/Doist/todoist-api-python/blob/main/CHANGELOG.md)).
- **IDs are opaque strings** such as `6XR4GqQQCW6Gv9h4`, and differ from the old numeric v2 IDs.
  An `id_mappings` endpoint translates old IDs to new ones. Store IDs as `TEXT`.
- There is **no official Go SDK**. The API is plain JSON over HTTPS with a Bearer token, so
  `net/http` is enough.

### Task endpoints (REST style, under `/api/v1/`)

All of these come from the TS SDK's `task-client.ts` and `endpoints.ts`, plus the Python SDK's `api.py`.

| Operation | Method and path | Notes |
|---|---|---|
| Create | `POST /tasks` | Body: `content` (required), `description`, `project_id`, `section_id`, `parent_id`, `labels[]`, `priority`, `order`, `assignee_id`, `due_string`/`due_lang`, **one of** `due_date` (YYYY-MM-DD) or `due_datetime`, `deadline_date`, `duration` + `duration_unit` (`minute`/`day`), `is_uncompletable`. Returns the full Task. |
| Update | `POST /tasks/{id}` | Same fields as create, except moves. `due_string: "no date"` clears the due date; `deadline_date: null` clears the deadline. Returns the Task. |
| Close (complete) | `POST /tasks/{id}/close` | Returns 2xx with no body. **On a recurring task this schedules the next occurrence instead of completing it** (Python SDK docstring on `complete_task`). |
| Reopen | `POST /tasks/{id}/reopen` | "Any parent tasks or sections will also be uncompleted." |
| Delete | `DELETE /tasks/{id}` | |
| Move | `POST /tasks/{id}/move` | Exactly one of `project_id`, `section_id` or `parent_id`. |
| Get one | `GET /tasks/{id}` | The TS SDK documents it as "Retrieves a single **active (non-completed)** task". Don't rely on it for completed tasks. |
| List active | `GET /tasks?project_id=&section_id=&parent_id=&label=&ids=a,b,c&limit=&cursor=` | Cursor-paginated, `limit` 1-200. Returns **active tasks only**. |
| Filter | `GET /tasks/filter?query=...` | Todoist filter language, query up to 1024 chars, `limit` up to 200. |
| Quick add | `POST /tasks/quick` | Natural-language text. Not needed here. |

**Task model** (TS `TaskSchema`): `id`, `user_id`, `project_id`, `section_id`, `parent_id`,
`labels[]`, `content`, `description`, `priority`, `due {date, datetime, string, timezone, lang,
is_recurring}`, `deadline {date, lang}`, `duration`, **`checked`**, **`completed_at`**,
**`is_deleted`**, `added_at`, **`updated_at`**, `child_order`, `day_order`, `is_collapsed`. The
v1 API replaced `is_completed` with `checked`/`completed_at`. The SDK derives the web URL as
`https://app.todoist.com/app/task/{id}`.

### Sync-style writes (optional)

`POST /sync` also takes batched `commands`: `item_add`, `item_update`, `item_complete`,
`item_uncomplete`, `item_delete`, `item_move` and others. Each command carries a client-chosen
`uuid` and an optional `temp_id`. The response reports a per-command `sync_status` keyed by
`uuid` and a `temp_id_mapping`. "The Sync API applies commands independently", so a batch can
partly succeed (TS `todoist-api.ts` `sync()` JSDoc). This only helps when the app needs to batch
many writes. For a handful of reminder tasks, REST is simpler.

### Idempotency

- **`X-Request-Id`.** The documentation conflicts:
  - Search snippets quote the v1 reference: "POST requests may provide an additional
    X-Request-Id HTTP header containing a unique string to ensure modifications apply only once.
    Requests having the same ID as a previously processed request will be discarded."
  - Doist's own Python SDK changelog for 3.0.0 says "Remove support for `X-Request-Id` header,
    **unused on the API level**". It was later re-added as a configurable `request_id_fn`
    defaulting to a random UUIDv4, apparently for tracing.
  - The TS SDK no longer auto-generates the header for `/api/v1/`, because "the API's CORS
    doesn't allow a request id". That is a browser-only concern; a Go server can send it.
  - **Verdict:** sending a stable `X-Request-Id` per logical operation is harmless and may help,
    but whether the server deduplicates is unverified.
- **Sync command `uuid`.** It is the per-command key for status reporting. Third-party clients
  describe it as an idempotency key, but I found no first-party statement of dedup semantics.
- **App-side approach (recommended):** write an outbox row such as
  `todoist_ops(id, record_id, op, status, todoist_task_id)` before calling the API. After a
  success, store the returned task ID. After an ambiguous failure (timeout), reconcile before
  retrying a create: list the dedicated project/label with `GET /tasks?project_id=...` or
  `?label=...`, and look for the app's marker in `description`. Close and reopen are naturally
  idempotent in effect: closing a closed task leaves it closed. That is an assumption to confirm
  in a spike.

### Labels vs a dedicated project

- Labels are free-form names on the task (`labels: string[]`). `GET /tasks?label=<name>` and
  filter queries (`@label`) can scope by label. Labels can be auto-created from names; whether
  `labels` on create requires an existing label wasn't verified.
- A **dedicated project** (for example, "Money") gives an obvious place in the Todoist UI and a
  cheap scope: `project_id=` on list, completed-task and activity endpoints. It also lets the
  sync handler ignore every other change by filtering `items[].project_id`.
- These aren't exclusive. A project for scoping plus a label (for example `smtm`) as a
  belt-and-braces marker covers the case where the user moves a task to another project.

## 2. Detecting completion without webhooks

### Why webhooks are out

Webhooks are configured per **developer app** (TS `AppWebhookSchema`: `status`, `callbackUrl`,
`version: "1"`, `events`). Events include `item:added`, `item:updated`, `item:completed`,
`item:uncompleted` and `item:deleted`. Todoist's servers POST to `callbackUrl`, so the URL must
be reachable from the public internet. A tsnet-only app has no such URL.

The Todoist docs also historically stated that webhooks fire only for users who authorized the
app through **OAuth**. That would rule out a personal-token setup even with public ingress.
*(From memory of the v9 docs; not re-verified this session.)*

The only way to get webhooks would be to expose one path publicly, for example through
Tailscale Funnel, which tsnet supports. That breaks the app's tailnet-only posture, so it isn't
recommended.

### Option A (recommended): incremental sync

- `POST /api/v1/sync`, form or JSON, with `sync_token=<last token>` and
  `resource_types=["items"]`. The first call uses `sync_token="*"`, a full sync. The response
  has a new `sync_token`, `full_sync: bool`, and `items[]` as full Task objects (TS
  `SyncRequest`/`SyncResponse` types).
- On an incremental call, `items` holds only tasks that changed since the token. The app
  filters to IDs it owns and reads `checked`/`completed_at` (completed or reopened) and
  `is_deleted` (deleted in Todoist).
  - That completed and deleted tasks appear in incremental `items` matches long-standing Sync
    API behavior and the `checked`/`is_deleted` fields on the schema. **Confirm with a spike**,
    because I couldn't read the v1 sync prose this session.
- Polling cost is **one request per poll, whatever the number of tasks**. Persist `sync_token`
  in SQLite. If the token is lost, or the server answers with `full_sync: true`, rebuild state
  from the full payload.
- Watch the noise: incremental sync returns *all* changed items in the account, not just the
  app's. Filter by `project_id` and the known-ID set. The payload is small for a personal account.
- Sync can also return `completed_info`, but that is per-project completed counts and not needed.

### Option B: diff the active set

- `GET /tasks?ids=<id1,id2,...>` (or `?project_id=`) returns only **active** tasks. An owned ID
  that is missing has been closed **or** deleted.
- To tell the two apart, query `GET /tasks/completed/by_completion_date?since=..&until=..&project_id=..`.
  That endpoint returns full Task objects, is cursor-paginated with `limit` up to 200, and allows
  a date window of **up to 3 months** (Python SDK docstring).
- This is simple and stateless with no token to manage, at a cost of 1-2 requests per poll.

### Option C: completed-tasks or activity endpoints

- `GET /tasks/completed/by_completion_date` alone, polled with `since=<last poll>`, catches
  completions but not reopen or delete.
- `GET /tasks/completed` (offset-paginated) is **deprecated** in favor of `by_completion_date`
  (TS JSDoc).
- `GET /activities` (activity log) can filter by `object_event_types` (for example
  `task:completed`, `task:uncompleted`, `task:deleted`), `object_id`, `parent_project_id` and
  `date_from`/`date_to`, with cursor paging. It gives exact event history. Historically, the
  activity log's depth depended on plan (Pro/Business), and the current plan gating wasn't
  verified. Use it as a secondary audit source, not the primary signal.

### Rate limits

Most of these numbers come from **search snippets that quote the official "Request limits"
section**, not verified first-hand:

- **1000 requests per 15 minutes per user** for REST-style calls.
- **1000 partial (incremental) sync requests per 15 minutes**, and **100 full syncs per
  15 minutes**.
- A sync request can batch **up to 100 commands** and still counts as one request.
- Exceeding a limit returns HTTP **429**. The SDKs don't implement 429 backoff themselves; the TS
  SDK retries only network errors, three times, with a 30 s timeout. So the Go client should
  back off on 429 and honor `Retry-After` if present (not confirmed that it is sent).
- Budget: a 60 s incremental-sync poll costs 15 requests per 15 minutes, 1.5 % of the limit.
  Writes from the app are rare: one per bill or reminder event.

## 3. Linking a Todoist task back to an app record

- **No custom fields.** The v1 Task schema has no metadata or external-ID property. The only
  `meta_data` string appears on records from the deprecated `/tasks/completed` endpoint.
- **Primary link:** store `todoist_task_id` (TEXT) on the app's record, or on a `todoist_links`
  table. Reverse lookup is then by Todoist ID in the app's DB.
- **Deep link for the user:** put a Markdown link in `description`, for example
  `[Open in app](https://money.example.com/bills/42)`. It only resolves on tailnet devices,
  which is fine because the user is always on the tailnet. Keep a stable, parseable marker such
  as `smtm:bill/42` in the description too, for reconciliation if the DB link is lost.
  - Caveat: the user can edit the description. Treat the DB link as authoritative and the marker
    as a hint.
- **Link from the app to Todoist:** `https://app.todoist.com/app/task/{id}`, as built by the SDK.
- **Comments** (`POST /comments` with `task_id`) can hold extra context or an audit trail, but
  aren't needed for linking.

## 4. Auth for a personal single-user app

- **Personal API token.** It is sent as `Authorization: Bearer <token>` (TS
  `getAuthHeader`). It is found in Todoist **Settings → Integrations → Developer** (from
  memory; the docs page wasn't reachable). It has full account access and no known expiry, and
  needs no app registration or redirect URI. That makes it the right fit for a self-hosted,
  single-user app.
  - Store it as a secret: environment variable or file, not in the repo. Show a clear error on
    401 so the user can rotate it.
- **OAuth 2.**
  - Requires registering an app in the Todoist App Management console, then the
    `authorize` → `access_token` flow at `https://todoist.com/oauth/`. Scopes are `task:add`,
    `data:read`, `data:read_write`, `data:delete` and `project:delete`, plus
    backup, billing and dev scopes.
  - New OAuth apps get **refresh tokens by default** with an `expires_in`. This is
    "immutable once on", so the app would have to store and refresh tokens. Apps without it get
    long-lived access tokens (TS `AuthTokenResponse` JSDoc).
  - An `access_tokens/migrate_personal_token` endpoint converts a personal token to an OAuth
    token for a registered app.
  - The redirect URI can be a tailnet URL, because the redirect happens in the user's browser.
  - OAuth only adds value if webhooks are ever pursued.

## Implications for the design

1. **Integration shape:** use a small Go client over `net/http` against
   `https://api.todoist.com/api/v1/`, with a personal token from config. No SDK dependency.
2. **Lifecycle mapping:**
   - App event "reminder due" → `POST /tasks` with `content`, `description` (deep link and
     marker), `project_id` (dedicated project), `labels`, and `due_date`/`due_datetime`.
   - App record changed → `POST /tasks/{id}`.
   - Settled in the app → `POST /tasks/{id}/close`.
   - Un-settled → `POST /tasks/{id}/reopen`.
   - Record removed → `DELETE /tasks/{id}`.
3. **Don't use Todoist recurrence** for recurring bills. Closing a recurring task reschedules it
   and doesn't mark it complete. The app should create one non-recurring task per occurrence,
   since the app owns the schedule.
4. **Completion detection:**
   - Run a background poller with incremental sync (Option A), persisting `sync_token`.
   - Default interval 60-300 s, which is far inside the limits. Optionally poll on demand when
     the user opens the relevant page.
   - Handle three transitions: `checked=true` (mark the record done in the app, recording
     `completed_at`), `checked=false` after done (reopen), and `is_deleted=true` (unlink, and
     possibly recreate or flag).
5. **Conflict rule:** decide which side wins when the app closes a task and the user reopens it
   in Todoist, or the reverse. The simplest rule is last-writer-wins by timestamp: app change
   time vs Todoist `updated_at`/`completed_at`.
6. **Idempotency:**
   - Add an outbox table, and send a stable `X-Request-Id` per outbox row.
   - Before retrying a create after a timeout, reconcile by listing the dedicated project and
     matching the description marker.
   - Treat 429 and 5xx as retryable with backoff; treat 4xx as permanent and surface it.
7. **Schema:**
   - Add `todoist_task_id TEXT` (nullable, unique) on linked records, or a `todoist_links`
     table with `(record_type, record_id, todoist_task_id, last_seen_checked,
     last_seen_updated_at)`.
   - Add a singleton row for `sync_token`.
   - Store the dedicated `project_id` (and label name) in settings.
8. **Privacy:** task content leaves the tailnet and lands at Todoist. Keep amounts or
   counterparties out of task text if that matters, and put details behind the deep link.
9. **Network:** the app needs **egress** to `api.todoist.com` only. No ingress is required.

## Open questions / unknowns

- **Rate-limit numbers** (1000 per 15 min REST and partial sync, 100 per 15 min full sync,
  100 commands per batch) and whether 429 responses carry `Retry-After` come from secondary
  sources. Verify against <https://developer.todoist.com/api/v1/> under "Request limits".
- **Incremental sync and completed or deleted tasks:** confirm with a spike that completed
  (`checked: true`) and deleted (`is_deleted: true`) tasks appear in incremental `items` for v1.
- **`X-Request-Id` deduplication:** the docs (as quoted) and the Python SDK changelog
  ("unused on the API level") conflict. A spike that sends the same ID twice on `POST /tasks`
  would settle it.
- **`GET /tasks/{id}` on a closed task:** does it return 404 or the task with `checked: true`?
  The SDK says "active (non-completed)".
- **Webhooks restricted to OAuth-authorized users:** from memory, not re-verified. It only
  matters if Funnel-based webhooks are ever considered.
- **Activity log plan gating** under current Todoist plans.
- **Labels on create:** does passing `labels: ["smtm"]` auto-create a missing personal label, or
  does the label need creating first with `POST /labels`?
- **Personal token location and lifetime** in current Todoist settings, and whether tokens can be
  scoped. Believed full-access and non-expiring.
- **Final shutdown date of REST v2 and Sync v9:** reported as 2026-02-10 by third parties. The
  official announcement wasn't reachable. Either way, it is past.

## Sources

Primary (first-party code, read at HEAD on 2026-12-11):

- Doist TypeScript SDK, `Doist/todoist-sdk-typescript` @ `49fb380` (2026-12-09):
  - [`src/consts/endpoints.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/consts/endpoints.ts): base URL, API version, endpoint paths
  - [`src/clients/task-client.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/clients/task-client.ts): HTTP methods per task operation
  - [`src/types/tasks/types.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/types/tasks/types.ts), [`src/types/tasks/requests.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/types/tasks/requests.ts): Task model, create and update args, completed-tasks args
  - [`src/todoist-api.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/todoist-api.ts): JSDoc for sync, `getTask`, the deprecated completed endpoint, close and reopen
  - [`src/types/sync/`](https://github.com/Doist/todoist-sdk-typescript/tree/main/src/types/sync): sync request and response, resource types, commands (`uuid`, `temp_id`)
  - [`src/transport/http-client.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/transport/http-client.ts), [`fetch-with-retry.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/transport/fetch-with-retry.ts): `X-Request-Id` and CORS note, retry and timeout behavior
  - [`src/types/apps/types.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/types/apps/types.ts), [`src/types/webhooks/tasks.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/types/webhooks/tasks.ts): webhook config (`callbackUrl`) and events
  - [`src/types/activity/`](https://github.com/Doist/todoist-sdk-typescript/tree/main/src/types/activity): activity log filters and event types
  - [`src/authentication.ts`](https://github.com/Doist/todoist-sdk-typescript/blob/main/src/authentication.ts): OAuth scopes, refresh tokens, personal-token migration
  - [`README.md`](https://github.com/Doist/todoist-sdk-typescript/blob/main/README.md): links to the official v1 docs and migration guide
- Doist Python SDK, `Doist/todoist-api-python` @ `3b7b8fb` (2026-12-08):
  - [`todoist_api_python/api.py`](https://github.com/Doist/todoist-api-python/blob/main/todoist_api_python/api.py): `complete_task` and recurring behavior, `uncomplete_task`, `get_tasks` (`ids`, `limit` up to 200), `get_completed_tasks_by_completion_date` (3-month window)
  - [`CHANGELOG.md`](https://github.com/Doist/todoist-api-python/blob/main/CHANGELOG.md): v1 migration in 3.0.0 (2025-04-11), `X-Request-Id` "unused on the API level", later re-added

Official, but **not reachable from this session** (cited by the SDKs and search results):

- Todoist API v1 reference: <https://developer.todoist.com/api/v1/> and <https://todoist.com/api/v1/docs>
- Migration guide: <https://todoist.com/api/v1/docs#tag/Migrating-from-v9>
- todoist-api Google Group: "Todoist API v1.0" announcement
  <https://groups.google.com/a/doist.com/g/todoist-api/c/LKz0K5TRQ9Q>, and "Final Shutdown of
  Sync API v9 and REST API v2" <https://groups.google.com/a/doist.com/g/todoist-api/c/brwENjfT_tk>

Secondary (used only where marked):

- Search-result snippets quoting the v1 "Request limits" section and the `X-Request-Id` text,
  for example <https://apis.io/rate-limits/todoist/todoist-rate-limits/> and
  <https://www.activepieces.com/blog/todoist-api-endpoints-rate-limits-and-errors-2026>
- Airbyte Todoist migration notes, for the v1 ID change:
  <https://docs.airbyte.com/integrations/sources/todoist-migrations>
- Drafts forum thread on the API deadline:
  <https://forums.getdrafts.com/t/todoist-api-updates-deadline-febrary-2026/16403>
