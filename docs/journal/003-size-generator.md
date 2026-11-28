# Journal — 003-size-generator

Append-only. Commands, outcomes, decisions and evidence for this feature.

## 2026-11-19 — interview (rounds 1–2)

Context at start: fresh session after `/clear`.

Owner answers (round 1 Q1–Q7, round 2 Q8):

| Q | Topic | Decision |
| --- | --- | --- |
| Q1 | Pairs the standard (P1) | Yes; no "berechnet"/"gestrickt" distinction in the app, history stays in research 002 |
| Q2 | Size list | Pairs only, with stitch count; the five old sizes are removed ("we rather iterate on experiments with the new sizes") |
| Q3 | Knittable now | Research 002 == acceptance |
| Q4 | 47/48, 49/50 | Hidden; computable later |
| Q5 | Count "Maschen reduzieren" | Yes, with the 2-stitch note; "no pair in progress support needed" (read back as: saved pairs keep working, no conversion) |
| Q6 | Adjust counts | No, not in this feature (M3) |
| Q7 | Timing | One round; 27/28 not started; change waits on the PR until she tried it |
| Q8 | Amend P1, P3 | Yes, as worded → constitution 2.0.0, ADR 0007 |

## 2026-11-19 — planning

- `/speckit-constitution` (project amendments only): P1 and P3 redefined,
  version 1.0.0 → 2.0.0 (MAJOR: principle redefinition); ADR 0007.
- `/speckit-specify` → spec.md (US1–US3, FR-001–FR-013, SC-001–SC-005);
  checklist passed in one pass. Clarify: skipped, interview settled all points.
- `/speckit-plan` → plan.md (Light; design decisions 1–10 serve as data model),
  quickstart.md. Constitution check: all pass.
- `/speckit-tasks` → T001–T013 (one C3 GATE).
- Analyze (manual coverage pass): FR-001→T005/T006, FR-002→T006,
  FR-003/004→T002/T003, FR-005→T002–T004, FR-006→T006, FR-007/008→T008/T009,
  FR-009→T006/T010, FR-010→T001/T010, FR-011→T001/T004/T005, FR-012→T006,
  FR-013→T006/T008/T012; SC-001/002→T003/T007, SC-003→T007, SC-004→T010,
  SC-005→T013. No gaps. Note: T001's fixture can only be written after
  T004/T008 produce the new shape (recorded in tasks.md order).

## 2026-11-20 — plan review by the owner (technical experience)

- Override 1: "Maschen reduzieren" shows Reihen, not Runden ("3 Reihen · bis 56
  Maschen (wie Anschlag)", "Letzte Reihe: nur 2 Maschen abnehmen"), button
  "Reihe fertig". Folded into spec Clarifications, FR-007/008, plan, tasks,
  quickstart. Spec fix: the note applies to 15/16 and 21/22 … 27/28 (17/18
  and 19/20 have middle 8).
- Choice 2 (inline plan on "Neue Socke"): yes.
- Open, non-blocking: does "always Reihen" also change the tip header
  ("Bandspitze · Runde 1 von 3")? Kept as is until the owner says otherwise.
- Owner: "Yes toe wording is fine" → tip keeps "Runden" headers.

## 2026-11-20 — implementation (T001–T011)

- T002/T003: `size-pairs.ts` ports `pairs.mjs` (fits computed at load from
  the same `KNITTED` data). Golden `fixtures/size-pairs-v1.json` generated with
  `node specs/002-sizing-research/pairs.mjs --pair <p>` for all 18 pairs, then
  frozen; `size-pairs.test.ts` checks it field by field, the 16 Tabelle 1 rows
  transcribed by hand, her knitted sizes (`size-18/37-38/50-51.json` counts),
  P3 (25/26 and 27/28 share construction), 47/48 = 66 and 49/50 = 71 foot rows
  not offered, and rejects non-pairs. All passed on the first run.
- T004: `materializePlan(pattern, pair)`, `SteppedPlan.construction`;
  `ActualSizeConfig`/`ACTUAL_SIZES` removed from the runtime; size JSONs and
  `SIZE_CHART` stay as reference data. New sessions: `chartSizeLabel ""`,
  `sizeModel "pairs-v1"`, `castOnTotal`; schema adds both as optional.
- T005: API `/preview/plan/:lo/:hi` and `POST /api/sessions {pair}` (zod
  regex + offered pairs only; 404 otherwise); auth guard unchanged (401 test).
  Limit: D1 does not persist `sizeModel`/`castOnTotal` yet (API not deployed;
  M3 work).
- T001/T010 data safety: key unchanged; old fixtures untouched (`git diff`
  shows no change under `storage-fixtures/` except the new file). New frozen
  fixture `sessions-v1-pairs.json` generated 2026-11-20 from the new code
  (vitest run from the scratchpad: 27/28, sock 1, reduce 1 of 3).
  `storage.test.ts`: old fixture's reduce stays `once`; pairs fixture loads
  with no notice; both shapes load together. US3 scenario 2 ("Fertig" on a
  saved single-tap reduce) is covered by the unit test of the stored unit plus
  the unchanged `once` → "Fertig" rule; no stored fixture is parked on that
  step, so no Playwright check of the button text.
- T006–T009: "Neue Socke" select "Größe" (16 pairs, "27/28 · 56 Maschen"),
  inline plan (`PlanList`), home "Pläne prüfen (G1)" and the preview view
  removed; `sizeTitle` for header/list; reduce line "3 Reihen · bis 56
  Maschen (wie Anschlag)" + note; new `e2e/size-pairs.spec.ts` (4 tests ×
  desktop/phone).
