# HTTP listeners and profiles

Unkn0wnC2 beacons can reach their listeners over HTTP or HTTPS as well as DNS. A **listener** (the DNS server you built under [DNS listeners](DNS-Listeners)) always answers DNS, and additionally binds an HTTP/HTTPS socket for every HTTP **profile** that Archon assigns to it. A profile describes how that socket looks on the wire: URIs, methods, headers, body codecs, status codes and the TLS pin.

## Transport modes

A beacon runs in one of three modes, set at build time and changeable on a live beacon:

| Mode | What travels over DNS | What travels over HTTP |
|---|---|---|
| `dns` (default) | everything | nothing |
| `http` | nothing | everything |
| `dual` | only the A-record task-readiness signal | registration, tasking, chunk fetches, results |

In **dual** mode the beacon polls with an A-record query. The listener answers with the task-ready IP if work is waiting, or the ACK IP if not. On a task-ready signal the beacon makes one HTTP request to pull the task, then returns results over HTTP. The A-record signal is only a peek: the HTTP request is the real delivery, so a task cannot be handed out twice.

## Authoring a profile

Go to **Listeners -> HTTP Profiles**. Each stored profile is a JSON document.

![HTTP Profiles editor](images/listeners-http.png)

- **Stored Profiles**: every profile, with the address beacons would dial and an **Assign to all** button. Click a profile to load it into the editor.
- **Editor**: **Name** (letters, digits, dot, dash or underscore) and **Document (JSON)**.
- **Save** stores and validates the profile. **Load Template** loads the shipped template. **Reformat** pretty-prints the JSON. **Download** saves a copy. **Delete** removes it. **New** clears the editor for a new profile.

A fresh install ships one profile named `default` (you can also fetch it from `GET /api/http/profile-template`). It serves `http` on port `8445`, carries a full ordered request-header template, HMAC auth and AES-GCM bodies, and sets `beacon_host` to `127.0.0.1:8445`. Before using it for real, change `beacon_host` to where beacons will dial (and `bind_port` if your listener uses another port).

### Profile reference

| Field | Meaning |
|---|---|
| `name` | Profile name. Defaults to the file stem / stored name. |
| `enabled` | `false` parks the profile without deleting it. |
| `bind_addr`, `bind_port` | Where the listener binds. Defaults `0.0.0.0`, `8443`. |
| `scheme` | `http` or `https`. Defaults to `http`; HTTPS must name its certificate. |
| `host_header` | Host header the beacon sends. Empty uses the connection host. |
| `beacon_host` | Where beacons connect, `host:port`. The listener ignores it; builds read it to fill the beacon's `host`. |
| `beacon_scheme` | Scheme builds dial (`http` or `https`). Useful behind a TLS-terminating proxy: the listener can serve `http` while beacons dial `https`. Empty means "use the served scheme". |
| `tls.cert_file`, `tls.key_file` | Required for `https`. |
| `tls.spki_sha256` | The pin: base64 SHA-256 of the certificate's SubjectPublicKeyInfo. |
| `tls.min_version` | `1.2` (default) or `1.3`. |
| `uris` | Paths for `register`, `task`, `result`, `ack`. One or more per operation; the beacon picks at random. |
| `methods` | HTTP method per operation. Defaults `POST`, `GET`, `POST`, `GET`. |
| `user_agents` | Pool the beacon picks from, one per transport instance. |
| `headers` | Legacy ordered custom request headers. |
| `request_headers` | Authoritative ordered request-header template. When present, only these headers are sent. |
| `response_headers` | Custom response headers (per-operation entries and templates supported). |
| `omit_response_headers` | Automatic response headers to suppress, for example `Date`. |
| `request_body`, `response_body` | Body codec and optional padding. |
| `auth` | `hmac-sha256` (default), `shared-header`, or `none`. |
| `status` | Status codes for `ok`, `empty`, `not_found`, `error`. |
| `jitter` | Random per-response delay in ms. |
| `max_body_bytes` | Request and response size cap. Default 1 MiB. |

**Body codecs:** `raw`, `base64`, `base36`, `aes-gcm-base64`, `aes-gcm-base36`. The AES codecs use the same key as the DNS path. `padding_field` with `pad_min`/`pad_max` adds random body padding.

### URIs and operations

| Operation | Protocol messages |
|---|---|
| `register` | `CHK`, `CHK_META` |
| `task` | `POLL`, `TASKGET` |
| `result` | `RESULT_META`, `DATA`, `RESULT_COMPLETE`, `RESULT` |
| `ack` | `STATUS` |

`POST` operations carry the message in the request body. `GET` operations carry it in the query parameter named by `request_body.field`.

### Custom request headers

`request_headers` is an ordered array of `{name, value, operations?}` entries. Its order is the literal wire order; no extra headers are added. Values can use:

