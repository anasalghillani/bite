<!-- claude-projects-attribution: {"github_login":"anasalghillani"} -->
_Requested by **Anas** · [project thread](https://claude.ai/code/project/chan_01FDwwwqA7K6wTS12m5wHC7C?thread=cmsg_01FDwwwqA7K6wTS12m5wHC7CT9jdAdc1c528XyeaL83tP3)_

## What changed

Rebuilt on main after #87, keeping only the change-PIN part, as asked in review.

- **Change PIN has its own dialog.** A person's page shows "PIN is set" (or "No PIN yet") and a Change PIN button. The PIN is picked in a dialog with its own Cancel and Save PIN, starting from a generated PIN.
- **The page button reads "Save details"**, so it never looks like it saves the PIN.
- **One PIN slip, not two.** After saving, the PIN is shown once on the same hand-over "Add a person" (#87) ends on. The digits block is now one shared component, `PinHandover`, used by both.
- **Same PIN box as #87.** The dialog reuses the `ap-pin` input, the "Another PIN" button and its hint.
- **Nothing kept.** The PIN is cleared from the page when the hand-over closes.

## Dropped since the first version

- The "add floor staff → PIN dialog → slip" path in `staff-member.tsx`. It was unreachable once #87 served `/staff/new` from `staff-new.tsx`.
- The tests that only exercised that dead path.
- The separate till-slip styling and the Hide PIN button.
- All `styles.css` changes, so the conflict with #90 is gone. The few new rules sit beside the hand-over rules in `kit.css`.

## Before / after

| | Before | After |
|---|---|---|
| Person's page | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/before-edit.png" width="420"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/after-edit.png" width="420"> |
| Person's page, Arabic | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/before-edit-ar.png" width="420"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/after-edit-ar.png" width="420"> |

## New in this PR

| Pick a PIN | PIN saved (same hand-over as Add a person) | Add a person, for comparison |
|---|---|---|
| <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/after-change-dialog.png" width="280"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/after-handover.png" width="280"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/add-person-handover.png" width="280"> |

| Arabic dialog | Arabic hand-over | Phone |
|---|---|---|
| <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/after-change-dialog-ar.png" width="280"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/after-handover-ar.png" width="280"> | <img src="https://raw.githubusercontent.com/anasalghillani/bite/admin-staff-pin-dialog/docs/pr/staff-pin/phone-handover.png" width="160"> |

## Checks

- `apps/admin`: 158 tests pass. The 4 new ones cover the `resetPin` action on an existing person: good PIN, first PIN, weak and malformed PINs kept out without a server call, and a refused save.
- Typecheck (all 8 packages), Biome and the admin build are clean.
- 23 browser checks against the real API: Cancel and Escape never save, the PIN really changes in the database, Enter saves, a refused save shows in the dialog, "Save details" leaves the PIN alone, `/staff/new` is still #87's page with the same hand-over, Arabic, phone.
- No API, contract or migration changes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01RhCTWmJu3wF1vcRDcbteYk
