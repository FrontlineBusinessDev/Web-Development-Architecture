# Tours: the welcome, the setup checklist and the page tour

A new person learns an FBS app from its tours, and many people use more than one FBS app. So every app's tour looks, moves and answers the keyboard the same way: a person who learns "Next is on the right, Esc ends it, the arrows step through" in one app is never caught out in the next (owner, 2026-12-21).

- **Applies to:** every FBS app's welcome dialog, setup checklist, page tours, guided and role tours, and the Test Drive's tours (rule 14).
- **Sources:** the tour audit of FBS People, Pay and Learn on 2026-12-21 (`laravel-fbs-people/docs/audits/2026-12-21-tour-guide-audit.md`).
  - Learn was the most complete for onboarding: a welcome, a setup checklist saved per user, and steps done by real records.
  - Pay had the best step mechanics: steps that wait for a click, "Do it for me", and notes when the target isn't found.
  - People fitted the shared shell best: the tour z-layer, tokens, and a tour on every page.
  - None moved focus into the card or had the tabbed catalog D10 asks for.
  - The cards, buttons and motion differed in every app.
- **Rules:** D10 (every page has a tour; the catalog is tabbed), 19 (keyboard and focus), 37 (motion), 41 (one z-index scale, portals), 14 (the Test Drive), 51 (300 lines).
- **Last updated:** 2026-12-21

## The three layers

