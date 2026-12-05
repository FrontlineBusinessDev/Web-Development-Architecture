# Shared Amazon SES keys from FBS CRM

Owner decision 2026-12-05: "Use the keys set from CRM when enabled and if not use the current each app setup." Rules 12 (keys on the platform page, never `.env`), 18 (send only what is needed), 31 (secrets encrypted at rest), 55.

Every FBS app already has an `ses` SMTP mailer and its own SES keys and switch on its keys page (2026-12-03). This contract lets FBS CRM's Developer › Integrations › Amazon SES keys serve every app from one place.

## 1. In FBS CRM

- The Amazon SES card gets a second switch, **Share with every FBS app** (off by default). It is an `integrations` row `ses_share` (only `enabled` used), changed by a Developer with the password asked again, audited.
- `GET /api/v1/mail/ses` (token-only, `active`, ability `launcher.read`, `throttle:60,1`): the FBS apps call it with the launcher token they already hold (their `fbs_crm` token).
    - Share on and the CRM's three SES keys set: `{success: true, message, data: {shared: true, host, port: 587, encryption: "tls", username, password, version}}`. `version` is a hash of the four values (never the values), so an app can tell a change.
    - Otherwise `{success: true, message, data: {shared: false}}`. Nothing else ever leaves.
    - Never logged with the values; the audit row says which token read it, at most once an hour per token.

## 2. In each FBS app

- **Order** (in the app's `PlatformMailer::apply()`, per request and before every job):
    1. CRM's shared keys, when the app holds a copy and it is fresh.
    2. Otherwise the app's own setup exactly as before: its own SES keys while its switch is on and they are set, else its other mailer.
- **Copy:** `php artisan fbs:shared-mail` (scheduled every 5 minutes, also run when the keys page opens) asks the CRM with the launcher token, 5 s timeout.
    - `shared: true`: keep `data` encrypted (`Crypt::encryptString` of the JSON) in the cache, key `fbs:shared-mail`, 30 minutes.
    - `shared: false`: forget the copy at once (the app goes back to its own setup on the next request).
    - Error, timeout, or no launcher address or token: change nothing; the copy runs out after 30 minutes, then the app uses its own setup. Mail never stops because the CRM is down for less than 30 minutes.
- **Keys page:** the Amazon SES card shows one line under its switch: "Using FBS CRM's shared keys" (with the last 4 of the username) or "Using this app's own setup". Read-only; nothing to type.
- **From address:** unchanged (each app's own `MAIL_FROM_ADDRESS`, e.g. `no-reply@frontlinebusiness.cloud`).
- **Tests:** shared on = `ses` mailer with the CRM's values; shared off or no copy = the app's previous mailer; a CRM error keeps the copy; the copy is encrypted in the cache.

## 3. Checklist

- [x] FBS CRM: switch, endpoint, card line
- [x] FBS People
- [x] FBS Pay
- [x] FBS Learn
- [x] FBS Work
- [x] FBS Stock
- [x] FBS Connect
