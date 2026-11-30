<!-- claude-projects-attribution: {"github_login":"anasalghillani"} -->
_Requested by **Anas** · [project thread](https://claude.ai/code/project/chan_01FDwwwqA7K6wTS12m5wHC7C?thread=cmsg_01FDwwwqA7K6wTS12m5wHC7CJXyZopVcjrfyfmXHBDJXha)_

## What changed
- **Lime line:** a thin lime line runs along the top when a page or save takes longer than 0.3 s. In Arabic it grows from the right.
- **Bite logo loader:** a page that takes longer than 1.5 s shows the Bite logo being eaten bite by bite in the content area. The sidebar stays usable. Arabic uses the بايت lettering.
- **Speed-critical pages:** Orders and Cash drawers only ever get the lime line, never the logo.
- **Very slow loads:** after 8 s the loader says the connection may be slow and offers Try again.
- **First open:** the boot screen shows the Bite logo instead of plain "Loading…", in the right language.
- **Reduced motion:** people who turn off animations get a gentle fade instead.
- **Untouched:** live order refresh stays silent, and saves never show the logo.

## Before / after
| | Before | After |
|---|---|---|
| First open | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/before-1-first-open.png" width="420"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/after-1-first-open.png" width="420"> |
| Slow page (Reports) | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/before-2-slow-page.png" width="420"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/after-2-slow-page.png" width="420"> |
| Orders (speed-critical) | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/before-3-orders.png" width="420"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/after-3-orders.png" width="420"> |
| Very slow (8 s+) | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/before-4-very-slow.png" width="420"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/after-4-very-slow.png" width="420"> |
| Arabic slow page | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/before-5-arabic-slow-page.png" width="420"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/pr-assets/loading/after-5-arabic-slow-page.png" width="420"> |

## Testing
- Unit tests, typecheck, lint and build all pass
- 48 browser journey checks against the real API with a slowed network: English and Arabic, desktop/tablet/phone, dark mode, reduced motion, platform console, Orders and Drawers, saves, Retry, branch switch

## Notes for review
- First-load `index.html` grows by about 17 KB gzipped (the prerendered boot loader in both scripts).
- **Rebased on main (30 Nov)**, after #92 and #93. No code changes; 186 admin tests, typecheck, Biome and build pass, and the slow-network browser checks were re-run.
- **On hold until #89 settles**, as agreed in review. It still conflicts with #89 in `apps/admin/app/routes/shell.tsx` (imports, and the close-the-drawer effect). The resolved result is ready on the fork as `admin-loading-animations-after-89` (197 tests pass, both features checked together), so the rebase after #89 lands is one push.
- Adds a `./brand` export to `@bite/ui` (the logo paths).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01RhCTWiuqf7a7GZFUQnY5mb

