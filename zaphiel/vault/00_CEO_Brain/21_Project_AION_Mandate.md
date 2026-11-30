# Project AION — permanent implementation mandate (Ryan, 2026-11-29 and 2026-11-30)

This note is the standing source of objectives for every Zaphiel / Claude Code session. Ryan gave it in full on
2026-11-29 ("ONE MASTER BUILD PROMPT") and 2026-11-30 ("FINAL SUPER MASTER IMPLEMENTATION & AUTONOMOUS EXECUTION
MANDATE"). It supersedes conflicting earlier prompts and keeps all working functionality, security, knowledge and
customer operations. Do not ask Ryan to repeat it. Work the queue in `22_Engineering_Queue.md`.

## Brand
FusionTech AI · platform FUSION AI · universal intelligence AION (replaces NOVA's visible identity; keep routes/ids).
Motto: Imagine Anything. Build Everything. FUSION = Freedom, Unity, Success, Innovation, Opportunity, Next Evolution.
Ambition (not a promise): a globally scalable AI operating system, valuation potential above US$100M.

## What it is
One universal AI operating system for any person or organisation (CEOs, corporates, employees, teachers, schools,
students, restaurants, retail, property, insurance, healthcare, architects, e-commerce, agencies, developers,
creators, individuals). People describe outcomes in plain language; AION picks agents and tools and delivers real
work (files, websites, campaigns, workflows), never only explanations. Every org: one isolated Company Brain with CEO,
COO and Employee Brains on the same knowledge and task queue. Every user: a Personal AI Brain (name, personality,
voice, language, memory, preferences, role, objectives; memory viewable, editable, deletable). Two founders (Ryan and
his father/co-founder): separate logins, AI identities, private chats; shared company knowledge and projects.

## Rules of work (non-negotiable)
- Build the spine first and plug features into it: identity/tenants/permissions, capability registry, durable jobs +
  worker, knowledge engine, AION orchestrator, evidence/observability. No feature gets a private engine.
- Finish vertically; Definition of Done = requested in the real UI → AION understood → specialist ran the real tool →
  genuine provider/backend result → user received it → permissions and failure handling verified → evidence recorded
  → verified in its intended deployment. Buttons, mockups, unit tests or PRs alone are not done.
- Never stop on a blocker: record it in the founder checklist and continue other work. No fake data, connections,
  progress or background work. No new subscriptions, paid credits, live ad spend, publishing, customer messaging,
  WhatsApp migration or production release without founder approval. Founder protection and backups never weakened.
- Report only: Working and verified (with evidence) · Currently executing · Genuine blockers · Founder actions (one
  grouped checklist, exact clicks). Keep engineering detail in the tracker.

## Workforce (one registry; old names map here)
AION (orchestrator; CEO/COO/Employee Brains) · TITAN (AI CTO: code, bugs, tests, n8n, security, releases; works with the
human Technical Director) · NEXUS (under TITAN: turns objectives into engineering tasks, independent reviews via
supported models — Claude for engineering, OpenAI/Grok via existing credentials only; bounded loops, no unapproved
spend) · APEX (marketing — IMMEDIATE COMMERCIAL PRIORITY) · JOHN (sales on WhatsApp/Respond.io-optional/Messenger/IG/
email/web) · HEPHAESTUS (websites/apps, ex Website Intelligence + Creator) · ATLAS (CRM/ERP/HR/finance/inventory/
documents/EDG planning; incl. ex SAGE) · SCRIBE (PDF, editable PPTX 20–40+ slides, DOCX, XLSX with formulas, CSV) ·
HERMES (research with real sources) · ATHENA (education: worksheets, exams, answer keys, rubrics, tutoring; official
curriculum vs AI suggestion kept apart; student privacy) · APOLLO (creative: Omneky, Higgsfield, Kling, HeyGen,
ElevenLabs; paid generation needs approval) · DAEDALUS (architecture/design concepts; conceptual vs certified).

## APEX (complete end to end, Brow Revolution pilot)
Verify read/write capability of every integration (Meta API, Omneky, Metricool, n8n, TikTok/Google/YouTube where
available, WhatsApp attribution). Metrics: spend, impressions, reach, frequency, CTR, CPC, CPM, CPL, CPA, WhatsApp
conversations ≠ leads ≠ qualified ≠ bookings ≠ sales, revenue, ROAS, fatigue. One APEX diagnosis engine for every
button: today/yesterday/3/7/14/30 days/custom, saved targets, what/why/evidence/action. Conversational campaign creator
(objective, names, ad set, audience, placements, budget, creative, copy, CTA, tracking, preview → edit/regenerate/
approve → real provider IDs). Execution: create/duplicate/ad set/ad/creative upload/pause/resume/budget/creative
replacement/targeting/publish/status sync; real PAUSED test campaign for approval. Creative intelligence via real
providers. Formal A/B tests where the platform supports them (distinct from comparisons; confidence before winners).
Controlled Autopilot (limits, minimum data, max change, cooldown, dedupe, emergency stop, logs) — live spend stays OFF
until Ryan approves. n8n: sync, diagnosis, optimisation, CEO report, research, safety, creative, campaign creation,
lead attribution, sales feedback, alerts. Ads → enquiry → qualified → appointment → sale → revenue, learning from sales.

## Acceptance tests (must be proven by execution, evidence kept)
1 AION delegates · 2 SCRIBE PDF from company knowledge · 3 editable 30-slide PPTX · 4 XLSX with working formulas ·
5 upload by one employee, retrieval by another · 6 two founders share projects, private chats stay private ·
7 restricted finance/HR blocked (UI, API, AI retrieval) · 8 customer isolation · 9 APEX real Meta data · 10 accurate
diagnosis · 11 real PAUSED campaign after approval · 12 supported ad controls · 13 supported A/B test · 14 marketing n8n
executions · 15 John test enquiry + follow-up · 16 website request → working preview · 17 ATLAS real workflow ·
18 ATHENA printable materials + answer keys · 19 TITAN finds, fixes, tests, releases a real defect · 20 NEXUS review via a
supported AI · 21 new customer workspace, isolated, configurable departments · 22 deployment approval not bypassable ·
23 backup restore in isolation · 24 multi-department project consolidated · 25 failed workflow retried/escalated.

## Execution system
- Requirements: this note. Queue, evidence and blockers: `22_Engineering_Queue.md`. Security: `20_Technical_Director_Access.md`.
- Worker reality: the platform's job worker (Supabase pg_cron → /cron/tick every minute) runs product jobs. Engineering
  work runs in Claude Code sessions (real repo, tests, PRs). A scheduled Claude Code wake-up continues the queue daily;
  nothing else claims to be "background engineering".