1. **Welcome** (first visit after sign-up, and the Test Drive's first visit): one dialog. It holds the app's mark, one line on what the app does for this role, and two buttons: **Show me around** (filled, first) and **Later**. Later never asks again by itself; the Help menu still offers the tour.
2. **Setup checklist** (a tenant admin of a real tenant):
   - **The list:** the steps a new tenant needs before the app is useful (people, schedule, pay calendar; school year, sections, first student).
   - **When a step is done:** when its real record exists, not when its page was opened.
   - **Where progress lives:** on the server per user, so it follows the person to another device.
   - **Where it shows:**
     - on the dashboard as a card ("Set up FBS {App} · n of N done", a progress bar, Open setup) until every required step is done;
     - in full on its own page or a floating panel.
   - **Each step:**
     - **Go** opens the page and spotlights the control to use.
     - In the Test Drive, **Do it for me** fills it with sample data.
3. **Page tour** (every page, D10): 3 to 6 steps on what this page is for and its main actions. It starts by itself the first time a page is opened (unless the address opens a dialog or sheet it would cover), and any time from Help › **Tour this page**.

**Role or guided tours** (a walk across pages, mostly in the Test Drive) use the same card and spotlight.

**One tour at a time:** starting one closes another, which stays due for later.

## The spotlight

- **Dim:** the page is dimmed with the app's scrim token (`--u-tour-scrim` / `--tour-scrim`): black at 55%, 65% in dark mode, the same in every app (owner, 2026-12-21: the plain dim, not a frosted blur). Never a hard-coded colour and never a `backdrop-filter` blur.
- **Ring:** a 3 px ring in the app's accent token stands 6 px out from the element, with an 8 px radius. It is one element: its box-shadow draws the ring and the dim together. With no element, it shrinks to a point in the middle, so the dim stays and the next ring grows out of it.
- **Finding the element:**
  - The target is the first `[data-tour~="name"]` element **with a box on screen** (width and height above 0). The shell marks some things twice (a search box and its icon, the sidebar and the phone menu), and only one shows at a time.
  - Keep looking for about 3 s while a page loads.
  - Then show the card in the middle with a note that says what to do ("Open the menu at the top left" wherever the sidebar is a drawer, at any width).
- **Following the element:** on scroll (in any scrolling box), on resize and when the element's size changes (`ResizeObserver`). Never by polling.
- **Clicks on the dim:**
  - On a step that explains, a click on the dimmed page does nothing; the tour ends only from its own buttons and Esc.
  - On a step that waits for the person ("Click Add employee"), only the ringed element takes clicks.
- **Layer:** the tour renders in a portal at `--z-tour`, the top of the app's z scale (rule 41).

## The card

- **Size:** 320 px wide (less on a narrow screen), 16 px padding, the app's panel surface, a 1 px line border, a 12 px radius and the modal shadow. All of these are tokens, so dark mode comes free.
- **Contents, top to bottom:**
  1. **Header row:** "Step n of N" in the accent (12 px, semibold), and an **X** with the label "End tour" on the right.
  2. **Title:** an `h2`, 15 px, semibold.
  3. **Body:** one to three short sentences at 13 px in the secondary ink, written as D10 says (plain words, sentence case).
  4. **Hint** (optional, on steps that wait): "Click the highlighted button to continue."
  5. **Footer:**
     - progress dots (6 px, the current one an 18 px pill in the accent, its width easing over 200 ms);
     - then **Skip tour** (ghost, left out on the last step);
     - **Back** (outline, left out on the first step);
     - and the primary button, last.
- **Primary button words:** **Next**, and **Done** on the last step. On a step that waits for the person: **Do it for me** or **Fill it in for me** in the Test Drive, **Skip this step** elsewhere. Never Finish, Got it or Close.
- **Placement:** from the card's measured size, never a guessed height. It keeps 12 px from the screen's edge and 14 px from the ring:
  - beside a sidebar entry when it fits to the right;
  - else below the element, else above it, else as low as it fits;
  - in the middle with no element;
  - under 640 px, docked across the bottom of the screen (the top when the element is in the lower half), with the ring kept.

## Motion

One set of values in every app (rule 37). Ease `cubic-bezier(.16, 1, .3, 1)`.

| What | How |
|---|---|
| Dim and ring appear | fade in, 200 ms ease-out |
| Ring moves to the next element | top, left, width and height, 250 ms |
| Card appears (each step) | opacity 0 → 1, `translateY(4px) scale(.96)` → none, 200 ms |
| Tour ends | everything fades out, 150 ms ease-in, then unmounts |
| Element scrolls into view | `scrollIntoView({ block: 'center', behavior: 'smooth' })` |
| Ring pulse (optional) | a slow 2 s glow, never on steps that only explain |

Under `prefers-reduced-motion: reduce`, nothing glides, scales, pulses or scrolls smoothly; the tour only appears and disappears (1 ms).

## Keyboard, focus and screen readers (rule 19)

- **The card's role:**
  - `role="dialog"`, with `aria-labelledby` the step title and `aria-describedby` the body.
  - `aria-modal="true"` on steps that explain; `"false"` on steps that wait for the person to use the page.
  - The screen-reader name carries the tour's name ("Getting around, step 2 of 6").
- **Focus:**
  - It moves to the primary button when a step that explains appears.
  - It stays on the page during a step that waits.
  - Tab and Shift+Tab stay inside the card while it is modal.
  - When the tour ends, focus goes back to where it was.
- **Keys:**
  - **Esc** ends the tour, unless a dialog, sheet or menu on the page took the same press (check `defaultPrevented` and whether a page dialog is open). Esc closes that first.
  - **→** is Next and **←** is Back, never while focus is in a field or a page dialog is open. On a step that acts on the page, → does not press "Do it for me".

## Leaving and coming back

Industry practice (Appcues, Pendo, Userpilot; the WAI-ARIA dialog pattern; NN/g on tours): a tour is easy to leave, a stray click never loses it, and a person who left can pick up where they were (owner, 2026-12-21).

- **Ways to leave, and only these:** the card's X (**End tour**), **Skip tour**, **Esc**, and **Done** on the last step. A click on the dim does nothing, in every app, whatever the library's default (driver.js and Intro.js close on an overlay click: turn it off). A checklist's own close is called **Close guide**; the card never uses that name.
- **Seen:** every way of leaving marks the tour seen, so it never starts by itself again.
- **Resume:** leaving before the last step keeps the step the person was on. Help then offers **Resume tour (step n of N)** first, and **Start again** beside it; resuming opens that step (and its page, for a tour across pages). **Done** clears it. A kept step that no longer exists (the tour got shorter, the role changed) is dropped and the tour starts from step 1.
- **A setup checklist** is itself the resume point: closing the spotlight keeps the checklist and its progress, and **Go** on the current step picks up there.

## Saving and the catalog

- **Real tenant:**
  - A tour's "seen", its resume step and the setup checklist's progress are kept per user (on the server for the checklist).
  - Save "seen" and the resume step on the server, on the person's account, so their other devices neither replay a tour nor lose its Resume: the tour's page key, the step it was left on (and its length where the tour's length can change), capped so a client cannot grow the column. The page reads them before a tour may start by itself. Tours an earlier version kept in the browser are added to the account once, then removed from the browser. A Test Drive that writes nothing keeps them in the browser.
- **Test Drive:** saved for the visit only (rule 14), the resume step included.
- **Help › Tours** opens the catalog, a dialog with tabs:
  - **This page**, **Getting started** (the welcome and the setup checklist), and **By role** or by hub;
  - a tick on each tour already finished, and **Resume (step n of N)**, **Start** or **Start again** on each.

## Tests (per app)

- Every step's target exists in its page, by sample role (a check like Learn's `tests/js/demo.check.mjs`).
- Placement, as a pure function: below / above / beside / docked / centred, and never off screen.
- The key rules, as a pure function: Esc after a dialog took it, arrows while typing.

## Each app today (2026-12-21)

| | FBS People | FBS Pay | FBS Learn |
|---|---|---|---|
| Spotlight and card | ✅ one `TourSpotlight` for the page tour and the guided tour (`kit3/tour/tour-spotlight.tsx`, placement in `tour-place.ts`) | ✅ Test Drive `ops/demo/DemoTour.tsx` (keys in `tourKeys.ts`); signed in `ops/components/tour/PageTourSpot.tsx` | ✅ driver.js highlight with its own footer (`components/onboarding/useSpotlight.ts`, `tourPopover.ts`, `spotlightLayer.ts`) |
| "Step n of N", dots, Back, Next / Done | ✅ | ✅ (progress bar instead of dots) | ✅ |
| Motion above, reduced motion | ✅ `resources/css/tour.css` | ✅ `resources/css/ops-motion.css` | ✅ same-page steps glide; another page fades in |
| `--z-tour`, scrim token | ✅ 70, `--u-tour-scrim` | ✅ 80 (Pay keeps its demo menu at 70; its toasts and loader at 100 stay above), `--tour-scrim` | ✅ 70, `--tour-scrim` |
| Focus, Esc, arrows | ✅ | ✅ (→ only on steps that explain) | ✅ |
| ✕ "End tour", a click on the dim does nothing | ✅ | ✅ | ✅ (the checklist's ✕ is "Close guide") |
| Resume tour (step n of N) | ✅ Help: page tour, saved on the account (`users.tours`, `POST /me/tours`, read from `auth.user.tours`; the Test Drive in the browser) and guided tour (`fbs_guided_at`, the visit) | ✅ Test Drive Help (`ops/demo/tourResume.ts`, the visit); signed-in Help and the phone's avatar menu, saved on the account (`users.tours`, `POST /me/tours`, read from `auth.user.tours`) | ✅ the checklist's Go (progress on the server); page tours in Help, the phone's avatar menu and All tours › This page, saved on the server with the guide (`users.onboarding` `tours_seen` / `tours_at`, `PATCH /user/onboarding` `page_tour`), so on every device |
| Welcome | Test Drive only | Test Drive (Quick guide) | ✅ every portal |
| Setup checklist on the dashboard | ✅ Home's "Set up FBS People" card (`screens/home/setup-panel.tsx`; steps by real records in `App\Support\SetupSteps`, hidden per user in `users.setup_hidden_at`; Go spotlights the page's actions, `kit3/tour/setup-go.ts`) | ✅ "Set up FBS Pay" card | ✅ floating checklist |
| Page tour on every page | ✅ | ✅ signed in: starts by itself on a page's first visit, Help › Tour this page (`ops/components/tour/`: the page's intro, the role tours' steps on it, its header buttons, Help; the menu fills a tour under 3 steps); Help also asks Lumi. Not in the Test Drive, which has its role tours | ✅ every page (`onboarding/usePageTour.ts`, steps in `pageTourSteps.ts`): the intro, the guide's step for the page, its tabs (`SubTabs` carries `data-page-tabs`), search box and main button, Help; starts by itself on the first visit of a page no guide step covers, Help › Tour this page any time |
| Tabbed catalog | ✅ Help › All tours (`kit3/tour/tour-catalog.tsx`): This page, Getting started, By hub (a page opened with `?tour=1` starts its tour) | ✅ Signed in Help › All tours (`ops/components/tour/PageTourCatalog.tsx`): This page, Getting started (the dashboard's tour, Set up FBS Pay, Ask Lumi), By section (every page in the person's menu and plan; Start opens it with `?tour=start` or `?tour=resume`). Test Drive Help › All tours (`ops/demo/TourCatalog.tsx`): This page (its tip, where the role tour visits it), Getting started (the role tour, Quick guide, Set up FBS Pay), By role (another role's demo opens and its tour starts) | ✅ Help › All tours (`components/onboarding/TourCatalog.tsx`): This page (the guide's steps on it), Getting started (welcome, the guide with Resume, the checklist), By section (every step with Go) |

**Decided:** the plain 55% dim (65% dark) in every app, owner 2026-12-21; Learn's frosted blur is gone.

**Decided (owner, 2026-12-21):** leaving only through the tour's own buttons and Esc, a click on the dim doing nothing, and Resume tour in every app (section "Leaving and coming back").
