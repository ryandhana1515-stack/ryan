# APEX — 30 acceptance tests (persistent status; update with evidence every session)
States:
- **PROD** — verified in production with real data.
- **BUILT** — code and tests done; release pending Ryan (now #120).
- **SIM** — tested on simulated provider responses only.
- **BLOCKED** — waiting on someone; that person is named.

| # | Test | State | Evidence / blocker |
|---|---|---|---|
| 1 | Brow campaigns retrieved | PROD | n8n 4056 meta.read; audit.full every 3 h |
| 2 | All ads retrieved | PROD | n8n 4071/4073: 40 Brow ads incl. paused/archived, 38 creatives, paginated + deduplicated |
| 3 | Existing videos without upload | BLOCKED (Ryan: Meta Page access) | n8n 4073: Meta refuses the file `(#10) Application does not have permission` — the system user has no Facebook Page and no pages_read_engagement; labelled thumbnails-only |
| 4 | Existing images | BUILT (#120 pending Ryan) | first 4 prod analyses used Meta's 64-px thumbnail → invalid; #120 reads the full-size library image |
| 5 | Period comparisons | PROD | audit today/yesterday/3/7/14/30 d; custom range via get_meta_insights |
| 6 | Diagnosis on real data + target | PROD | diagnose.auto 2026-12-01: 4 on target, 1 over (S$10) |
| 7 | Ad ranking | PROD verdicts (n8n 4073) + BUILT class ranking (Ad Library) | New Engagement 6.34 best; Video 11 9.45; Video 6 25.42 / 0 conv |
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
| 24 | Every n8n workflow has a successful run | PROD | 4073 (2026-12-01 15:54) all nodes green incl. cycle + creative library; watchdog/report/research green. Library node held until #120 |
| 25 | Scheduled diagnosis | PROD | every 3 h since 2026-11-27 |
| 26 | Daily CEO report | PROD | NhthDWWJUfrv80UV |
| 27 | Decisions reviewed (learn) | BUILT (tests) | |
| 28 | AION commands APEX | PROD code (#116); not yet run by Ryan in the UI | |
| 29 | Tenant isolation | PROD RLS + tests | |
| 30 | Live autopilot after owner activation | BLOCKED (Ryan: LIVE switch after #118) | |


## 2026-12-01 16:10 UTC evidence
- #119 (Meta read sharing) live: merged 079412d, tree = approved 4d0e027, release-check 200. Run 4073 had no rate limit.
- APEX cycle first success (4073): assisted mode, 2 campaigns / 3 ads monitored, 1 recommendation (resume at 9.98 vs 10 — rule fixed in #120), 0 executed.
- Post-based ads (Brow's main 'New Engagement Ad') were skipped by the library — fixed in #120.
