# PROJECT APEX — Final Super Master Mandate (Ryan, 2026-12-01; supersedes conflicting earlier APEX prompts)

Ryan's standing instruction. Every session reads this before touching marketing; never ask him to repeat it.

## Objective
APEX is an Autonomous AI Marketing Director that does a marketing department's daily work. It is not a dashboard and not an advice chatbot. Its permanent cycle is:

**MONITOR → ANALYSE → DIAGNOSE → DECIDE → CREATE → EXECUTE → VERIFY → LEARN → REPORT.**

Every recommendation connects to a real execution function. Every execution is verified. Every recoverable failure is repaired and retested. Every verified result feeds the company's marketing intelligence.

## Scope now
- APEX only. Deferred: Respond.io, John, CRM expansion, sales attribution, accounting, HR, website, education, PPT, Excel, PDF, unrelated agents, dashboard redesigns.
- Pilot company: Brow Revolution. The architecture stays reusable per tenant.

## Hard requirements (summary of sections 3–35)
- **Inspect first.** Reuse what works; never build duplicate engines or workflows. Classify each capability: prod / not deployed / local only / simulated / blocked / missing. Then fix it; never stop at an audit.
- **Workforce under APEX:** Data Intelligence, Diagnosis, Creative Intelligence, Campaign Operations, A/B Testing, Research, Autonomous Optimisation, Reporting. The founder talks only to APEX (or AION).
- **Integrations:**
  - Meta first; Omneky (creative + intelligence); Metricool (social analytics, scheduling); n8n (orchestration).
  - TikTok, Google and YouTube later; never let them block Meta.
  - Native ad APIs for write operations.
- **Automatic retrieval of every Brow campaign, ad set and ad**, with creative IDs, video and image IDs, texts, CTA, targeting, budgets and stats. Pagination, incremental sync, deduplication, rate limits, token-expiry detection, persistent provider IDs. No manual uploads.
- **Non-negotiable: automatic retrieval of existing ad videos and images** via Meta. Deduplicate; analyse each once and cache. If the original video is not accessible, find out the exact restriction and label the result "thumbnails/stats only". Never claim a full video analysis without the video.
- **One diagnosis engine for every screen and workflow:**
  - periods: today, yesterday, 3, 7, 14, 30 days and custom;
  - weighted metrics; incomplete-day caution;
  - each finding states: what, which ad, which metric, how much, evidence, possible cause, data sufficiency, action, executed?, verified result;
  - conversations ≠ leads ≠ sales; never invent revenue or ROAS.
- **Targets:**
  - per company, campaign and objective;
  - covers cost per conversation, CPL, CPA, ROAS, daily and monthly budget, max change, minimum data, creative credits, allowed actions;
  - Brow's S$10 metric must be confirmed — never apply the wrong metric silently.
- **Ad ranking:**
  - classes: winning / scaling candidate / stable / monitor / underperforming / fatigue / replacement required / insufficient data;
  - shown with name, preview, stats and action;
  - answers "which video is best / wasting money / pause / duplicate / why CPL rising / what to make next".
- **Full video intelligence:**
  - adaptive frames, scene detection, audio and transcription, subtitles and on-screen text;
  - covers the hook at 0–3 s and 0–5 s, scene by scene, timestamped observations, strengths and weaknesses, retention, improvements, replacement strategy;
  - correlation ≠ causation;
  - analyse once, reuse; new creatives are analysed automatically.
- **Image intelligence, and fatigue from multiple signals** (never frequency alone), followed by replacement → test → verify → monitor.
- **Omneky generation:**
  - briefs built from winners, the Brand Kit, approved offers and research;
  - every generation tracked (provider, credits, asset, version, campaign);
  - a limited founder-approved test first;
  - no unauthorised credits.
- **Brand intelligence:** from the Company Brain or Brand Kit, per tenant. No invented prices, claims or testimonials.
- **Conversational campaign creator:**
  - covers objective, names, audience, placements, budget, schedule, creative, texts, CTA, destination, tracking, preview;
  - edit / regenerate / approve / create paused / launch;
  - executed by deterministic backend functions that return real IDs.
- **Real execution through native APIs:**
  - create campaign / ad set / ad, upload, duplicate, pause, resume, budget up or down, replace creative, targeting changes, status;
  - each runs validate → permissions → policy → limits → current state → execute → read back → verify → record → report.
- **Genuine A/B tests:**
  - Meta experiments with hypothesis, control, variation, metric, budget, duration, minimum data and stopping rules;
  - no winner on thin data;
  - findings go to the Company Brain;
  - never fake experiment IDs or confidence.
- **Decision engine:** deterministic policy validation. No pause on one bad day. Each decision carries ID, data, target, evidence, sufficiency, risk, approval and status.
- **Three modes:**
  - Manual (instruction → act + verify);
  - Approval (APEX prepares → founder approves → execute + verify);
  - Autopilot (within the approved policy; escalates exceptions).
  - The active mode is always visible. Not permanently practice-only after verification + founder activation.
- **Autopilot safety:**
  - owner-only activation;
  - daily and monthly limits; max campaign budget; max increase and decrease; max actions per run;
  - minimum data and age; cooldowns; creative credit limit; approved categories; **protected campaigns**;
  - duplicate prevention; stale-data and failure handling; emergency stop; logs; escalation;
  - the AI can never change its own limits;
  - the emergency stop does not pause live ads by itself (a separate pause does).
- **n8n:** logical workflows A–N (sync, diagnosis, creative intelligence, fatigue, decision, approval, autopilot, generation, A/B, campaign creation, research, learning, CEO report, watchdog). Consolidate; each needs a trigger, credentials, error handling, bounded retries, dedupe, records and real test runs. A 3-hour schedule plus a daily report.
- **Learning:**
  - before / action / reason / approval / timestamp / provider response / after / verdict;
  - the review window is evidence-based and configurable;
  - no assumed causation;
  - findings go to the Company Brain;
  - never retrain models on company data.
- **Research:** public sources with references; never invent competitor budgets or ROAS.
- **Metricool:** verify brands and accounts; analytics and scheduling only; no add-on purchases.
- **AION** delegates any marketing request to APEX and returns real results through the deployed UI.
- **CEO dashboard:**
  - existing design, real data only, "unavailable" instead of invented figures;
  - every button real: keep, pause, resume, duplicate, budget up / down, generate replacement, create campaign, A/B test, ask APEX, approve / reject, emergency stop.
- **Daily CEO report** in simple English.
- **Roles:** TITAN builds and tests; NEXUS reviews where available (never a blocker).
- **Testing:** browser and integration tests; repair and retest; unit tests ≠ production.
- **Real Meta verification:**
  - a dedicated paused test campaign; duplicate, budget, replace and pause tested on it;
  - resume only under a separate safe procedure;
  - no uncontrolled tests on live campaigns.
- **30 acceptance tests** (section 35 of Ryan's message, 2026-12-01). Never mark one passed without evidence.

## Security and communication
- **Founder protection** stays intact. No self-approval and no self-raised limits. No automatic production release, ad spend or uncontrolled API use.
- **Reports** have only four sections: WORKING AND VERIFIED / CURRENTLY EXECUTING / GENUINE BLOCKERS / FOUNDER ACTIONS REQUIRED.
- **Founder actions** go in one short checklist: exact site, menu, button and why.

## Persistent queue
The APEX task queue lives in `22_Engineering_Queue.md`, workstream A. Resume from it every session.
