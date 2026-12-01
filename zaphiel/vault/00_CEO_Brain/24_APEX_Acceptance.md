# APEX — 30 acceptance tests (persistent status; update with evidence every session)
States:
- **PROD** — verified in production with real data.
- **BUILT** — code and tests done; release #118 pending Ryan.
- **SIM** — tested on simulated provider responses only.
- **BLOCKED** — waiting on someone; that person is named.

| # | Test | State | Evidence / blocker |
|---|---|---|---|
| 1 | Brow campaigns retrieved | PROD | n8n 4056 meta.read; audit.full every 3 h |
| 2 | All ads retrieved | PROD for ads with spend; BUILT for every ad incl. paused/archived (creative library) | #118 apex-creatives, paginated |
| 3 | Existing videos without upload | BUILT (SIM Meta, real video file) | ffmpeg frames + scene change; real access depends on Meta `source` permission |
| 4 | Existing images | BUILT (SIM) | image intelligence |
| 5 | Period comparisons | PROD | audit today/yesterday/3/7/14/30 d; custom range via get_meta_insights |
| 6 | Diagnosis on real data + target | PROD | diagnose.auto 2026-12-01: 4 on target, 1 over (S$10) |
| 7 | Ad ranking | BUILT (SIM) | rank_ads, Ad Library panel |
| 8 | Video content: audio, subtitles, hooks, CTA | BUILT (SIM Meta, real video) | transcript needs ElevenLabs Speech-to-Text key (Ryan) |
| 9 | Timestamped recommendations | BUILT (SIM) | improvements[].at_s |
| 10 | Fatigue on sufficient evidence | PROD (tool #116) + BUILT (cycle) | 3 vs 14 d, 2 signals |
| 11 | Real creative generated | BLOCKED (Ryan: one approval code; Omneky 2,952 credits) | |
| 12 | Campaign plan from plain words | PROD | plan_campaign |
| 13 | Real PAUSED Meta campaign | BLOCKED (Ryan: plan code + create code) | Omneky preflight passes |
| 14–18 | Duplicate / pause / resume / budget / replace on a real test object | BUILT; real run BLOCKED until #13 exists | engine with Meta read-back |
| 19 | Genuine A/B (Meta ad study) | BUILT (#116 prod code) — real run needs 2 running campaigns + code | |
| 20 | Approval workflow | PROD (codes); BUILT approval mode | |
| 21 | Autopilot limits | BUILT (SIM) | daily, monthly, campaign, %, cooldown, run limit, protected |
| 22 | Emergency stop | PROD + tests | |
| 23 | Duplicate-execution prevention | BUILT (tests) | |
| 24 | Every n8n workflow has a successful run | PROD for sync/diagnose/optimise/watchdog/report/research; cycle + creatives nodes after #118 | 4056, 4057 |
| 25 | Scheduled diagnosis | PROD | every 3 h since 2026-11-27 |
| 26 | Daily CEO report | PROD | NhthDWWJUfrv80UV |
| 27 | Decisions reviewed (learn) | BUILT (tests) | |
| 28 | AION commands APEX | PROD code (#116); not yet run by Ryan in the UI | |
| 29 | Tenant isolation | PROD RLS + tests | |
| 30 | Live autopilot after owner activation | BLOCKED (Ryan: LIVE switch after #118) | |
