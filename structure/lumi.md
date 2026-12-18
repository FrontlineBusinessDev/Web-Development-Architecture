# Lumi: one look in every app

How Lumi, the FBS assistant, looks and behaves wherever it appears: the header button and panel inside the app, and the chat bubble on the landing, sign-in, sign-up, forgot and reset password and two-step pages. What Lumi can *do* (tools, proposals, credits, safety) is in [../integrations/in-app-ai-agent.md](../integrations/in-app-ai-agent.md); this file is what it looks like and how a conversation reads (system rule 81).

- **Applies to:** FBS Learn, FBS Pay, FBS People, FBS Work and FBS Connect first, then every FBS app with an assistant.
- **Reference:** **FBS Learn** (the character, the chat and the signed-out window) and **FBS Pay** (the panel header and the Make wider toggle). FBS People's glasses and tie are its prop on the shared ball, not a character of their own.
- **Sources:** an audit of the five apps' code on 2026-12-04; Learn `resources/js/components/agent/*` (`LumiMascot`, `AgentLauncher`, `AgentPanel`, `ComposerExtras`), `components/auth/SupportChat.tsx`; Pay `resources/js/ops/features/lumi/*`, `landing/LumiGuide.tsx`; design profile D10 in [../rules/system-rules.md](../rules/system-rules.md); [app-shell.md](app-shell.md).
- **Last updated:** 2026-12-17

## Decisions (2026-12-04)

