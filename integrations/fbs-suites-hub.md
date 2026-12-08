# FBS Suites hub: the event contract

How an FBS app tells the rest of the suite that something happened (a sign-up, a payment, a demo visitor), and how the FBS CRM receives it.

- **Applies to:** every FBS app that sends events (People, Pay, Learn, Connect, Work, Stock), the hub (`fbs-suites-mcp`) and the receiver (`laravel-fbs-crm`).
- **Sources:**
  - `fbs-suites-mcp`: `docs/superpowers/specs/2026-11-05-mcp-fbs-suites-design.md` (Webhook hub), `app/Hub/{Signature,Router,HookRefusal,HookCheck}.php`, `app/Http/Controllers/HookController.php`, `app/Jobs/DeliverEvent.php`, `app/Coolify/*` (Platform › Coolify), migrations `2026_11_10_000100_route_demo_opened_to_crm` and `2026_11_12_000100_route_subscription_paid_to_crm`.
  - The senders `app/Support/SuiteHub.php`, `app/Jobs/SendSuiteHubEvent.php` and `app/Http/Controllers/SuiteHubCheckController.php` in People, Stock, Work, Learn, Pay and Connect.
  - `laravel-fbs-crm`: `routes/api.php`, `app/Http/Requests/Api/SignupIntakeRequest.php`, `app/Support/Intake/*`.