| Template | Expansion |
|---|---|
| `{{host}}` | `host_header`, or the connection target |
| `{{user_agent}}` | The user agent chosen for this transport instance |
| `{{content_type}}` | `application/json` when the request has a body, else empty |
| `{{content_length}}` | Exact encoded body length (`0` for GET) |
| `{{auth}}` | The auth header value |
| `{{method}}` | Upper-case method |
| `{{path}}` | Path without query |
| `{{request_target}}` | Full request target including query |
| `{{operation}}` | `register`, `task`, `result`, `ack` |

An authoritative template is rejected unless every operation has a `Host` header, body operations have `Content-Length: {{content_length}}`, and authenticated operations carry the auth header with `{{auth}}`.

### Authentication and TLS

- `hmac-sha256` signs `METHOD`, the full request target (query included), timestamp and body with a key derived from the C2 encryption key, sent as `<unix-timestamp>.<signature>` in the configured header. `max_skew_secs` (default 60) bounds replay.
- For HTTPS, `tls.spki_sha256` makes a self-signed listener trustworthy: the beacon aborts the handshake unless the certificate's SPKI matches the pin. The listener refuses to start if its certificate does not match its own pin. Renewing a certificate with the same keypair keeps the pin valid.
- Behind a TLS-terminating proxy such as Cloudflare (Flexible mode), serve `http` on the origin with `beacon_scheme: https` and `beacon_host` set to the proxy hostname. No origin certificate or pin is needed in that setup; keep bot challenges off that hostname and restrict the origin port to the proxy's egress.

## Assigning profiles to a listener

Open the listener from the Listeners table (**Listeners -> DNS Servers -> click the row**).

![Listener detail](images/listener-detail.png)

- **Assigned HTTP Profiles**: pick a profile under **Select a profile...** and click **Assign**. **Manage Profiles** opens the profile editor.
- **Cover site (optional)**: upload a folder (with `index.html` at its root) that the listener serves for paths that are not C2 URIs.
- **HTTP Listeners on this host**: what the listener reports it is actually serving, and why a profile is not running (port in use, missing certificate, pin mismatch).

The listener pulls its assignments from Archon every 60 seconds and applies them without a restart. URI, header, status and codec changes take effect immediately. A change to bind address, port, scheme or certificate makes that listener rebind. Removing an assignment stops that socket. The last known assignment stays in force if Archon is unreachable. A broken assignment is reported on the listener page, not fatal: the listener keeps answering DNS.

## Building a beacon for HTTP

In **Payloads**, set **Transport** to **HTTP only** or **Dual (DNS + HTTP)**, tick the HTTP profiles to embed, and build. `beacon_host` from the profile fills the beacon's target host. For dual mode you can also set the fallback threshold and retry interval.

In **dual** mode, after `http_fallback_after_failures` consecutive HTTP failures (default 3) the beacon returns to the full DNS path and retries HTTP after `http_retry_backoff_secs` (default 60). In **http** mode there is no fallback: failures are retried on the normal sleep interval.

## Changing a live beacon's transport

On the beacon page, **Overview -> Transport**:

1. Tick the DNS domains and HTTP listeners the beacon may use. The mode follows the selection: DNS only, HTTP only, or both (dual).
2. Click **Apply To Beacon**. Archon sends an `update_transport` task over the transport the beacon is currently using; the beacon applies it without restarting.

If you move a beacon to `http` and its listener is unreachable, the beacon is blind (no DNS fallback) but not bricked: it keeps retrying and registers again when a listener answers. Use `dual` when you cannot tolerate an unreachable window.

## Changing a profile safely

A profile lives on two sides: the listener and the copy embedded in each beacon. Fields fall into three classes:

- **Listener-only** (change any time): `enabled`, `jitter`, `status.empty`, `status.error`, `auth.max_skew_secs`, padding, `max_body_bytes`.
- **Listener rebind** (no beacon change needed unless the beacon's target moves): `bind_addr`, `bind_port`, `scheme`, `tls.*`.
- **Must match the beacon** (coordinated change): `uris`, `methods`, `auth.mode`/`auth.header`, body codecs, `beacon_host`, `tls.spki_sha256`.

URIs and methods rotate with zero downtime: add the new path alongside the old in the profile and in beacons, wait for beacons to pick up the list, then remove the old path. For the rest, either push the new configuration to the beacons first and then change the listener, or add a second profile on a second port, move beacons to it, and retire the old one.

## Verifying a deployment

1. Start the listener. Log lines report each HTTP listener and its bound address.
2. A request to an unmatched path returns the profile's `not_found` status with an empty body. Scanners see the same response for a wrong path, a wrong signature or a non-C2 request; probes never reach the C2 pipeline.
3. Assign the profile to the listener. Within a minute the listener page shows it running with its bound address.
4. Build and run a `dual` beacon; its registration appears on the Dashboard.
5. Queue a task; the A-record poll reports task-ready and the HTTP request delivers the task; results return over HTTP.
6. Remove the assignment: the socket stops. Re-assign it: it comes back without touching the host.
7. Stop the HTTP assignment on a dual beacon and confirm it falls back to DNS after `http_fallback_after_failures`, then resumes HTTP when the profile is back.

Full reference: https://github.com/abb3rrant/Unkn0wnC2/blob/main/docs/http-transport.md