| # | Topic | Decision |
|---|---|---|
| L1 | Character | One Lumi, drawn the same way in every app (Learn's animated ball), in the app's own colour with one prop that belongs to the app. |
| L2 | In-app chat | Learn's running chat and cards, with Pay's panel header (name and a line saying what Lumi can see) and Pay's Make wider toggle. |
| L3 | Header button | An outlined **Ask Lumi** pill; `Ctrl J` opens and closes it (`Ctrl K` stays search). |
| L4 | Signed-out Lumi | Learn's chat window (today labelled "Support"), named **Lumi**, on every landing and auth page of every app. |
| L5 | Where | Lumi is on every landing page, every auth page and inside every app that has AI. Nowhere is an assistant called anything but Lumi, or drawn as a robot, sparkles or a generic icon (D10). |

## Character

- **One drawing:** an animated SVG (Learn `components/agent/LumiMascot.tsx`, 120 × 120 viewBox): a round ball in the app's accent gradient, two dark oval eyes, and the two curved FBS stripes cut out of the face. A thin `--color-neutral-0` outline keeps it clear on light and dark.
- **One prop per app,** small, on or beside the head, recorded in the app's D12:

| App | Colour | Prop |
|---|---|---|
| FBS Learn | orange (or the school's accent) | graduation cap with a swinging tassel |
| FBS Pay | green | peso coins (they fly out while Lumi thinks) |
| FBS People | crimson | glasses and a tie (owner 2026-12-15); the glasses come off for a polish and the tie straightens while idle |
| FBS Work | magenta | to be chosen |
| FBS Connect | blue | to be chosen (replaces the headset) |

- **Moods:** `still`, `blink` (every 2.5–5 s), `idle` (blinks plus a trick every 3–5 s: the prop moves, Lumi looks around, hops), `think` (looks up, bobs; the prop's thinking move). Every mood stops under reduced motion.
- **Sizes:** 20 px (header button), 32 px (panel header, thinking), 36 px (signed-out bubble), 80 px (empty state).
- **Never:** a PNG or JPG Lumi, a robot, sparkles, a headset, or any other assistant icon; another app's prop on Lumi.

## Header button (inside the app)

- **Place:** in the header after the app slot ([app-shell.md](app-shell.md#header-inside-the-app)), only when the person can use Lumi.
- **Look:** an outlined pill, 36 px tall, rounded-full: the 20 px Lumi (`still`) and **Ask Lumi** (12.5–13 px semibold). Icon only when the header is narrower than 44 rem.
- **Open:** Lumi switches to `blink`, the pill takes the accent's soft background and border and a soft glow.
- **Keyboard:** `Ctrl J` (`⌘ J` on a Mac) opens and closes the panel. Tooltip "Ask Lumi (Ctrl J)".
- No floating bubble inside the app.

## Panel (inside the app)

- **Side and size:** a right-hand panel, 400 px wide. **Make wider** widens it to `min(44rem, 40vw)` from 1024 px; the choice is remembered.
- **Docking:** from 1440 px it sits beside the page and the page narrows (width eases over 0.25 s), with no backdrop. Below 1440 px it slides over the page with a `black/20` backdrop. Below 1024 px it is full screen. `Esc` or a click anywhere outside the panel closes it, docked too; menus, dialogs and tooltips the panel opens count as inside, and the buttons that open Lumi toggle it themselves (FBS Pay, owner 2026-12-11).
- **State in the URL:** `?ask=…` (rule 34); the panel is lazy-loaded.
- **Header (56 px, the same height as the app header):**
    1. Lumi (32 px, `blink`, a small accent dot)
    2. **Lumi**, and under it one line saying what Lumi can see, in the app's words: "Sees what you can see in {school}" / "FBS Pay help. I can't see your data."
    3. Icon buttons, in this order, each with a tooltip, those the app has: What I remember · Saved reports · Chat history · New chat · Make wider / Make narrower · Open full screen · Close. Icons as FBS Learn: `ChevronsLeft` / `ChevronsRight` for Make wider, `Maximize2` for Open full screen. Make wider and Open full screen show from 1024 px only (below it the panel is already full screen). With seven buttons the line under the name is cut short in the 400 px panel, so it carries a `title` with the whole line.
    4. A second Lumi in the same app (a staff console's) uses the same header with every tool. FBS People's console Lumi keeps its own memory and saved reports per staff member (2026-12-17).
- **Header menus** (What I remember, Saved reports, Chat history): open just under the header, lined up with the right edge of the icon row, never with the right edge of their own icon, and at most the screen width minus 32 px wide. That way they always open inside the panel. The docked panel clips anything past its edge, so a menu tied to an icon in the middle of the row gets cut off on the left (FBS Learn, fixed 2026-12-04). Only one is open at a time; a click outside or `Esc` closes it.
- **Full screen:** the same conversation over the whole page, its thread, box and menus kept to 760 px in the middle. FBS Learn opens its `/assistant` page; FBS People grows the panel over the page (no page load, so the box and any files keep their state), with the button turning into **Leave full screen** and `Esc` leaving full screen before it closes Lumi. Closing Lumi ends full screen.

## Conversation

- **Empty state:** Lumi at 80 px (`idle`), then the greeting and one line: "What's on your mind, {first name}?" / "Happy to dig into whatever is next." (each app may set its own two lines; the format stays), then the starter questions as stacked, full-width rows (3–5, by role) right under the greeting, in the scrolling area. Never pin them above the composer: there they take half the panel (FBS People, owner 2026-12-18).
- **Your message:** right-aligned bubble, the accent colour with white text, `rounded-2xl` with the bottom-right corner small, at most 85% wide, 14 px text.
- **Lumi's answer:** left-aligned bubble on the `sub` surface with ink text, bottom-left corner small, at most 85% wide. Markdown subset: bold, lists, links, tables (rule 65). Never the same colour as your bubble.
- **Thinking:** Lumi at 32 px (`think`) beside a bubble with three bouncing dots, then the running step's friendly label ("Checking attendance…", "Step 2 · Reading invoices…"), or a short line in the app's voice while nothing is named.
- **Under each answer:** follow-up chips (rounded-full, outlined) · sources · thumbs up / down (down asks "What was wrong? (optional)") · Copy · Answer again.
- **Cards** (same look in every app): **Action** (white card, 288 px, "Needs your OK" pill; **Confirm** filled, **Cancel** outlined in the danger tone; "Done" / "Cancelled" / "Expired" / "Failed" afterwards), plan (**Confirm all (N)**), report (PDF, Print, Excel, CSV), chart (with "Show data", rule 9), stat tiles, **Open in page** link, and **From the guide** article rows for help answers.
- **Errors:** a danger-tinted bubble saying what happened and what still works ("Lumi could not be reached. The guide still works.").
- No timestamps in the thread; the history list has the dates.
- **Toasts:** while the panel is open, toasts show at the top centre instead of the bottom right, so they never cover the composer (FBS People, owner 2026-12-18).

## Composer

- An auto-growing textarea, at most 6 lines (144 px), with the send button (square, accent, `Send` icon) on its right.
- **Placeholder:** "Ask Lumi…", plus " / commands, @ people" where the app has them. It fits on one line in the 400 px panel (owner 2026-12-04); never a hint long enough to wrap.
- Paperclip (files up to 5 MB, drag and drop, paste) and microphone where the app supports them; up-arrow recalls the last question.
- **One line under it, always, never wrapping in the 400 px panel:** "AI can be wrong · " plus the app's short privacy phrase ("your school can review these chats" / "don't type names, salaries or IDs"). When credits run low it starts with "{N} credits left · " ("No AI credits left · " at none). It truncates as a safety net, and its tooltip holds the whole line plus "Double-check replies." (Learn, 2026-12-07: the longer two-sentence wording wrapped to two lines at 400 px.)
- In a demo: "Demo mode · simulated answers, nothing is sent to the AI." (rule 14).

## Signed-out Lumi (landing and auth pages)

Learn's `SupportChat`, renamed Lumi, in every app.

- **Where:** the landing page and every auth page: sign in, sign up, forgot password, reset password, two-step, account activation or invitation, verify email. Not inside the app (the header button is there).
- **Bubble:** fixed bottom right (16 px from the edges, 24 px from 640 px), 48 px circle in the accent with a popover shadow, Lumi at 36 px inside. It springs in after 0.4 s, grows to 1.08 on hover, turns into an × while open, and shows a green dot until first opened. Tooltip and `aria-label` "Ask Lumi". Lumi keeps the corner; the Back to top button (rule 42) sits above it, 76 px from the bottom (84 px from 640 px), as in FBS Learn, so the two never overlap (Pay moved to this 2026-12-08).
- **Window:** 340 px wide and up to 560 px tall (never taller than the screen minus 104 px), anchored above the bubble, no backdrop; full width minus 16 px on a phone (FBS People, owner 2026-12-18: 460 px left answers too little room). `Esc` or a click anywhere outside the window and its bubble closes it (FBS Pay, owner 2026-12-11).
- **Header:** the accent colour, Lumi, **Lumi**, and a subtitle naming the page's topic: landing "Questions about FBS {App}", sign in "Sign-in help", sign up "Sign-up help", forgot and reset "Password help", two-step "Two-step help".
- **First message:** "Hi! 👋 I'm Lumi. How can I help you with FBS {App}? Pick a question or type your own." (a tenant's own sign-in page names the tenant).
- **Chips:** rounded-full with an accent border; the page's question set (landing: plans, prices, the free plan, the demo, data safety; sign in: forgot password, no code, locked out, which account; sign up: what it costs, how long it takes, what is needed; forgot and reset password: the email not arrived, an expired link, the password rule, other FBS apps, two-step after a reset; the two-step code page: the code not working, a lost phone, where the code is, a refused recovery code, no phone and no codes; verify email, titled Email help: the email not arrived, why verify, an expired link, opened on another device, a wrong email, too many resends, the wrong account; confirm password, titled Password check: why it asks again, which password, how often, forgot it, a passkey that fails, a wrong password; join a company, titled Joining help: accept, decline, the shared password, what each company sees, an unknown company, an expired invitation, the Employee role). Two at first and **More questions**; the tray above the input is at most three rows tall and scrolls past that, so the conversation keeps most of the window (FBS People, owner 2026-12-18).
- **Input:** a pill, placeholder "Type your question…", at most 500 characters, Enter sends.
- **Answers:** from the page's question list, matched in the browser, with follow-up chips. No sign-in, no personal data asked. An app that already sends landing questions to its AI (Work) keeps that behind this same window, rate-limited.

## Check

Run per app; an item is ticked once every app passes it. **FBS Pay: every item passes (2026-12-08)**, after the docking fix below.

- [ ] Open each app's landing page, sign in, sign up and forgot password: the same Lumi bubble, window, header, first message and input.
- [ ] Inside each app: the same Ask Lumi pill, `Ctrl J`, panel width and docking, header, bubbles, cards and composer line; only the colour, the prop and the app's words differ.
- [ ] Open What I remember, Saved reports and Chat history with the panel docked (1440 px and up), sliding over the page and on a 390 px phone: each menu shows whole, inside the panel, nothing cut off on the left.
- [ ] `grep -rniE "ai assistant|ask ai|chat with us|sparkles|support chat" resources/js` finds no assistant that a person sees.
- [ ] With the panel at 400 px, the empty composer is one line high: its placeholder never wraps.
- [ ] With the panel at 400 px and credits low, the line under the composer is one line and not cut off.

## What each app changes

### FBS Learn (reference)

- [x] Header button: label **Ask Lumi**, `Ctrl J` (`AgentLauncher.tsx`).
- [x] Panel: 56 px header; Make wider toggle (`usePanelWidth`, remembered) (2026-12-04).
- [x] Composer: the placeholder "Ask Lumi… / commands, @ people" fits on one line in the 400 px panel (2026-12-04).
- [x] Panel: the header's subtitle line ("Sees what you can see in {school}"); Lumi's bubble on the `sub` surface (Learn's `neutral-100`) with markdown (`LumiMarkdown`) (checked 2026-12-07).
- [x] Composer: the line under it fits on one line at 400 px ("50 credits left · AI can be wrong · your school can review these chats", 376 px) (2026-12-07).
- [x] Signed-out: `SupportChat` header and tooltip say **Lumi** / "Ask Lumi"; a subtitle per page (`subtitleFor`) (checked 2026-12-07).

### FBS Pay

- [x] Character: the PNG money bag becomes the SVG Lumi in green with the peso coins; the coin animation moves into the `think` mood (`features/lumi/components/LumiMascot.tsx`, the brand tokens so a company's logo colours follow; 2026-12-07).
- [x] Header button: the filled "Ask Lumi" button becomes the outlined pill; `Ctrl K` → `Ctrl J` (`LumiButton.tsx`, icon only below 44 rem of the header; 2026-12-07).
- [x] Panel: Learn's chat layout (thread, bubbles, textarea composer, Copy, Answer again) in place of the one question / one answer view; guide answers show as **From the guide** rows inside Lumi's bubble; the header and Make wider stay (`useLumiThread`, `LumiTurnView`, `LumiComposer`: placeholder "Ask Lumi…", one line "{N} answers left · AI can be wrong · don't type names, salaries or IDs"; 2026-12-07).
- [x] Signed-out: `LumiGuide` becomes the shared window (48 px bubble, 340 × 460), and it is added to the sign-in, forgot and reset password pages (and two-step; `AuthLumi.tsx`, questions per page in `landing/lumiGuideTopics.ts`; on the landing below the floating Back to top; 2026-12-07).
- [x] Docking as in [Panel](#panel-inside-the-app): beside the page from 1440 px, sliding over it with a `black/20` backdrop that closes it from 1024 px, full screen below (it docked from 1024 px and went full screen only below 640 px); Make wider from 1024 px; the sparkles next to Lumi's answers on the landing and the AI credits pack are Lumi (`LumiPanel.tsx`, `LumiHeader.tsx`; 2026-12-08).

### FBS People

- [x] Character: the glasses-and-tie avatar becomes the shared Lumi in crimson with People's prop. Done 2026-12-15: the drawing was already the shared ball, so the glasses and tie stay as the prop (owner), in `--u-accent` with the surface outline and the `still` / `blink` / `idle` / `think` moods (`components/lumi/lumi-avatar.tsx`).
- [x] Header button and panel: the 440 px sheet becomes the standard panel and header. Done 2026-12-15 (`kit3/ask-ai/lumi-dock.tsx`): 400 px, Make wider, docked from 1440 px, over the page with a 20% backdrop from 1024 px, full screen below; the 56 px header with "Sees what you can see in {company}"; the outlined pill and Ctrl J. Then the same day: stacked starter rows by role, "{N} credits left" in the composer line, and the console's Lumi on the same panel.
- [x] Header tools as FBS Learn's (2026-12-17, `kit3/ask-ai/toolbar.tsx`): Open full screen added (the panel over the page, `useFull`), Learn's icons, 32 px buttons from 1024 px; the console's Lumi gets the same toolbar with Chat history (its conversations by first question, `GET /console/ask?thread=`) and New chat. The same day, What I remember and Saved reports in the console too: console Lumi's `remember` and `save_report` tools keep each staff member's notes and the questions it asks again weekly (Monday 07:00 Manila) or monthly (the 1st) and emails to them alone (`platform-ai:reports`, hourly); Forget, Pause / Resume and Delete in the menus, as FBS Learn's.
- [x] Signed-out: `LumiChat` becomes the shared window, keeping its per-page question sets (they match the standard). Done 2026-12-16 (`components/lumi-chat/`): the 48 px accent bubble springing in after 0.4 s with a green dot until opened, "Ask Lumi"; the 340 × 460 window, accent header **Lumi** with the page's topic (Questions about FBS People, Sign-in help, Sign-up help, Password help, Two-step help); the shared first message; the input pill, 500 characters, matched in the browser (`chat-input.tsx`); Back to top above the bubble on the landing.

### FBS Work

- [ ] Name and character: "AI Assistant", "Ask FBS Work", "Chat with us" and the Sparkles icon become **Lumi** with the shared character in magenta.
- [ ] Header button: the sparkles icon button becomes the Ask Lumi pill.
- [ ] Panel: the 448 px slide-over with "Online" becomes the standard panel and header.
- [ ] Signed-out: the landing chat becomes the shared window (its AI answers stay behind it), and it is added to every auth page.

### FBS Connect

- [ ] Character: the headset Lumi becomes the shared Lumi in blue with Connect's prop.
- [ ] Panel: the generic drawer titled "Ask Lumi" becomes the standard panel and header.
- [ ] Signed-out: `QuickAnswers` ("Ask about FBS Connect") becomes the shared window, and it is added to every auth page.

## Open questions

- **The props for Work and Connect.** (People: glasses and tie, owner 2026-12-15.)
- **Where the shared Lumi parts live,** with the shell components ([app-shell.md](app-shell.md#open-questions)).
