# App shell

The frame every FBS app shares: the landing header's buttons, the landing footer, the sign-in and sign-up pages, and, inside the app, the header, the sidebar frame, the account menu, sign-out and the theme switch. **Only two things differ from app to app: the sidebar's menu items and the page content on the right, below the header** (system rule 80).

- **Applies to:** FBS Learn, FBS Pay, FBS People, FBS Work and FBS Connect first, then every other FBS app and every new project.
- **Sources:** an audit of the five apps' code on 2026-12-04 (landing headers, auth pages, top bars, sidebars, account menus, theme toggles); the decisions of 2026-12-04 below; design profile D1, D5, D10 and D11 in [../rules/system-rules.md](../rules/system-rules.md); [design-system.md](design-system.md); [tenancy-and-auth.md](tenancy-and-auth.md) (account chooser); [../integrations/fbs-app-launcher.md](../integrations/fbs-app-launcher.md).
- **Last updated:** 2026-12-21

## Decisions (2026-12-04)

| # | Topic | Decision |
|---|---|---|
| 1 | What differs | Only the sidebar menu items and the page content. Everything in this file is the same in every app. |
| 2 | Brand | Each app keeps its own accent colour and logo through the shared tokens ([design-system.md](design-system.md)). Layout, sizes, words and behaviour are identical. |
| 3 | App-specific header items | One fixed **app slot** in the header, in the same place in every app (school year, trial pill, timer). Nothing else in the header is app-specific. |
| 4 | Learn's sidebar | The one exception: FBS Learn's sidebar is filled with the school's colour (white text). Its layout still follows this file. |
| 5 | Words | **Sign in / Sign out**, never "Log in / Log out". |
| 6 | Sign-out | Last item of the avatar menu, top right of the header. Never in the sidebar. |
| 7 | Tenant switcher | A context card under the sidebar logo (company, branch, school, workspace). |
| 8 | Header left | Breadcrumbs (the last crumb only on a phone). |
| 9 | Landing sign-up | **Start free**, filled and first in every button group (hero, plan cards, closing band); Try the demo outlined beside it; Install the app a small link under the hero buttons. The landing header is a full-width bar (not a floating pill). An app with no free plan and no trial says **Choose a plan** instead ([Paid-only apps](#paid-only-apps), owner 2026-12-11). |
| 10 | FBS apps launcher | One launcher: the **FBS apps** grid button in the header, next to the bell. The sidebar logo opens nothing (no hover panel, no chevron); two launchers in the same shell were one too many (FBS Learn, 2026-12-04). |
| 11 | Theme inside the app | Only in the avatar menu (the Light / Dark control). **No theme button in the header**: it repeated the avatar menu's control (owner, 2026-12-07). The landing and sign-in pages keep their theme icon, because a signed-out page has no avatar menu. |
| 12 | Light · System · Dark in the menu | The avatar menu's control offers **Light, System, Dark**, System in the middle (owner, 2026-12-07, revised the same day: System is back). The icon button on the landing and sign-in pages toggles Light ↔ Dark only, from the theme on screen. System follows the device and repaints when the device changes. |
| 13 | Landing footer | One footer for every landing page ([Landing footer](#landing-footer)): brand with Frontline's logo above the family line "FBS {App} is part of FBS Suites, a family of business apps by Frontline Business Solutions, Inc.", then Product · Company · Account · Contact us, an optional notice and the legal row (owner, 2026-12-07; FBS Learn is the reference). |
| 14 | Phone menu | **No bottom tab bar.** On a phone the header's menu button opens the sidebar as a drawer, in every app (owner, 2026-12-15: FBS Learn and FBS Pay have none; FBS People's goes). This closes the open question D1 and D11 left. |

These replace, for the shell only, the 2026-11-06 decision that existing apps are left as they are: the existing apps move onto this shell ([change list](#what-each-app-changes)).

## Build it once

The shell is one set of shared components, not five copies of a description. Copies drift: that is how the five apps came to differ.

| Component | Covers |
|---|---|
| `LandingHeader` | The landing page's header and auth buttons |
| `LandingFooter` | The landing page's footer and the company's details ([Landing footer](#landing-footer)) |
| `AuthLayout` | Sign in, sign up, forgot and reset password, the two-step code page, kept accounts |
| `AppShell` | Header, sidebar frame, phone drawer, collapse |
| `AccountMenu` | Avatar menu, Switch FBS app, kept accounts, Sign out |
| `ThemeSwitch` | Icon button Light ↔ Dark; menu control Light · System · Dark; one stored choice |
| Shared parts | FBS apps grid ([launcher](../integrations/fbs-app-launcher.md)), bell, search (`Ctrl K`), breadcrumbs |
| Lumi | The Ask Lumi pill, panel and the signed-out Lumi bubble on landing and auth pages: [lumi.md](lumi.md) (rule 81) |

An app passes in only:

- `nav`: its menu (groups, items, icons, count badges, the permission each item needs, rule 30);
- its pages;
- `app`: name, logo pair, the addresses the shell needs (sign-out, profile, settings, search endpoint);
- `appSlot`: what goes in the header's app slot, if anything;
- `context`: the tenant switcher's current value and choices.

Where the components live (one package for both UI kits, or one copy per kit kept in this repo's `templates/`) is decided in the build plan, under rule 35. Until then, a change to the shell is made here first and in every app in the same piece of work (rule 66).

## Words

| Use | Never |
|---|---|
| Sign in, Sign out, Sign out of all accounts | Log in, Log out, Login, Logout, Sign In, Log Out |
| Start free (landing CTA); **Choose a plan** in an app with no free plan and no trial ([Paid-only apps](#paid-only-apps)) | Get started, Register now, Start your free trial; Start free in a paid-only app |
| Create account (the last sign-up button) | Register, Sign up (as a button) |
| Try the demo | Live demo, Try the live demo, Demo |
| Continue with Google, Continue with Microsoft (sign-in and sign-up) | Sign in with Google, Sign up with Google |
| Remember me (owner 2026-12-15, was Keep me signed in) | Keep me signed in, Keep me logged in, Keep me signed in on this device, Stay signed in (on the sign-in form) |
| Forgot password? | Forgot your password? |
| Welcome back (sign-in heading) | Good morning, welcome back!; Good to see you again |
| New to FBS {App}? Create an account | New here?, New store? |
| Already have an account? Sign in | Back to log in |
| Light, System, Dark | Follow device, Auto, Dark mode / Light mode |
| Terms and Conditions, Privacy Policy | Terms, Terms of Service, Privacy |

Sentence case everywhere (D10). Button labels carry no trailing arrow except the landing's Start free.

## Logo lockup

The app icon, then "FBS {App}" over the small spaced descriptor (FBS Learn's lockup is the reference; owner 2026-12-08). **The icon is always the taller part:** the two lines of words sit centred on it and never reach above or below it. Size the words from the tile, each line with a line height of 1 (a font-size utility with its own line height breaks this): the name 40% of the tile, a 10% gap, the descriptor 21% (in emails, a tagline line 25%), so the words stand about 70% of the tile. 40 px is the usual tile (sidebar, landing, sign-in), 44 px at the top of an email, 34 px in an email footer. The same rule holds wherever the lockup appears: the app, its landing and legal pages, emails and PDFs.

## Pointer

Everything clickable shows the hand, on the landing, the sign-in pages and inside the app (owner 2026-12-08). Tailwind v4 no longer gives buttons `cursor: pointer`, so each app adds it back in its base layer, as FBS Learn does: buttons and every control with a clickable role (`button`, `link`, `menuitem`, `option`, `tab`, `switch`, `checkbox`, `radio`, `combobox`), `summary`, `label[for]`, `select` and the clickable inputs; disabled ones show not-allowed. A `cursor-*` utility on an element still wins. Backdrops behind dialogs keep the arrow. FBS Pay's copy: `resources/css/pointer.css`.

## Landing header

- **Bar:** full width (never a floating pill), fixed at the top, 64 px; clear over the hero, then the surface colour with blur and a bottom border once the page scrolls.
- **Left:** logo and app name, then the section links (desktop).
- **Right, left to right:** theme switch (icon) · **Try the demo** (secondary, outline; only when the app has a demo) · **Sign in** (text link) · **Start free** (primary, filled, always last).
- **Signed in:** Sign in and Start free become one primary **Open FBS {App}**.
- **Tablet and phone (below 1024 px):** the section links move into a menu button at the far right. The bar keeps the logo, theme switch, **Sign in** and **Start free**; Try the demo moves into the menu (a phone may show it as a strip under the bar). Sign in never hides only inside the menu.
- **Small phones (360 px and under, or a zoomed-in window; decided 2026-12-04):** the bar keeps every item and tightens instead: smaller gaps and 34 px round buttons, a smaller Start free (32 px buttons under 300 px). The page never scrolls sideways at any width from 280 px.
- **Menu:** the section links, then Start free (filled, full width), Try the demo, Sign in. It fills the screen under the bar, the links large and numbered (01, 02, …) with a line between them, and Esc closes it; below 640 px the bar may show the app icon alone, with Try the demo as a slim strip under it (Learn and Pay, 2026-12-08).

## Landing buttons

Sign-up has one name, one look and one place in every button group on the landing page (decision 9): **Start free**, filled, **first** (left) in its group, and it always goes to `/signup`. Nothing on the landing page says Register, Get started, Sign up or Create your account.

| Spot | Buttons, left to right |
|---|---|
| Header | theme · Try the demo (outline) · Sign in (text link) · **Start free** (filled, last in the bar) |
| Hero | **Start free** (filled) · Try the demo (outline). Under them, a small text link **Install the app** (rule 26); inside the installed app it is hidden. |
| Plan cards | One full-width button at the bottom of every card. Free: **Start free**. Paid: **Choose {Plan}** (goes to `/signup?plan={key}`). The recommended plan's button is filled, the others outlined. While paid plans are closed: **Coming soon** (disabled). Custom: **Contact us**. |
| Closing band (above the footer) | **Start free** (filled) · Try the demo (outline), the same pair as the hero, then "Already have an account? **Sign in**" under them. |
| Footer | An "Account" column: Start free, Sign in, Try the demo, Forgot password (text links); the rest in [Landing footer](#landing-footer). |
| Phone (390 px) | Button pairs stack full width, **Start free** on top. |

- **One sign-up page:** every Start free and Choose {Plan} opens `/signup`; never a sign-up form inside the landing page.
- **Exactly these labels:** no arrows, emoji or extra words ("Start free →", "Register your company →", "Start your free trial"), so the button reads the same in every app.
- **Try the demo** is always the outlined partner of Start free, and only where the app has a demo. Without a demo, Start free stands alone.
- **Signed in:** every Start free becomes **Open FBS {App}**, same place and look.

### Paid-only apps

An app with no free plan and no trial (today FBS Pay: every sign-up is invoiced at once) never says Start free, which would promise something it does not give (owner, 2026-12-11). It says **Choose a plan** in every spot this section and [Landing header](#landing-header) give Start free: same place, same filled look, first in its group, last in the header bar, same `/signup` link (the sign-up page has the plan picker), no arrow. The same goes for the app's demo banners, nudges and emails. Everything else is unchanged: Try the demo beside it, Open FBS {App} when signed in, the plan cards' Choose {Plan}. When the app later adds a free plan or a trial, it goes back to Start free.

## Landing footer

One footer on every FBS landing page (decision 13): one component and one copy of the company's details. Only the tagline, the Product links and an optional notice change from app to app; the look follows the app's own colours. **Reference: FBS Learn** `resources/js/pages/public/LandingFooter.tsx` and `resources/js/lib/fbsCompany.ts` (2026-12-07).

The audit of 2026-12-07 found the five footers close in content but different in detail: four apps put their own logo in the brand block and Learn put Frontline's; the credit was "A product of Frontline" as a logo, a chip or a sentence, and Pay and Connect added "Powered by" on top; Pay, Stock and Work said Log in; the contact email was one of three addresses, one of them a person's; Terms was "Terms", "Terms and Conditions" or "Terms of Service"; People typed the year; Pay and Work put a Back to top button and Pay a call to action inside the footer.

**Desktop (from 1100 px), left to right:** Brand · Product · Company · Account · Contact us. Under them the notice (when set), then the legal row.

1. **Brand:**
    - The app's logo lockup, linking to the top of the page.
    - One sentence on what the app is for (the tagline, about 110 characters at most).
    - **Frontline's logo** (the white `frontline-logo-white.png`, 128 px wide, `alt` "Frontline Business Solutions, Inc. (opens in a new tab)"), linking to frontlinebusiness.com.ph in a new tab, directly above the family line (owner, 2026-12-07).
    - **The family line, word for word:** "FBS {App} is part of FBS Suites, a family of business apps by [Frontline Business Solutions, Inc.](https://frontlinebusiness.com.ph/)". The company name is the link and opens in a new tab (owner, 2026-12-07).
    - The social icons, in this order: Facebook, LinkedIn, YouTube, Instagram, TikTok. Each is a 40 px round button with `aria-label` "{Network} (opens in a new tab)".
2. **Product:** links to the landing's own sections, in page order, only the ones the page shows (Features, Product tour, Plans & pricing, Pricing calculator, FAQ). Never a link into the app.
3. **Company:** About Frontline (frontlinebusiness.com.ph) · Frontline's services: Web Solutions · Virtual Assistant Solutions · Accounting Solutions · Learning Center Solutions (each its page on frontlinebusiness.com.ph; all new tab) · Contact us (jumps to the Contact us block). Add FBS Suites when the landing has a suite section. The old "Quick links" column is folded in here (owner, 2026-12-07); its "Subscribe to our newsletter" (it only opened the home page) and "Payment" (Frontline's own payment page, easily taken for the app's billing) are not carried over.
4. **Account:** Start free · Sign in · Try the demo (only where the app has a demo) · Forgot password. Signed in: **Open FBS {App}** instead of the first two.
5. **Contact us:** in an `<address>`:
    - Address, which opens Google Maps.
    - Main & Accounting Office, Company phone and Web & LCS Office, as `tel:` links.
    - Email, both shared role addresses (owner, 2026-12-07): **General inquiries** `contact@frontlinebusiness.com.ph` · **Sales** `marketing@frontlinebusiness.com.ph`, as `mailto:` links. Never a person's own address.
6. **Notice (optional):** one bordered line above the legal row for what the law or the product needs said (FBS Stock's "not a BIR-accredited POS" disclaimer). Staff set it in the landing editor where the app has one.
7. **Legal row:**
    - "© {year} Frontline Business Solutions, Inc. All rights reserved." The year is worked out when the page renders, never typed.
    - Privacy Policy · Terms and Conditions (the app's own `/privacy` and `/terms` pages) · EULA (frontlinebusiness.com.ph/eula, new tab).
    - Then any links the landing editor adds.

**The shared values** (keep them identical in every app; change them here first, then in each app):

| Value | Text |
|---|---|
| Company | Frontline Business Solutions, Inc. · https://frontlinebusiness.com.ph |
| Address | Baloc road, Brgy. San Ignacio, San Pablo City, Laguna, 4000 |
| Phones | Main & Accounting Office (049) 501 3592 · Company phone (+63) 927 168 6810 · Web & LCS Office (049) 530-2112 |
| Logo | /images/brand/frontline-logo-white.png (640 × 209, shown 128 px wide) |
| Email | General inquiries contact@frontlinebusiness.com.ph · Sales marketing@frontlinebusiness.com.ph |
| Services | Web Solutions /webapp-hris?id=2 · Virtual Assistant Solutions /va-administrative?id=13 · Accounting Solutions /accounting-bookkeeping?id=12 · Learning Center Solutions /college-ojt?id=8 (on frontlinebusiness.com.ph) |
| Social | facebook.com/frontline.business · linkedin.com/company/frontline-business-solutions-inc · youtube.com/@frontlinebusinesssolutions6578 · instagram.com/frontline.business · tiktok.com/@frontlinebusinessinc |
| Legal | /privacy · /terms · https://frontlinebusiness.com.ph/eula |

**Rules:**

- **One credit.** Frontline's logo and the family line under it are the one credit in the brand block, read together ("who" and "how"): no "A product of" logo or chip, no "Powered by", no "under FBS Suites".
- **Nothing else in the footer.** No call to action: the closing band sits above the footer ([Landing buttons](#landing-buttons)). No Back to top: the floating one (rule 42) does that.
- **Words** as in [Words](#words): Sign in, Start free, Try the demo, Terms and Conditions.
- **External links** open a new tab with `rel="noopener noreferrer"`, show a small ↗ that stays on the line of the last word (never alone on a line), and tell a screen reader "(opens in a new tab)".
- **Markup:**
    - `<footer>` around it all.
    - The three link columns inside one `<nav aria-label="Footer">`, each column title an `h2`.
    - The contact details inside `<address>`.
    - Phone and email as `tel:` / `mailto:` links.
- **Responsive:**
    - Below 1100 px: brand and Contact us side by side, the link columns as a full row under them, the legal row stacked on the left.
    - Below 760 px: one column.
    - Below 420 px: the link columns two by two.
    - No sideways scroll from 280 px.
    - Every link at least 32 px tall; text at least 4.5:1 on the footer.
- **Room for what floats:** below 1100 px the footer leaves 8 rem under the legal row, so Lumi's bubble and Back to top never cover a link.

## Sign in

- **Layout:** split from 1024 px: a brand panel on the left, **45%** of the width (the app's colour, logo at the top left), and the form on the right, the other **55%** (no cap on either side; owner 2026-12-17, as FBS Learn and FBS Pay), its form in a centred column at most 440 px wide. Below 1024 px a short brand bar with the logo, then the form.
- **Corners of the form side:** "← Back to home" at the top left, the theme switch (icon) at the top right.
- **Form, top to bottom:**
    1. **Welcome back**, then one line: "Sign in to FBS {App}." (or the tenant's name on a tenant's own sign-in page)
    2. Kept accounts ("Continue as …") when there are any, with **Sign out of all accounts** under them ([tenancy-and-auth.md](tenancy-and-auth.md))
    3. Email address
    4. Password (show / hide eye, Caps Lock note)
    5. One row: **Remember me** (left), **Forgot password?** (right)
    6. **Sign in**: primary, full width
    7. A divider with "or"
    8. **Continue with Google**, **Continue with Microsoft** (outline, full width, through FBS ID)
    9. "New to FBS {App}? **Create an account**" (when the app has public sign-up)
- **Footer:** © year, Privacy, Terms.
- The two-step code page, forgot password and reset password use the same layout, heading style and button.
- The form's heading is the page's one `h1`; the brand panel's text is not a heading. Fields and buttons follow [design-system.md](design-system.md#controls-and-touch): inputs 36–38 px with the border, buttons 36 px, Google / Microsoft included (Pay and Learn, 2026-12-08).
- The signed-out **Lumi** bubble sits at the bottom right of every auth page and the landing page ([lumi.md](lumi.md#signed-out-lumi-landing-and-auth-pages)).

## Sign up

- **Address:** `/signup` (an old `/register` redirects to it). Its own page, never a section of the landing page.
- **Layout:** the sign-in layout; the left panel may show a live preview of what is being created.
- **Top of the form:** "Step N of M" with a segmented bar when there is more than one step; **Already have an account? Sign in** at the top right, on **every** step.
- **First step:** heading **Create your account**, one line naming the tenant ("Set up your school in minutes"), then **Continue with Google** above an "or" divider, then the fields.
- **Buttons:** **Back** (secondary, left) from step 2 on; the primary on the right says what happens next (**Continue**, **Send code**, **Continue to payment**), and the last one says **Create account**.
- **One step at a time:** only the current step's fields show; **Continue** checks that step only, **Back** keeps what was typed, and an error from the server opens the step holding that field (Pay and Learn, 2026-12-08).
- Terms checkbox on the step that creates the account. The steps' fields are the app's content.

## Header (inside the app)

- **Bar:** 56 px (52 px on a phone; two rows when narrow, below), stays on screen while the page scrolls, the surface colour with blur and a 1 px bottom border, no shadow.
- **Left to right:**
    1. Menu button (opens the drawer; below 1024 px only)
    2. **Breadcrumbs** (`Staff › Faculty › Juan Dela Cruz`; takes the free space; only the last crumb while it is under 22 rem wide)
    3. **Search** with `Ctrl K` (240–320 px from a 1280 px header; an icon below)
    4. **App slot**: the app's own items (school year, trial or plan pill, timer). Empty in most apps.
    5. **Ask Lumi** pill (where the app has AI; `Ctrl J`; [lumi.md](lumi.md))
    6. **Help** (?) and the page tour
    7. **Bell**
    8. **FBS apps grid**
    9. **Avatar** with name and role (name and role from 1024 px), always last
- **No theme button in the header** (decision 11): light and dark are chosen in the avatar menu.
- Every icon button: 36 px square, plain (no border or fill, 6 px radius, a faint tint on hover, a 20 px icon), a tooltip, `aria-label`. The FBS apps grid, the app slot's items and the Ask Lumi pill keep a 1 px border (FBS Learn, 2026-12-08).
- **The page below the header:** 24 px padding (16 px on a phone).
- On a phone the bar keeps the menu button, the last crumb, the app slot (if any), the bell, the FBS apps grid (the only launcher, decision 10) and the avatar; search, Lumi and help move into the avatar menu or the drawer.
- **Responsive by the bar's own width, never the screen's** (decided 2026-12-04): the breakpoints are container queries on the header, so it folds the same way when the window is resized, the page is zoomed (400% on a 1280 px screen is a 320 px bar) or the open Lumi panel narrows it. Nothing in the bar overlaps, spills or is cut to nothing at any width from 280 px:
    - **Below 40 rem (640 px):** two rows: the buttons on the first, the breadcrumbs on a full-width second row, so the page title always shows. Below about 300 px the buttons may wrap onto a row of their own; they never shrink or overlap.
    - **From 30 rem:** Help shows (before that it is in the avatar menu).
    - **Labels from 64 rem (1024 px):** the school year, the trial pill's words, Ask Lumi's word and the avatar's name and role; below it they are icons.
    - **Full search box from 80 rem (1280 px)**, 320 px from 90 rem; an icon button below.
    - **Breadcrumbs:** the crumb list is its own container and takes the space left; the earlier crumbs show only while it is 22 rem or wider; every crumb truncates with an ellipsis (the earlier ones first, never below 40 px) and shows its full text as a tooltip. The list clips (`overflow: hidden`), so it never runs under the search or the buttons.
    - The right-hand buttons never shrink; the breadcrumbs give way first.
- Every portal of an app (a school's teacher, parent, student portals) uses this header. A portal differs only in its menu and pages.
- **Dialogs and panels opened from the header go into `<body>` (a portal).** The header is translucent (the card colour at 80%) with `backdrop-filter`, which makes it the box a `position: fixed` child fills, so a dialog left inside it sits on the 52 px header, cut off at the top, instead of the middle of the screen (Learn, 2026-12-07: the FBS apps "Request" question). The launcher panel, its tooltips and its dialogs all render in `<body>`.
- **Search dialog** (`Ctrl K`; FBS Learn's `GlobalSearchModal` is the reference, 2026-12-08): 672 px wide at 12% from the top, a 10 px radius, the page darkened (not blurred) behind it; a 56 px search row with a 20 px icon and a clickable Esc; before anything is typed, a hint saying what it finds; the hits grouped under 11 px uppercase headings, each row an icon tile, the name and a line under it, the highlighted one with ↵; a footer with ↑↓ Navigate, ↵ Open, Esc Close.
- **Bell panel:** 384 px (320 px on a phone), an 8 px radius, the heading at 13 px semibold with Mark all read; unread rows tinted with a dot; empty: a quiet one-line note. The bell's `aria-label` says the count: "Notifications, 3 unread".
- **Page-loading cover** (FBS Learn's `NavigationLoader`, 2026-12-08): a page opened from the sidebar or drawer shows a blurred cover with the app's mark for at least 250 ms and up to 300 ms more for its first data; never for filters, tabs, saves or other in-page visits, and never with reduced motion.
- **Error pages** (FBS Learn's `ErrorScene`, 2026-12-08): 403, 404 and 429 are the app's own branded page, not the framework's: big digits whose "0" is a spinning dashed ring with an icon (no "0": the ring sits above), a title with the accent full stop, one line and a short tip, **Back to home** (primary) and **Go back** (`history.back()`). Light and dark, no animation with reduced motion, and it works without the app's JS build.

## Avatar menu

Opens from the avatar, right-aligned under it, about 256 px wide. In this order:

1. Name, email, role (and the tenant's name)
2. **Switch FBS app** ([launcher](../integrations/fbs-app-launcher.md)); hidden when there is nothing to switch to
3. The other kept accounts, then **Add another account** ([tenancy-and-auth.md](tenancy-and-auth.md))
4. **Profile**, **Settings**
5. **Theme:** a Light · System · Dark segmented control, System in the middle (D5, decision 12)
6. Divider
7. **Sign out**: danger text, `LogOut` icon, always last. **Sign out of all accounts** when more than one account is kept. In a demo: **Leave the demo**.

Sign out asks nothing (no confirm), runs the app's short sign-out transition, and lands on the app's sign-in page (a tenant's own sign-in page when the person came from one), whether or not FBS ID is on. The transition (FBS Learn's `authTransition`, 2026-12-08): the brand colour floods the screen from where the person pressed with "See you soon, {first name}." and the sign-in page folds it into its title's accent dot. A sign-in the server accepts floods the same way and the first page says "Welcome back, {first name}." before it folds away; a refused sign-in never floods. A full page load in between keeps the cover (painted before the first frame), and reduced motion skips it all. Sign out never appears in the sidebar, the header's other buttons or a page.

## Sidebar

- **Width:** 256 px open, 72 px folded. The folded state is remembered per person.
- **Colour:** the app's `side` token (light in every app except FBS Learn's school colour, decision 4), with a 1 px right border.
- **Top block:** 56 px, the same height as the header so their lines meet: the logo and app name, and nothing else. The logo opens no launcher (no hover panel, no chevron): the FBS apps grid is only in the header (decision 10, [launcher](../integrations/fbs-app-launcher.md)).
- **Context card** (decision 7), under the logo, when the person has a tenant, branch or workspace to switch: its name and a chevron; a menu of the choices. Hidden when there is only one.
- **Menu** (the app's content): uppercase group headings (11 px, tracking); items 36 px tall, 8 px in from the sidebar's edges, with an 18 px stroke icon, a 12 px gap, the label at 13 px (semibold when active), a 6 px radius and an optional count badge; the first group is **Overview** (the dashboard), so its crumb reads Overview › Dashboard; at most one level of sub-items. Group order, words and icons: [navigation.md](navigation.md) (Settings always last, one icon per concept).
- **Active item:** the accent's soft tint, accent text and icon, and a 3 px accent bar on the left. The same for every role. Hover is a faint tint.
- **Folded:** icons only, each with a tooltip; group headings become thin dividers; badges become dots.
- **Bottom, top to bottom:** the plan card (tenant owners only; hidden when folded) · **Help** / **Guide** · **Collapse** (a full-width row with the `PanelLeftClose` icon; tooltip "Collapse sidebar" / "Expand sidebar").
- **No account, profile card or sign-out** in the sidebar (decision 6).
- **Phone and tablet (below 1024 px):** the sidebar becomes a 280 px drawer from the left (never wider than the screen less 48 px, so a strip of backdrop is always there to tap), opened by the header's menu button, over a 40% dark backdrop. It closes on Esc, a tap on the backdrop, a choice in the menu, or when the window grows past 1024 px.
- **Short screens (under 640 px tall:** a landscape phone, a zoomed-in laptop; decided 2026-12-04): the whole sidebar or drawer scrolls as one column (menu, plan card, Collapse), so the plan card never squeezes the menu to a sliver. Taller screens keep the top block and the bottom fixed and scroll only the menu. The logo shrinks before the drawer's close button does.

## Theme

- **Choices:** the avatar menu offers Light · System · Dark, in that order (decision 12); the checked one is the stored choice, not the colours on screen. System follows the device (`prefers-color-scheme`) and repaints at once when the device changes. A first visit, before any choice, is System.
- **Where:** inside the app, only the avatar menu's three-way segmented control (decision 11; never a header button). On the landing and sign-in pages, which have no avatar menu, an icon button shows the theme on screen (sun for Light, moon for Dark) and one click switches to the other; its tooltip and `aria-label` name the theme it switches to ("Switch to dark mode").
- **One stored choice:** `localStorage` key `appearance` (`light` | `dark` | `system`) and an `appearance` cookie so the server renders the right class before the first paint, the same for the landing, sign-in pages and the app. A signed-in person's choice is also saved on their account.
- **How:** the `.dark` class on `<html>`; the first-visit default follows `prefers-color-scheme` through script only, never in CSS ([design-system.md](design-system.md)). Print and exports stay light.

## Check

Open each app side by side, in light, dark and at 390 px:

Run per app; an item is ticked once every app passes it. **FBS Pay: every item passes (2026-12-08).** Fixed on the way: the landing bar's small-phone tightening now starts at 380 px (at 360 px the menu button was cut off), the footer's contact links are 32 px tall, the avatar menu gained Settings, and the starter-kit pages say Sign in / Sign out / Keep me signed in.

**FBS People: every item passes (2026-12-16).** Checked in the Test Drive in light, dark and at 390 px, at the listed widths (zoom 50% to 400% as the widths it gives: 2880 down to 360 px), with Lumi shut and open; the console only type-checked (no staff account here). Fixed on the way: under 480 px the landing lockup shows the mark only, so theme, Sign in, Start free and the menu button fit from 280 px; the tour card is placed again on every resize (it stayed where a wider window had put it once its target went into the drawer); Lumi's name keeps its room in the panel header at 280 px; the demo's "when you log out" and the two-step page's "login using … code" say sign out / sign in. The noun "login", the account HR gives (shared rule 78, "Give login"), stays.

- [ ] The landing header, hero, plan cards, closing band and footer show the same buttons, words and order; every sign-up button says Start free (Choose a plan in a [paid-only app](#paid-only-apps)), is filled and first, and opens `/signup`.
- [ ] Sign in and sign up match field by field and word by word, and Already have an account? shows on every sign-up step.
- [ ] The header has the same height and the same buttons in the same order; only the app slot differs.
- [ ] The landing page at 280, 320, 360, 390, 768, 1024 and 1920 px (scrolled through, so every reveal has played): no sideways scroll, nothing outside the screen, and the bar keeps the logo, theme, Sign in, Start free and the menu button below 1024 px.
- [ ] The sidebar and drawer at 280, 375 and 667 x 375 px and a 1280 x 320 window: every menu item and the plan card can be reached by scrolling, nothing is cut sideways, the close button shows and the backdrop can be tapped; folded, every icon fits in 72 px.
- [ ] Drag the window from 1920 px down to 280 px (and zoom 50% to 400%), with the Lumi panel shut and open: no button or crumb overlaps another or leaves the bar, the page title always shows (on its own row below 640 px), and the earlier crumbs and labels fold as in [Header](#header-inside-the-app).
- [ ] The sidebar has the same widths, top block, active item, bottom and drawer; only its menu items (and Learn's colour) differ. Hovering or clicking the sidebar logo opens no FBS apps panel; the header's grid button does.
- [ ] Sign out is the last item of the avatar menu, says Sign out, and is nowhere else.
- [ ] Inside the app the header has no theme button; the avatar menu has the Light / Dark control (decision 11).
- [ ] The avatar menu offers Light · System · Dark (System in the middle, the stored choice checked); the icon buttons toggle Light ↔ Dark (decision 12).
- [ ] Changing the theme on the landing page carries into the app, and a first visit follows the device.
- [ ] The landing footers match part for part ([Landing footer](#landing-footer)): the family line word for word, the same columns in the same order, the same contact details and legal row, the current year, nothing under the floating buttons at 280, 375, 820 and 1440 px.
- [ ] `grep -rniE "log ?out|log ?in\b|keep me (signed|logged) in" resources/js` finds nothing a person reads.

## What each app changes

The audit of 2026-12-04. Each app ticks these off as it moves onto the shared shell.

### FBS Learn

- [ ] Landing: hero Install the app (filled) · Try the app → Start free (filled) · Try the demo (outline), Install the app as the link under them; the closing band's Try the demo · Start free → Start free · Try the demo; plan cards and footer as in [Landing buttons](#landing-buttons).
- [ ] Words: Get started → Start free; Sign In → → Sign in; Remember me stays (owner 2026-12-15); the portals' Log Out → Sign out; the agent launcher is named Lumi (D10).
- [ ] Header: 64 → 56 px; school year and trial pill into the app slot; the order above; every portal (Teacher, Student, Parent, Registrar, Accounting, Guidance, Platform) uses the one header.
- [ ] Sidebar: 260 → 256 px; Guidance uses the same school colour as the others; "© school" line leaves the sidebar bottom.
- [x] Launcher: the sidebar logo's hover panel and chevron are gone; the header's FBS apps grid is the only one, on a phone too (2026-12-04).
- [x] Header responsive by its own width: breadcrumbs on a second row below 40 rem, labels from 64 rem, search box from 80 rem, nothing overlaps from 280 to 1920 px (2026-12-04).
- [x] Sidebar on short and narrow screens: one scrolling column under 640 px tall, the drawer at most the screen less 48 px wide (2026-12-04).
- [x] Landing bar fits small phones (360 px and under tightens, never hides Sign in); no sideways scroll from 280 px (2026-12-04).
- [x] Header: the theme button is gone; the avatar menu's Light / Dark control is the only one inside the app (`AppHeader.tsx`, 2026-12-07).
- [x] Theme: the icon button toggles Light ↔ Dark (`ThemeToggle`, `lib/theme.ts` `nextTheme`), the avatar menu's `ThemeSegmented` is Light · System · Dark; one stored key `appearance` for the landing and the app (2026-12-07).
- [x] Landing footer: the reference (`LandingFooter.tsx`, `lib/fbsCompany.ts`): the app's lockup, Frontline's logo above the family line, Frontline's four services in the Company column, both emails; the editor's footer text is the optional notice (2026-12-07).

### FBS Pay

- [x] Launcher: the sidebar logo opens nothing (no hover panel, no chevron); the FBS apps grid is in the header only (decision 10; since 2026-11-27, checked 2026-12-07).
- [x] Header responsive by its own width (container queries, as in [Header](#header-inside-the-app)): nothing overlaps or is cut to nothing from 280 px up (`Topbar.tsx` is `@container/header`; the menus, the FBS apps panel, its tooltips and dialogs render in `<body>`; 2026-12-07). Breadcrumbs and search are still to come (the Header item below).
- [x] Sidebar on short and narrow screens, as in [Sidebar](#sidebar): one scrolling column under 640 px tall; the drawer at most the screen less 48 px wide. Done 2026-12-07 (`ops/components/layout/Sidebar.tsx`; the drawer 256 → 280 px; checked at 1280 x 320, 667 x 375 and 280 px).
- [x] Landing: header reordered (theme · Try the demo · Sign in · Start free) and Sign in kept in the bar on phones; the bar stays light on scroll (today dark brand); hero Install the app · Register your company → → Start free · Try the demo, Install the app as the link; every Register button → Start free to `/signup`. Done 2026-12-07: the header order and Sign in on phones (`landing/Chrome.tsx`), the hero Start free · Try the demo with Install the app as the link (`landing/Hero.tsx`), every Register button → Start free to `/signup`, Choose {Plan} → `/signup?plan=`, Custom → Contact us. The bar is clear over the hero and the page's surface (`mist`, light or dark) with blur and a bottom line once it scrolls (2026-12-07).
- [x] Words: Log in / Log out → Sign in / Sign out; Register now → Start free; Log In → → Sign in; Sign in with Google → Continue with Google. Done 2026-12-07: Sign out (avatar menu), the sign-in page (Welcome back, Sign in, Continue with Google / Microsoft), Back to sign in, the landing's Sign in. Register now → Start free in the landing header, hero, footer, demo and emails (2026-12-07).
- [x] Sign up: its own `/signup` page instead of the landing's `#register` section; a Create an account link on sign-in; a theme switch on sign-in. Done 2026-12-07 (`LandingController::signup`, `landing/SignupPage.tsx`; `/register` moves there for good, Google's sign-up answer comes back to it).
- [x] Header: 64 → 56 px; add breadcrumbs and search; bell and the apps grid move from the sidebar into the header; company and branch move to the sidebar's context card. Done 2026-12-07 (`ops/components/layout/Topbar.tsx`, `Breadcrumbs.tsx`, `HeaderSearch.tsx`, `AccountMenu.tsx`, `SidebarContext.tsx`): search finds pages and people; Help asks Lumi about the page (Pay has no page tour); the context card has no chevron, as Pay has no company or branch to switch there.
- [x] Sidebar: one active-item style for every role (today a filled pill for Company Admins); fold to 72 px. Done 2026-12-07 (`ops/components/layout/Sidebar.tsx`, `.nav-pill` / `.nav-active` in `resources/css/ops.css`): tint, accent text and the 3 px bar from `--primary` (a company's logo colours carry); folded icons with tooltips, dividers and dots; Help and Collapse at the bottom; the logo block meets the header's line. The sidebar is light (white; dark in dark mode) since 2026-12-07, like every app but Learn (decision 4); the company's logo colours colour only the active item.
- [x] Theme: menu Light · System · Dark, icon Light ↔ Dark (decision 12); one stored key `appearance` (localStorage and cookie, `resources/js/lib/theme.ts`, `partials/theme-head.blade.php`; `fbs-ops-theme` read once and removed; `/settings/appearance` retired); no theme button in the header (decision 11); the theme icon on the landing and sign-in pages (2026-12-07).
- [x] Landing footer: the closing call to action moves out of the footer into the closing band above it; the "A product of" chip and "Powered by" → the family line; the footer's Back to top goes (the floating one stays); Company (Register now, Try the demo, FAQs, Contact us) → Product / Company / Account as in [Landing footer](#landing-footer); Log in → Sign in; the personal email goes (both shared emails instead); Frontline's logo above the family line and its services in Company. Done 2026-12-07 (`landing/LandingFooter.tsx`, `landing/fbsCompany.ts`, `landing/ClosingBand.tsx`, a floating `landing/BackToTop.tsx`); Start free goes to `/signup` (2026-12-07).
- [x] Paid-only: Start free → **Choose a plan** everywhere (landing header, menu, hero, closing band, footer, install section, AI credits, FAQ, Test Drive banner, nudges and locked dialog, demo page, newsletter), since Pay has no free plan or trial ([Paid-only apps](#paid-only-apps)). Done 2026-12-11.

### FBS People

- [x] Launcher: the sidebar logo opens nothing (no hover panel, no chevron); the FBS apps grid is in the header only (decision 10). Since 2026-11-27, checked 2026-12-15.
- [x] Header responsive by its own width (container queries, as in [Header](#header-inside-the-app)): nothing overlaps or is cut to nothing from 280 px up. Done 2026-12-15 (`bar-parts.tsx` `@container/header`, crumbs `@container/crumbs`; checked at 320 to 1440 px).
- [x] Sidebar on short and narrow screens, as in [Sidebar](#sidebar): one scrolling column under 640 px tall; the drawer at most the screen less 48 px wide. Done 2026-12-15 (`kit3/shell/sidebar-frame.tsx`, `phone-drawer.tsx`; checked at 1280 x 320 and 280 px).
- [x] Landing: header Sign in moves after Try the demo; Start free → → Start free; hero Try the live demo → Try the demo; Install the app link under the hero buttons. Done 2026-12-16 (`pages/welcome/site-header.tsx`, `mobile-menu.tsx`, `hero.tsx`, `closing/final-cta.tsx`, `components/pricing/plan-card.tsx`): one 64 px bar, theme · Try the demo · Sign in · Start free (Open FBS People signed in), no PH · ₱ pill; below 1024 px Try the demo moves into the menu (01 … links, Start free, Try the demo, Sign in); under 480 px the lockup shows the mark only; plan cards Start free / Choose {Plan} to `/signup?plan=` / Contact us; the closing band ends with Already have an account? Sign in. Checked at 280 to 1440 px.
- [x] Words: Live demo / Try the live demo → Try the demo; Remember me stays (owner 2026-12-15); "Profile and settings" → Profile, Settings; the old shell's and verify-email's Log out → Sign out. Done 2026-12-15: also Register your company → Start free (demo) and Create an account (sign-in), and every visible "Test Drive" → "the demo" (decision 4 of People's plan); code names and routes keep Test Drive.
- [x] Sign in: Google and Microsoft move below the form. Done 2026-12-16 (`pages/auth/login.tsx`, `social-buttons.tsx`): Welcome back with the accent's dot and "Sign in to FBS People." (the company's name on its own page), Continue with Google / Microsoft full width under an "or" divider, then the passkey; fields 38 px and buttons 36 px; "© {year} FBS People · Privacy · Terms" replaces the Data Privacy Act line.
- [x] Sign up: Already have an account? Sign in on every step. Done 2026-12-16: sign-up at `/signup` (Fortify `paths.register`; an old `/register` is a 301 with its query, and a sign-up posted there still works); Create your account (`h1`), Continue with Google above "or", Continue (no arrow), Back, Create account on the last step, Terms and Conditions.
- [x] Header: add the avatar and the avatar menu; the account button leaves the sidebar bottom. Done 2026-12-15 (`kit3/shell/topbar.tsx`, `account-menu.tsx`, `theme-choice.tsx`): the avatar last with name and role from 64 rem; the menu with Profile, Settings, Light · System · Dark and Sign out in the danger tone; the theme button gone from the header and the console; Ctrl J opens Lumi; the phone sheet menu retired for the same avatar menu. Switch FBS app added 2026-12-15 with the launcher (`account-apps.tsx`).
- [x] Sidebar: Collapse row instead of the edge handle; the phone drawer opens from the header's menu button, not the logo; the active item drops the ring and icon tile. Done 2026-12-15: 256 / 72 px, 57 px top block, 36 px items with 18 px icons, the accent tint and 3 px bar, Help and Collapse at the foot, the drawer below 1024 px at 280 px over a 40% backdrop (company app and console).
- [x] Menu: the phone bottom tab bar goes (decision 14); each hub becomes a sidebar group and its tabs the group's items, as in FBS Learn and FBS Pay; sub-tabs stay as tabs inside the page (owner 2026-12-15). Done 2026-12-15 (`kit3/shell/menu.ts`, `sidebar-nav.tsx`; the hub tabs row is gone, sub-tabs sit under the page title; no address changed).
- [x] Theme: menu Light · System · Dark (System in the middle), icon Light ↔ Dark (decision 12); the old 2.x shell is retired. Menu done and the 2.x shell retired 2026-12-15; the choice is saved on the account too (`users.appearance`, `POST /account/appearance`, `HandleAppearance`). The landing icon is named by what a press does, Switch to dark mode / Switch to light mode (2026-12-16, `pages/welcome/theme-toggle.tsx`).
- [x] In-app finishing parts, as in [Header](#header-inside-the-app) and [Error pages](#error-pages): the crumb Overview › Dashboard on Home; the page-loading cover at once for 250 ms at least, never for in-page visits; the search dialog (672 px, 10 px radius, 56 px row, clickable Esc, grouped hits, ↑↓ · ↵ · Esc footer); the bell panel 384 px (320 on a phone) with unread rows tinted; the logo lockup at 40 px; the sign-out flood "See you soon, {first name}." in the accent; 403 / 404 / 429 with the ring digit, the accent full stop, Back to home and Go back, in the app and in the Blade fallback. Done 2026-12-15 (`kit3/command-results.tsx`, `lib/flood.ts`, `components/error-digits.tsx`, `views/errors/layout.blade.php`).
- [x] Landing footer: "FBS People is a product of Frontline Business Solutions Inc. under FBS Suites." → the family line "FBS People is part of FBS Suites, a family of business apps by Frontline Business Solutions, Inc."; Company (Start free, Try the live demo, FAQs, Contact us) → About Frontline, Contact us, with Start free and Try the demo in Account; "© 2026" → the current year; Terms → Terms and Conditions; Frontline's logo above the family line, its services in Company, both shared emails. Done 2026-12-16 (`pages/welcome/footer.tsx`, `fbs-company.ts`, `public/images/brand/frontline-logo-white.png` from FBS Learn): one `<nav aria-label="Footer">` with `h2` titles (Product · Company · Account), Contact us in an `<address>` (map, three phones, both shared emails), external links `noopener noreferrer` with ↗ and "(opens in a new tab)", legal row Privacy Policy · Terms and Conditions · EULA with 8 rem under it below 1100 px.

### FBS Work

- [ ] Landing: hero Try the demo → (filled) · Install the app · Start free → Start free (filled) · Try the demo (outline), Install the app as the link; the header's filled button is always Start free.
- [ ] Words: Log in / Log out → Sign in / Sign out; Get started → Start free; Register → Create account; Keep me logged in → Remember me; Sign up with Google → Continue with Google; Back to log in → Already have an account? Sign in.
- [ ] Landing header: a menu button below 1024 px; Try the demo becomes the secondary button, Start free the primary.
- [ ] Header: add the avatar and the avatar menu with Sign out (the sidebar's profile card and sign-out icon go); timer into the app slot; workspace switcher to the sidebar's context card; the apps grid moves from the logo into the header (decision 10).
- [ ] Header responsive by its own width (container queries, as in [Header](#header-inside-the-app)): nothing overlaps or is cut to nothing from 280 px up.
- [ ] Sidebar on short and narrow screens, as in [Sidebar](#sidebar): one scrolling column under 640 px tall; the drawer at most the screen less 48 px wide.
- [ ] Sidebar: 240 → 256 px; fold to 72 px with a Collapse row.
- [ ] Theme: menu Light · System · Dark (System in the middle), icon Light ↔ Dark (decision 12).
- [ ] Landing footer: add the Company column (About Frontline moves there from Account); the "A product of" logo → the family line; the footer's Back to top goes; Log in → Sign in; the personal email goes; Privacy and Terms point to the app's own `/privacy` and `/terms`, Terms of Service → Terms and Conditions; Frontline's logo above the family line, its services in Company, both shared emails.

### FBS Connect

- [ ] Launcher: the sidebar logo opens nothing (no hover panel, no chevron); the FBS apps grid is in the header only (decision 10).
- [ ] Header responsive by its own width (container queries, as in [Header](#header-inside-the-app)): nothing overlaps or is cut to nothing from 280 px up.
- [ ] Sidebar on short and narrow screens, as in [Sidebar](#sidebar): one scrolling column under 640 px tall; the drawer at most the screen less 48 px wide.
- [ ] Landing: the floating dark pill becomes the full-width bar; hero Install the app · Start free · See plans · Try the demo → Start free · Try the demo, Install the app as the link (See plans goes: the header's Pricing link covers it); closing band Start free · Sign in → Start free · Try the demo with the Sign in line under them.
- [ ] Words: Get started → Start free; Keep me signed in on this device → Remember me; Sign up with Google → Continue with Google; Log out → Sign out.
- [ ] Landing header: a menu button below 1024 px.
- [ ] Sign in: a theme switch.
- [ ] Header: search moves from the sidebar into the header; the business name to the sidebar's context card; the plan pill into the app slot.
- [ ] Theme: dark mode inside the app (every screen needs its dark values first), then the switch in the avatar menu (decision 11).
- [ ] Landing footer: the "A product of" logo and "Powered by" → the family line; Account's "Create an account Free" → Start free, plus Try the demo where there is one; Company keeps About Frontline and Contact us and gains Frontline's services (Product suite moves to Product while the section stays); Frontline's logo above the family line; both shared emails.

### FBS Stock

Not in the shell audit of 2026-12-04; only the footer was checked (2026-12-07).

- [ ] Landing footer: the BIR disclaimer becomes the footer's notice line (same words); the "A product of" logo → the family line; add the Company column (About Frontline moves there from Account); Log in → Sign in; the personal email goes; Terms of Service → Terms and Conditions; add the EULA link; Frontline's logo above the family line, its services in Company, both shared emails.

## Open questions

- **Where the shared components live:** one package for both UI kits, or one copy per kit in `templates/` (rule 35, [frontend-patterns.md](frontend-patterns.md)).