- **Last updated:** 2026-11-21 (optional `demo.from_app` on `demo.opened`, section 4; the demo hop). Before: 2026-11-19 (FBS Sample `reset` and Reset sample data, section 2.2). Before: 2026-11-18 (planned: several tenants per org, zero setup and two-value switches §2.4, new events §4, gateway features §11, client webhooks §12). Before: 2026-11-18 (FBS Sample `accounts` and the shared password, section 2.2). Before: 2026-11-17 (connectors carry records, events ids only; the gateway's `fbs__guide` and daily cap). Before: 2026-11-10 (only proved emails for `tenant.signed_up` and `demo.opened`)

Copy the sender from [`templates/hub/`](../templates/hub/). When you add or change an event, update this file in the same piece of work.

Events carry no records between apps: an app that hands records to another app uses a direct connector, and an event between apps carries ids only. See [fbs-suites-connectors.md](fbs-suites-connectors.md).

The same FBS Suites also scans uploads for viruses, with its own per-app **scan secret** (`FBS_SCAN_URL` / `FBS_SCAN_SECRET`, written by Platform › Coolify › Connect next to the hub env): [fbs-suites-scanner.md](fbs-suites-scanner.md).

## 1. The flow

```text
FBS app                         FBS Suites hub                          FBS CRM
-------                         --------------                          -------
model event / payment / demo
  SuiteHub::send()
  -> queue SendSuiteHubEvent
     (after the DB commit)
  -> POST {FBS_HUB_URL}/hooks/{app} --> HookController
     signed with FBS_HUB_SECRET         verify signature + clock skew
                                        store once in app_events
                                        answer 202
                                        RouteEvent -> Router
                                          one app_deliveries row per
                                          active destination that
                                          lists the event
                                          DeliverEvent ------------------> POST /api/v1/intake/signups
                                          (Bearer token)                    SignupIntake::record()
                                                                            (idempotent on event id)
```

- The app never calls the CRM directly. The hub is the only pipe.
- Routes are data. Each destination (`app_destinations`) lists the `events` it receives and its intake `path` (default `/api/v1/intake/signups`). Staff edit them on Platform › Destinations.
- An event that no destination lists is marked `ignored`. **An ignored event is never replayed.** So a new event needs its route before the first app sends it (section 7).

## 2. Leg 1: app → hub

### Request

`POST {FBS_HUB_URL}/hooks/{app}` with the JSON body and these headers:

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `X-FBS-Event-Id` | The event's `id` (a UUID). It must equal `id` in the body. |
| `X-FBS-Timestamp` | Unix seconds when the request was signed. |
| `X-FBS-Signature` | `sha256=` + hex HMAC-SHA256 of `timestamp + "." + raw body`, keyed with the app's secret. |

Signature, in PHP:

```php
'sha256='.hash_hmac('sha256', $timestamp.'.'.$body, $secret)
```

Test vector (use it in a unit test in every app and in the hub):

- secret `test-secret`, timestamp `1700000000`, body `{"a":1}`
- gives `sha256=8cb2c3355fca388e9ac2caec004f4d5d7045d74937ab5faad61dc11682247a9f`

Rules:

- Encode the body **once** and sign that exact string. Never re-encode after signing.
- The hub refuses more than **300 seconds** of clock skew (`Signature::MAX_SKEW_SECONDS`) and compares with `hash_equals`.
- `{app}` is the app key (section 5). The secret is per app.

### Answers

| Status | Body | Meaning |
|---|---|---|
| 202 | `{"success":true,"message":"Accepted","data":{"id":…,"duplicate":false}}` | Stored and queued for routing. |
| 202 | same, with `"duplicate":true` | Already stored under the same `(app, event_id)`. Treat it as done. |
| 200 | `{"success":true,"message":"Signature OK: …","data":{"ping":true,"app":…}}` | A verified `hub.ping` (section 2.1). Not stored, not routed. |
| 401 | `{"success":false,"message":"<the reason in words>","data":{"reason":…}}` | `reason` is `app_disabled`, `no_secret`, `bad_timestamp`, `stale_timestamp` (more than 300 s off) or `bad_signature`. |
| 404 | | No app with that key on Platform › Apps. |
| 422 | same shape | `reason` is `not_json` (not a JSON object), `id_mismatch` (`id` not a UUID or not the header's) or `no_event` (missing or over 60 characters). |

- The `message` says what to fix (`App\Hub\HookRefusal`), so a sender can put it in its own error: the job's log then reads "the app's FBS_HUB_SECRET is not the secret on Platform › Apps", not a bare 401.
- The hub audits every refusal with the app and the reason only, and keeps the last one on the app (`hook_refused_at`, `hook_refusal`; the last accepted hook in `hook_ok_at`), shown on Platform › Apps. It never audits the body.

### 2.1 Checking the connection

Platform › Apps › **Test connection** (`App\Hub\HookCheck`) proves both settings of one app in one round trip, from the hub's screen:

1. The hub POSTs `{"id":<uuid>,"event":"hub.check","version":1,"app":<key>,"hub_url":<hub address>}` to `{app base_url}/api/fbs-hub/check`, signed with that app's webhook secret (same headers and signature as section 2).
2. The app verifies it with its `FBS_HUB_SECRET`. A mismatch answers 401 with `data.reason` and `data.fingerprint` (the first 8 hex characters of `sha256(secret)`, never the secret), so the hub can show both fingerprints.
3. On a match the app sends a signed `hub.ping` to its `FBS_HUB_URL` exactly as its queued events go, and answers 200 with `data.hub_url` and `data.hub_reply` (`status`, `success`, `message`: what the hub said).

The result is kept on the app (`hook_test_*`). No session, API key or database is involved on the app's side. Locally the hub must serve more than one request at a time, because the app calls back during the test.

### 2.2 The FBS Sample tenants

Platform › **Sample org** (`App\Http\Controllers\Platform\SampleController`, steps in `App\Jobs\RunSampleStep`) is one switch that gives every app one real **FBS Sample** tenant in production, holding invented people only, so the suite assistant and the connectors can be tested end to end without staging or any `.env` change (owner, 2026-11-17).

- **Endpoint:** each app answers `POST {base_url}/api/fbs-hub/sample`, signed like section 2.1. The binding contract is `mcp-fbs-suites/docs/contracts/fbs-hub-sample.v1.md`.
- **Actions:**
  - `ensure`: make or reuse the sample tenant quietly (no `tenant.signed_up`, so no CRM lead), never billed, and return a tenant MCP key for the sample admin, plus `accounts`: every active sign-in user of the sample tenant (`{email, first_name, last_name, role}`, at most 200, each email marked verified in the app; never staff, another tenant's user or a password).
  - `link_pay` / `link_people`: pass the connector codes Pay → People → Learn.
  - `pause`: switch it off. Nothing is deleted.
  - `reset` (2026-11-19): delete the sample tenant and all its data, so the next `ensure` makes it fresh with its seed data. The app finds it by the exact sample name **and** its sample marker (People and Pay `billing_exempt`; the others the sample MCP key only `ensure` issues), refuses with 404 `no_tenant` when there is none and 409 `several_tenants` when more than one tenant has the name, and deletes it through its own tenant-delete / purge path inside `SuiteHub::quietly()` (no `tenant.cancelled`, no backup). It never touches another tenant. Audited `sample.reset` with counts.
- **Reset sample data (hub, 2026-11-19):** Platform › Sample org › Reset sample data (platform staff, a danger confirm, only while On) queues `reset` on every ready app, each followed by removing that app's FBS Sample `app_org_tenants` row and the sample accounts' App links, then the normal On steps, then the shared password again. The chain stops at the first failure; an app answering `no_tenant` counts as nothing to delete.
- **On the hub:** the key is stored as the sample admin's App link and checked with `whoami`, which binds `app_org_tenants` for the org **FBS Sample**.
- **Sample sign-ins (2026-11-18):** every person in `accounts` gets an FBS Suites account in **FBS Sample** with the sample's one **shared password** (Platform › Sample org › Shared password, encrypted, shown once). Each app checks passwords with FBS ID, so the testers sign in to every app as any listed sample person with that one password. An app keeps its own random password copy for them and changes nothing else.
- **Connector pass:** only these tenants get it (`connector_pilot`), so the connectors work for them while the global flags stay off for real tenants.

### 2.3 Fully automatic for real tenants (owner, 2026-11-17)

Spec: `mcp-fbs-suites/docs/superpowers/specs/2026-11-17-fully-automatic-integration.md`. A real tenant gets connectors and AI with no setup: no pasted codes and no hand-made keys.

- **Automatic links** (replaces "off by default", D6 of both integration plans). When one org has tenants in both apps of a connector pair (Pay ↔ People, People ↔ Learn; Connect ↔ Work when its connector exists), the hub links them by itself. Each app answers `POST {base_url}/api/fbs-hub/link`, signed like section 2.1 (contract `mcp-fbs-suites/docs/contracts/fbs-hub-link.v1.md`): `code` returns the tenant's connector code, `link_pay` / `link_people` paste it and set the tenant's connector pass.
- **The tenant keeps an Off switch** on its connection screen ("Linked by FBS Suites"). Off pauses the link and is remembered: the app then answers 409 `tenant_off` and the hub never asks again.
- **A connection the tenant already uses keeps its key.** When the target already linked by hand (Pay: People holds the connection; People: Learn linked), the source's `code` answers 409 `already_linked`; the hub counts the pair as linked and never asks the target to paste (People↔Suites audit 2026-11-20).
- **Real tenants switch:** Platform › Orgs, default **off**. The hub links real orgs only after the owner turns it on, once the lawyer / NPC check has cleared. FBS Sample links either way.
- **Tenants made before the hub:** each app answers `POST {base_url}/api/fbs-hub/tenants` (contract `fbs-hub-tenants.v1.md`): real tenants with their owner, 100 a page. `php artisan hub:import-tenants {app} [--apply]` gives each one an org (same owner email = same org). No CRM event, no email.
- **Org merge:** Platform › Orgs › Merge, for one customer who signed up with different emails. Refused when both orgs have a tenant in the same app.
- **AI with no keys:** see section 11 (token exchange and the FBS connector).

### 2.4 Several tenants per org, zero setup, switches (planned, owner 2026-11-18)

Spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-18-multi-tenant-advanced-tools-webhooks.md` (§0, §1, §2). **Not built yet:** nothing here may be relied on until the spec's phases ship. It is written here so new work follows it (rule 66).

**Zero setup (§0).** A client only signs up and uses the apps. Everything else happens by itself:
- **Joining the org:** a new tenant joins its org when FBS ID has verified the admin's email and that person is the org's admin. Otherwise it waits as "Wants to join" for the org admin; it never joins silently.
- **Pairing tenants:** automatic by `parent_tenant_ref`, then the same name, then the same admin. The org admin is asked only when no rule decides.
- **Other defaults:** staff flow between apps, clear matches auto-link, logins are made from FBS ID, money approved in the source arrives approved (see `fbs-suites-connectors.md` section 7).
- **What still asks a person:** a true record conflict, money no one approved, the per-school switch for Learn admission inquiries into Connect, and FBS's lawyer / NPC check.

**Several tenants of one app in one org (built in the hub 2026-11-18, `mcp-fbs-suites` plan `2026-11-18-phase-1-multi-tenant-hub.md`; the apps' `not_a_member` refusal and §1.2 joins are still to come):**
- `app_org_tenants` drops unique (`org_id`, `app_id`) and keeps (`app_id`, `tenant_ref`).
- App links are per person, app and tenant.
- Every gateway tool takes an optional `tenant` argument (left out = the person's default; `"*"` = a read on every tenant, run in parallel, each upstream call counted in the daily cap).
- New tools `fbs__my_tenants` and `fbs__set_default_tenant`.
- The tool list is the union of the person's tenants.
- Org merge is no longer refused when both orgs use the same app.

**Connector tokens (built 2026-11-18, `mcp-fbs-suites` plan `2026-11-18-every-app-two-way-sync.md` Task 1; contract `docs/contracts/fbs-connector-token.v1.md`):** an app asks `POST /api/fbs-id/connector-token` (Basic with its FBS ID client) for a 5-minute token to another app's tenant, and `GET /api/fbs-id/connector-peers?tenant=` for its linked apps, their address and the shared types. The receiving app checks the token with FBS ID's JWKS (`aud` = itself, single-use `jti`). This is how every app sends shared records (`fbs-suites-connectors.md` section 7).

**Switches (§2): two values, both default on.** Contract `mcp-fbs-suites/docs/contracts/fbs-hub-switch.v1.md`. **Hub side built 2026-11-19**; each app adds its side (below).
- Three switches per tenant: `ai` (MCP tools), `link` (connector records), `events` (thin app-to-app events).
- The app's own switch (`admin_on`, set only by its admin) and the hub's (`suite_on`, Integrations page `/integrations`, set only by the org admin). The effective state is both on, and neither side writes the other's. Turning one side back on never needs the other.
- The hub enforces its own value and its copy of yours:
  - `ai` off: no FBS ID token exchange or service token, and gateway calls get JSON-RPC -32001 "Switched off in FBS Suites" (or "Switched off in {App} by its admin").
  - `link` off: no connector token and no peers for a pair with that tenant (`tenant_off`). `ai` off never stops records.
  - `events` off: the hub delivers nothing from or to that tenant; the event is marked `switched_off`.
- **Hub → app, display only:** `POST {app}/api/fbs-hub/switch` (signed like `/api/fbs-hub/link`) `{id, event: "hub.switch", version: 1, app, tenant_ref, switch, on, by: {first_name, last_name}}`. Store it as your `suite_on` copy ("Off in FBS Suites by Maria Reyes"), never change `admin_on`, answer `200 {success: true, data: {admin_on}}`. Refusals: 401 / 409 as the link contract, 404 `no_tenant`, 422 `unknown_switch`. A lost call changes nothing that matters; the hub retries it.
- **App → hub:** send `tenant.switch_changed` (section 4) whenever your admin flips one of the three.
- **Missed messages:** your MCP `whoami` adds `"switches": {"ai": bool, "link": bool, "events": bool}` (your `admin_on` values), readable with the org service token. The hub reads it nightly and corrects its copy (audited `switch.drift`). Until you add it, the hub skips you quietly.

**Staff accounts in each app (owner 2026-12-05).** Contract `mcp-fbs-suites/docs/contracts/fbs-hub-staff.v1.md`. From FBS Suites' Platform › Staff, a platform admin presses Give access in every app (or Remove access) and confirms; the hub signs `POST {app}/api/fbs-hub/staff` (`action` `ensure` | `remove`, `sub`, `email`, first / last name, the hub role) like `/api/fbs-hub/switch`. Each app makes or links **only a platform account** in its own role (an existing one keeps its role), with no email sent, refuses `client_account` where it cannot hold the email beside a tenant account and `primary` for removing the primary account, and switches the account off on `remove` (never deletes). FBS CRM takes it too: its staff users (Developer / Admin roles), a Client Portal user being `client_account`, with `FBS_HUB_SECRET` on its Developer › Integrations.

**Company profile (built 2026-11-20, FBS Connected Data phase 1 §3).** Contract `mcp-fbs-suites/docs/contracts/fbs-hub-profile.v1.md`. FBS Suites keeps one company profile per org (Integrations › Company profile) and is its center.
- **Hub → app:** `POST {app}/api/fbs-hub/profile`, signed like `/api/fbs-hub/switch`, `{id, event: "hub.profile", version: 1, app, tenant_ref, profile: {...}}`, the whole profile after every change, only while the tenant's `link` switch is on. Write the fields your app keeps as received (FBS Suites already settled which change wins), mark the save as received so it never goes back, and answer `{success: true, data: {taken: [...]}}`; 404 `no_tenant` for a demo or closed tenant.
- **App → hub:** when your admin changes a kept field, `POST {FBS Suites}/api/fbs-id/profile` (Basic with your FBS ID client) `{tenant, fields, changed_at}`; later change wins per field.
- Each app's settings say beside these fields that they are shared through FBS Suites (rule 72). Each app's field mapping is in the contract.

## 3. The envelope

Every event has these top-level keys, then its own blocks:

```json
{
  "id": "<uuid>",
  "event": "tenant.signed_up",
  "version": 1,
  "occurred_at": "<ISO 8601>",
  "app": "people"
}
```

- `event` is `noun.verb_past`, lowercase.
- `version` starts at 1. Bump it only for a breaking change, and keep the old version working until every sender moved.
- Receivers ignore unknown fields. Missing optional fields are null.

## 4. Event catalogue

### `tenant.signed_up` (v1)

A new tenant (company, school, business, workspace or store) was created.

```json
{"id":"<uuid>","event":"tenant.signed_up","version":1,"occurred_at":"<ISO 8601>","app":"pay",
 "tenant":{"ref":"42","name":"Acme Trading Inc.","type":"company","email":null,"phone":null,"country":"PH","website":null},
 "contact":{"first_name":"Maria","last_name":"Reyes","email":"maria@example.com","phone":null,"job_title":"Owner"},
 "plan":{"slug":"free","name":"Free","trial_ends_at":null},
 "signup":{"method":"web"}}
```

- **Fired from** the tenant model's `created` event, not the sign-up form, so every path is caught (web form, Google sign-up, staff-created tenant).
- **Only proved emails (owner, 2026-11-10):** the contact's email is proved before the event goes, in every app. A self sign-up waits for the email check and sends then (People: `SuiteHub::ownerVerified` on `Verified`, `companies.owner_verified_at`). A tenant made from a request sends only once the request's email passed an emailed code (Pay: `AccessRequestVerification`). A staff-created tenant counts as proved.
- `signup.method` is `web`, `google` or `staff`.
- **Skipped:** demo and sandbox tenants (`SuiteHub::quietly()`), tenants made from the console or seeders (`runningInConsole()` and not unit tests).
- **Sent by:** all six apps.
- **Routed to:** the `crm` destination. It also gives the contact an FBS ID (`OrgProvisioner`), after the deliveries are queued and inside a catch, so it can never keep a lead from the CRM.

### `subscription.paid` (v1)

A tenant's payment was settled or approved: first payment, upgrade, renewal or one-off. The CRM wins the app's lead and marks the client as paying. A repeat changes nothing there.

```json
{"id":"<uuid>","event":"subscription.paid","version":1,"occurred_at":"<ISO 8601>","app":"people",
 "tenant":{"ref":"42","name":"Acme Trading Inc.","type":"company","email":null,"phone":null,"country":"PH","website":null},
 "contact":{"first_name":"Maria","last_name":"Reyes","email":"maria@example.com","phone":null,"job_title":"Owner"},
 "plan":{"slug":"pro","name":"Pro"},
 "payment":{"amount":1499.00,"currency":"PHP","provider":"paymongo","reference":"INV-0012","paid_at":"<ISO 8601>"}}
```

- `payment.amount` is in **major units** (pesos, not centavos), 2 decimals. Convert cents before sending.
- `payment.currency` is 3 letters, uppercase. `PHP` when the app has one currency.
- `payment.provider` is `stripe`, `paymongo`, `xendit` or `manual` (staff approved a proof of payment). `xendit` added 2026-12-08 (the CRM takes it; an app sends it only once it takes Xendit payments).
- `payment.reference` is at most 120 characters.
- **No console skip:** a payment is real wherever it is settled. Demo sandboxes are still skipped.
- **Never let the hub fail the payment.** Send after the commit (the job does this), and wrap any lookup in the sender in `try` / `report()` (Work does).
- **Sent by:** People (`Ledger::settle`), Stock (admin approval of a payment), Work (Stripe webhook, card payment, staff marking an invoice paid), Pay (`OnboardCompany`, and plan changes approved in `PlatformController`).
- **Routed to:** `crm` (migration `2026_11_12_000100_route_subscription_paid_to_crm`).
- **What the CRM does with the payment (2026-12-08):** besides winning the lead and noting the deal, it records the money in Billing as an issued, fully paid invoice for the client (`APP-{APP}-{payment.reference}`, source `app`, one line "FBS {App} · {plan} plan") with one payment row, so it shows in the client portal and the revenue and payment reports. The same `payment.reference` again records nothing twice, so a renewal needs its own `reference`. An event with no reference uses the event `id`. A tenant with no client yet (a lead that did not convert) bills nothing.
- The hub spec does not list this event yet. This section is the contract.
- **`payment.kind` (optional, 2026-12-08):** `subscription` (default), `renewal`, `addon` or `upgrade` (the prorated difference when a plan goes up). Every charge, add-ons and prorated ones included, goes out as its own `subscription.paid` with its own `payment.reference`; the CRM keeps the kind on the invoice and names the line after it.
- **`payment.refunded` (v1, 2026-12-08):** the app gave money back for a payment taken twice by mistake (its only cash refund: a cancel gets none, a downgrade becomes a credit). Same envelope as `subscription.paid` (`tenant`, `contact`, `plan`) plus `"refund":{"payment_reference":"<the original payment.reference>","amount":2000.00,"currency":"PHP","reference":"<this refund's own id>","reason":"duplicate","refunded_at":"<ISO 8601>"}`. `amount` is major units. The CRM adds a negative "refund" line and a negative payment row to that payment's invoice (once per `refund.reference`, never more than is still paid), notes the deal and emails staff. A downgrade with no money back stays `tenant.plan_changed`. The hub must route `payment.refunded` to `crm` (add-only data migration, see the checklist below) before an app sends it.

### `demo.opened` (v1)

A live-demo visitor left their details and agreed to be contacted. There is no tenant yet.

```json
{"id":"<uuid>","event":"demo.opened","version":1,"occurred_at":"<ISO 8601>","app":"learn",
 "tenant":{"ref":null,"name":"Sample School","type":"school","email":null,"phone":null,"country":null,"website":null},
 "contact":{"first_name":"Ana","last_name":"Cruz","email":"ana@example.com","phone":null,"job_title":null},
 "demo":{"visits":1,"consented_at":"<ISO 8601>","from_app":"people"}}
```

- `contact.email` and `demo.consented_at` are required by the CRM. Send only visitors who ticked the consent box.
- **Only proved emails (owner, 2026-11-10):** send only after the visitor typed the code emailed to them (6 digits, 10 minutes, 5 tries). Nothing about the visitor is stored before that (People: `App\Demo\LeadVerification`; Pay: its Test Drive code).
- `demo.visits` is at least 1.
- `demo.from_app` (optional, 2026-11-21): the app key whose demo the visitor came from through the launcher's **Try the demo** (the demo hop, [fbs-demo-pass.md](fbs-demo-pass.md)). One of the app keys in section 5, never `app` itself; leave it out otherwise. The CRM keeps its one lead per email per app as before and notes "Came from the FBS {App} demo" on the deal.
- Send once per lead. Later page views or beacons send nothing.
- Does not make an FBS ID.
- **Sent by:** People, Connect, Learn, Stock, Work and Pay (`DemoController`).
- **Routed to:** `crm` (migration `2026_11_10_000100_route_demo_opened_to_crm`).

### Events between FBS apps (thin, per org): Phase 5a

Spec: `mcp-fbs-suites/docs/superpowers/specs/2026-11-17-phase-5-hub-events.md`.

These events tell **the same org's** other apps that something happened. The receiver fetches any data it needs through its connector.
- **Ids only.** Besides the envelope, a body may carry only `tenant` (`ref`, `type`) and `subject` (`type`, `id`, `external_id`). The hub refuses anything else with 422 `not_thin` (rule 18).
- **Who gets them.** The hub sends one to an app destination (`kind = app`) only when the sender's tenant and a tenant of the listening app belong to the same org (`app_org_tenants`). See section 6.1 for how it is delivered.

| Event (v1) | Sender, when | Listener (route) | What it does |
|---|---|---|---|
| `people.employee.separated` | People, when an employee becomes separated or inactive, for companies linked to FBS Learn | Learn (`app-learn`) | Notifies the School Admins to review that staff member; Learn never changes them itself |
| `people.employee.changed` | People, when an employee who came from Learn changes | Learn (`app-learn`) | Logged; reserved for refreshing `people_external_id` |
| `person.erased` | People, when its retention purge erases a former employee (only People starts an erasure; owner 2026-11-20), for companies linked to FBS Learn or FBS Pay, or a person another FBS app shares | Learn (`app-learn`), Pay (`app-pay`), Connect (`app-connect`), Work (`app-work`), Stock (`app-stock`), each at `POST /api/fbs/hooks` | Asks the admins to erase their copy or keep it ("Erased in FBS People": Learn on Settings › School › FBS People, Pay on Integrations › FBS People, Connect, Work and Stock on Settings › FBS apps; each choice confirmed in the app's modal, which says the tenant is connected through FBS Suites); never erased automatically. Pay keeps payroll records; Connect, Work and Stock switch the account off and replace its name and sign-in email. Hub spec `2026-11-20-person-erased` |

Example:

```json
{"id":"<uuid>","event":"people.employee.separated","version":1,"occurred_at":"<ISO 8601>","app":"people",
 "tenant":{"ref":"5","type":"company"},"subject":{"type":"employee","id":42,"external_id":"people:5:42"}}
```

### `tenant.switch_changed` (v1): your admin flipped a switch (hub only)

Contract `mcp-fbs-suites/docs/contracts/fbs-hub-switch.v1.md` §3; section 2.4 above. Thin: only the envelope, `tenant` (`ref`, `type`) and `switch` (`name` = `ai` | `link` | `events`, `on` = bool). Anything more is refused with 422 `not_thin`.

```json
{"id":"<uuid>","event":"tenant.switch_changed","version":1,"occurred_at":"<ISO 8601>","app":"pay",
 "tenant":{"ref":"42","type":"company"},"switch":{"name":"ai","on":false}}
```

- **Send** through `SuiteHub::send()` after commit, whenever your admin flips AI access, Linked by FBS Suites or "Share events with my other FBS apps". Never from a demo, the FBS Sample or the console. Never for a change the hub told you (`/api/fbs-hub/switch` only sets your `suite_on` copy).
- **The hub** updates its copy of your `admin_on`, forgets that tenant's tool lists and audits `switch.changed` (side `app`). An event older than the copy it holds (`occurred_at`) is ignored. The event shows as `applied` on Platform › Webhooks.
- **Routed to:** the hub itself. Never to other apps.

### `tenant.plan_changed` and `tenant.cancelled` (v1): Phase 5b

Spec: `mcp-fbs-suites/docs/superpowers/specs/2026-11-17-phase-5b-tenant-lifecycle.md`. FBS's upsell and churn signals. They go to the CRM only (an external destination, so not thin): the same `tenant` and `contact` blocks as `subscription.paid`, so the CRM finds the client's deal by email. The CRM adds a note to the app's deal (the won deal first, else the open lead) and opens nothing for a tenant it never saw.

```json
{"id":"<uuid>","event":"tenant.plan_changed","version":1,"occurred_at":"<ISO 8601>","app":"work",
 "tenant":{"ref":"7","name":"Acme Agency","type":"workspace","email":null,"phone":null,"country":"PH","website":null},
 "contact":{"first_name":"Maria","last_name":"Reyes","email":"maria@example.com","phone":null,"job_title":"Owner"},
 "plan":{"from":"starter","to":"pro"}}
```

```json
{"id":"<uuid>","event":"tenant.cancelled","version":1,"occurred_at":"<ISO 8601>","app":"stock",
 "tenant":{"ref":"3","name":"Sari-Sari Alpha","type":"store","email":null,"phone":null,"country":"PH","website":null},
 "contact":{"first_name":"Ana","last_name":"Cruz","email":"ana@example.com","phone":null,"job_title":"Owner"},
 "cancellation":{"reason":"cancelled","effective_at":"<ISO 8601 or null>"}}
```

- `plan.from` / `plan.to` are the app's own plan slugs. `plan.to` is required; `plan.from` is null when there was none. Send only when the slug really changes, from any cause (tenant, staff, payment, scheduled change, trial ending). Never on creation.
- `cancellation.reason`: `cancelled` (the tenant chose to end or not renew, or staff cancelled at their request), `lapsed` (not paid or not renewed: the app marked it expired, read-only or suspended for non-payment), `suspended` (FBS staff suspended it). `effective_at` is when access ends, null when it is now.
- Send once per change at the place the app records it. A reactivation sends nothing (later: `tenant.reactivated`). A purge or data deletion sends nothing more.
- Same skips as `subscription.paid`: demo sandboxes, the FBS Sample tenant and console-made tenants never send (`SuiteHub::quietly()`), and the hub never fails the billing action (send after commit, `report()` lookups).
- **Sent by:** all six apps (`SuiteHub::planChanged()`, `SuiteHub::cancelled()`).
- **Routed to:** `crm` (migration `2026_11_18_000400_route_tenant_lifecycle_to_crm`).

### Planned, not built

`tenant.trial_ending`, `tenant.reactivated`, and tenant-level `customer.*` sync. Do not send them until they are added here and routed.

Added by spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-18-multi-tenant-advanced-tools-webhooks.md` §6.1 (owner 2026-11-18). These are planned and **not sent yet**: each is added to the catalogue above with its full shape before the first app sends it.

| Event (v1) | Kind | Sender | Routed to |
|---|---|---|---|
| `tenant.created` | external | any app, a second or later tenant made inside it (`parent_tenant_ref`) | crm, hub |
| `tenant.trial_ending` | external | apps with trials, 7 days before the end | crm |
| `tenant.reactivated` | external | any app | crm |
| `ai.proposal.decided` | thin | any app, a proposal confirmed, rejected or expired | hub |
| `fbs.record.changed` | thin | any app, a connector record (`person`, `time`, `customer`, `product`, `work_item`, `pay_item`, `money_item`) created, updated or archived; carries `origin.app` | the linked apps that take that type |
| `pay.payroll.finalized` | thin | Pay | People, Learn, Work, Stock (lock paid days and sales), hub |
| `people.employee.hired` | thin | People | Pay, Learn |
| `stock.low_stock` | thin | Stock | hub (events to the AI, client webhooks) |

- `fbs.record.changed` replaces one event per record type. Named events stay only where a person is told something.
- A new destination kind `hub` handles hub-only events inside the hub.

## 5. App keys and tenant types

| App | Key (`services.fbs_hub.app`) | `tenant.type` | Tenant model |
|---|---|---|---|
| FBS People | `people` | `company` | `Company` |
| FBS Pay | `pay` | `company` | `Company` |
| FBS Learn | `learn` | `school` | `School` |
| FBS Connect | `connect` | `business` | `Business` |
| FBS Work | `work` | `workspace` | `Workspace` (the account's first) |
| FBS Stock | `stock` | `store` | `Store` |

- The key is hard-coded in `config/services.php`, not read from the environment, so the URL is `{FBS_HUB_URL}/hooks/{key}`.
- The same keys are listed in the hub (`SuiteApp::KEYS`) and the CRM (`SignupIntake::APPS`). A new app needs all three, plus its row in FBS CRM › Settings › FBS apps for the app launcher ([fbs-app-launcher.md](fbs-app-launcher.md)).

## 6. Sender rules (every app)

Use the template in [`templates/hub/`](../templates/hub/). It already does all of this:

1. **Off without settings.** No `FBS_HUB_URL` or no `FBS_HUB_SECRET` (from the app's keys page, else `.env`) means nothing is sent.
2. **After commit.** `SendSuiteHubEvent::dispatch(...)->afterCommit()`, so a rolled-back sign-up never reaches the CRM.
3. **Quiet mode.** `SuiteHub::quietly(fn () => ...)` sends nothing inside the callback. It uses hidden `Context`, so it is per request and per job (Octane-safe). Demo seeding and sandboxes run inside it.
4. **Contact read in the job.** The event carries a reference (for example `['company_id' => 42]`). The job reads the contact when it runs, once the records exist. Null (tenant gone, or a sandbox) skips the event.
5. **No redirects followed.** `Http::withoutRedirecting()`. A redirect (an `http://` address, a wrong host) would turn the POST into a GET and look like a success. A redirect is an error with a clear message.
6. **Only the hub's own success counts.** A 2xx answer with JSON `success: true`. Anything else throws, so the queue retries.
7. **Retries.** `$tries = 6`, `$timeout = 20`, `backoff() = [60, 300, 1800, 7200, 43200]` (1 min, 5 min, 30 min, 2 h, 12 h).
8. **The queue can hold a job for 12 hours.** Redis runs with `appendonly yes`, and the queue's `retry_after` is longer than the job timeout.
9. **Never break the user's action.** The hub is a side effect. A sign-up or a payment succeeds even if the hub is down.
10. **Say why it failed.** A refusal's error carries the hub's `message` (the template does this).
11. **Answer the hub's check.** Copy `SuiteHubCheckController` from the template and route it outside the `api` / `web` group, with a throttle, because the signature is the credential (no session, key or CSRF):

    ```php
    // routes/api.php (or routes/web.php as 'api/fbs-hub/check' with ->withoutMiddleware('web'))
    Route::post('fbs-hub/check', SuiteHubCheckController::class)->withoutMiddleware('api')->middleware('throttle:30,1')->name('api.fbs-hub.check');
    ```

Optional, from Learn: keep the last result on the tenant (`hub_sent_at`, `hub_error` in plain words) and give staff a **Send to CRM** button plus an Artisan command for tenants made before the hub existed.

Every sender (People, Pay, Learn, Connect, Work, Stock) now does both checks; new apps copy the template.

### 6.1 Receiving events from the hub (listening apps, Phase 5a)

An app that listens to events between apps (section 4) adds `POST /api/fbs/hooks`, routed like the check (outside `api` / `web`, with a throttle). The hub (`DeliverEvent`) sends:

- **The same `X-FBS-*` headers and signature as section 2**, signed with **this app's** webhook secret, which is its `FBS_HUB_SECRET`. There is no bearer token, and redirects are not followed.
- **The event as the sender sent it, plus `"target": {"app": "<this app>", "tenant_ref": "<its tenant in the sender's org>"}`.**

The app:
1. Checks the signature and the 300 s skew like `/api/fbs-hub/check` (401 with a reason), and refuses a `target.app` that is not its own (422).
2. **Stores the event once by `X-FBS-Event-Id`** (a table such as `fbs_hook_receipts`: event id unique, event, tenant, received_at, handled_at). A repeat answers 202 and does nothing (rule 32).
3. Answers **202** and queues the handler, which runs inside `target.tenant_ref`'s tenant and is safe to run twice (rule 33). An event it does not handle is 202 and ignored, so the hub does not retry it.
4. Never makes a change on its own when the change belongs to a person. It notifies, or proposes (rule 20).

### Settings

| Key | Value |
|---|---|
| `FBS_HUB_URL` | The FBS Suites base address: `https://`, no path, no trailing slash. |
| `FBS_HUB_SECRET` | This app's webhook secret from FBS Suites › Platform › Apps. Shown once on create; Rotate makes a new one. |

Each app reads both from its own **keys page** (its platform / developer settings, beside its FBS ID settings): saved encrypted in the app's database, write-only (the page shows only that a value is set, never the value), applied with no restart (rule 12, audit 2.2). `.env` is only the fallback when the keys page has no value. Never commit them, log them or put them in an audit row.

**Set them from FBS Suites:** Platform › Coolify reads the server (address and an API token with `read`, `read:sensitive`, `write` and `deploy`, saved encrypted in the hub's database and tested before it is saved, rule 12). It reads each application's `APP_URL` from its env, because the apps route their domains in their own compose files and Coolify often knows none (`read:sensitive` is what lets the token see env values), and matches each app to its resource by that host, a Coolify domain, or the app key in the resource or project name. **Connect** writes `FBS_HUB_URL` and a new `FBS_HUB_SECRET` into that resource's env (Coolify first, so a refused write changes nothing), then sets the app's Base URL (its `APP_URL`) and MCP path in the hub. Keep each app's `APP_URL` its public `https://` address: the hub uses it as the app's Base URL. The apps load their env with `env_file: .env`, which Coolify writes when it deploys the resource, so **Restart** (asked first: Coolify's restart is not the rolling deploy, a short downtime) applies the values, and the page runs Test connection until the app is back. These env values are the fallback: a value saved on the app's keys page wins, so after Connect, clear the keys page (or paste the new secret there) if it already held one.

## 7. Leg 2: hub → destinations

- `Router::route()` makes one `app_deliveries` row per **active** destination whose `events` list has the event. It is idempotent (`firstOrCreate` on event + destination).
- `DeliverEvent` POSTs the stored payload to `{destination url}{path}` with `Authorization: Bearer <destination token>` and `X-FBS-Event-Id`.
- **Lead department.** A destination may name the department each app's leads are filed under (`app_destinations.departments`: a default plus per-app choices, `Destination::departmentFor($app)`). `DeliverEvent` sends it as `X-FBS-Department: <department key>`. With no choice it sends no header. The body is never changed: the department is the hub's routing, not the sender's data.
- **Test connection** (Platform › Destinations, `POST /platform/destinations/{id}/test`) is `GET {url}/api/v1/intake/ping` with the token. It audits `destination.tested` and keeps the departments the ping lists (`offered_departments`), which fill the department choices. The answer says where each app's leads go, and names any chosen department the CRM no longer lists.
- **2xx** = `sent`.
- **408, 429, 5xx, connection error** = retry on the same backoff `[60, 300, 1800, 7200, 43200]`, then `dead`.
- **Any other 4xx** = `failed` at once. Retrying won't fix it.
- Staff replay any event from Platform › Webhooks. An event that was never routed (no deliveries, not `ignored`) is routed on replay.
- Destination tokens use the `encrypted` cast, are shown once, and never appear in JSON, logs or audit rows.

## 8. Leg 3: the CRM intake

- `POST /api/v1/intake/signups` (and `GET /api/v1/intake/ping`).
- `ping` answers `{"success":true,"message":"pong","data":{"departments":[{"key":"WebSolutions","name":"Web Solutions"}]}}`. Those are the departments the hub may file leads under: active ones with a Leads board (`IntakeDepartments::offered()`).
- Department of a new lead: the `X-FBS-Department` header when it names one of those, else `INTAKE_DEAL_DEPARTMENT`, else none. Any other key is ignored. An open lead with no department takes the hub's department on its next event. `data.department` in the answer says which department was used.
- A lead with no client and no department shows on every department's Leads board, and Admin and Developer see every department's leads (`isUnassignedProspect` in the CRM's `resources/js/lib/prospect.ts`).
- Middleware: `auth:sanctum`, `token-only` (a browser session is refused), `active`, `abilities:intake.signups`, `throttle:120,1`.
- The token is made in CRM › Developer › Integrations, stored hashed and shown once. Paste it into the hub's `crm` destination.
- Validation (`SignupIntakeRequest`): `version` must be 1; `event` must be in `SignupIntake::EVENTS`; `app` must be in `SignupIntake::APPS`; `tenant.type` is `company|school|business|workspace|store`; `signup.method` is `web|google|staff`; `payment.provider` is `stripe|paymongo|xendit|manual`; `demo.from_app`, when sent, is in `SignupIntake::APPS` and not `app`.
- Idempotent on the event id (`deals.source_event_id`, unique).
- Matching: a contact with the same email (then its company); else a company with the same email or website domain (free-mail domains never match); else a new lead. One open deal per company and app, so a resend adds nothing twice.

## 9. Adding a new event

1. Name it `noun.verb_past`, version 1. Write its payload in section 4 of this file first.
2. **Sender:** add a method to the app's `SuiteHub` that calls `self::send()`. Decide the console and demo skips. Add a feature test that fakes `Http` and asserts the URL, headers and body.
3. **Receiver:** add it to the CRM's `SignupIntake::EVENTS` and its fields to `SignupIntakeRequest`, with a test.
4. **Route:** add it to the destination's `events` with an add-only, idempotent data migration in the hub (like `2026_11_12_000100_route_subscription_paid_to_crm`), with a test. Deploy the hub and the CRM **before** any app sends it.
5. Update this file and, if needed, [`templates/hub/`](../templates/hub/).

`hub.check` and `hub.ping` are connection checks, not events: the hub never stores or routes them, and a sender never sends them from its own code.

## 10. FBS ID (single sign-on)

- FBS Suites is the OpenID Connect provider for every FBS app (Laravel Passport, `App\FbsId\*`). Setup: `fbs-suites-mcp/docs/fbs-id-setup.md`.
- Google and Microsoft sign-in go through it. Staff need two-step login or a passkey.
- `tenant.signed_up` gives the sign-up's contact an FBS ID.
- The apps keep their own sign-in pages with FBS ID behind them (password check, Google / Microsoft through FBS ID, `/api/fbs/*`); built in Pay, the other apps next. See [`structure/tenancy-and-auth.md`](../structure/tenancy-and-auth.md).

## 11. AI keys for the MCP gateway

FBS Suites is also the MCP gateway: Claude (or another MCP client) calls `POST /mcp` with one `fbsm_` key, and the gateway calls each FBS app's own MCP endpoint with a key the person pasted on **App links**. Only FBS staff sign in to FBS Suites, so App links hold staff keys; customer keys stay for organizations that still have FBS Suites logins. Spec: `fbs-suites-mcp/docs/superpowers/specs/2026-11-05-mcp-fbs-suites-design.md` (Per-app contract); plan for Pay, People and Connect: `fbs-suites-mcp/docs/superpowers/plans/2026-11-07-staff-ai-keys-pay-people-connect.md`.

The tools an MCP endpoint lists are the same classes as the app's in-app agent ([in-app-ai-agent.md](in-app-ai-agent.md), section 5).

**No keys for tenants (owner, 2026-11-17; section 2.3):**

- A tenant connects the **FBS connector** in Claude and signs in with FBS ID (OAuth on the gateway's `/mcp`). They never make a gateway key.
- For each app the person's org has a tenant in, the gateway swaps a signed 60-second assertion at `POST {app}/api/fbs/token` for a 15-minute token of the app's own MCP type. That token is for that person, in that tenant. Contract: `mcp-fbs-suites/docs/contracts/fbs-id-token.v1.md`.
- Each app checks, in order: the person belongs to the tenant, the plan includes AI, and the tenant's **AI access** switch is on (default on).
- A key pasted on App links still wins for that app. Staff keep their staff keys.
- The **org service token** is the same exchange with `kind: service`. It reaches aggregate tools only (counts and totals, never names), for suite metrics.

**Suite metrics (Phase 9, spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-18-phase-9-analytics-anomalies-digests.md` §1):**

- Every night at 02:30 Asia/Manila the hub calls one aggregate tool per app with the org service token: People `workforce_metrics`, Pay `company_totals`, Learn `school_summary`, Connect `pipeline_summary`, Work `workspace_totals`, Stock `sales_summary` (Work and Stock for yesterday).
- These tool names and the fields the hub reads are a contract: rename a field only with a new field next to the old one. The hub keeps only listed numeric fields (`App\Hub\SuiteMetrics::TOOLS`), never text.
- Learn can add `teaching_minutes_week` to `school_summary`; the hub reads it when it is there.
- Org admins see their own org's latest figures on the hub Dashboard (**Your suite**, Connected Data phase 6, pick 46); members never do.

**Accounting export (Connected Data phase 6, pick 43, spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-21-connected-data-phase-6.md`):**

- Integrations › Accounting in the hub gives org admins a Xero manual journal CSV for a month: FBS Pay payroll and FBS Stock sales, one balanced journal per tenant, with the org's own account codes. The hub never posts to Xero and keeps nothing of the export. Connect is left out: it sends its invoices to Xero itself.
- It uses two more service-key tools, also a contract (same rule as above): Pay `payroll_journal {month}` (sums of the finalized runs paid in the month, plus the finalized 13th month runs generated in it: `gross_pay`, `net_pay`, `withholding_tax`, each SSS / PhilHealth / Pag-IBIG share, `runs`, `thirteenth_month_runs`, `headcount`, and apart `service_charge_gross` / `_tax` / `_net` of the service charge runs paid in the month) and Stock `sales_summary` with `credit_collected` (utang paid back in the range) and `received_by_method` (money taken in per method: split parts, change off cash, utang paid back).

**Proposal tools by app (Phase 7, spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-18-phase-7-cross-app-proposals.md`):**

- A call only stores the change. The person, or an approver, confirms it on the app's page, which re-checks permission at that moment.
- From MCP a proposal never runs by itself, and it waits 7 days (People: until someone decides).

| App | Tools | Confirmed on |
|---|---|---|
| People | its `propose_*` tools (`ProposeTool` → `AgentAction`) | Approvals |
| Learn | `propose_section_move`, `propose_document_request`, `propose_report` | AI proposals (School Admins) |
| Connect | `propose_contact`, `propose_deal_stage` (`create_contact` deprecated) | AI proposals |
| Stock | `propose_supplier_order` (makes a draft order) | Settings › AI proposals (owners) |
| Work | `propose_task`, `propose_task_update`, `propose_time_entry` | Waiting for your OK |
| Pay | none: read-only | — |

**Gateway protocol (spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-18-multi-tenant-advanced-tools-webhooks.md` §3, built 2026-11-18):**

- `prompts/*`: ready-made workflows such as `month_end_payroll_check`, `client_renewal_prep` and `store_reorder_plan`, hub templates that name tools. A prompt is listed only when the person has every tool it names, so **a prompt appears once your app ships the tools it names** (the list is in the spec's §3.2).
- `resources/*`: `fbs://guide`, `fbs://tenants`, `fbs://events/recent` (thin: ids, type, time, app, tenant label). Help articles and one-use document links come with the app tools `get_knowledge` and `document_link` (not built in any app yet).
- `completion/complete`: `tenant` from the person's tenants; a prompt argument naming a record (`company`, `person`, `school`, `store`) through **an app's optional `complete` tool** (`{kind, prefix}` → `structuredContent.values`: at most 10 `{value, label}`). An app without it gives no completions.
- **What an app can add, at its own pace:** `title` and `outputSchema` on its tool definitions, and `structuredContent` beside the `content` text in `tools/call` answers. The gateway passes them through unchanged, and drops them for a client whose `MCP-Protocol-Version` is `2025-03-26`.
- SSE progress for a `tools/call` with `_meta.progressToken`, and `listChanged: true` (a link that turns failed during a call adds `notifications/tools/list_changed`).

**Planned gateway features (owner 2026-11-18, same spec §4–§5; not built yet):**

- **Cross-app tools, joined in memory only** (the hub keeps nothing): `fbs__search` and `fbs__recent_events` are built (2026-11-18): `fbs__search` calls **an app's read tool named `search`**, else its first `list_*` tool whose input takes `search` or `query` (and `limit` / `per_page` when it has one), so an app joins the search by having one. `fbs__person_360`, `fbs__org_overview` and `fbs__reconcile` wait on the §5 app tools. This replaces "no server-side joins".
- **Every app adds the shared tools:** `get_knowledge`, `document_link`, `complete`, `list_proposals`, `cancel_proposal`, `recent_activity`, `sync_status`, `holds`. Plus its own list in the spec's §5.
- **No new direct writes.** Work's `create_task` and `log_time_entry` and Connect's `create_contact` go next release.
- **The CRM gets an MCP server** for FBS staff only.

**Knowledge search by app (Phase 8, spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-18-phase-8-search-knowledge.md`):**

- Every app lists `search_knowledge` (`readOnlyHint: true`): input `query` (+ optional `limit`, 1 to 10), output `{results: [{source_id, title, snippet, url}]}`. `url` is empty when no page opens the source; cite `source_id` then.
- It runs inside the key's tenant with the app's normal masking, reuses the app's own retrieval (keyword, no vector store) and is never open to a service key. `fbs__guide` tells the assistant to fan out and cite.

| App | Searches | Tenant documents |
|---|---|---|
| People | policies, handbooks, the labor-law library and DOLE updates, in-app help (`App\Ai\Knowledge`) | policies and handbooks |
| Pay | Lumi help articles the user may open (`App\Lumi\Knowledge`) | none |
| Learn | the school's knowledge documents and the platform guides, by role (`KnowledgeSearch`) | school documents |
| Connect | Lumi help articles (`ArticleIndex`, kept as Lumi's `Answerer` keeps them) | none |
| Work | plan, price and billing facts (no help articles yet) | none |
| Stock | the help chatbot's fixed-text topics (`ChatBot`) | none |

**Every app's MCP endpoint:**

- Answers `initialize`, `tools/list` and `tools/call` (JSON-RPC 2.0, plain JSON, no sessions) with a bearer key, never a browser session.
- Always lists and answers `whoami`: `{kind: 'tenant', tenant_ref: <tenant id>, tenant_name, user_name}` for a customer key, `{kind: 'staff', tenant_ref: null, …}` for a staff key. The gateway refuses a staff key pasted by a customer and the other way round.
- Marks each tool with `annotations.readOnlyHint` (a tool without `true` is a write). A **proposal tool** (it only stores the change; a person confirms it in the app, rule 7 and [in-app-ai-agent.md](in-app-ai-agent.md) section 7) also sets `_meta: {"fbs/proposal": true}`; name it `propose_…`.
- Proposal tools need the app's own propose ability on the customer key (Work: `mcp.propose`), never a staff key. A plain write tool is being retired (owner, 2026-11-17): new keys get propose instead of write, and an app keeps an old write tool one release, marked "Deprecated, use propose_…".
- Refuses one call inside MCP (a JSON-RPC error in a 200: -32001 not allowed, -32602 bad arguments). An HTTP 401 or 403 makes the gateway mark the link failed, so keep those for a key that no longer works; a plan without AI access answers inside MCP too (empty tool list, -32001 on calls).
- Writes every tool call to the app's own audit trail (rule 31).

**A staff key:**

- Is the staff member's own platform account's key, made on a page in the app's platform console (and `php artisan mcp:staff-key {email} --days=` for developers): read only, abilities `mcp.read` + `mcp.staff` (People: its own staff token), always expires (1, 7 or 30 days), shown once, listed with last used, revocable.
- Offers `list_tenants` (no arguments needed; `search`, `page`), and every other tool takes `tenant` (the account id, sent as a string; the gateway adds it to each tool's schema).
- Runs each call inside that tenant under the app's own staff rule, read tools only, and audits it in that tenant.

| App | MCP path | Customer key | Staff key | Staff rule |
|---|---|---|---|---|
| Work | `/api/mcp` | Settings › API keys (read, or read + propose) | Platform › View as a user › Staff AI keys | `tenant` + `reason`, as View as |
| Stock | `/api/mcp` | Settings › API keys (store owners, Essential or Growth; read only) | Account Settings › Staff AI keys | `tenant` + `reason` |
| People | `/mcp` | Me › Settings › Connected assistants | Console › My settings › AI keys for FBS Suites (roles that may enter companies) | `tenant` + `reason`, as Console › Tenants › Enter; never a Test Drive sandbox |
| Pay | `/api/v1/mcp` | Integrations › API keys ("AI assistants (MCP)") | Platform › Security › Staff AI keys (super admins, two-factor on) | a live support access to that company, covering the tool's module; masked |
| Connect | `/api/integrations/mcp` | Settings › API keys (AI module) | Platform › Security › Staff AI keys (two-factor on) | `tenant` + `reason`, as Platform › Enter (the business's Developer role); the key reaches only MCP |
| Learn | `/api/mcp` | Settings › School › API Keys | Platform › Settings › Staff AI keys | as Enter school |

**The gateway's own tools** (`fbs__…`, so no app may use the key `fbs`): `fbs__whoami` (the linked apps and, per app, the tenants), `fbs__my_tenants` (the companies, schools or workspaces the person reaches, and the default), `fbs__set_default_tenant` (the person's own default per app; read-only, `_meta["fbs/preference"]`, audited `link.default`) and `fbs__guide` (how records join across apps: People's `external_id` is the shared person id, what `employee_number` means in each app, tenants, masking). The hub answers both itself. A gateway key may make 60 requests a minute and `mcp.daily_cap_per_key` tool calls a day (default 2000, then JSON-RPC -32003, audited once a day as `mcp.cap_reached`).

**Gateway key classes** (`KeyPolicy::classOf`): read (any key), propose (a tenant key with `propose`, or `write`), write (a tenant key with `write`). Staff keys hold neither. New keys page: Read only, Read + propose, Read + write (being retired).

| App | Proposal tools | Confirmed in |
|---|---|---|
| Work | `propose_task`, `propose_task_update`, `propose_time_entry` (7 days to confirm) | the AI assistant panel, "Waiting for your OK" (`app_ai_proposals`) |
| Connect, Stock, People, Learn, Pay | planned (`fbs-suites-mcp/docs/superpowers/plans/2026-11-17-connect-work-stock-mcp-hooks-ai.md` Phase 3, `…learn-pay-people-integration.md` Phase 7) | the app's approvals list |

The hub shows where to make the key in the Paste key dialog (`SuiteApp::KEY_PAGES` in `fbs-suites-mcp`): keep that list in step when a key page moves.

## 12. Client webhooks (built 2026-11-18)

Spec `mcp-fbs-suites/docs/superpowers/specs/2026-11-18-multi-tenant-advanced-tools-webhooks.md` §6.2, §6.4 and §11 (C6). Contract: `mcp-fbs-suites/docs/contracts/fbs-client-webhooks.v1.md` (verifier samples in PHP and Node, test vectors). Built in the hub only: **apps change nothing**. Every event an app already sends reaches these endpoints once its account is bound to an org.

- **Endpoints:** an org admin registers up to 5 HTTPS endpoints on **Integrations › Webhooks** (`/integrations/webhooks`). Only public addresses are accepted, checked on save and before each send. The connection is pinned to the checked address and redirects are never followed. Each endpoint picks events (or `*`), apps and accounts, and gets a secret that is shown once; Rotate replaces it.
- **Payload:** the **thin form** of each event only (`id`, `event`, `version`, `occurred_at`, `app`, `tenant {ref, label}`, a subject's ids), never a contact block or a name (rule 18). The client looks the record up through the app's API or MCP with its own key. `hub.*` events never leave the hub.
- **Signing and retries:** signed like section 6.1, with the endpoint's secret. Retries follow `[60, 300, 1800, 7200, 43200]`; any other 4xx fails at once. 20 failures in a row disable the endpoint and email the org admins once. Deliveries are kept 30 days, never with the response body.
- **Tools (gateway):** `fbs__list_events`, `fbs__get_event`, `fbs__failed_deliveries`, `fbs__list_endpoints`, and `fbs__replay_event` (org admin with a write key, own endpoints only). Staff keys read every org's events and never replay.

## 13. One connection per app (rule 83, built 2026-12-05)

Owner decision 2026-12-05: every FBS app (the CRM included) holds **one** connection to FBS Suites, the hub address and one root secret, paired once with a pairing code. Binding contract: `mcp-fbs-suites/docs/contracts/fbs-hub-connection.v1.md` (format, keys, endpoints, test vectors). Plan: `mcp-fbs-suites/docs/superpowers/plans/2026-12-05-one-hub-connection.md`. Rules 12, 18, 20, 23, 31, 55, 83.

- **Direct peers** (owner 2026-12-05, contract §4 "Peers"): once connected, each app calls the apps it needs directly, per module, with one key per pair from its config `services.peers` (launcher and shared mail from the CRM; shared records, People ↔ Pay payroll included, with the tenant pairs the hub allows). The hub is not in the request path; it pushes `config-changed` when a switch or link changes.

- **Pairing:** FBS Suites › Platform › Apps › **Connect** shows `fbsc1.…` once (expiry Never by default; 30, 90 or 365 days). Paste it once on the app's platform page, in the **FBS Suites connection** card; the card calls `POST {hub}/api/fbs-hub/connection/hello` and shows "Connected to FBS Suites".
- **Purpose keys:** `hash_hmac('sha256', $purpose, $root)` for `hooks` (the section 2 signature, both directions), `scan` (the scanner), `hub-calls` (app → hub calls, and the encryption of secrets the hub hands back) and `fbs-id`. The root never crosses.
- **Config:** `GET {hub}/api/fbs-hub/connection/config` answers `services` (`fbs_id`, `scanner`, `launcher`, `mail`, and every later one). Pulled on pairing, every 10 minutes (`php artisan fbs:hub-sync`) and on `POST {app}/api/fbs-hub/config-changed`. An app reads the services it knows and ignores the rest: **a new feature is a new service block, never a new key** (rule 83).
- **Launcher and shared mail:** the apps ask the hub (`GET /api/fbs-hub/launcher`, `POST /api/fbs-hub/launcher/requests`; `services.mail`), which asks the CRM over the CRM's own connection. They replace `FBS_CRM_URL` / `FBS_CRM_TOKEN` and the CRM's `GET /api/v1/mail/ses` call ([fbs-app-launcher.md](fbs-app-launcher.md), [fbs-shared-mail.md](fbs-shared-mail.md)).
- **Hub → CRM:** deliveries carry the `hooks` signature with the CRM's connection, beside the Bearer token until the cutover.
- **Rotate:** one click, the new root pushed to the app over the old connection (`POST {app}/api/fbs-hub/connection/rotate`); both roots work for 24 h. **Disconnect:** the app's calls answer 401 `revoked`, and it falls back to its own setup.
- **During the move:** every check accepts the old secret (`FBS_HUB_SECRET`, `FBS_SCAN_SECRET`, the CRM tokens) and the new keys. The hub signs its pushes with the old webhook secret while it holds one. The old fields go in the cutover (plan step 6), after Platform › Apps shows every app Connected.
- **Checklist:**
    - [ ] FBS Suites hub
    - [ ] FBS CRM
    - [ ] FBS People
    - [ ] FBS Pay
    - [ ] FBS Learn
    - [ ] FBS Work
    - [ ] FBS Stock
    - [ ] FBS Connect
