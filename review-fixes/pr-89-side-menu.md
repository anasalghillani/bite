<!-- claude-projects-attribution: {"github_login":"anasalghillani"} -->
_Requested by **Anas** · [project thread](https://claude.ai/code/project/chan_01FDwwwqA7K6wTS12m5wHC7C?thread=cmsg_01FDwwwqA7K6wTS12m5wHC7C5UZbPxGYsiKTJs481gHtef)_

## Review fix (30 Nov): setup card is now lazy and cheap

Addresses the blocking point in review.

- **One small request instead of four big ones.** New `GET /v1/admin/locations/:id/setup` answers the guide's steps as yes/no (one location row + four `EXISTS` checks). The shell no longer loads locations, the full menu, staff and devices to draw the card.
- **Nothing at all once setup is done.** The last answer is saved per branch in the browser. When every step is done, the shell stops asking for that branch.
- **While steps are open, it asks only when something could have changed:** first load, branch switch, after a save, and on leaving Menu, Staff, Tablets or Branch settings. Moving between other pages asks nothing.
- **The setup page feeds the card.** It already loads everything, so it refreshes the saved answer, and reopens a finished branch if a step came undone.
- **Errors are no longer swallowed.** If the check fails and nothing is saved, the card says "Couldn't check setup progress" with Try again. With saved progress it keeps showing that.
- **Managers see the card.** The endpoint is open to anyone who manages the branch (404 outside reach), and doesn't depend on staff-list access.
- **Rebased on main** (after #92 and #93).

| Requests made by the shell | Before this fix | After |
|---|---|---|
| Full page load, setup not finished | locations + categories + products + modifier groups + staff + devices | 1 × `/setup` |
| Full page load, setup finished | same 6 | 0 |
| Branch switch | same 6 | 1 × `/setup` (0 if finished) |
| Moving between pages | 0 | 0, or 1 × `/setup` after a save or leaving a step page |

| Check failed, nothing saved | Arabic | Setup page refreshed the card |
|---|---|---|
| <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/review-card-failed-en.png" width="240"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/review-card-failed-ar.png" width="240"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/review-card-7of8.png" width="240"> |

**Needs Nasser's eye:** the new endpoint is tenant-scoped (read-only, no migration). It uses `requireLocation` + `adminTx`, has a cross-tenant case in `cross-tenant-admin.ts`, and 6 tests in `admin-org.test.ts`.

**Deploy order:** API first. An admin build that reaches an API without the endpoint shows the "Couldn't check" card.

**Still conflicts with #91** in `routes/shell.tsx` (imports, and the close-the-drawer effect). The resolved result is on the fork as `admin-loading-animations-after-89`, tested with both features together.

## What changed

- **Sidebar = labelled rail + panel.** 14 links in 3 groups become 5 labelled sections on a green rail (Overview, Sales, Menu, People, Branch). The panel next to it lists the picked section's pages.
- **Regrouped by job:** Sales = Orders, Cash drawers, Reports. Menu = Menu, Options and extras, Prices & availability, Promotions. People = Guests, Loyalty, Staff. Branch = Floor plan, Branch settings.
- **Setup guide → setup card** at the foot of the panel: "Azaiba setup 7/8", a progress bar, and an ↑ arrow that opens every step (done ones crossed out). It hides once every step is done. Setup guide is still reachable from search and G then U.
- **Phones:** the drawer shows rail + panel. A rail tap switches the list without leaving the page.
- **Tablets** (new in #87) sits in the Branch section: Floor plan, Tablets, Branch settings.
- **Unchanged:** routes, permissions, the command palette, and every G-key shortcut.

## Works alongside the loading PR

The admin loading PR (lime loading line + Bite logo loader) also edits `apps/admin/app/routes/shell.tsx`. The two touch different parts of the file; applying one on top of the other has 2 small conflicts (imports, and the close-the-drawer effect). Both have been tested together (197 tests pass): a rail tap in the phone drawer keeps it open, picking a page closes it at once. Whichever merges second gets rebased.

## Before / after

| | Before | After |
|---|---|---|
| Desktop, English | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/before-en-desktop.png) | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/after-en-desktop.png) |
| Desktop, Arabic | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/before-ar-desktop.png) | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/after-ar-desktop.png) |
| Phone drawer, English | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/before-en-phone.png) | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/after-en-phone.png) |
| Phone drawer, Arabic | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/before-ar-phone.png) | ![](https://raw.githubusercontent.com/anasalghillani/bite/pr-assets-side-menu/side-menu/after-ar-phone.png) |

## Checks

- `apps/admin`: 165 tests pass. API: 281 tests pass against Postgres (6 new for the endpoint + the cross-tenant case). Typecheck (all 8 packages), Biome and the admin build are clean.
- 12 browser checks against the real API: request counts per page load, finished branch asks nothing, save refreshes the card, tick/undo, a step coming undone, failed and offline states in English and Arabic.
- Checked at 390, 768, 1024, 1366×768, 1280×600 and 1920 widths in English and Arabic.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01RhCTWgx1aqCc5DTMhqeRHq
