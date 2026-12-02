# PROJECT TITAN — the autonomous engineering loop (Ryan, 2026-12-01; "the LAST master prompt")

Ryan's standing instruction. Every session reads this; never ask him to repeat it. After this, TITAN writes the tasks.

## Objective
Work must keep executing between sessions without the founder pasting prompts. Every requirement and task lives in the
database; a scheduled loop dispatches the next task to an unattended coding worker (Claude Code), checks it with CI and
an independent verifier, records evidence, retries failures, and asks the founder only for production approval.

## The loop (as built, fusion-edg-core #122)
- Founder words (Master Control → TITAN, or chat) → Claude supervisor → `app.titan_tasks` (acceptance criteria, code area, dependencies).
- n8n "TITAN — Heartbeat" (j819BlxVF3LTTEyr) every 30 min → `/platform/titan/heartbeat`:
  - stop switch → budget guard (80%) → stale-run recovery → READY tasks;
  - one task per code area (areas waiting for approval stay locked), dependencies done, max_parallel.
- Each task → a GitHub issue labelled `titan-task` → `.github/workflows/titan.yml`:
  - Claude Code worker: read-only GitHub, no git credentials → patch;
  - a plain script pushes `titan/*` and opens the PR;
  - CI (typecheck + full suite on Postgres 16);
  - independent verifier (a separate Claude run) → `<!-- TITAN-RESULT … -->` comment.
- n8n reports the result to TITAN:
  - FAIL → retry with the error (max 3);
  - permanent error → BLOCKED (one founder action line);
  - PASS + green CI → a pending `production_deploy` in Master Control → Security.
- After founder approval: n8n merges exactly the approved commit (only if main is an ancestor). The Vercel release gate builds production only for approved trees.
- Daily digest 8:05 SGT by email + TITAN page: COMPLETED · EXECUTING · RECOVERED · BLOCKED · FOUNDER ACTION · NEXT.

## Rules (from Ryan's prompt)
- Minimum working loop first; APEX work flows through it first, then Website AI (HEPHAESTUS), then the rest of the workforce and AION.
- Reuse Supabase, n8n, GitHub, Vercel and the dashboard; no new platforms or paid services without approval.
- TITAN never:
  - merges to production without founder approval;
  - changes secrets or security roles;
  - grants itself permissions;
  - exceeds budgets;
  - disables branch protection;
  - approves its own security changes.
- No false completion: DONE only with verifier-approved evidence and the founder-approved merge.
- Founder interruptions only for: login or consent, credentials, new spending, production approval, security authority, real business decisions. Bundle them into one list.

## Queue order
A. APEX (`docs/titan/backlog.json` in fusion-edg-core): data service first, then screens, analytics, A/B, diagnosis truth, creative replacement, workforce names.
B. Website AI.
C. Workforce and AION per 21_Project_AION_Mandate.

## Acceptance (section 6)
13 proofs with real APEX work:
1. Command → tasks.
2. Tasks persisted.
3. Automatic dispatch.
4. PR with CI and preview.
5. Verifier PASS/FAIL.
6. A failure is detected.
7. A repair task is dispatched.
8. The repair passes.
9. State is preserved after the session ends.
10. The heartbeat resumes the work.
11. Approval is requested only for the production merge.
12. Other work continues while it waits.
13. The digest carries the evidence.
