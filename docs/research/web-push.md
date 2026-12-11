# Web push to a tailnet-only PWA (iOS, Android) and sending it from Go

Research for ticket #9. Researched 2026-12-11.

## TL;DR

**Yes, it works.** Web push needs no inbound traffic from Apple, Google or Mozilla to our server. The Go server makes outbound HTTPS POSTs to the push endpoint stored in each subscription. The phone gets the message over its own always-on connection to its vendor's push network (APNs on Apple devices, FCM for Chrome on Android). The push service never fetches our origin, so a tailnet-only origin is fine.

What the origin does need:

- **A secure context.** The Push API is `[SecureContext]`. A publicly trusted certificate on the custom domain (for example Let's Encrypt issued via DNS-01) meets this. The device only needs to reach the origin over Tailscale when it:
  - installs the app,
  - registers or updates the service worker,
  - subscribes,
  - opens a URL after the user taps a notification.

**iPhone/iPad:**

- iOS/iPadOS 16.4 or later.
- The app must be added to the Home Screen and opened from there. On iOS 26 every Home Screen site opens as a web app by default.
- The permission request must come from a user gesture, such as tapping a button.
- Every push must show a visible notification. If it does not, Safari revokes the permission.
- Payload limit is 4 KB. TTL storage is at most 30 days.
- Badges work through `navigator.setAppBadge`.

**Android:** Chrome or Firefox supports push in a normal browser tab. Installing the app is not required.

**From Go:** use `github.com/SherClockHolmes/webpush-go` (MIT, v1.4.0 from Jan 2025, last commit Apr 2026, imported by about 262 modules). The alternative is its modernised fork `github.com/ergochat/webpush-go/v2`. Either handles VAPID (RFC 8292) and `aes128gcm` payload encryption (RFC 8291) in one call.

## 1. Platform requirements

### iOS / iPadOS (Safari/WebKit)

- **Version and install requirement.** Apple: "Add web push to Home Screen web apps in iOS 16.4 or later and Webpages in Safari 16 for macOS 13 or later." In a regular iOS Safari tab, push is not available. It only works in a Home Screen web app. ([Apple][apple-webpush])
- **No Apple developer account needed.** "You don't need to join the Apple Developer Program to send web push notifications." ([Apple][apple-webpush])
- **Permission prompt rule.** "Provide a method for the user to grant permission with a gesture, such as clicking or tapping a button. When the user completes the gesture, call the push subscription method immediately from the gesture's event handler code." ([Apple][apple-webpush])
- **No silent push.** "Safari doesn't support invisible push notifications. Present push notifications to the user immediately after your service worker receives them. If you don't, Safari revokes the push notification permission for your site." ([Apple][apple-webpush])
  - Practical consequence: the service worker's `push` handler must always call `showNotification`.
- **iOS 26 Home Screen change.** Since iOS/iPadOS 26, any site added to the Home Screen opens as a web app by default. The "Open as Web App" toggle in the Add to Home Screen sheet can turn this off. Before iOS 26, a manifest `display` value (or the legacy meta tag) was needed. ([WebKit, Safari 26.0][webkit-26]; [heise][heise-ios26])
  - We should still ship a manifest with `display: standalone` for older iOS versions.
- **Declarative Web Push (iOS/iPadOS 18.4+, Safari 18.4+).**
  - A push payload that is JSON with `"web_push": 8030` and a `notification` object (at least `title` and `navigate` URL) is shown by the browser without running any service worker code.
  - `app_badge` can update the badge.
  - `"mutable": true` hands the message to the service worker so it can rewrite the notification. If the service worker fails or has been evicted, the declarative notification is shown as a fallback.
  - `PushManager` is also exposed on `window`.
  - Messages without the magic key fall back to classic service-worker push. This keeps it backward compatible. ([WWDC25 "Learn more about Declarative Web Push"][wwdc25-235]; [W3C Push API editor's draft][w3c-push])
  - There is an open, unconfirmed WebKit bug report that `tag` coalescing does not work with declarative push on 18.4 ([WebKit bug 319860][wk-319860]).
- **Badging.** "To display badge counts on your web app's icon, use `navigator.setAppBadge` … Clear the badge count with `navigator.clearAppBadge`. Users can configure badging permissions for your Home Screen web app in Notifications settings in iOS 16.4 or later." ([Apple][apple-webpush])
- **EU.** iOS 17.4 betas removed Home Screen web apps in the EU (DMA). Apple reversed this on 2024-03-01, and Home Screen web apps (WebKit-based) remain available in the EU. ([MacRumors][macrumors-eu]; [TechCrunch][techcrunch-eu])
  - This is a reminder that the platform can change under us.
- **Storage eviction.** Apple's WWDC25 talk notes that "Intelligent Tracking Prevention limits the lifetime of the JavaScript required for original Web Push" ([WWDC25][wwdc25-235]). This means service workers can be removed, and it is one of the motivations for declarative push.
  - I could not reach webkit.org to confirm exactly how ITP's 7-day script-storage cap applies to Home Screen web apps. See Open questions.

### Android and desktop

- **Chrome (Android and desktop) uses Firebase Cloud Messaging** as its push service. Endpoints look like `https://fcm.googleapis.com/...`. ([Chrome for Developers, "Use Web Push"][chrome-ext-push], snippet via search because developer.chrome.com was not reachable from this session)
  - Push works from a normal browser tab. Installing the PWA is not required.
- **Chrome requires `userVisibleOnly: true`** for web pages: `subscribe()` is rejected otherwise. Only extensions (Chrome 121+) may set it to false. ([W3C public-webapps-github, Dec 2025][w3c-gh-uvo]; [Chrome "Use Web Push"][chrome-ext-push]; [Blink intent to ship][blink-its])
  - Historically, Chrome showed a generic notification ("This site has been updated in the background") if a push arrived and the service worker showed nothing ([Mozilla bug 1437919][moz-1437919]). The rule is the same as on iOS: always show a notification.
- **Firefox (Mozilla autopush).**
  - Endpoints are on `push.services.mozilla.com` / `updates.push.services.mozilla.com`.
  - A `TTL` header is required; the service may clamp it and returns the effective value ([Mozilla Services blog, 2016][moz-ttl]; [autopush-rs HTTP docs][autopush-rs]).
  - Older autopush docs mention a reduced payload limit (about 2744 bytes) on bridged (FCM/APNs) connections, such as Firefox for Android/iOS. This doc is marked obsolete and I could not confirm the current number ([autopush legacy docs][autopush-legacy]).
- **Permission prompts.** Chrome does not require a user gesture for `Notification.requestPermission()`, but it may apply a "quieter" permission UI. Firefox requires a gesture (from memory, not verified this session). Asking from a button click is the safe design on every platform.
- **Badging on Android.** From memory, not verified this session: the Badging API is not supported on Chrome for Android, where launchers show notification dots instead. It works for installed PWAs on desktop Chrome and Edge on Windows and macOS. Treat badges as an iOS/desktop nicety.

## 2. Server side: VAPID, subscription storage, encryption

### Protocol pieces

| Piece | Spec | What we do |
|---|---|---|
| Delivery | RFC 8030 (Generic Event Delivery Using HTTP Push) | `POST` the encrypted body to `subscription.endpoint` with `TTL`, optional `Urgency` (`very-low`/`low`/`normal`/`high`) and optional `Topic` (≤32 base64url chars, collapses pending messages) |
| Payload encryption | RFC 8291 (Message Encryption for Web Push) + RFC 8188 (`aes128gcm`) | ECDH with the subscription's `p256dh` key + `auth` secret, `Content-Encoding: aes128gcm` |
| Server identity | RFC 8292 (VAPID) | One P-256 ECDSA key pair per deployment. The public key is passed to `pushManager.subscribe({applicationServerKey})`. Each request carries an ES256 JWT (`aud` = push service origin, `exp` ≤ 24 h, `sub` = `mailto:` or `https:` contact) |

Apple's requirements, from [Apple][apple-webpush]:

- **Network allowlist.** "If your network infrastructure limits which URLs your server can access, allow access for `https://*.push.apple.com`."
- **Transport.**
  - TLS with SNI.
  - HTTP/1.1 (the default) or HTTP/2 via ALPN.
  - At most 100 unacknowledged pipelined requests on HTTP/1.1.
  - On HTTP/2, respect `SETTINGS_MAX_CONCURRENT_STREAMS`.
- **Required headers.**
  - `TTL`: positive number. "may store the notification for 30 days or fewer … The number of notifications the push services stores while the device is offline is limited."
  - `Authorization` (VAPID JWT + public key). "The public key you include must match the public key you provided to `PushManager.subscribe`. Don't refresh your JWT more frequently than once per hour."
  - `Content-Encoding`.
  - Optional `Topic` and `Urgency`. "To attempt to deliver the notification immediately, specify `high`."
- **Error handling.** The responses we must handle:
  - `201` OK.
  - `400` bad request.
  - `403` auth error, with `reason` codes:
    - `BadJwtToken`: sub not a URL or `mailto:`, wrong `aud`, or `exp` more than one day ahead.
    - `VapidPkHashMismatch`.
    - `BadVapidPublicKey`.
  - **`410` "The device token has expired"**: delete the subscription.
  - **`413` `PayloadTooLarge` "over the limit of 4 KB"**.
  - **`429` `TooManyRequests`** to the same device.
  - `500` / `503`: retry later.

FCM and Mozilla use the same RFC 8030 status semantics. `404`/`410` mean the subscription is gone and should be deleted. This is standard behaviour, but I could not fetch those vendors' docs this session.

### Subscription storage

The browser gives `PushSubscription.toJSON()` = `{endpoint, expirationTime, keys: {p256dh, auth}}` ([W3C Push API][w3c-push]). Store per device:

- `endpoint` (unique; its host tells you which vendor)
- `p256dh`, `auth` (base64url)
- `expiration_time` (nullable; usually null)
- the user/account it belongs to
- a device label (for example a user-agent summary) so the user can see and revoke devices
- `created_at`, `last_success_at`, `last_error`

Lifecycle:

- Delete the row on `404`/`410`.
- The spec defines a `pushsubscriptionchange` event, fired when the UA refreshes or loses a subscription. The client should re-POST the new subscription when this fires.
- Also re-sync on every app launch: call `getSubscription()` and upsert. This is a cheap safety net, because event support varies by browser (not verified per browser).
- Rotating the VAPID key pair invalidates every existing subscription. Apple rejects mismatches with `VapidPkHashMismatch`. Generate the key pair once and keep it with the app's other secrets.

### What the push vendors see

- Payloads are end-to-end encrypted (RFC 8291). Apple, Google and Mozilla see:
  - the endpoint,
  - the timing,
  - the ciphertext size,
  - our server's public egress IP,
  - the VAPID `sub` contact.
- `webpush-go` pads every message to the full 4096-byte record by default, so even size leaks little.
- **The `sub` contact is sent to the vendors.** Use a dedicated address or an `https:` URL, never a personal mailbox hard-coded in the repo. Keep it in runtime config.
- The notification **text is visible on the lock screen.** For a finance app, decide whether to include amounts at all.

## 3. Go libraries

### `github.com/SherClockHolmes/webpush-go` (the de facto choice)

From the cloned source and pkg.go.dev:

- **Health and versions.**
  - MIT licence.
  - Tags: v1.4.0 (2025-01-02), v1.3.0 (2023-10-03), v1.2.0 (2022-02-01).
  - Untagged commits after v1.4.0:
    - 2025-11-07: race fix (the message buffer is copied) and the `VapidExpiration` option now honoured.
    - 2026-04-21: `AuthScheme` option adds the `WebPush` scheme in addition to the default `vapid t=…, k=…`.
  - pkg.go.dev reports "Imported by: 262 modules". Maintenance is low-cadence but alive.
  - Dependencies: `golang-jwt/jwt/v5` and `golang.org/x/crypto` (for HKDF).
- **API.**
  - `GenerateVAPIDKeys()`.
  - `SendNotificationWithContext(ctx, msg, *Subscription, *Options) (*http.Response, error)`.
  - `Options{Subscriber, VAPIDPublicKey, VAPIDPrivateKey, TTL, Urgency, Topic, RecordSize, HTTPClient, VapidExpiration, AuthScheme}`.
- **Behaviour worth knowing.**
  - Encrypts with `aes128gcm` and sets `Content-Encoding`, `TTL`, `Topic`, `Urgency`.
  - **Pads to `MaxRecordSize = 4096`** by default. The maximum plaintext is therefore about 3993 bytes; `ErrMaxPadExceeded` is returned if it is too big.
  - The JWT has `aud` = the endpoint's scheme+host and `exp` defaults to now + 12 h. This fits Apple's 24-hour cap. Note that in v1.4.0 a custom `VapidExpiration` was ignored, which was fixed after the tag.
  - **Gotcha:** `Subscriber` gets `mailto:` prepended unless it starts with `https:`. Passing `"mailto:x@example.com"` produces `mailto:mailto:…`, which Apple rejects as `BadJwtToken`. Pass the bare address or an https URL.
  - A **new JWT is signed for every send.** Apple says not to refresh more than once per hour. At our volume (a few notifications per day per user) this is very unlikely to matter, but a cached-token wrapper is easy if Apple ever starts returning 403/429.
  - It returns the raw `*http.Response`. We must read the status code and `reason` JSON ourselves, delete the subscription on 404/410, and close the body.

### `github.com/ergochat/webpush-go/v2` (fork)

- v2.0.0, 2025-01-16. Maintained by the Ergo IRC server project for its own use.
- **Uses stdlib `crypto/ecdh`.** Keys are typed: `Keys{Auth [16]byte; P256dh *ecdh.PublicKey}`, validated by `DecodeSubscriptionKeys`.
- `VAPIDKeys` serialises as PEM (PKCS#8).
- `SendNotification(ctx, …)` takes a context.
- `EncryptNotification` is exported, which makes testing easy.
- It does not double-prefix `mailto:`.
- JSON forms of subscriptions are compatible with v1. ([pkg.go.dev][ergo-pkg], CHANGELOG in repo)
- Smaller user base. Its `go.mod` pins older `x/crypto` (v0.9.0) and `jwt` (v5.2.1).

### Rolling our own

The whole RFC 8291 + 8292 path is roughly 150 lines with Go stdlib alone: `crypto/ecdh`, `crypto/ecdsa`, `crypto/aes`/`cipher`, `crypto/hkdf` (stdlib since Go 1.24), and a hand-built ES256 JWT. Both libraries above are small enough to read, so vendoring or rewriting is a low-risk fallback if neither stays maintained.

## 4. Tailnet-only origin: does anything need to be inbound?

- **No inbound path from push services.** The application server initiates the RFC 8030 flow (`POST` to the endpoint). The push service delivers to the user agent over the UA's own connection. Nothing in Apple's server requirements involves the push service contacting our origin: they only cover outbound access to `*.push.apple.com` ([Apple][apple-webpush]). The VAPID `aud` is the push service's origin, not ours.
- **Outbound egress is required.** The Go process must reach `*.push.apple.com`, `fcm.googleapis.com` and Mozilla's push hosts over the public internet.
  - tsnet only affects connections made through the `tsnet.Server`.
  - A plain `http.Client` uses the host's normal network, so this works as long as the host has internet egress.
- **The service worker works on a tailnet-only origin** as long as it is a secure context with a valid publicly trusted certificate. A DNS-01-issued certificate on a custom domain qualifies. Specs and browsers do not care where the origin's IP is routable. ([W3C Push API: `[SecureContext]`][w3c-push])
- **The device needs Tailscale connected only when talking to the origin:**
  - first install and subscribe,
  - service worker updates,
  - API calls the service worker makes on `push` (avoid these; put what you need in the payload),
  - opening the app after a tap.
  - **Receiving and displaying a notification does not need Tailscale up**, because APNs/FCM run over the phone's normal connection.
  - If Tailscale is off when the user taps, the app opens and the page load fails until the VPN connects. Design the notification so it is useful without a tap.
- Declarative Web Push on iOS 18.4+ goes further: it needs no service worker code to display the notification, which removes another origin dependency.

## 5. Limits

- **Payload size.**
  - Apple: 4 KB (`413 PayloadTooLarge`).
  - RFC 8030 requires push services to accept at least 4096 octets.
  - RFC 8291 leaves about 3993 bytes of plaintext in a single 4096-byte record.
  - Firefox on bridged mobile connections may be lower (about 2744 bytes, per obsolete docs).
  - **Budget about 2 KB of JSON**: title, short body, URL, badge count, tag.
- **Delivery guarantees: none beyond best effort.**
  - Apple stores undeliverable messages for up to `TTL` (≤30 days) and keeps only a limited number per offline device. "If the push service can't deliver the notification, the push service removes the notification from storage permanently." ([Apple][apple-webpush])
  - `Topic` lets a newer message replace a pending one.
  - `Urgency: high` asks for immediate delivery. `low`/`very-low` let the device batch for battery.
  - There is no delivery receipt to the application server. The `201` only means the push service accepted the message.
  - Users can mute the app via Focus/notification settings.
- **Rate.** Apple: `429` for "too many consecutive requests to the same device token". Use at most 100 in-flight requests on HTTP/1.1. Irrelevant at our scale.
- **Badges.**
  - iOS 16.4+ Home Screen apps and desktop installed PWAs: `navigator.setAppBadge(n)`, callable from the service worker's `push` handler, or `app_badge` in declarative push.
  - Users can disable badges per app on iOS.
  - Not on Chrome for Android (unverified this session).

## Implications for the design

1. **Push is viable with the tailnet-only design and needs no inbound exposure.** The server needs internet egress to `*.push.apple.com`, `fcm.googleapis.com` and Mozilla's push hosts, and must not send these requests through tsnet.
2. **iPhone users must install the PWA to the Home Screen** before they can enable notifications.
   - The settings page needs an "Enable notifications" button that calls `Notification.requestPermission()` / `pushManager.subscribe()` in the click handler.
   - It should explain the install step when `PushManager` is missing (iOS Safari tab).
3. **Every push must produce a visible notification.** No silent or background-sync pushes on iOS or Chrome. Do not design features (such as "refresh cached balances overnight") around invisible push.
4. **Send self-contained payloads.**
   - Title, short body, tag/Topic, target URL, badge count, kept ≤ about 2 KB.
   - Prefer the Declarative Web Push JSON shape (`web_push: 8030`) plus a classic service worker that handles the same JSON, so one payload works on iOS 18.4+, older iOS, Android and desktop.
   - Do not fetch the origin from the service worker's push handler, because Tailscale may be down.
5. **Privacy.** Lock-screen text is visible to anyone holding the phone, and push vendors see metadata (not content).
   - Default to non-sensitive text ("3 transactions need review") rather than amounts.
   - Possibly make detail a per-user setting.
6. **Data model.** Add a `push_subscriptions` table:
   - `endpoint` (unique), `p256dh`, `auth`, `user_id`, device label, timestamps, last error.
   - Delete on 404/410; upsert on every app launch.
   - Store the VAPID key pair once in server config/secret storage; never rotate it casually.
   - Put the VAPID `sub` contact in runtime config.
7. **Library choice.** Use `SherClockHolmes/webpush-go`. If we want the post-v1.4.0 fixes, pin a recent commit; otherwise accept v1.4.0's 12 h fixed expiry. `ergochat/webpush-go/v2` is the alternative if we prefer stdlib `crypto/ecdh` types. Either way, wrap it in a small `notify` package that:
   - maps status codes and Apple `reason`s to actions (delete, retry, alert),
   - closes response bodies,
   - passes `Subscriber` without a `mailto:` prefix.
8. **Delivery is best effort.** Anything important (a due bill, a failed import) must also be visible in-app, for example an inbox or badge on next open. Push is a nudge, not the record.

## Open questions / unknowns

- **ITP and Home Screen apps.** I could not confirm from webkit.org whether Safari's ITP script-storage eviction (7 days without interaction) applies to Home Screen web apps' service workers and push subscriptions. Declarative Web Push sidesteps this for display, but a lost subscription still needs re-subscribe-on-launch.
- **`pushsubscriptionchange` support.** Support across Safari, Chrome and Firefox is not verified. The plan relies on re-syncing on launch anyway.
- **Silent-push revocation threshold.** Apple's doc says permission is revoked if a notification is not shown. The exact tolerance is undocumented in the sources I reached.
- **Other vendors' current limits.** FCM web push TTL maximum (commonly cited as 4 weeks) and Mozilla's current payload/TTL caps: their primary docs (firebase.google.com, developer.chrome.com, mozilla-services GitHub docs) were not reachable from this session.
- **Android badging and Firefox's gesture requirement** are stated from memory, not verified this session.
- **Declarative push `tag` coalescing bug** on iOS 18.4 ([WebKit bug 319860][wk-319860]): status unknown. Prefer `Topic` (server-side collapse) as well as `tag`.
- **Per-send JWT and Apple's hourly guidance.** Whether Apple ever enforces "don't refresh your JWT more frequently than once per hour" against per-send JWTs is unknown. It is low risk at our volume.
- **Primary sources I could not reach** because the session's network policy blocked them:
  - webkit.org (Web Push for Web Apps on iOS and iPadOS, Meet Declarative Web Push, Safari 26 features),
  - developer.mozilla.org,
  - developer.chrome.com / web.dev,
  - rfc-editor.org,
  - tailscale.com.
  
  The facts attributed to them come from search-result snippets or well-known RFC content, and are marked as such. The RFC 8030/8291/8292 details above are from the RFCs as I know them and were not re-fetched this session.

## Sources

- [apple-webpush]: Apple Developer, "Sending web push notifications in web apps and browsers" — https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers (fetched via its JSON data endpoint, 2026-12-11)
- [wwdc25-235]: Apple, WWDC25 session 235 "Learn more about Declarative Web Push" (transcript) — https://developer.apple.com/videos/play/wwdc2025/235/
- [w3c-push]: W3C Push API editor's draft (source) — https://raw.githubusercontent.com/w3c/push-api/gh-pages/index.html ; published drafts e.g. https://www.w3.org/TR/2026/WD-push-api-20261121/
- [webkit-26]: WebKit, "WebKit Features in Safari 26.0" — https://webkit.org/blog/17333/webkit-features-in-safari-26-0/ (search snippet only; not fetched)
- [heise-ios26]: heise, "iOS 26 and iPadOS 26: Changed web app behaviour on the home screen" — https://heise.de/-10749652
- WebKit, "Web Push for Web Apps on iOS and iPadOS" — https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/ (not reachable from this session)
- WebKit, "Meet Declarative Web Push" — https://webkit.org/blog/16535/meet-declarative-web-push/ (not reachable; search snippet only)
- [wk-319860]: WebKit Bugzilla 319860 — https://bugs.webkit.org/show_bug.cgi?id=319860 (search snippet only)
- [macrumors-eu]: MacRumors, "Apple Walks Back Decision to Disable Home Screen Web Apps in the EU" (2024-03-01) — https://www.macrumors.com/2024/03/01/apple-walks-back-decision-to-disable-eu-web-apps/
- [techcrunch-eu]: TechCrunch, "Apple reverses decision about blocking web apps on iPhones in the EU" — https://techcrunch.com/2024/03/01/apple-reverses-decision-about-blocking-web-apps-on-iphones-in-the-eu/
- [chrome-ext-push]: Chrome for Developers, "Use Web Push" — https://developer.chrome.com/docs/extensions/how-to/integrate/web-push (search snippet only)
- [w3c-gh-uvo]: W3C public-webapps-github archive, Dec 2025 (userVisibleOnly discussion) — https://lists.w3.org/Archives/Public/public-webapps-github/2025Dec/0018.html (search snippet only)
- [blink-its]: Blink "Intent to Ship: Push API" — https://groups.google.com/a/chromium.org/g/blink-dev/c/UdGlL9PtBLo (search snippet only)
- [moz-1437919]: Mozilla Bugzilla 1437919 — https://bugzilla.mozilla.org/show_bug.cgi?id=1437919 (search snippet only)
- [moz-ttl]: Mozilla Services blog, "WebPush's New Requirement: TTL Header" (2016) — https://blog.mozilla.org/services/2016/02/20/webpushs-new-requirement-ttl-header/ (search snippet only)
- [autopush-rs]: Mozilla autopush-rs, HTTP endpoints — https://mozilla-services.github.io/autopush-rs/http.html (search snippet only)
- [autopush-legacy]: autopush (legacy, marked obsolete), HTTP endpoints — https://autopush.readthedocs.io/en/latest/http.html (search snippet only)
- SherClockHolmes/webpush-go source (cloned 2026-12-11, HEAD 2026-04-21) — https://github.com/SherClockHolmes/webpush-go ; pkg.go.dev versions/importers — https://pkg.go.dev/github.com/SherClockHolmes/webpush-go
- [ergo-pkg]: ergochat/webpush-go v2 — https://pkg.go.dev/github.com/ergochat/webpush-go/v2 ; source/CHANGELOG — https://github.com/ergochat/webpush-go
- RFC 8030 (HTTP Push), RFC 8291 (Message Encryption for Web Push), RFC 8292 (VAPID), RFC 8188 (aes128gcm) — https://www.rfc-editor.org/rfc/rfc8030 , /rfc8291 , /rfc8292 , /rfc8188 (not reachable from this session)

[apple-webpush]: https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers
[wwdc25-235]: https://developer.apple.com/videos/play/wwdc2025/235/
[w3c-push]: https://www.w3.org/TR/2026/WD-push-api-20261121/
[webkit-26]: https://webkit.org/blog/17333/webkit-features-in-safari-26-0/
[heise-ios26]: https://heise.de/-10749652
[wk-319860]: https://bugs.webkit.org/show_bug.cgi?id=319860
[macrumors-eu]: https://www.macrumors.com/2024/03/01/apple-walks-back-decision-to-disable-eu-web-apps/
[techcrunch-eu]: https://techcrunch.com/2024/03/01/apple-reverses-decision-about-blocking-web-apps-on-iphones-in-the-eu/
[chrome-ext-push]: https://developer.chrome.com/docs/extensions/how-to/integrate/web-push
[w3c-gh-uvo]: https://lists.w3.org/Archives/Public/public-webapps-github/2025Dec/0018.html
[blink-its]: https://groups.google.com/a/chromium.org/g/blink-dev/c/UdGlL9PtBLo
[moz-1437919]: https://bugzilla.mozilla.org/show_bug.cgi?id=1437919
[moz-ttl]: https://blog.mozilla.org/services/2016/02/20/webpushs-new-requirement-ttl-header/
[autopush-rs]: https://mozilla-services.github.io/autopush-rs/http.html
[autopush-legacy]: https://autopush.readthedocs.io/en/latest/http.html
[ergo-pkg]: https://pkg.go.dev/github.com/ergochat/webpush-go/v2