- T011: AGENTS cheat-sheet, `groessenmodell.md` banner, `gestrickte-groessen.md`
  note.
- `pnpm verify` (2026-11-20): exit 0 — lint, typecheck, dep:cruise (no
  violations, 64 modules), shared 109, web 22, api 11 tests, Playwright 28
  passed (desktop + Pixel 7). One earlier run failed on Biome formatting only;
  fixed with `biome check --write`.

## 2026-11-20 — GATE T013, round 4 (C3)

- Dev server `pnpm --filter @socky/web dev --host 127.0.0.1 --port 5173
  --strictPort`; `curl http://127.0.0.1:5173/` → 200 (this computer only).
- Reviewer (fresh context): no blockers. Verified the golden fixture against
  fresh `pairs.mjs` output (18 pairs, 0 mismatches); old fixtures byte-identical
  to `main`; seeded an old 40/41 pair parked at "Maschen reduzieren" in the
  browser: "Reduzieren auf 68 Maschen (wie Anschlag)", "Fertig", 0 / 1, one tap
  to Fuß, no fields added on save (covers US3 scenario 2 in a browser). Reran
  `pnpm test`, lint, typecheck, dep:cruise: green.
- Should-fix, fixed: (1) the 2-stitch note also applies to 29/30 and 31/32
  (60 M, 10-10-10): spec US2 scenario 3 corrected; the earlier journal line
  "15/16 and 21/22 … 27/28" is wrong, correct is "15/16 and 21/22 … 31/32";
  `materialize.test.ts` gains 29/30, 31/32, 33/34 rows (shared 112 tests
  pass). (2) T012 ticked: reviewer's Pixel 7 screenshots show select, plan
  and the wrapped reduce line fit; German wording unchanged from the rules.
  (3) STATUS updated.
- Nits: report step 1 now lists "3 nach dem Zusammenstricken"; "her choice
  39/40 = 50" worded apart from knitted pairs; T005 text aligned (404 for a
  pair not offered); Bündchen "33 Reihen" (plan) vs "33 rechte Reihen"
  (knitting screen) is pre-existing, listed as a known limit, not changed
  without her say; select defaults to 15/16 as planned.
- Screenshots: `specs/003-size-generator/review/round-4/{1,2,3}-{desktop,mobile}.png`.
- Context at end of this session part: about 200k tokens.

## 2026-11-20 — acceptance and publish

- Round 4 feedback (r28 accept, r29 first check on the deployed version)
  recorded in `feedback/round-4.md` (commit 5f2d241). T013 ticked; spec status
  Accepted with SC-005 (her P2 check) open until she starts 27/28 live.
- Retro entry written (`docs/retro.md`), not sent.

## 2026-11-28 — round 5 (her 27/28 on the live app)

- Branch `003-size-generator-c2` checked out from `origin`. Context at start:
  small (fresh session).
- Feedback round 5 recorded before triage (`feedback/round-5.md`, commit
  cb4ac27): r30 length ~16.5 cm heel to tip vs. modelled sole 16.2 cm (84
  rounds / 5.2), within ±2 foot rows → as expected, fit on the foot open;
  r31 Maschen reduzieren = middle / 2 half-round Reihen of 2 decreases.
  Owner answers "Both yes": foot counts stay; saved pairs keep their step.
- Triage: r30 → question, answered (no change); r31 → change: spec
  Clarifications "Session 2026-11-28", US2, FR-003, FR-007, FR-008, SC-001;
  tasks T014–T017. Analyze (by hand): every new task cites FR/SC IDs; no
  coverage gap; the golden fixture's `gusset` field stays the length in
  rounds (frozen, P1), so the app count and the foot model are split in
  `size-pairs.ts` (`reduceRowsFor` vs `reduceLengthRoundsFor`).
- Implementation commit 7c5d0a5. Storage and golden fixtures untouched
  (`git diff --quiet` on both folders).
- `pnpm verify` (orb, Node 26.13.1, pnpm 9.15.9): lint, typecheck,
  dep:cruise green; shared 112, web 22, api 11 unit tests; Playwright 28
  passed (first run failed only because the orb lacked the Chromium headless
  shell; installed with `playwright install chromium`).
- Server: `amp orb service start socky-web` (Vite dev), loopback 200; portal
  https://t-03hbdco8bpj213keddnp8ireb-p23839.onamp.dev/ needs Amp sign-in.
- Reviewer (fresh context): no blockers, no should-fix. Walk-through on
  Desktop Chrome and Pixel 7 from a fresh context, tapping only: 27/28 plan
  "5 Reihen · bis 56 Maschen (wie Anschlag)", no note; reduce step reached
  after 76 taps at 0 / 5, stored `targetCount: 5`, no note key; exactly 5
  taps to Fuß. Nits fixed: report step 3 tap count (77 to 1 / 5); US2
  heading and scenario 1 "rounds" → "Reihen"; STATUS updated.
- Screenshots: `specs/003-size-generator/review/round-5/{1,2,3}-{desktop,mobile}.png`.

## 2026-11-28 — round 5 accepted and publish

- Preview server and portal proxy had stopped (orb pause, clean log); restarted
  with `amp orb service restart socky-web`, portal 200 with Socky page.
- Round 6 feedback (r32 accept) recorded in `feedback/round-6.md` (commit
  91a109e). T017 ticked; spec status accepted; retro entry written, not sent.
- Publish: `pnpm ship --mode expert-review` (new PR from `003-size-generator-c2`).
