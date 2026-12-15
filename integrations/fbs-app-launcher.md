# FBS app launcher (contract `fbs-app-launcher.v1`)

What every FBS app shows behind the **FBS apps** grid button in its header, next to the bell (the one launcher, [../structure/app-shell.md](../structure/app-shell.md) decision 10): the FBS apps the customer's organisation has (open them), and the other FBS apps, greyed, with what each does, how it would connect, and a way to subscribe.

- **Applies to:** every FBS app. Built in FBS People, FBS Pay, FBS Learn, FBS Work, FBS Stock and FBS Connect; the CRM follows.
- **Source:** FBS CRM (`laravel-fbs-crm`) only. Not FBS Connect, and not the FBS Suites hub (the hub keeps its own technical link data, `app_org_tenants` and `connector-peers`, which the launcher never reads).
- **Owner decision:** 2026-11-21. Placement changed 2026-12-04: the header's grid button only; the sidebar logo opens nothing.
- **Rules:** 3 (skeleton while it loads), 12 (the token is a key), 14 (Test Drive sample), 41 (floating layer), 60 (ask before Request), 63 (an app the customer lacks stays visible with the way to get it), 75 (pull before you plan).

## 1. Where the data lives (FBS CRM)

| Table | What | Screen |
|---|---|---|
| `fbs_apps` | The catalog: `key` (the hub app key, section 5 of [fbs-suites-hub.md](fbs-suites-hub.md)), `name`, `tagline`, `description`, `connects` (`{app_key: "how this app connects to that one"}`), `color`, `icon`, `app_url`, `self_serve` + `signup_url`, `sort`, `status` | Settings › FBS apps (`ServiceCatalog` module) |
| `company_fbs_apps` | Which client has which app: `fbs_app_id`, `tenant_ref` (the app's own tenant id), `company_id` (null while still a lead), `status`, `since`, who requested it | Client 360 › FBS apps (`ClientRecords` module) |

`status` is one of `requested`, `trial`, `subscribed`, `cancelled`. The CRM keeps it from the hub's intake events, with nothing extra for the apps to send:

| Hub event | Status |
|---|---|
| `tenant.signed_up` | `trial` (never takes `subscribed` back) |
| `subscription.paid` | `subscribed` |
| `tenant.cancelled` | `cancelled` |

A lead's rows move to its client when the lead is converted. Staff add or correct a row on Client 360.

## 2. API (the apps call the CRM)

Token-only (a browser session is refused). The token is made in FBS CRM › Developer › Integrations › FBS app launcher (abilities `launcher.read` and `launcher.request`). Each app keeps it as a secret (`services.fbs_crm.url` and `services.fbs_crm.token`, set in its own Keys & secrets screen; rule 12). Answers use `{ success, message, data }`.

### `GET /api/v1/launcher?app={key}&tenant={ref}`

```json
{
  "success": true,
  "message": "OK",
  "data": {
    "company": { "id": 12, "name": "Bayanihan Foods" },
    "apps": [
      { "key": "people", "name": "FBS People", "tagline": "Employee records, time, leave and HR.", "color": "#c22d40", "url": null, "status": "here", "connects_here": null, "self_serve": false, "signup_url": null },
      { "key": "pay", "name": "FBS Pay", "tagline": "Payroll, payslips and remittances.", "color": "#1d9e75", "url": "https://pay…", "status": "subscribed", "connects_here": "Takes people, time and leave from FBS People", "self_serve": false, "signup_url": null }
    ]
  }
}
```

- Every active catalog app, in `sort` order. `status` is `here` for the asking app, else the organisation's status, else `none`.
- The organisation is found from the asking tenant's own row; when that row belongs to a client, every row of that client counts.
- An unknown tenant gets the whole catalog with nothing subscribed, never a 404.
- `connects_here` is how that app connects to the asking one.
- `open_url` (added 2026-11-22) is `{url}/login?sso=1`, null without a `url`. A card the organisation has links there, not to `url`: an app's `/` is often a public landing page that never asks FBS ID. Each app's `/login` treats `sso=1` as "ask FBS ID with `prompt=none` again, even if this browser session already tried", never after the app's own sign-out, idle timeout or FBS ID's back-channel sign-out in that session.

### `POST /api/v1/launcher/requests`

Body: `app`, `tenant`, `tenant_name`, `wants` (an active app key, not `app`), `name`, `email` (the person asking). The CRM makes a `requested` row and a lead (`source = fbs-{app}-launcher`; the new-lead alert tells staff). Asking again while the request is open returns the same row (200 instead of 201).

### `PUT /api/v1/launcher/sample` (the hub only, launcher Part A, 2026-11-21)

The FBS Sample sends no hub events, so the hub tells the CRM its tenants itself: after Sample On and every Reset, its `fbs.crm` step sends `{ company: "FBS Sample Company", apps: { pay: "18", people: "14", ... } }` with the CRM destination's intake token (ability `intake.signups`, not the launcher token). The CRM keeps one client of that name, makes or moves each app + ref row to it as `subscribed`, deletes its rows for refs no longer sent (tenants a reset removed) and touches nothing else (`App\Support\Launcher\SampleTenants`). A refusal shows on Platform › Sample org and never stops the sample's own steps.

## 3. In each app

- **Server:** one small client (People: `App\FbsCrm\Launcher`) with a 5 s timeout and a 10-minute cache per tenant. On any error it returns an empty list: the shell never breaks. Off while the address or token is empty.
- **Endpoints:** `GET /shell/apps` (`{apps, can_subscribe}`) and `POST /shell/apps/request` (tenant admins only, audited, never from a sandbox or the Test Drive).
- **UI:**
    - The **FBS apps** grid button in the header (36 px, next to the bell, on a phone too) opens the panel on click or keyboard, below the button and right-aligned, always inside the window; `Esc` or a click outside closes it. It is the only launcher: the sidebar logo has no hover panel and no chevron (2026-12-04; there used to be both, which was one too many).
    - With no apps (not set up or unreachable), there is no button and no panel.
    - **Header:** "FBS apps" and, for admins, **Manage**, which goes to the app's linked-apps settings page (hidden while that page is Coming soon).
    - **Size:** 400 px wide (the window less 16 px when narrower), as tall as the window allows, scrolling up and down inside; it **never scrolls sideways** (`overflow-x: hidden`, and nothing inside may be wider than the panel).
    - **One tile grid** (owner 2026-12-04): 3 columns, 56 px icons, no section headings. First the apps the organisation has, then the apps it lacks whose `connects_here` is set (they work with this app). While there are fewer than three tiles, each is a full-width row instead (icon, name, state and tagline), so the panel is never two-thirds empty.
    - **An app the organisation has** opens in **one click** (`open_url`, a new tab); there is no "pick it, then read a card" step.
        - This app has a soft brand tint and "Current".
        - A green dot with "Connected" means the app is linked.
        - On the plan but not linked yet: an amber dot with "Set up" (admins: a link to the setup page) or "Not linked yet" (others).
        - Status never relies on colour alone: there is always a word too.
        - Hover or focus shows a tooltip with what the app does and "Connected: …".
    - **Tooltips** (both kinds of tile) are drawn over the page, not inside the panel (a portal above the panel's layer), so neither the panel's edges nor the folded list can cut them off: above the tile, below it when there is no room above, always 8 px inside the window. They show after about 450 ms of hover or at once on keyboard focus, leave on mouse out, blur, click, scroll or resize, and are the tile's `aria-describedby` while shown.
    - **An app the organisation lacks** has a grey icon (in colour on hover or focus), a tooltip with what it does and "Works with {this app}: …" (the `connects_here` text), and **one** action under its name:
        - Admins: **Get** (Subscribe and pay: that app's own sign-up and billing in a new tab, labelled "Subscribe and pay" for screen readers) when the app is `self_serve`, else **Request** (asks first, then "FBS will contact you"). Both stay on the app's FBS apps settings page.
        - Others: "Ask your admin". Once requested: "Requested".
        - While the app's own FBS apps settings page is Coming soon, the tile says "Coming soon" instead; the same switch drives both. Make it a platform setting that platform staff flip in the console (FBS Learn: Platform › Settings › FBS apps for schools), not a constant in the code, shared with every page and checked on the server too (Request refused, the FBS apps pages not found).
    - **The other FBS apps** (no `connects_here`): never imply a link the catalog does not state. Folded into one line (the panel is for switching apps): "N more FBS apps" with their small grey icons and names, opening the same tiles in place (`aria-expanded`, a spring on the height), closed again each time the panel opens. When no app connects here, they are a plain open "More FBS apps" section instead.
    - **Motion (2026-12-04, FBS Learn first):**
        - The panel glides out of the button's corner on a critically damped spring: no overshoot, only transform and opacity, no blur.
        - Its tiles and rows follow in a short stagger (about 30 ms apart), and one hover highlight glides between the tiles.
        - Closing is a quick fade (about 170 ms), and a click mid-animation reverses from where the panel is.
        - Under reduce motion, everything is a fade.
    - **Keyboard and small screens:** arrow keys move through the items (up and down by grid row, one column when the tiles are full-width rows), `Enter` opens, and `Esc` closes and puts focus back on the button. On a device that hovers, a footer shows the keys: the four arrows drawn as icons in equal-sized keys (the ← → characters render as dashes at 10 px), `Enter` open, `Esc` close. Under 640 px the panel is a bottom sheet.
    - **Bringing each app to this picture (2026-12-04):** FBS Learn is the reference. Each other app moves to it when its team next works on the launcher:
        - [x] FBS Learn: one grid, offer tiles, "N more FBS apps", floating tooltips, key hints, the Platform › Settings switch (2026-12-04).
        - [x] FBS People: one grid, 56 px icons, grey tiles with one action, "N more FBS apps", floating tooltips, no sideways scroll, key-hint icons, bottom sheet under 640 px, all in `<body>` (`kit3/shell/bento-launcher.tsx`, `app-launcher.tsx`, `app-launcher-tiles.tsx`, rules in `launcher-groups.ts`; 2026-12-15). No Coming soon switch: People's FBS apps page is live. `GET /shell/apps` sends `connected` for each app the company has (2026-12-16, `App\FbsCrm\LauncherLinks`: from People's own records, the FBS Pay connection, an FBS Learn school, else a tenant pair in the FBS Suites config; all false while "Linked by FBS Suites" is off), so the dots show.
        - [x] FBS Pay: one grid, 56 px icons, grey tiles with one action, "N more FBS apps", floating tooltips, key-hint icons, bottom sheet under 640 px, all in `<body>` (`AppLauncher.tsx`, `AppLauncherPanel.tsx`, `AppLauncherTiles.tsx`, helpers in `lib/launcher/groups.ts`; 2026-12-07). No Coming soon switch: Pay's FBS apps settings are live. The Connected / Set up dots show once `GET api/shell/apps` sends `connected` (not yet).
        - [ ] FBS Work: the same list.
        - [ ] FBS Stock: the same list.
        - [ ] FBS Connect: the same list, and the launcher moves from the sidebar logo to the header's grid button ([app shell](../structure/app-shell.md) decision 10).
    - The Test Drive answers from a sample and sends nothing.
- **FBS staff** (owner 2026-12-05, [rule 82](../rules/system-rules.md#rule-82-fbs-staff-get-the-fbs-apps-launcher-in-every-app)): a platform account (developer, system admin, staff) has the grid button on every page it can open, platform pages with no tenant included.
    - `GET /shell/apps` for a platform account asks the CRM with no tenant (the whole catalog) and answers every active app as openable: `open_url` = that app's sign-in (`/login?sso=1`, which signs staff in silently through FBS ID), this app "Current", `can_subscribe: false`.
    - No "Set up", **Get**, **Request**, "Ask your admin" or "N more FBS apps" fold for staff: every app is one tile that opens in one click. `POST /shell/apps/request` refuses a platform account (403).
    - The CRM and the FBS Suites console show the same launcher to their staff.
    - Checklist:
        - [x] FBS People (2026-12-05)
        - [x] FBS Pay (2026-12-05)
        - [x] FBS Learn (2026-12-05)
        - [x] FBS Work (2026-12-05)
        - [x] FBS Stock (2026-12-05)
        - [x] FBS Connect (2026-12-05)
        - [x] FBS CRM (2026-12-05)
        - [x] FBS Suites console (2026-12-05)
- **Reference:** FBS People `resources/js/components/kit3/shell/bento-launcher.tsx`, `app-launcher.tsx`, `app-launcher-api.ts`, `app-launcher-sample.ts`; `app/Http/Controllers/ShellAppsController.php`; tests `tests/Feature/MultiCompany/AppLauncherTest.php`. FBS Pay (ops kit, react-router) `resources/js/ops/components/layout/AppLauncher.tsx` (with `AppLauncherPanel.tsx` and `AppLauncherTiles.tsx`, framer-motion), `lib/services/launcherService.ts`, Test Drive `demo/modules/launcher.ts`; `ShellAppsController` on `api/shell/apps` (`notifications.view|ess.view` to read, `settings.company.edit` to request); tests `tests/Feature/AppLauncherTest.php`, `tests/js/launcher.test.mts`. FBS Learn (kit B, no popover dependency) `resources/js/components/AppLauncher.tsx` (its own portal panel, framer-motion; parts and motion in `AppLauncherTiles.tsx`, the 2026-12-04 reference for the layout and motion above) in the shared header `components/shell/AppHeader.tsx` of every portal; the CRM address and token on Platform › Settings › FBS app launcher (`App\FbsCrm\FbsCrmSettings`, a `SuiteHubSettings` subclass, and `SuiteHubCard` with `LAUNCHER_CARD`); a demo school is answered server-side from `LauncherSample` and sends nothing; `ShellAppsController` on `/shell/apps` (School Admin to request); tests `tests/Feature/Integrations/AppLauncherTest.php`. FBS Work (no popover dependency) `resources/js/components/app-launcher.tsx` (its own portal panel, lazy-loaded by `shell.tsx`, confirm through `lib/confirm.ts`); the CRM address and token (`FBS_CRM_URL`, `FBS_CRM_TOKEN`) beside FBS ID on Console › View as a user › FBS ID (`App\Support\FbsIdSettings`, `FbsIdSettingsController`); tenant = the workspace; a demo sandbox is answered server-side from `App\FbsCrm\LauncherSample` and sends nothing; `ShellAppsController` on `/shell/apps` (`routes/shell.php`, workspace admin to request); tests `tests/Feature/AppLauncherTest.php`. FBS Stock (JavaScript, no popover dependency) `resources/js/components/AppLauncher.jsx` (lazy-loaded by `layouts/AppLayout.jsx`; its own portal panel `AppLauncherPanel.jsx`, loaded on hover or focus with a skeleton); tenant = the store id, the ref Stock reports to the hub; the CRM address and token on Settings › FBS ID (`FbsIdSettingsController`, `PlatformSettings` `FBS_CRM_URL` / `FBS_CRM_TOKEN`); the FBS Sample store reads its apps but never requests, the browser demo answers a sample; `ShellAppsController` on `/shell/apps` (store owner or admin to request); tests `tests/Feature/AppLauncherTest.php`. FBS Connect (own kit, no popover dependency) `resources/js/components/layout/AppLauncher.tsx` (lazy-loads `AppLauncherPopover.tsx` and `AppLauncherPanel.tsx`, its own portal panel, confirm through `useConfirm()`) around `Sidebar.tsx`'s logo, off for the client portal; the CRM address and token on Platform › Integrations › FBS app launcher beside FBS ID (`App\FbsCrm\FbsCrmSettings`, a `SuiteHubSettings` subclass, and `SuiteHubPanel` with `LAUNCHER_PANEL`); tenant = the business id; the demo sandbox is answered server-side from `LauncherSample` and its request refused, nothing sent; `Api\ShellAppsController` on `api/shell/apps` (any staff to read, Admin / Developer to request; named-keys JSON `{apps, can_subscribe}`); tests `tests/Feature/MultiBusiness/AppLauncherTest.php`. FBS CRM `app/Support/Launcher/Launcher.php`, tests `tests/Feature/Launcher/LauncherTest.php`.

### In a demo (the hop, 2026-11-21; rules 14, 18, 20)

In an app's demo (Test Drive, sandbox or sample), the launcher lets the visitor try another FBS app's demo without filling in the form again. Plan `fbs-suites-mcp` `docs/superpowers/plans/2026-11-21-demo-hop-between-apps.md`; app side in [fbs-demo-pass.md](fbs-demo-pass.md); hub contract `fbs-suites-mcp` `docs/contracts/fbs-demo-pass.v1.md`.

- **Try the demo** is the first button on every other FBS app, whatever the sample says the company owns. **Subscribe and pay** stays where the app sells itself (`self_serve`). Production **Open** links are not shown in a demo.
- The button posts to the app's own server (`POST /demo/hop {app}`), the Test Drive's one real call (rule 14), and opens the answered `url` in the same tab. The visitor's details come from the app's own verified demo lead, never from the browser, and never go through the hub (rule 18): the hub only signs a pass.
- No verified lead with consent (409 `no_lead`) opens nothing new: the app asks the visitor to finish its own demo form first.
- Hidden when FBS ID is not set up in the app (it could not verify a pass coming back).
- The target app opens its own demo start, prefilled as a **Continue** card, with its own consent tick unticked; it sends its own `demo.opened` with `demo.from_app` ([fbs-suites-hub.md](fbs-suites-hub.md) section 4). Any failure opens its normal demo start, empty.

### SSO hint cookie (FBS ID, 2026-11-22; rules 22, 29)

- **Name and value:** `fbs_sso=1`. It carries no identity.
- **Attributes:** Domain = the parent of FBS ID's host (`.frontlinebusiness.cloud` for `mcp.frontlinebusiness.cloud`; the hub's `FBS_SSO_HINT_DOMAIN` overrides it; none locally when the host has no parent), Path `/`, Secure, not HttpOnly, SameSite=Lax, session cookie (no expiry), not encrypted.
- **Meaning:** this browser probably has an FBS ID session. Never trust it for anything but deciding to try one `prompt=none` trip. A guest on an app's bare `/` with no `fbs_sso` gets the app's own sign-in page, so bots and new visitors are never sent to FBS ID.
- **Set** by FBS ID when its browser session starts or is used: the session hop (`/fbs-id/session`, good ticket), a password / Google / Microsoft sign-in on FBS ID itself, and `/oauth/authorize` answering a code to a signed-in person.
- **Cleared** (expired on the same domain) on FBS ID sign-out, `GET /oauth/logout`, and `/oauth/authorize?prompt=none` answering `login_required`, so a stale hint costs one trip. `POST /api/fbs-id/sign-out` is server to server and cannot clear it; the next `prompt=none` trip does. That sign-out ends the person's FBS ID browser sessions in any session store (Redis in production: a mark checked on every request, `EndedSessions`, 2026-11-24), so that trip answers `login_required` and single logout holds.
- **App side (Part 1b, built in all six apps):** a guest's bare `/` with `fbs_sso=1` and no silent-sign-in flag yet in the session makes the one `prompt=none` trip (`SilentSignIn::fromLanding`); a refusal comes back to `/` (session `fbsid.silent_back`, `SilentSignIn::back`), not the sign-in form; never after a try or a sign-out. Each app lists `fbs_sso` in `encryptCookies(except: …)`. People `9d987fb6`, Pay `a898740a`, Learn `f30fdcda`, Connect `a9bee24d`, Work `b19e26a`, Stock `cacfcd8`; tests in each app's `FbsIdSilentSignInTest`.

## 4. Adding an app

Add its key in the hub, the CRM intake (`SignupIntake::APPS`) and the app ([fbs-suites-hub.md](fbs-suites-hub.md) section 5), then add it in FBS CRM › Settings › FBS apps with how it connects to each app.
