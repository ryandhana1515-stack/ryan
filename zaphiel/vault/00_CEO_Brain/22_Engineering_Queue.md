# Engineering queue — Project AION (persistent; every session reads and updates this)

States: QUEUED · IN PROGRESS · DONE (evidence) · BLOCKED (on whom). Work top to bottom within each workstream,
APEX first. One line per item; evidence = file, job id, n8n execution id, provider id, PR, test name.

## Acceptance tests status
| # | Test | State | Evidence / blocker |
|---|---|---|---|
| 1 | AION delegates to a specialist | DONE (local UI + prod deploy) | fusion-edg-core#114; aion-scribe.test.ts; Playwright run 2026-11-29 |
| 2 | SCRIBE PDF from company knowledge | DONE locally; prod run BLOCKED (Ryan: FusionTech AI workspace) | PDF 1 page, cites S1/S3 |
| 3 | Editable 30-slide PPTX | DONE locally (real UI); release WAITING for Ryan's approval | fusion-edg-core#115; scribe-office.test.ts (python-pptx: 32 slides, all editable, 30 with notes); Playwright 2026-11-30 |
| 4 | XLSX with working formulas | DONE locally (real UI); release WAITING for Ryan | #115; LibreOffice recalculation: margins and totals correct; unsafe formulas refused |
| 5 | Upload by one employee → retrieval by another | QUEUED (needs file ingestion, P3) | |
| 6 | Two founders, shared projects, private chats | QUEUED (P2); prod BLOCKED (father's email) | |
| 7 | Restricted finance/HR blocked in UI/API/AI | PARTIAL | RLS on knowledge + files tested (aion-scribe isolation test); HR/finance UI+API tests exist (hr tests) |
| 8 | Customer isolation | DONE (tests) | aion-scribe 404 cross-org; tenancy tests |
| 9 | APEX real Meta data | DONE (prod) | apex_events 2026-11-30 16:17 meta.read: S$34.25, 8 conversations |
| 10 | APEX diagnosis | DONE (prod) | audit.full 30 d S$1,328.53 / 182 conversations; diagnose.auto 4 on target, 1 over |
| 11 | Real PAUSED campaign after approval | READY, WAITING for Ryan's words + code | Omneky preflight 2026-12-01 all 4 checks pass (incl. page_in_promote_pages); min daily budget SGD 6.49 (engagement) |
| 12 | Supported ad controls | BUILT (prod: pause/resume/budget/duplicate; #116 adds replace creative) | marketing-omneky.test.ts "APEX lab"; live use needs Ryan's code |
| 13 | Supported A/B test (Meta ad study) | LIVE (prod ed54e0b, #116) | Meta ad_studies SPLIT_TEST, 50/50 cells, code-bound, read back (test) |
| 14 | Marketing n8n executions | DONE (prod) | APEX workflows wzHChw7JrQy9Lrcw / NhthDWWJUfrv80UV / r6QQng5iDbDC1qjT / vdCBhDOgA31LOuG7 all successful since 2026-11-27 |
| 15 | John test enquiry + follow-up | QUEUED | |
| 16 | Website request → working preview | QUEUED (website.build needs GitHub+Vercel tokens for client sites) | |
| 17 | ATLAS real workflow | DONE (tests) / prod via crm.task_create | action-engine tests |
| 18 | ATHENA worksheet + answer key | QUEUED (on SCRIBE) | |
| 19 | TITAN finds/fixes/releases a defect | FIX DONE; release WAITING for Ryan | ai-team tests failed on Mondays ("Monday numbers" genuinely due); root cause found, tests fixed, in #115 |
| 20 | NEXUS review via supported AI | QUEUED (n8n AI gateway credits or existing keys; no new spend) | |
| 21 | New customer workspace, isolated | DONE (existing provisioning + Master Control) | provisioning tests |
| 22 | Deploy approval not bypassable | PARTIAL | release-check live + DB protections tested in prod; Vercel Ignored Build Step NOT pasted (Ryan) |
| 23 | Backup restore in isolation | DONE | 2026-11-28: 135 tables, 20,371 rows restored, counts equal |
| 24 | Multi-department project | QUEUED (P2 projects) | |
| 25 | Failed workflow retried/escalated | DONE (tests) | aion-scribe retry test; action-engine simulate_failure |

## Workstream queue
- A APEX (2026-12-01): #116 = fatigue, image/video review, replace creative, Meta split test, ad→sale funnel (CTWA referral), AION→APEX;
  RELEASED 2026-12-01 (ed54e0b, migration 063 applied). #117 daily fatigue+funnel job: request 3a8b5a40 PENDING Ryan. A1 campaign creator end to end with real PAUSED campaign (after Ryan's code) · A2 Meta ad study (formal A/B)
  · A3 lead→sale attribution from John/CRM · A4 creative production via Omneky with approval · A5 Autopilot live switch
  (OFF until Ryan).
- A status 2026-12-01 17:10 UTC: #120 RELEASED (run 4080 green, full-size analyses). #121 one-department wiring: request 60d2d001 PENDING Ryan → after approval: merge, verify, browser check on prod, then demonstrate the real cycle (paused copy as the test campaign → budget/pause on it → read back → learn after 3 days).
- (previous) A status 2026-12-01 16:10 UTC: #118 + #119 RELEASED (n8n 4073 fully green). #120 (real pictures, post-based ads, safer resume) request 267039c3 PENDING Ryan → after approval: merge, verify, re-queue the 6 analyses made on 64-px pictures, RE-ENABLE the n8n "Creative library" node (disabled while #120 waits). Blocked on Ryan: Meta Page access for video files (#10), Rules limits + target metric, paused test campaign, one creative code, ElevenLabs STT key, LIVE switch last.
- B TITAN/NEXUS: B1 daily Claude Code wake-up continuing this queue (REFUSED by the safety system when it could release unattended; DECISION for Ryan: a wake-up that only builds, tests and opens PRs, releases stay with him) · B2 TITAN
  platform inventory (all pages/buttons/routes → status table) · B3 NEXUS review step (second model) · B4 TITAN ops view
  in Master Control from real job/test records.
- C AION/Company Brain: C1 FusionTech AI workspace + Master Company Brain loaded (BLOCKED: Ryan creates it) · C2
  Personal Brain (AI name, style, memory view/edit/delete) · C3 projects (shared/private) · C4 COO/Employee Brain views.
- D SCRIBE: D1 PPTX (30 slides) · D2 XLSX (formulas) · D3 DOCX · D4 file ingestion (upload, extract, chunk, cite) ·
  D5 versions.
- E HEPHAESTUS: E1 website.build to a preview URL.  F JOHN: F1 test enquiry + follow-up.  G ATLAS: G1 natural-language
  module requests.  H ATHENA/HERMES/APOLLO/DAEDALUS on the same spine.  I onboarding flow.  J security finish (Ryan steps).

## Founder checklist (current)
See the latest report in chat; kept in `Open loops.md`.
