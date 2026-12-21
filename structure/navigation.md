# Navigation: menu order, names and icons

The sidebar menu is the one part of the shell each app fills in itself (rule 80). This file makes it predictable: the same groups in the same order, the same words for the same things, and **one icon per concept, one concept per icon, across every FBS app**, so a person who learns "the gear is Settings" or "the sparkles are AI" in one app is never misled in the next (owner, 2026-12-21).

- **Applies to:** every FBS app's sidebar and phone drawer, the platform console's menu, the header search's page hits and the page tour's targets.
- **Sources:** the audit of FBS People, Pay and Learn on 2026-12-21 (`laravel-fbs-people/docs/audits/2026-12-21-suite-ui-alignment-audit.md`): three icons for Dashboard, Attendance, Leave and Reports; Wallet, CreditCard and Sparkles meaning different things in different apps; settings in the middle of one menu and last in the others; Title Case in one app, sentence case in another.
- **Last updated:** 2026-12-21

## Group order

Top to bottom, every app, every role (a group the person's role does not reach is left out, rule 30):

1. **Overview**: Dashboard, always first, so its crumb reads Overview › Dashboard ([app-shell.md](app-shell.md#sidebar)).
2. **The person's own things** (my profile, my time, my pay, my requests): People's Me hub, Pay's Self-service. An employee-only menu may be just these two groups.
3. **The app's work groups**, in the order of the work (People: HR, then Time & Pay; Pay: Workforce, then Payroll; Learn: Admissions & people, Academics, Operations, Finance, Communication).
4. **Insights**: Reports and Analytics.
5. **Settings, always last**: company or school settings, users and roles, billing, integrations, backups (People's Company hub, Pay's Settings, Learn's System).

## Words

- **Sentence case** for every group and item (D10): "Payroll runs", not "Payroll Runs". Names and acronyms keep their capitals (FBS Pay, AI, KPIs, 13th month pay).
- **At most about 24 characters**, so an item never truncates in the 256 px sidebar (rule 64). Say more in the page heading, not the menu.
- **The same word for the same thing:**

| Concept | Menu word | Never |
|---|---|---|
| The home page | Dashboard | Home (as an item), My Dashboard |
| The people records | Employees (a school says **Staff**) | Staff Members, Employee List |
| The person's own record | Profile (inside a "My" group: My profile) | Account (as a group), My Info |
| Who can do what | Users & roles | Users & Access, User Management |
| The app's subscription | Billing | Subscription & Plan, Plans |
| Lists and exports | Reports | Analytics and Reports, Team Reports (as a group) |
| Charts and trends | Analytics | Insights & Decision Making Support, Visual Report |
| The settings group | Settings (People keeps its Company hub, last) | System, Configuration |
| Things waiting for a decision | Approvals | Approval Queue |

`&` joins two things in one item ("Users & roles"); "and" is for running text.

## Icons

`lucide-react`, stroke icons at the sizes in [app-shell.md](app-shell.md#sidebar). The concept owns the icon in **every** app: an app's own item may use any other lucide icon, but **never one from this table for another meaning**, and never a second icon for a concept in this table.

| Concept | Icon | Concept | Icon |
|---|---|---|---|
| Dashboard | `LayoutDashboard` | Reports | `FileBarChart2` |
| Employees, staff | `Users` | Analytics, insights | `ChartNoAxesColumn` |
| A team, class or group of people | `UsersRound` | AI, Lumi's work (only these) | `Sparkles` |
| Profile | `UserCircle` | Users & roles | `UserCog` |
| Attendance | `CalendarCheck` | Security | `ShieldCheck` |
| Schedules, shifts | `CalendarRange` | Billing, plan | `CreditCard` |
| Leave | `CalendarOff` | Bills, claims (a receipt) | `Receipt` |
| Overtime | `Timer` | Payslips | `ReceiptText` |
| Approvals | `ClipboardCheck` | Pay, payroll runs, payments | `Wallet` |
| Loans & deductions | `HandCoins` | Service charge, tips | `Coins` |
| Benefits | `HeartPulse` | Documents | `FileText` |
| Announcements | `Megaphone` | Integrations | `Plug` |
| Places and organisations: branches, facilities, tenants | `Building2` | Backups | `HardDriveDownload` |
| Settings | `Settings` | Keys & secrets | `KeyRound` |
| Audit log | `ScrollText` | Cases, relations | `MessagesSquare` |
| System health | `Activity` | Logs and errors | `Bug` |
| A module's own setup | `Wrench` | | |

- A hub's Overview item uses the hub's own icon (People); that is the one repeat allowed.
- The header's icons are fixed by [app-shell.md](app-shell.md#header-inside-the-app): `Search`, `CircleHelp`, `Bell`, the FBS apps grid, and in the avatar menu `UserCircle` (Profile), `Settings` (Settings), `LogOut` (Sign out).

## Check

- Open the three apps side by side as an admin, a manager and an employee: Dashboard is first, Settings last, and every item in the tables above has the same word and icon.
- `grep` each app's menu files for the icons in the table: each appears only for its concept.
- No item is longer than about 24 characters or written in Title Case.

## What each app changed (2026-12-21)

- **FBS People** (`resources/js/components/kit3/shell/hub-icons.ts`): Home `House` → `LayoutDashboard`; Company hub `Building2` → `Settings` and moved last; Insights moved after Time & Pay; Employees `BookUser` → `Users`; Leave `Plane` → `CalendarOff`; Approvals `CircleCheckBig` → `ClipboardCheck`; Reports `FileText` → `FileBarChart2`; Me › Profile `IdCard` → `UserCircle`; Me › Pay `Wallet` → `ReceiptText`; Insights › Workforce plan `CalendarRange` → `TrendingUp`; People › Setup and Time › Setup `Settings2` → `Wrench`. Console (`console-sidebar.tsx`): AI & agents `Bot` → `Sparkles`, Plans `Layers` → `CreditCard`, Health `HeartPulse` → `Activity`, Logs & errors `ScrollText` → `Bug`, Audit log `History` → `ScrollText`, Staff `UsersRound` → `UserCog`.
- **FBS Pay** (`resources/js/ops/components/layout/navConfig.ts`): sentence case and shorter labels; Attendance `Clock` → `CalendarCheck`; Leave `CalendarDays` → `CalendarOff`; Benefits & loans `CreditCard` → `HandCoins`; Service charge `HandCoins` → `Coins`; Reports `LineChart` → `FileBarChart2`; Analytics (was Insights & Decision Making Support) `Sparkles` → `ChartNoAxesColumn`; Users & roles `ShieldCheck` → `UserCog`; Billing (was Subscription & Plan) `Gauge` → `CreditCard`; the admin's sidebar "Account › My Profile" goes (the avatar menu has Profile); the manager's own group moves up under Overview.
- **FBS Learn** (`resources/js/lib/navConfig.ts`, the portal sidebars): sentence case; Staff `IdCard` → `Users`, Parents / guardians `Users` → `UsersRound`; one `FileText` for every Documents item; Term enrollment `GraduationCap` → `BookOpenCheck`, Scholarship `GraduationCap` → `Medal`; Visual report `TrendingUp` → `ChartNoAxesColumn`; Class advisory and Student billing off `Users2` (`UsersRound`, `Receipt`); My cases `FolderOpen` → `MessagesSquare`; Attendance `CalendarCheck2` → `CalendarCheck`; the guidance Schedule `CalendarDays` → `CalendarRange`.
