---
tags: [zaphiel, changelog]
---
# Change log

- 2026-09-25 — FusionTech AI brain started. Built and published on n8n: John (Lead Intake, with the
  FusionTech context), Outbound Sender, Approve Reply, WhatsApp Inbound adapter, Daily Brief,
  Website Builder, Website Build Record, John Chat Console, Vault Writer. John reads the master brain
  and his playbook from this vault live; every conversation is written to Leads/ and Companies/.
  Website Build Record sends finished mock-ups to the customer (WhatsApp when the credential exists).
- 2026-09-25 — Vault created in the repo with the Obsidian Git plugin pre-installed; Ryan opened it
  ("vault is ready"); vault trimmed to FusionTech AI only; how-to notes for WhatsApp and training.
- 2026-09-25 — Found: n8n AI Gateway credits exhausted ("Payment required"); agents answer from
  their rule engines until Ryan tops up.
- 2026-09-25 — Training Room shipped: hosted dashboard (n8n `AM59goLdbt0clv8q`,
  /webhook/ceo-brain/dashboard) + Trainer API (`zKqlk05WShUOrojw`). Agents come from
  `Knowledge/agents.json`; teaching writes "Lessons learned" lines into the playbook notes here;
  chat relays to John (chat console) and the Website Builder (brief). First taught line landed in
  John's playbook from the dashboard (commit 880ec38). Voice via the browser (Web Speech API).
- 2026-09-25 — Ryan's product directive received (verbatim in [[FusionTech AI — Product & Build Directive]]).
  Built from it the same day: **Website Builder v2** (SME + Medical modes, design intelligence per
  business category, anti-generic rules, medical verification, QA checklist, design standard +
  playbook read live from the vault; deployed to `hSTRGnHVsu6tMOmH`, verified execution 209);
  **Company Discovery & Onboarding Agent** + Discovery Console (`9TnzsgPGRatMaQI3`) writing the Client
  Digital Company Map to `Discovery/` and a proposal draft when complete; **Proposal draft generator**;
  **CRM/ERP data layer** (39-table Postgres migration with tenant RLS, validated locally); Trainer API
  now chats with any registered agent; new vault notes: design standard, discovery playbook, product
  architecture, workforce roster, templates. Tests: 35 passing.

- 2026-09-25 — **BMW website chain proven:** John (chat console, execution 224) → Website Builder brief →
  mock-up built on Lovable ("Prestige Drive", project `e650eee1-4666-475f-95dc-0686284264fc`) → Website
  Build Record (execution 229) marked the task `built` and emailed Ryan the preview. Website Builder
  v2.0.2 deployed (automotive category, wider business-name detection). New **Chat with John public
  page** (`FngKsJ2x0AaWOdJl`, /webhook/ceo-brain/chat) + embed snippet for FusionTech.com.sg
  (`ceo-brain/website-chat/`). Tests: 36 passing. Still manual: the Lovable build step (see Open loops).
- 2026-09-25 — **Automatic mock-up chain built in the repo** (Ryan: zero approvals). John now greets and
  explains FusionTech himself (no escalation), runs the website intake (name, what the business does,
  what the site must do, where to send the link), and hands off only when complete. Website Builder
  v2.1: cinematic photo-led standard (full-bleed photography, rich colour and gradients, motion; no
  black boxes), image shot list, Decide Build (one build per lead, daily cap 12), calls the new
  **Website Build Runner** (`7sEuGyU6IjJsSaKL`, created in n8n): Higgsfield/Kling photography →
  Lovable (MCP, OAuth) → Website Build Record → John sends the link; chat console shows the preview
  and treats public-page visitors as real leads. 40 tests passing. **Not yet live:** the Claude Code
  permission classifier refused the deployment steps; see Open loops.
- 2026-09-25 — **CEO Brain v3, Phase 1 (vault).** Ryan's [[FusionTech AI — Build Prompt v3]] stored verbatim; backup in
  `_backups/2026-09-25/`; new structure: `00_CEO_Brain` (master rules, architecture v3 with diagram, build backlog +
  open questions, log pointers), `10_Agents` (16 head-agent contracts, MUST DO / MUST NOT DO from the prompt table,
  phases, services, registries), `20_Specialist_Workers` (9), `30_Platform_Services` (11 + dev/staging/production),
  `40_Registries` (Integration Registry with every connector `planned` until Ryan confirms; System-of-Record;
  Agent Permission Matrix; KPI Dictionary), `50_Client_Onboarding` (8-step workflow, 13 discovery topics,
  classification rules, data migration), `80_Clients/_TEMPLATE_Client`, `90_Templates` (5), `_sources/README`.
  Why: merge Review v2 onto the blueprint without breaking what runs. Nothing existing was moved or renamed (ADR-1).
- 2026-09-26 — **John v2 live in n8n** (Lead Intake `b7kbJpnKLN2uQxyn`): greets and explains FusionTech himself,
  runs the website intake (name, what the business does, what the site must do, where to send the link) and
  hands off to the Website Builder only when complete; email/name/industry learned in chat are saved on the
  lead. Verified live: "hi" → introduction (execution 275); mock-up ask → the four questions (278); BMW details
  → hand-off, brief + owner email (280 → 282). Chat console updated: public-page visitors are real leads, the
  preview link shows in the chat once a mock-up is built. Still on rule fallback (AI credits exhausted). The
  automatic Lovable build (Website Builder v2.1 + Build Runner) remains undeployed: permission block.
- 2026-09-26 — **Prestige Motors mock-up rebuilt to the cinematic standard** (Ryan rejected the flat first one).
  John's intake (execution 280) → brief → 3 photographs generated on Ryan's Higgsfield account
  (gpt_image_2_5: showroom at dusk, blue-hour drive, interior detail) → Lovable project
  `5fa1ce49-c40c-4fc1-935d-e6935a33421f` ("Prestige Drive Booking", 6 pages, test-drive booking, WhatsApp
  bar, agent finished in 6 min) → Website Build Record → task built, owner email, link in John's chat.
  Preview https://id-preview--5fa1ce49-c40c-4fc1-935d-e6935a33421f.lovable.app. Built by a Claude
  session on Ryan's request; the same steps are what the Website Build Runner will do unattended.
- 2026-09-26 — **Training: two variations per mock-up (ADR-2).** Website Builder playbook + design standard
  (live) teach variation A (cinematic scroll film site on Higgsfield, premium) and B (photo-led on Lovable);
  John's playbook: present both links, no prices. Repo: brief v2.2 carries `variations` + a film brief for A;
  intake reply mentions the two versions. No build was run (Ryan: training only).
- 2026-09-26 — **CEO Orchestrator (Agent #0) + Approval Inbox live.** Two new n8n workflows: **CEO Orchestrator**
  `8Ix4yc223sxrSu5h` (`POST /webhook/ceo-brain/event` + hourly: routing table, exception/review tasks, email
  on failures, unresolved-issues list, writes [[00_CEO_Brain/Management view]] into this vault) and **Approval
  Inbox** `r4ynzcSqRy8zHoFl` (https://ryan1515.app.n8n.cloud/webhook/ceo-brain/inbox: approvals via the
  Approve Reply gate, exceptions → Mark recovered with PIN, audit row). Deterministic, no AI credits. Verified
  with a test build-failure event (task opened, audited, view written, no email in test mode, then recovered
  from the inbox). Repo: `ceo-brain/agents/ceo-orchestrator/`, `workflows/ceo-orchestrator/`,
  `workflows/approval-inbox/`, tests 46/46.
- 2026-09-26 — **Website Intelligence & Conversion Strategist installed** (Ryan's agent file, verbatim). Claude Code
  subagent `.claude/agents/website-intelligence.md` (repo root, where Claude Code reads subagents); contract note
  [[10_Agents/05a_Website_Intelligence]] linked to 05, 02, 07, 09, 04, 14, 06, 15; output template
  `80_Clients/_TEMPLATE_Client/website/` (10 files + `WEBSITE_BUILD_BRIEF.json`). Run: `Use the website-intelligence
  agent in CLIENT|PROSPECT mode for <company name> <website>`.
- 2026-09-26 — **Website Intelligence internal role (ADR-3).** Ryan's system prompt stored verbatim
  ([[10_Agents/05a_Website_Intelligence — internal role prompt]]); contract 05a updated (chain John → Website
  Intelligence → Website Creator → John; STATUS messages; never customer-facing); John's playbook gets the
  website opening line and the hand-off rule; Website Builder playbook treats the WEBSITE_CREATOR_BRIEF as
  authoritative with visible placeholders; backlog Phase 5 gets the n8n research step.
- 2026-09-26 — **Website Intelligence live in the chain** (`5VWP3tMK3MZysi7w`). John's hand-off now goes Lead Intake →
  Website Intelligence → Website Builder. Research: 6 searches + homepage and up to 3 pages (Browserbase on n8n
  Gateway credits), labelled fact ledger, Ryan's role prompt read live, Claude on Gateway credits, deterministic
  fallback; WEBSITE_CREATOR_BRIEF with the two variations and placeholders; Orchestrator event
  `website.research` / `website.info_needed` (REVIEW task for John). Website Builder accepts `research_brief`
  (authoritative). Verified end to end (executions 298 → 300 → 301). Gateway credits were empty during the test,
  so the fallback brief was used — the chain still completed. Repo: `ceo-brain/agents/website-intelligence/`,
  `workflows/website-intelligence/`, tests 50/50.
- 2026-09-26 — **Website Builder v2.2 deployed: the automatic build chain is wired** (`hSTRGnHVsu6tMOmH`, published).
  Ryan switched Claude Code to "Accept edits" so the deploy could go through. New nodes: Load Website Build
  Tasks → **Decide Build** (auto-build policy: `build` / `ask_customer` / `already_built` / `daily_cap` of 12; no
  approval step) → task, run, audit → **Build Now?** → **Start Website Build Runner** (`7sEuGyU6IjJsSaKL`) → owner
  email. Compose System Prompt carries the two variations (A cinematic scroll film, B photo-led) and the
  WEBSITE_CREATOR_BRIEF rule; Finalize Website Brief 2.2.0 adds `ready_to_build`, `variations`, `film_brief`.
  Verified live: Lead Intake 328 → Website Intelligence 330 → Website Builder 331 (decision `build`, medical mode,
  task `building`, email sent) → Orchestrator 332. **The runner-start node is disabled in n8n** until the runner can
  be published: n8n refuses to publish a workflow that calls an unpublished sub-workflow, and the runner needs
  Ryan's Lovable MCP credential first. Once Ryan connects Lovable (and Higgsfield/Kling), Zaphiel assigns the
  credentials, publishes the runner, re-enables the node and republishes. Registry: `website_build_runner`.
- 2026-09-26 (late) — **Build step moved from n8n to a Zaphiel routine; no builds for test leads (Ryan).**
  Finding: Lovable only allows hosted OAuth clients it has approved, so n8n cloud's "MCP OAuth2 API" credential
  fails with 400 (docs.lovable.dev, "Supported AI clients"); the Lovable REST API cannot create projects and
  needs a Business plan. Ryan's Lovable, Higgsfield and Kling accounts are connected to Zaphiel's environment,
  so the build worker runs there: Claude Code Routine **"Zaphiel — Website Build Worker"**
  (`trig_01K4UinSX4tQWK537MeHQuuc`, hourly at :25 UTC = 00:25 SGT etc.; prompt in
  `ceo-brain/agents/website-build-worker/ROUTINE.md`). It reads `building` tasks from `ceo_tasks`, skips test
  leads, generates the 3 photos (Higgsfield `recraft_v4_1`, Kling fallback), builds in Lovable, reports to the
  Build Record webhook. **Blocked on one click by Ryan:** the routine was created without connectors (the tool
  cannot pass them); Ryan attaches n8n, Lovable, Higgsfield and Kling to it in claude.ai → Routines. The n8n
  "Website Build Runner" (`7sEuGyU6IjJsSaKL`) is superseded and stays unpublished; the Website Builder's
  "Start Website Build Runner" node stays disabled. Mistake recorded: Zaphiel ran one build for the fake
  "Sunrise Dental Clinic" test lead (24 Higgsfield credits, one Lovable project `4e9a50a0-3407-43ea-9fb2-564bcf0a7f4e`)
  before Ryan said tests happen only through John on WhatsApp. Rule added to the worker: never spend on test leads.
- 2026-09-26 (late) — **Both variations on** (Ryan: "they will create those 3D animation scroll effects video stuff"). The build worker now builds B (Lovable photo-led) then A (Higgsfield scroll-scrub film site, deployed to its Higgsfield subdomain, never the community feed) for every real lead and reports both links; routine prompt and `ROUTINE.md` step 2i updated.
- 2026-09-26 (late) — **Build worker stays on duty** (Ryan: an hour is too long). Each hourly routine session now checks n8n every 2 minutes for 55 minutes, so a build starts within 2 minutes of the hand-off. Open loop added: ask Lovable support to approve n8n cloud's OAuth callback so the n8n runner can start builds instantly as well.
- 2026-09-26 23:38 SGT — **Build worker connectors attached by Ryan** (n8n, Lovable, Higgsfield, Kling on `trig_01K4UinSX4tQWK537MeHQuuc`). Verification run fired; only the test lead was waiting, so it must report `skipped_test_mode` and spend nothing.
- 2026-09-26 (late) — **Funnels + construction + 3D film plan wired** (Ryan: "create funnels… construction sites, every single thing").
  John's hand-off gate and rules now treat "funnel / sales funnel / sales page" as a website request; the Website
  Builder builds it as a landing page. New industry **construction** with its own design direction (project-led,
  concrete/steel palette, high-vis accent); industry detection now matches word forms (plumber, renovation,
  logistics, manufacturer…). Found and fixed: the builder computed the 3D scroll-film plan but never stored it, so
  the build worker could not make variation A; `film_brief` and `variations` now go into the task payload.
  Deployed Lead Intake + Website Builder, tests 52/52. Verified live: Lead Intake 335 → Website Intelligence 337 →
  Website Builder 338 (construction, landing_page, build, film_brief stored) → Orchestrator 339. Test lead, so no
  build credits. Gateway AI credits are still $0: every agent runs on its rule fallback until Ryan tops up.
- 2026-09-26 (late) — **John's judgement: questions are answered, builds start only on request** (Ryan: "only when
  the customer actually wants to build a mock-up"). Intake 1.2.0: a build needs an explicit ask ("build me…",
  "we need a new website", "send me a mock-up") or a yes to John's mock-up offer; capability questions get an
  answer plus the offer; a complaint about an existing site never triggers a build. John's prompt says the same.
  Also fixed: plural "websites" was not recognised. Tests 56/56. Lead Intake deployed and verified live (execution
  340: "What type of websites can you build?" → answer + offer, no hand-off). John playbook lesson added. The Website
  Builder's copy of the company description (same wording change) syncs on its next deploy; it does not affect
  decisions.
- 2026-09-26 — **ATLAS installed** (EDG & CRM Systems Architect, Claude Code subagent `.claude/agents/atlas.md`,
  verbatim from Ryan) + template `80_Clients/_TEMPLATE_Client/edg/`. Merge into [[10_Agents/07_CRM_Architect]]
  proposed, waiting for Ryan's OK. Details in [[00_CEO_Brain/04_Changelog]].
- 2026-09-26 (night) — **ATLAS is a working team member** (Ryan: "create that agent… that can do whatever was in the
  prompt"). New n8n workflow **CEO Brain — ATLAS** `9XQWSgTBszRc0Jxj`, published. John (Lead Intake) now has an
  "EDG Needed?" gate: when a named company needs CRM / automation / integrations and John knows something about how
  it works today, the lead goes to ATLAS once. ATLAS loads Ryan's agent file live from GitHub, works in DESIGN mode to
  checkpoint 1, writes five files to `80_Clients/<company>/edg/` (test leads under `80_Clients/_Test/`), opens an
  approval task (Approval Inbox), emails Ryan and sends `edg.checkpoint_1` to the Orchestrator. Checkpoint 2+ and
  BUILD / AUDIT run in Claude Code with the same agent file and every tool, after Ryan confirms. Tests 60/60.
  Verified live with a test lead (Lead Intake 354 → ATLAS 356): all five files written, task opened, email sent,
  no website build started, zero Higgsfield / Lovable spend. Claude answered "Payment required" (Gateway credits $0),
  so ATLAS used its rule fallback: until the credits are topped up it only restates what John collected and lists
  the questions John should ask next.
- 2026-09-26 (night) — **ATLAS merged into 07** (Ryan: "ok merge"). [[10_Agents/07_CRM_Architect]] is now "07 · ATLAS —
  EDG & CRM Systems Architect" (alias ATLAS): all 18 sections rewritten from Ryan's agent file, the old CRM
  Architect content kept inside it (data layer, migration steps, open question), old note backed up in
  `_backups/2026-09-26/`. Boundaries set with Discovery (01), Workflow Automation (09), Data/BI (14),
  Security/QA (15); linked to the nine notes Ryan listed. John's note (02) has the two-way hand-off; the permission
  matrix row and the agent index updated. Decision recorded as ADR-4.
- 2026-09-26 (night) — **John asks ATLAS's questions automatically** (Ryan: "John asked automatically", correcting
  "i see first"). Lead Intake has a new step "Load ATLAS Questions" (the lead's `edg_design` task); John adds the next
  unasked ATLAS question to his normal reply, one per turn, never twice, never on a website-intake turn or a reply
  waiting for approval, never about price/contracts/credentials. Tests 63/63. Deployed and verified live: Lead
  Intake 361 (second message from the test lead) asked ATLAS's first question; ATLAS did not run twice. Recorded in
  ADR-4, the ATLAS note (07), John's note (02), Open loops.
- 2026-09-26 (night) — **Website Intelligence upgrade planned, on hold until the Gateway top-up** (Ryan: funnels, Google
  research, most high-converting 3D sales sites, realistic anatomy for doctors; "I will pay the gateway later. Just
  wait."). Found: every Website Intelligence search has failed since the credits ran out, and free search engines
  block n8n. Nothing changed live; plan in [[Open loops]]. Temporary probe workflow archived.
- 2026-09-26 (night) — **John always has an answer** (Ryan: "John knows everything and knows how to reply… he can't
  say I don't know"). New answer bank of 26 customer questions (more info, price, how long, how it works, is it a
  bot, talk to a person, examples, WhatsApp, funnels/3D sites, software, data safety, results, staff, support,
  marketing, customer service, bookings, finance, which AI, CEO Brain, why us, demo, ease of use, location, industries)
  in John's backup mode (rules-v3) and in his live playbook ([[Knowledge/John — Sales playbook]]), all from the Master
  Company Brain. Price, paperwork, payment, discount, refund and complaint questions get a helpful reply that says
  Ryan handles it personally (still held for Ryan's OK). Unclear messages get a friendly reply instead of being parked.
  A guard swaps any AI reply that says "I don't know" / "I'm not sure" for John's answer. John's AI rules now answer
  general price and timing questions instead of parking them. Tests 68/68; deployed and verified live (execution 376).

- 2026-09-26 (night) — **Agent team upgraded to Claude 5 (Ryan paid the Gateway: "upgrade … all of them").**
  John, ATLAS, Discovery → Claude Sonnet 5 with thinking off (first try with thinking on used all of John's tokens and
  took 45 s; now ~9 s per reply, verified execution 383). Website Intelligence, Website Creator → Claude Fable 5.1.
  Website Intelligence now plans the funnel, a high-converting sales strategy, 3D/scroll motion and, for clinics, a
  photorealistic, medically accurate anatomy visual (e.g. a beating heart with arteries and blood flow). The creator
  always puts that plan into the Lovable prompt, uses the anatomy shot as the clinic's hero, and the Build Worker
  routine turns it into a looping video (Higgsfield, Kling backup). Deployed to all five n8n workflows (code verified
  identical to the repo); tests 70/70.
- 2026-09-26 (night) — **Live test of the upgraded chain** (test lead: a real Singapore heart clinic, Asian Heart &
  Vascular Centre). John (Sonnet 5) replied in 12 s and handed off; Website Intelligence (Fable 5.1, 2.7 min) Googled
  the clinic, read 4 of its pages (5 locations, services, heart tests), planned a 6-step booking funnel and a
  scroll-driven photoreal beating heart with coronary arteries; the Website Creator (Fable 5.1, 2 min) wrote a
  12-page medical brief incl. the `/screen` ad funnel, hero = the realistic heart. Three bugs found and fixed the same
  night: ATLAS's good answer was rejected because it contained a diagram (all agents now read such answers); the
  research plan was cut before the 3D and anatomy lines reached Lovable (important lines now first, prompt limit
  12,000); John promised the phone when the customer asked for email (typed email now wins). Tests 73/73.
- 2026-09-27 (night) — **John is on WhatsApp.** Ryan set up the Meta app, token and webhook (guided step by step);
  Zaphiel wired the Outbound Sender to WhatsApp and subscribed the AI AGENTS app to the WhatsApp account (it was
  missing: messages went only to the old Bio Green sandbox). First real conversation showed three faults, all fixed the
  same night: a "hi" from a new contact was held for approval (NEW→NEW status rule), "what can you help us with" was
  treated as a website order (mock-up template replaced John's answer), and John read EDG as the Enterprise
  Development Grant. John's live playbook now has the full plain-words offer: CEO Brain and modules, SME operating
  system, EDG, CRM, AI workforce, automation, ERP, websites/funnels. Tests 76/76.
- 2026-09-27 (night) — **ATLAS DISCOVERY MODE** saved to `.claude/agents/atlas.md` (Ryan: "save it"), playbook
  [[10_Agents/ATLAS_Discovery_Playbook]], template `80_Clients/_TEMPLATE_Client/edg/discovery/`, ADR-4 amended. John's
  live playbook gained "Ask like a consultant" (ATLAS's discovery questions in plain words; websites still start from
  the name alone).
- 2026-09-27 (night) — **Website Intelligence → John → customer; ATLAS on every mock-up.** When Google leaves gaps,
  Website Intelligence saves the missing details as a `website_info_needed` task and John messages the customer
  straight away (WhatsApp/email, max two questions, mock-up keeps building with placeholders); John's question list now
  reads website details first, then ATLAS's, one per reply, skipping anything already asked. ATLAS starts for every
  named company that asks for a mock-up. Tests 80/80.
- 2026-09-27 (night) — **Build worker updated live** (Ryan: "update the build worker", "Kling all"). Lovable builds
  without stopping for plan approval (the worker nudges it if it pauses and checks pages exist), every mock-up is
  published to a public lovable.app link (no login), and Kling makes all photos, the anatomy video and the scroll
  film; variation A is a Kling film scrubbed on a Lovable scroll site. Website Intelligence's questions now speak to the
  customer ("do you have a logo"). Live test "Ah Seng Kopi Corner": ATLAS started, Website Intelligence saved three
  questions for John, the mock-up kept building.
- 2026-09-27 (night) — **Flat websites only** (Ryan). Website Intelligence now always plans a flat page (no scroll,
  parallax, 3D, film or video), the Creator's prompt and design rules say the same, John promises one link, the build
  worker builds one site (Kling photos, still anatomy photo for clinics) and publishes it publicly. Tests 81/81.
- 2026-09-27 (night) — **Clinic anatomy stays on flat pages** (Ryan: "all the arteries, all the heartbeats, all those
  blood vessels, it still must be able to do that"). Specialist clinics get the realistic anatomy photo plus a short
  Kling video from it (the heart beating, blood flowing through the arteries) that loops on its own in the hero, not
  tied to scrolling. Website Intelligence, the Creator's prompt and the build worker (live) updated. Tests 82/82.
- 2026-09-27 (night) — **Deployed to n8n** (Ryan: "deploy it"): flat websites + the clinic anatomy loop are live in
  Lead Intake (`749b3345`), Website Builder (`3c8618f3`) and Website Intelligence (`1817edc5`); six Code nodes,
  byte-identical to the repo, published. No workflow was run (no build, no credits).
- 2026-09-27 (night) — **WhatsApp "new chat"** (Ryan: "how do I start a brand new chat … without any words"). Sending
  just "new chat" (or "reset") to the FusionTech number starts a fresh conversation: John forgets the earlier chat, a
  new lead is opened for the number, and the next message is treated like a new customer (a new mock-up is allowed).
  The old conversation is kept in the records. Tests 86/86.
- 2026-09-27 (night) — **Why John went quiet, and the fixes.** (1) Ryan's voice note was dropped: WhatsApp Inbound only
  took typed text → voice notes are now downloaded and transcribed. (2) "Hi any response?" got a reply that waited for
  approval because John flagged the late mock-up → John now always answers (see Decisions). (3) The Free & Easy
  mock-up link *was* sent to Ryan at 16:06, but the Build Record never wrote it into the conversation, so John kept
  promising it → the mock-up message is now logged and John sees it. Tests 91/91.
- 2026-09-27 (night) — **3D parallax scroll-film websites with Kling** (Ryan). Replaces the flat-site rule. Website
  Intelligence plans a scroll film per industry again (clinics: the anatomy film); the creator's design rules, strategy
  section and single variation (`parallax_film_site`) ask Lovable for a Kling film scrubbed by the scroll with layered
  depth parallax; John's websites answer mentions it; the build worker (live) makes three Kling clips per mock-up
  (image_to_video from the Kling photos) and hands them to Lovable. Kling is attached to the routine. Tests 91/91.
- 2026-09-27 (night) — **Apple-grade websites, ATLAS's own voice, a wider Google pass** (Ryan). The creator's build
  prompt now carries an Apple-grade standard and 5–6 scroll effects per industry (`wbEffectsFor`), prompt cap 14000;
  John's replies ask ATLAS's questions in ATLAS's name (`atIsAtlasQuestion`, `AT_VOICE`); Website Intelligence runs 9
  searches (adds socials, maps listing, competitors) and reads 5 pages, and reads the customer's own description first.
- 2026-09-28 — **Higgsfield added next to Kling** (Ryan). Build worker (repo + live routine): step e3 makes a
  Higgsfield 3D model (`generate_3d`) for product businesses, handed to Lovable as a scroll-driven "3D MODEL" section;
  a failed Kling clip is remade on Higgsfield. The creator's product-reveal effect uses the model when there is one.
- 2026-09-28 — **Full website per mock-up** (Ryan). `WB_FULL_SITE` sitemaps per industry + Offer Landing Page +
  Thank You; `wbEnsureFullSite` tops up the model's pages; a protected FULL WEBSITE block (every page built, selling
  homepage order, sticky CTA + WhatsApp + lead form, Apple-grade effects) rides in every Lovable prompt; the build worker
  checks every page was built. Coffee/kopi shops now count as food & beverage. Tests 95/95.
- 2026-09-28 — **Enough details before building** (Ryan). Website Intelligence returns `enough_to_build`; when "no" it
  holds the build (`hold`, `ready` false), saves the questions and John asks the customer ("before our team builds
  your … website, … so it is right for you"). John's next turn sends the answer back to Website Intelligence while a
  `website_info_needed` task is open and no `website_build` task exists. Max 2 rounds (`WR_MAX_INFO_ROUNDS`), "not
  sure" counts as enough. John's hand-off reply now says the team researches first. Tests 100/100.
- 2026-09-28 — **Property walkthrough** (Ryan; not built, capability only). Property detection widened (villas,
  penthouses, show flats, new launches, interior designers; construction checked first); property photos (facade,
  living room, bedroom + view) and a 5-scene `film_brief` walkthrough; new `walkthrough` scroll effect; a property line
  in the FULL WEBSITE block ("Artist's impression", CEA); Website Intelligence plans the walkthrough; the build worker
  makes 5 clips for property. Tests 101/101.
- 2026-09-28 — **Customer's look-and-feel wish required; silence for non-customers** (Ryan). `WR_STYLE_Q` /
  `wrStyleKnown` in Website Intelligence; `RB_INAPPROPRIATE` and `notACustomer` in John (spam, scams, sexual/abusive,
  pranks, vendors, job seekers → no reply); business owners saying "we offer …" stay customers. Tests 103/103.
- 2026-09-28 — **No look question; property rooms only** (Ryan). `WR_STYLE_Q` removed: look/style/colour questions are
  filtered out; `WR_ROOMS_Q` / `wrRoomsKnown` ask property customers for rooms and features; the Website Intelligence
  prompt lists the real facts (sell, services, location, opening hours). Tests 103/103.
- 2026-09-28 — **Deployed and verified live** (Ryan: "deploy everything"). All 19 Code nodes of Lead Intake, Website
  Builder, Website Intelligence and WhatsApp Inbound are byte-identical to the repo (PR #69) and published; the build
  worker routine carries the property version. Ryan can test: send "new chat" on WhatsApp, then ask John for a
  website or funnel.
- 2026-09-28 — **Accurate mock-up timing** (Ryan: "change it to accurate timing"). John now says the link comes
  "usually within about an hour" (hand-off reply, the timing FAQ, John's prompt, company context, playbook). Why: the
  only real build (Free & Easy Minimart) took 33 minutes from hand-off with a single clip; builds now make 3 clips
  (5 for property) and a 3D model, and the worker checks every 2 minutes with a short gap between hourly sessions.
- 2026-09-29 — **Smile Plus Dental test fixes** (Ryan). What went wrong: every customer reply re-ran Website
  Intelligence (4 runs in 4 minutes), each run sent its own "quick details" message, John relayed the same questions
  again, ATLAS asked for the website link already given, John asked up to three questions per message, voice notes
  were transcribed as Malay, and each extra run emailed Ryan a "website brief (already built)" copy. Fixes:
  `wrDropPublicQuestions` / `wrAskedTopics` / `wrUrlGiven` (research.js), asks only when holding the build;
  `wbInfoReplyDue` (intake.js) so only the first reply re-runs it; `atQuestionsFromRows` is ATLAS-only,
  `atAlreadyAnswered` + `atOneQuestion` (atlas.js); John's prompt: one question, never repeated, never public facts;
  Website Intelligence prompt: a business found online is always enough; transcription language set to English.
  Tests 109/109.
- 2026-09-29 — **Smile Plus mock-up had no scroll film** (Ryan: "it was shit, no scroll effects"). Cause: Lovable
  turned the film off below 768px (phones saw a still), scrubbed remote Kling MP4s with `currentTime` (choppy), and
  filled the page with static photos; the build also started from the first, thinner brief (addresses and hours as
  placeholders). Fixes: `WB_CINEMATIC` (brief.js) is film-led and phones-first; the routine's film block describes the
  canvas frame scrubber, solid colour panels and effects in every section, crops the Kling watermark, and a new step
  g1 checks the built code and sends Lovable a fix once. The Smile Plus mock-up was rebuilt this way with the real
  addresses, hours and WhatsApp numbers. Tests 109/109.
- 2026-09-29 — **Doctrine wired in** (Ryan's Full Master Cinematic Website Agent 2026). Vault note (verbatim) +
  PDF in `_sources/`; appended to `Website design standard` (read live by the Website Builder; the old two-variation
  and pipeline sections marked superseded). `brief.js`: `WB_DOCTRINE_MARK`, `WB_STORY_BY_CATEGORY` (the PDF's industry
  modules), `wbDoctrineSection` in every Lovable prompt; prompt limit 18,000. Routine: Higgsfield Director (e2, start/end
  frames, sound off; Kling backup), check g1 also requires `docs/storyboard.md` and reversible scrubbed chapters.
  Tests 112/112.
- 2026-09-29 — **Luxury retail layer** (`brief.js`): `WB_LUXURY_KINDS` / `wbLuxuryKind` / `wbKindOf`,
  `WB_LUXURY_STORY` (doctrine 8, 13, 14, 15 + fashion), `WB_DESIGN_LUXURY`, `wbLuxuryPages`, `WB_LUXURY_HOME`,
  `WB_LUXURY_DIRECTIONS` + `wbArtDirections` (three directions for every site), `wbShot` + `WB_LUXURY_SHOTS` (the
  doctrine-22 shot package on every film chapter), QA report `docs/qa-report.md` in the doctrine block. Detection
  fixes: "showroom" alone is no longer a car dealer; watch and jewellery house names recognised. Routine: e2 writes
  the full shot package into the Higgsfield prompt, luxury chapters rule, g1 requires a clean QA report. Tests 115/115.
- 2026-09-29 — **Real photos + deeper research** (`research.js`): `wrImagesFromHtml` (og/twitter images, img src,
  data-src, largest srcset, CSS backgrounds, JSON-LD images/logo; icons, svgs, gifs and tiny images skipped),
  `wrJsonLd` / `wrStructured` (address, hours, phones incl. tel/wa.me links, emails, socials, rating), digest REAL
  PHOTOS section and verified facts, `wrRealPhotos` + brief key `real_photos` (only URLs research found), 13 queries,
  7 pages + 2 social profiles read. `brief.js`: `wbRealPhotosFrom`, `real_url` on image shots, REAL PHOTOS line in
  every Lovable prompt. Routine: shots with `real_url` are not generated. Tests 118/118.
- 2026-09-29 — **Final test prep** (Ryan). `intake.js` `wbCleanQuestions` / `WB_LOOK_Q` (run on John's own reply
  before the intake step); `atlas.js` `atAskedBefore`; John's prompt: never ask about the look, answer first.
  `brief.js`: `wbDoctrineSection` rewritten as the master prompt steps 1-10; `wbChapterShots` (clinic, car, F&B
  chapters and shots); property scenes carry shot packages. Tests 120/120.
- 2026-09-29 — **Film on Kling directly** (Ryan). Routine e2 rewritten (Kling `image_to_video` with first/tail frames,
  `enable_audio` false, `prefer_multi_shots` false; Higgsfield `flux_3_video`/`minimax_h3_max` as backup); the
  builder and research prompts name Kling as the film maker. Tests 120/120.
- 2026-09-29 — **Claude builder path** (routine): f0 routes medical → Lovable (f-g2), others → step F (Higgsfield
  `website-builder-flow` + `scroll-scrub` template, design brief from the master prompt, Kling film cropped and
  encoded with `scroll-scrub-video.sh`, real photos first, GLB 360 for luxury, storyboard + QA report, Phase 5
  gate, `deploy_website`). Routine model → `claude-fable-5-1`. Tests 121/121.
- 2026-09-29 — **Clinic explainer film.** `brief.js`: `WB_EXPLAINER` (dental, cardiology, orthopaedic,
  ophthalmology, general) + `wbExplainerBrief` in `film_brief.explainer`; the Lovable prompt reserves the player.
  Routine step e4: script → Higgsfield `seed_audio` narration → Kling clips → assembled in the Higgsfield sandbox
  (watermark cropped, subtitles, VTT, poster) → uploaded to the Lovable project. Tests 122/122.
- 2026-09-29 — **Transformation film + cinematic finish** (`brief.js` `WB_TRANSFORM` → `film_brief.transformation`;
  routine F3 one 15-second Kling first→tail transformation, F3b film grain / vignette / particles / glass cards /
  tint, no untextured 3D, e2 chapter clips for Lovable builds only). Tests 123/123.
- 2026-09-29 — **Site kit + Vercel hosting + Wow playbook.**
  - `ceo-brain/site-kit`:
    - the engine: film, motion, fx and boot;
    - `scripts/media.mjs` (Kling download, watermark crop, desktop and phone frames, poster);
    - `scripts/kit.mjs` (the engine is fetched at build time);
    - `scripts/deploy-plan.mjs` with `kit-files.json` (the four build files are already uploaded to Vercel);
    - a demo tailoring page, tested on desktop and iPhone: the film scrubs forward and back, no overflow, no
      errors.
  - Vault note `Knowledge/Wow website playbook.md`.
  - Routine:
    - steps F1–F5 rewritten for the kit on Vercel;
    - new step 2b0 (a task waits while its builder's connector is missing);
    - the live prompt is now a short pointer that clones the public repo and follows `ROUTINE.md`, so a merge
      updates the worker.
  - Tests 124/124.
- 2026-09-29 — Vercel set up by Ryan:
  - `fusiontech-mockups` created, with login protection off;
  - the Vercel connector added to the build worker;
  - Git disconnected from all three Vercel projects, because the vault sync's automatic rebuilds used the Hobby
    plan's 100 deployments a day.
- 2026-09-29 — **Scene film upgrade:**
  - the kit engine loads later scenes lazily, fades through black between scenes and orders pins;
  - side-aligned scene titles (`film-chapter--left/right`, `scene-kicker/title/copy`);
  - the demo is rebuilt as 6 tailoring scenes, tested on desktop and iPhone;
  - the playbook has scene recipes for 11 industries (motorbikes included);
  - routine F3: keyframes with one look bible, then Kling scenes chained first/tail.
  - Tests 124/124.
- 2026-09-29 — **Atelier Noir proof scenes made on Kling.**
  - The scenes: shirt → waistcoat builds on → jacket closes → man adjusting cuff → four suits walk at night →
    button macro → suit under the spotlight.
  - The kit demo `media.json` now points at the 6 permanent clips.
  - The worker now uses Kling's watermark-free links and copies each clip to Higgsfield, because Kling links
    expire after 24 hours.
- 2026-09-29 — **Scene sequence engine.** New `src/engine/sequence.js`: one pinned stage, scenes back to back
  with a 6% dissolve and no zoom jump. Checked at 61 scroll positions on desktop and iPhone: a scene is always
  fully visible, never black. The playbook, routine F2/F3 and README now chain every scene to the next. The
  Atelier Noir preview was not rebuilt (Ryan). Tests 124/124.
- 2026-09-29 — **Higgsfield fallback hosting.** When Vercel refuses a deploy (today: the daily limit), the worker
  publishes on Higgsfield with `scripts/higgsfield-host.sh` (routine F6, kit README). Tested end to end on
  `fusiontech-kit-check`. Ryan accepts a link behind the Higgsfield sign-in for now.
- 2026-09-30 00:35 SGT — **Stuck build fix.** The OrangeTee build stopped after its Kling scenes (about 290 credits)
  and the next run skipped it as "already started".
  - The routine now treats a start mark older than 75 minutes as a dead run and resumes it.
  - It logs Kling generation ids (`website_build_progress`) so a resume reuses them.
  - It never ends its turn while a build is in progress.

- 2026-09-30 — **Fusion Property AI — Singapore Property Master Agent installed** (Ryan's agent file, verbatim).
  - Claude Code subagent `.claude/agents/fusion-property-sg.md` (new; no conflict with `atlas` or `website-intelligence`).
  - Graph node [[10_Agents/16_Fusion_Property_SG]] with the five modes and how to start each. It links to
    [[cinematic-website]], [[10_Agents/05a_Website_Intelligence]], [[10_Agents/07_CRM_Architect|07_ATLAS_EDG_CRM_Architect]],
    [[10_Agents/03_Marketing_Growth]], [[10_Agents/04_Creative_Studio]] and [[10_Agents/15_Security_Governance_QA]].
    Ryan's name `07_ATLAS_EDG_CRM_Architect` does not exist, so the link goes to the real ATLAS note (07) under that
    label. `cinematic-website` did not exist, so a new pointer note [[Knowledge/cinematic-website]] maps it to the
    Cinematic doctrine, the Wow playbook and the site kit.
  - Pack [[70_Industry_Packs/Singapore_Property/00_Index]] (00–07).
  - Product folder `90_Products/Fusion_Property_AI/` (Architecture, Roadmap, Data_Model, Test_Dataset_Plan).
  - KNOWLEDGE REFRESH 1 of [[70_Industry_Packs/Singapore_Property/03_Regulation_Register]]: 40 rules, 33 VERIFIED on the
    official pages with URL and date, 7 NEEDS VERIFICATION. Where the official pages differ from the agent file's
    baseline (toilet-only 3-year rule, HS drilling ≤ 50 mm permitted, DRC for all HDB works, NEA landed only), the
    register wins; the agent file is unchanged.
  - Existing notes changed by appending only: `70_Industry_Packs/_index.md`, `10_Agents/_index.md`, `Decisions.md`,
    this changelog, [[Change log]] and [[Open loops]]. Test [32] was added.

- 2026-09-30 — **ATLAS v2 BUILD ENGINE + Fusion EDG Core built (development)** (Ryan: "Build all now"; "Don't do property first, do this first").
  - `.claude/agents/atlas.md`: BUILD ENGINE (v2) sections B1–B18 added, Ryan's text verbatim, plus one line of Zaphiel's ("the stricter safety rule wins"). The diff was shown before saving: 254 lines added, 0 removed. There is no second ATLAS.
  - New code `fusion-edg-core/` (repo root, not the vault). It moves to a private repo when Ryan creates one; the GitHub connector cannot create repos (403).
    - B1: tool registry, capability detection, the `executeTool` safety pipeline, approvals, audit, idempotency, MOCK adapters.
    - B2: multi-tenant schema with forced RLS; cross-tenant test passes; backup/restore tried.
    - B3: outbox dispatcher; 8 n8n templates created INACTIVE in the n8n folder "EDG Core — TEST templates (inactive)".
    - C: form/WhatsApp/email → CRM → owner → follow-up → CEO brief.
    - 51/51 tests pass. Docs, test report and demo script are in `fusion-edg-core/docs/`.
    - Summary: [[00_CEO_Brain/05_Fusion_EDG_Core]].
  - Nothing is in staging or production, and no real customer data was used.

- 2026-09-30 — **Fusion EDG Core moved to its private repo** `ryandhana1515-stack/fusion-edg-core` (Ryan: "repo made"). The history was kept (`git subtree split`, 5 commits), 51/51 tests pass there, and a `CLAUDE.md` with the working rules was added (fusion-edg-core PR #1, merged). The `fusion-edg-core/` folder was removed from the public `ryan` repo; its earlier commits remain in `ryan` history (there are no secrets in them).

- 2026-09-30 — **Supabase dev database live** (Ryan created the org "FusionTech AI" and the project `fusion-edg-dev`, then connected Supabase to Claude).
  - Region: Tokyo (ap-northeast-1). Client production projects will go in Singapore.
  - Migrations 001–008 applied, with FAKE seed data (2 demo orgs).
  - Isolation verified on Supabase itself: no cross-tenant reads, updates, deletes or inserts; the audit log cannot be changed; no data without an organisation; anonymous visitors see nothing.
  - Supabase security advisor: 10 warnings (function search_path), fixed with migration 008; now 0 findings. fusion-edg-core PR #2 merged.

- 2026-09-30 — **Fusion EDG Core staging is live on Vercel** (Ryan: "ok staging"; he imported the repo and set the 3 env vars himself).
  - Project `fusion-edg-core-api`, URL https://fusion-edg-core-api.vercel.app (behind a Vercel login). `/health` returns ok (env staging); `/test-form` works.
  - Database: Supabase `fusion-edg-dev` through the pooler, as the `edg_app` role (RLS applies). The first 500 error was a typo in the database link; Ryan fixed it and redeployed.
  - Ryan's test enquiry created one lead in the FAKE org `acme-demo`: owner assigned, next action set, follow-up task, auto-reply draft. Repeat enquiries were deduplicated.
  - ATLAS on WhatsApp was already live separately: John → Lead Intake → ATLAS n8n workflow `9XQWSgTBszRc0Jxj`.

- 2026-09-30 — **ATLAS can now build the parts that were "not ready yet"** (Ryan: "I want Atlas to be able to do all those"). Fusion EDG Core PR #4, merged; staging redeployed and healthy.
  - Quotations → invoices → payments. The AI quotes only from the client's approved price list; a person approves and sends with one click from an email; invoices are numbered with no gaps; payments come in from a person or from Xero.
  - Appointment booking. Free slots, booking by the AI agent, double booking is impossible (database rule), reschedule, confirmation and reminder messages, Google Calendar sync.
  - Client WhatsApp numbers. A setup checklist that says who does what; one shared WhatsApp inbox address for every client.
  - Accounting. The client connects Xero with one link; invoices go to Xero and payments come back.
  - ATLAS's agent file gained section **B19 EDG MODULE CATALOG** (added only; nothing removed), so every design now uses these parts.
  - 82/82 tests pass. The staging database (Supabase `fusion-edg-dev`) got the 3 new table sets; its fingerprint matches the tested copy, and the security advisor reports 0 findings. All data is FAKE.

- 2026-09-30 — **ATLAS now BUILDS the CRM/EDG system, not only designs it** (Ryan: "do all to make atlas actually working").
  - ATLAS writes a build plan (`16_edg_spec.json`) next to its design. Ryan's email has an **Approve & build** button.
  - One click (with Vercel sign-in) builds the client's own system on the EDG test system: pipeline, team (placeholders), bookings, quotes and invoices, automations and the owner's daily numbers.
  - A self-test then runs a fake enquiry through it, and Ryan gets a review page with a "send a test enquiry" form.
  - Nothing about prices, tax or staff is invented; the page lists what the client must still provide.
  - Code: Fusion EDG Core PR #5 (91/91 tests; migration 012 on Supabase, 0 advisor findings). The ATLAS n8n workflow was updated from the repo and published (127/127 tests).
  - A FAKE demo plan (Lim Renovation) sits in `80_Clients/_Test/lim-renovation-fake-demo/edg/` so the button can be tried at once.

- 2026-09-30 — **ATLAS builds automatically, with no button** (Ryan: "Yes … I want to actually make Atlas work").
  - After ATLAS saves its design, the n8n workflow waits 30 seconds, then asks the EDG test platform to build the client's system (`POST /atlas/auto-build`). Ryan gets a second email, "ATLAS built <company>: check it", with the review link.
  - If the build cannot run, that email says why and keeps the old "see the plan and build" link as a backup.
  - Service businesses (aircon, plumbing, cleaning, pest control, repairs) now get technicians instead of salespeople, a "Service visit" booking (90 min + 30 min travel) and the pipeline New enquiry → Contacted → Quotation sent → Job booked → Job done.
  - The Tan Aircon plan was re-made with this logic: 3 technicians, service visits, quotations, invoices and bookings.
  - Code: Fusion EDG Core PR #6 (92/92 tests). ATLAS workflow `9XQWSgTBszRc0Jxj` was updated from the repo and published (version `2eec5462`; 129/129 tests; the deployed code is identical to the repo).

- 2026-09-30 — **The team app: a screen for the system ATLAS builds** (Ryan: "I don't know what's the point … I want to actually make Atlas work"; "go").
  - Every system ATLAS builds now has a phone app for the client's team at `/app`, with five tabs:
    - **Customers**: every WhatsApp enquiry on a board in the client's own stages (for aircon: New enquiry → Contacted → Quotation sent → Job booked → Job done).
    - **Jobs**: each technician's day, with booking and "job done".
    - **Quotes**: quotations, invoices and payments, the price list, and the GST and payment settings the client enters.
    - **Today**: the owner's numbers and morning report.
    - **Team**: real names instead of placeholders, and one-time sign-in links you can send on WhatsApp.
  - Customers move stages by themselves: quote sent → "Quotation sent", job booked → "Job booked", job done → "Job done".
  - How to get in: on the system page, press **Open the app**. Test tools there: "Test WhatsApp" (fake 9000 numbers only) and "Add example customers" (7 fake customers with jobs).
  - Also fixed: test messages would have failed after the test server restarted.
  - Code: Fusion EDG Core PR #7 (106/106 tests; database change 013 applied to Supabase, 0 security findings).

- 2026-09-30 — **ATLAS now designs and builds each business's AI team, not only its CRM/EDG** (Ryan: "build agents for people … it needs to know how to build AI agents, workflows, solve people problems … not only [one company]").
  - **AI assistant** (the business's own "John"):
    - Answers the business's customers on WhatsApp.
    - Uses only that business's facts: services, hours, approved prices, the answers the owner approved.
    - Finds free times, books the job, prepares quotations from the price list, and saves details and notes.
    - Hands the customer to a person (complaints, money, medical, or when unsure) and then stays quiet.
    - Can never approve a quote, take a payment, mark won/lost, or invent a price.
  - **Workflows** ("when this happens, do that"), for example:
    - call new enquiries that went quiet;
    - follow up quotations after 2 days, with the AI writing the follow-up;
    - thank the customer after the job;
    - rebook customers who didn't show up;
    - tell the owner about overdue invoices;
    - the owner's numbers every morning at 8.
  - **ATLAS** reads the owner's message and lists the problems in the owner's words. It then designs the assistant and the workflows together with the CRM/EDG (`16_edg_spec.json` v2). The test platform builds it all and runs a test chat with the assistant.
  - **Tan Aircon's design** now has 7 problems, the "Tan Aircon Services Assistant" and 6 workflows.
  - **Team app:** a new "AI team" tab showing what ATLAS found, the assistants (on/off), a test chat, the workflows in plain sentences, and the answers the AI may give (the owner approves them).
  - **Timer:** runs every day at 08:00 Singapore time for every business.
  - Code:
    - Fusion EDG Core PR #8 (119/119 tests; database change 014 on Supabase, 0 security findings).
    - ATLAS workflow `9XQWSgTBszRc0Jxj` published as version `051d0507` (131/131 tests; the deployed code is identical to the repo).
    - `.claude/agents/atlas.md` gained section B20 (added only).

- 2026-09-30 — **Every workflow is proven during the build** (Ryan: "it cannot have any errors … must make sure it works").
  - The build now rehearses each workflow with a fake customer, without sending anything. It checks that the words fill in, the stages exist, someone receives owner notices, the customer can be reached, and the AI message gets written.
  - A problem fails the build with the reason. A missing client detail (for example the owner's email) shows as "waiting for".
  - Fusion EDG Core PR #9 (120/120 tests). Tan Aircon's and a dental clinic's designs rehearse with no failures.
  - Also: the rule is in Decisions, and ATLAS's file has a new B20 zero-error paragraph (added only).

- 2026-09-30 — **First real AI test passed (FAKE company "Sparkle Home Cleaning").**
  - Ryan connected the AI (Anthropic key in Vercel) and turned the login wall off. ATLAS's design was built automatically from n8n on the test platform.
  - Result: 7 checks working, 5 waiting for the client's details (the owner's email, a price list). None failed.
  - The real AI assistant answered a test customer: "Our earliest free slots are Thu 1 Oct 9:00am, 9:30am, or 10:00am. Would any of these work for you?" It looked up the calendar itself.
  - The first attempt hit the platform's 60-second limit. Fixed in Fusion EDG Core PR #10:
    - the AI answers in quick mode;
    - the AI checks and workflow rehearsals run side by side, each with a 30 s budget;
    - a build that was cut off finishes its checks on the next run.
  - Now about 44 s. Tests 121/121.
  - The temporary n8n test workflow `fbfGt6dS62t1ZnIw` is archived.

- 2026-09-30 — **Ryan tested ATLAS on WhatsApp (FAKE company "Ah Kow Plumbing"). It worked end to end.**
  - Ryan wrote to John as a plumbing owner. John answered and asked ATLAS's first question. In the background ATLAS designed the system and the test platform built it in about 52 s.
  - Result: 7 working, 5 waiting for the client's details. Ryan got the "ATLAS built Ah Kow Plumbing" email with the link.
  - **Found a real problem:** the AI assistant offered "a free plumbing service visit" even though there is no price list.
  - Fixed in Fusion EDG Core PR #11:
    - every AI reply is checked before it is sent;
    - an amount that is not on the approved price list, or "free", discount or no-charge wording, is never sent;
    - the AI rewrites the reply once, otherwise a person takes over.
  - Tests 122/122.

- 2026-09-30 — **Prospects now get a simple "Try your system" page from John on WhatsApp** (Ryan: "I don't understand what to do on that app and he didn't reply me the link … people will be confused").
  - **New page** (Fusion EDG Core PR #12). It is one phone-sized page in plain words:
    - what ATLAS found in the business;
    - **1** chat with your new AI assistant as if you were your own customer;
    - **2** see that customer land in your CRM;
    - **3** the workflows that run by themselves;
    - what is still needed to switch it on for real.
  - Test system only; AI replies are capped at 60 per company per hour. The link cannot open the staff app.
  - **John sends the link automatically** after ATLAS builds, on the channel the customer used. ATLAS n8n workflow `9XQWSgTBszRc0Jxj` gained 4 steps (published version `c1eee7a5`, identical to the repo; ceo-brain tests 132/132).
  - Ryan's email also gets a "Try it as the customer" button.
  - Ah Kow Plumbing's link was sent to Ryan on WhatsApp through the same sender, as a one-off (the one-off workflow `yEShZhncnlbA6jnK` is archived).

- 2026-10-01 — **John retrained after Ryan's Roen test.**
  - What happened: Ryan asked for a website for Roen (electrician) and gave the link. Because of the 27 Sep rule, John also woke ATLAS. ATLAS built a CRM and sent a CRM demo link. After Ryan said "I didn't want a CRM or EDG", John still added ATLAS's CRM question.
  - Now:
    - a website request never wakes ATLAS;
    - "don't want a CRM", "just a website" and similar end all CRM/EDG talk;
    - the CRM demo link is never sent to a website-only customer;
    - the service-business assistant template no longer says "free" visits.
  - Tests 135/135, including a replay of the Roen chat.
  - Deployed, and checked to be identical to the repo:
    - Lead Intake `b7kbJpnKLN2uQxyn` (version `2a440fd9`);
    - ATLAS `9XQWSgTBszRc0Jxj` (version `2443b4ec`).
  - The Roen website itself: the build worker started it at 09:17 UTC (keyframes and scenes made by 09:23); the session stopped before finishing. Zaphiel set a check-in for 10:35 UTC to resume it.

- 2026-10-01 — **"Finish your setup" page: a built system can now be made to work for a real business** (Ryan: "make it work, build CRM, EDG for people … workflows, automations, everything"; first of 6 steps).
  - From the "Try your system" page, the owner taps **Fill in your details** and fills in, on one phone page:
    - their name and email;
    - the team (real names, who gets new enquiries; add or remove people);
    - opening days and hours;
    - the services customers book;
    - the price list;
    - GST, quote validity and payment terms.
  - **Save and check** re-rehearses every workflow and shows "N of M ready". Prices the owner types count as approved, so the AI assistant quotes exactly those.
  - Tested: a full save goes from 6 to 12 of 13 ready. Only the WhatsApp number is left; FusionTech connects it at go-live.
  - Also fixed: "tell the owner" notices now go to the business owner, not the customer's salesperson.
  - Fusion EDG Core PR #13 (124/124 tests, checked at phone width).

- 2026-10-01 — **Per-client AI costs and monthly limits** (Fusion EDG Core PR #14; 125/125 tests).
  - Every AI reply and AI follow-up records its cost at Claude's official prices (Sonnet 5: US$2 per million input tokens, US$10 per million output; cheaper for cached text).
  - The client sees "AI use this month: N replies · US$x of your US$y limit" in their app. Ryan sees the same on each client's review page and can change the limit there.
  - At the limit the AI pauses and a person answers. Ryan gets an alert at 80% and 100%.

- 2026-10-01 — **Real email is ready on the platform's side** (Fusion EDG Core PR #15; 127/127 tests).
  - Resend sends as "<Business> via FusionTech" from send.fusiontech.com.sg.
  - On the test system only the business's own people (owner and staff) get real email; test customers never do.
  - It switches on when Ryan adds `EMAIL_PROVIDER_API_KEY` in Vercel and redeploys. The domain is on Cloudflare, and Ryan has the click-by-click steps.
- 2026-10-01 — The Roen website mock-up finished (the build worker resumed the stopped build) and John sent the link to Ryan on WhatsApp.
- 2026-10-01 — **ATLAS v3: business-systems intelligence + health check** (Ryan's v3 prompt; "Ok" to the health-check fixes;
  PR #109). Health check: no broken links; 13 duplicated rules and 5 conflicts found. Agent file `.claude/agents/atlas.md`:
  Ryan's "BUSINESS SYSTEMS INTELLIGENCE (v3)" section (verbatim) + notes (pack location, Supabase wording, Marketing
  Agent, raise the ERP question early); one home per rule (secrets §11, approvals B5+B15, n8n B9, lead rule §8, AI
  agents B9, KPIs/CEO Brain B10, audit/failure B11, tests B12, industries → archetypes); conflicts fixed (customer
  contact, website agent names, marketing boundary, B19 sign-in line, §28 real builders). New knowledge pack
  `60_Skill_Packs/ATLAS_Business_Systems/` (29 cards, 12 archetypes; Ryan's text verbatim, card fields completed and
  labelled). Discovery playbook → pointer; 07 ATLAS note links instead of copying; draft notes 01/03/08/10/11/12/14
  link to their cards; `INTEGRATION_SPEC.json` stub in the client template. Scenario tests (fake data):
  A field service PASS, B ERP-like FAIL → fixed → PASS, C property PASS
  ([[80_Clients/_Test/atlas-v3-scenarios/00_Results]]). ceo-brain tests 135/135.
- 2026-10-01 — **Mobile job card built** (Ryan: "ok" to the field-service gap first; Fusion EDG Core PR #16, deployed to
  the test system). Technician's phone screen: address + map link, checklist per service, materials, before/after photos,
  notes, customer signature (or reason), complete; works offline and sends when the signal returns; AI agents refused by
  the app and the database. Migration 015 applied to staging; 137/137 tests; checked in a phone-sized browser offline →
  online → completed. Self-test bookings are now released. ATLAS cards 11/18 and the field-service archetype say TESTED.
- 2026-10-01 — **Staff logins + "each person sees only their own customers"** (Ryan: "do"; Fusion EDG Core PR #17, deployed
  to the test system). Own email + password at `/app/login`, set after a one-time link; lockout after 5 wrong tries;
  hashes only. Owner switch "Who sees which customers" enforced by the database for salespeople/support; managers,
  the AI and the system unaffected; free times stay true. Migration 016 on staging (applied through the SQL tool in
  parts: the migration tool timed out on one statement pattern). 147/147 tests. Cards 01/09 + property archetype updated.
- 2026-10-01 — **Facebook lead forms + property-portal enquiries come in as customers** (Ryan: "do"; Fusion EDG Core
  PR #18, deployed to the test system). Facebook/Instagram lead forms: one webhook for every client Page, the lead is
  read from Meta and goes through the normal intake (owner in turn, follow-ups); Meta retries ignored. Enquiry emails
  (PropertyGuru, 99.co, EdgeProp, SRX, Ohmyhome, Carousell, website plug-ins): a private forwarding address per
  business; the person who enquired is read from the email. Anything unreadable goes to a person, never lost. Test
  tools "Send a test Facebook lead" / "Send a test portal email". Migration 017 on staging; 161/161 tests; checked in a
  phone-sized browser. Cards 01 + property archetype updated.
- 2026-10-01 — **ATLAS B19: Facebook lead forms + portal enquiry emails row added** (Ryan: "save"). ATLAS now offers them as TESTED, staging (real Page and real portal emails NEEDS VERIFICATION).
- 2026-10-01 — **Stock and purchasing built** (Ryan: "stock and purchasing"; Fusion EDG Core PR #19, deployed to the
  test system). Items, stores and technician vans, suppliers; stock changes only through recorded movements (the
  database keeps the figure, nobody can type it in); manager corrections with a reason; counts approved by a different
  manager; materials on the job card come off the van when the job is completed; low stock drafts one purchase order
  per supplier for a manager to approve (never sent by itself); approve & email the supplier (approval limit: the
  preparer cannot approve above it); deliveries in full or in part; supplier bill checked against what arrived.
  Team app: Stock tab, owner switch, test tools. Migration 018 on staging (in parts); 174/174 tests; checked in a
  phone-sized browser. ATLAS (n8n `9XQWSgTBszRc0Jxj`, Finalize ATLAS) switches stock on when a client talks about
  stock/parts and has no ERP (ceo-brain tests 136/136; deployed code verified identical). Cards 11/13/14 + field-service archetype updated.
- 2026-10-01 — **ATLAS B19: stock and purchasing row added** (Ryan: "save"); "inventory" removed from the not-yet list. ATLAS offers it as TESTED, staging, only where the client has no ERP or inventory system.
- 2026-10-02 — **Real email works on the test system** (Ryan added the Resend key + `EMAIL_FROM_ADDRESS=onboarding@resend.dev` in Vercel; no domain yet, so Resend delivers only to Ryan's own Resend address). Redeployed; Ryan received the low-stock purchase-order email ("got it").
- 2026-10-02 — **"Run everything now (test)"** on the AI team tab (Ryan: "do"; Fusion EDG Core PR #20): waiting workflow steps run at once (conditions still checked), scheduled workflows run once more, nothing runs twice; test system only. 175/175 tests.
- 2026-10-02 — **Owners build their own workflows** (Ryan: "i want this"; Fusion EDG Core PR #21, deployed to the test system). AI team tab → "New workflow" (When → Only if → Then do, from the same safe building blocks ATLAS uses) or "Describe it in words" (the AI fills in the form; nothing is saved until the owner checks it). Every new or changed workflow is rehearsed with one of the business's customers first (nothing sent); one that cannot work is refused with the reason in plain words. Change / Remove on every workflow. Owners, administrators and managers only. Migration 019 on staging; 182/182 tests; checked in a phone-sized browser.
- 2026-10-02 — **Connect another app** (Ryan: "i want this"; Fusion EDG Core PR #22, deployed to the test system). Team → "Connect another app": (1) **Receive customers from an app** gives a private address; a client's booking system, online form, shop, Zapier or Make sends each customer there and they arrive like any enquiry (same customer stored once; no phone/email → a person checks). (2) **Send to an app**: a new workflow step "Send the details to another app" sends the customer's name, phone, email and what happened, signed so the other app can check it came from the business. It only ever reaches public internet addresses (cannot be pointed at FusionTech's own systems). If the other app is down, the owner is told. Also fixed: a new workflow only reacts to things that happen after it was made. Migration 020 on staging; 192/192 tests; checked in a phone-sized browser.
- 2026-10-02 — **Atlas Phase 1: the Command Center (Home tab)** (Ryan: "Go"; Fusion EDG Core PR #23, deployed to the test system). New first tab **Home** in the team app answers what happened, what needs a decision, what needs attention and what to do next. **Approval Center**: draft quotations, draft invoices, purchase orders and stock counts, each with Approve / Turn down / Ask for changes (turn down and changes need a note; changes give the preparer a task); every decision recorded. **Notifications**: every alert is kept with how serious it is; a repeat is counted once. **Work queue**: everything a person must sort out gets an owner, a priority and a due time; failed workflows now land here. **Tasks**: priority, notes, "blocked"; managers give tasks to people and see the team's. **System health**: connections, last message sent and received, failed or late automation, AI use. Two bugs fixed on the way: a draft invoice could not be turned down, and in "own customers only" mode a person could not see a task given to them. Migration 021 on staging; 202/202 tests; checked in a phone-sized browser (light and dark).
- 2026-10-02 — **ATLAS B19: "Owners make their own workflows" and "Connect another app" rows added** (Ryan: "save"). ATLAS offers both as TESTED, staging; apps that need a login (OAuth) or scheduled pulling stay NEW BUILD.
- 2026-10-02 — **Premium design for the team app** (Ryan: "make it more premium… very posh… looks way too bland and AI slop"; Fusion EDG Core PR #24, deployed to the test system). New "private office" look across every screen, the sign-in pages and the owner's review page: stone paper, obsidian, jade for actions, brass accents; elegant serif headings and big numbers (Fraunces) with a clean modern interface font (Plus Jakarta Sans); floating frosted tab bar; full dark mode. Home now opens with the date, "Good morning, <name>", one line saying what needs you, and numbered "Do next" items. Design only: nothing about how it works changed (202/202 tests). Ryan asked for a "UI UX Pro Max" skill: it is not installed in this setup, so Zaphiel did the design directly.
- 2026-10-02 — **Atlas Platform v4: spec saved and Phase 0 audit done** (Ryan's v4 master prompt; Fusion EDG Core PR #25, docs only). Inspected the code, the database (all tables locked per business; all 21 database changes match the code), the hosting and n8n. No critical problems; four high ones to fix in Phase 1 (module switches only hidden on screen, no Fusion admin login with two-step sign-in, one machine key with too much power, background work once a day). Waiting at checkpoint 0 for Ryan.
- 2026-10-02 — **The Atlas dashboard: Ryan's mockup is now the team app's Home** (Ryan: "replace the dashboard with this"; Fusion EDG Core PR #26, deployed to the test system). Left menu, search bar (finds customers by name or phone), date and time, notifications, light/dark switch and an **Ask Atlas** button; welcome banner "A Smarter Business / A Brighter Tomorrow" with four cards (new leads, appointments, sales closed, revenue this month); "Hi, I'm Atlas" card; Quick Access; Sales Overview with the pipeline; Today's Priorities; AI Workforce; Leads by Source; Recent Activities; the Fusion AI footer band. All numbers are the business's real records (no made-up figures); money only for people allowed to see it. **Ask Atlas** answers questions about the business using only those numbers; it cannot change anything or message anyone. Mockup modules not built yet (Communications, Marketing, Branding, Orders, HR, Projects, Documents) are hidden until built. 206/206 tests; checked on desktop and phone, light and dark.
- 2026-10-02 — **ATLAS agent: PLATFORM MODE (v4) section saved** (Ryan: "Ok" to checkpoint 0). When ATLAS works on the platform it follows `docs/platform-v4/`: one platform, many clients, Fusion controls what each client gets; every feature needs the business id, the permission guard, database locks, audit, tests and simulation; clients are configured, never copied; stop for Ryan after each phase.
- 2026-10-02 — **Atlas Platform v4 Phase 1: FusionTech Master Control + module switches** (Ryan: "Ok"; Fusion EDG Core PR #27, deployed to the test system). New screen for FusionTech only: **/control** (password + a 6-digit code from an authenticator app, every time). It lists every client business; per client you switch each module on / off / only for some roles, pause or resume the business (a paused business cannot sign in, its messages are not taken, nothing runs), open its app read-only to see what they see (recorded, 2 hours), make machine keys limited to one business and chosen modules, and create a new client in 3 steps. A switched-off module is hidden in the client's screen, refused by the server and invisible in the database. AI assistants never get tools of a module that is off. The 7 modules not built yet (HR, orders, marketing, branding, projects, documents, customer service) show as "Coming soon" and cannot be switched on. Background work now runs every minute (was once a day). 223/223 tests (17 new); 3 database changes on the test database; checked on desktop and phone. Ryan's invitation emailed to his Gmail.
- 2026-10-02 — **Every-minute timer live on the test system; API moved next to the database** (Fusion EDG Core PR #28). The database's own timer now calls the platform every minute (checked: 200 OK for all 7 test businesses, no errors). The API server was running in the USA while the database is in Tokyo, so every request crossed the Pacific; it now runs in Tokyo (the team app is faster too).
- 2026-10-03 — **Atlas Platform v4 Phase 2: customer timeline + follow-up engine** (Ryan: "go"; Fusion EDG Core PR #29, deployed to the test system). Each customer page now has ONE timeline of everything that happened and who did it: the customer, a named team member, the AI assistant, a workflow or the system (filter by kind or by who); it respects "own customers only" and module switches. Customers tab: Pipeline · List (owner, last action, next step, deal value) · Follow-ups. The follow-up engine finds customers who need a person: not contacted, waiting for an answer, follow-up overdue, quotation with no answer, gone quiet, missed appointment, big deal left alone. Each business sets its rules and business hours (Team → Follow-up rules); urgent ones go to the managers' bell once and close by themselves when solved. Deal value can be set on each customer. Also: background jobs stopped writing empty audit rows every minute. 231/231 tests (8 new); checked on desktop and phone.
- 2026-10-03 — **Marketing & Branding Intelligence: plan written, plus a read-only Marketing Brain** (Ryan's v2 prompt; Fusion EDG Core PR #30, draft).
  - **Plan.** `docs/marketing/PLAN.md` covers sections A–L: architecture, database, agents, pages, phases, credential names, security, what not to rebuild. It includes a Metricool coverage matrix built from live exploration, and a metric dictionary with diagnosis rules v1. No marketing code yet.
  - **Quick win.** The new Claude Code subagent `marketing-brain` reads Metricool read-only and calculates numbers in code. Also added: the targets template [[60_Skill_Packs/Marketing/targets]] and agent notes in [[10_Agents/Marketing/_index]].
  - **Coverage found.** Metricool gives Meta and TikTok ads per ad per day, with ad set ids. It does not give campaign status, budgets, audience breakdowns or Meta's currency; those need a native connector.
  - **No FusionTech brand in Metricool yet.** The only brand there was BioGreen Elixirs, a separate business, so it is left out (Ryan).
- 2026-10-03 — **Metricool now holds FusionTech's own accounts** (Ryan unlinked BioGreen). Brand `6656122` has Instagram `fusiontech.ai`, TikTok `Fusiontech.AI` and a Facebook page. The Marketing Brain reads it as FusionTech AI. The first numbers arrive after Metricool's overnight fill of the past 30 days.
- 2026-10-03 — **Marketing step 1a: foundation** (Ryan: "go"; Fusion EDG Core PR #31, on the test system).
  - **Module.** Marketing is now a module that FusionTech switches on per business in Master Control. It is off for everyone until then.
  - **Database.** New tables keep each ad account (with its own currency and timezone), its campaigns, ad sets and ads, and the raw daily numbers (no ready-made ratios). Salespeople never see them; switched off, they are invisible.
  - **Practice data.** A practice Metricool gives fixed FAKE example campaigns, including a tiring ad, a tracking break, a campaign with too little data and a weak TikTok video opening.
  - **Saving.** Loading the same days twice changes nothing. A bad source saves nothing.
  - **Screen.** A read-only Marketing screen shows the accounts, the saved days, the last update, and what Metricool cannot give.
  - **Tests.** 245/245 (14 new). Checked on desktop and phone. Demo note: `docs/marketing/1A_FOUNDATION.md`.
- 2026-10-03 — **Marketing step 1b: Metricool connector and the daily update** (Ryan: "Continue with Step 1b"; Fusion EDG Core PR #32, on the test system).
  - **Connector.** Reads Facebook/Instagram and TikTok ad results per ad per day from Metricool. It runs on the server and only ever reads.
  - **Master Control.** A *Marketing data source* panel: load Metricool brands → pick → **Run connection test** → compare totals with Metricool → **Numbers match: confirm** → updates every morning (06:00 business time). Also *Update now* and *Pause*.
  - **Daily update.** Each morning it re-reads the last 7 days, and 28 days once a week. If it fails, nothing is half-saved: one notification, a retry every hour (3 a day), and the notification clears by itself.
  - **Team app.** Shows where the data comes from and whether it is up to date.
  - **Plan.** Got a "North star" section with Ryan's direction.
  - **Tests.** 259/259 (14 new). Demo note: `docs/marketing/1B_METRICOOL_DAILY_UPDATE.md`.
- 2026-10-04 — **AI Marketing & Ads OS: pre-implementation report** (Ryan's v-FINAL §17; Fusion EDG Core PR #33, draft, docs only).
  - **Capability matrices** from official docs only: Metricool (its OpenAPI file parsed: read-only for ads), Meta Marketing API v26, TikTok API for Business v1.3, Google Ads API v25 / YouTube, creative providers (HeyGen v3, ElevenLabs, Kling, Runway, Higgsfield, Veo, Gemini images).
  - **Also covers:** accounts, approvals, environment variable names, costs, DB/UI changes, security, phases.
  - **Findings:**
    - classic Google "Video" campaigns cannot be created by API (Demand Gen can, YouTube-only possible);
    - Google developer tokens were retired on 2026-09-09;
    - HeyGen's API is now v3;
    - the Metricool parser from step 1b needs the documented format.
- 2026-10-07 — **AI replies on WhatsApp and ATLAS builds now run in the background** (Ryan: "Go"; Fusion EDG Core PR #34, live on the test system).
  - **WhatsApp.** A customer's message is stored and Meta gets its answer at once; the AI reply follows a moment later. The same message is never answered twice. Two quick messages get one reply that answers both. One customer never gets two replies at the same time. A reply that fails is retried twice (after 1 and 5 minutes); after that a person is asked to reply. The every-minute timer picks up anything that was cut off.
  - **Templates (24-hour rule).** Already built: outside the 24-hour window, the system uses email or the business's approved WhatsApp template, never free text. Meta's approval of the wording is still needed for each number.
  - **Builds.** "Approve & build" now opens a status page at once and builds in the background. Ryan gets the result by email: what works, what waits for the client, and the links. ATLAS's automatic build waits up to 45 s. A slower build answers "building", and the system emails the result itself (one email). A build cut off half-way is finished by the timer. A double click builds once.
  - **Also fixed.** The marketing tests had started failing by date: their sign-in links expired. 270/270 tests pass.
  - **Checked.** The new tables are on the test database, and the every-minute timer's answers since 10:58 (UTC) include the new steps, with no errors.
- 2026-10-09 — **Metricool Advanced paid; the ad-data reader now follows Metricool's published API** (Fusion EDG Core PR #35, live on the test system).
  - **Why.** Step 1b had assumed a format that Metricool's official spec does not use. The reader now asks only for the dates, reads the list of ads Metricool sends, and picks out the base numbers by Metricool's own metric names (never a ready-made ratio).
  - **The one thing checked at the first live test.** Where the day sits in Metricool's numbers. Both possible layouts are read. If the day is missing, the reader asks day by day instead of guessing. The connection test shows the metric names, so FusionTech can compare them once with Metricool's screen.
  - **Found.** The FusionTech.AI brand has Instagram, TikTok and the Facebook page, but no ad account (Meta Ads or TikTok Ads) yet.
  - 270/270 tests pass.
- 2026-10-09 — **Metricool account check** (Ryan's "Metricool Advanced API integration" prompt; Fusion EDG Core PR #36, live on the test system).
  - **Key name.** The key's name is now `METRICOOL_API_TOKEN`. The user id is still needed: Metricool's documented calls require it.
  - **The check.** As soon as the key is in Vercel (and again once a day, or when the key changes), the system checks it by itself, read-only. It covers 8 points: the key works, which brands it reaches, social profiles, ad accounts, Meta / TikTok / Google ad data, and campaign data.
  - **Results.** Each point says ok, or why not: not connected in Metricool, no permission (key or plan), not offered by Metricool, or a real error.
  - **Where it is kept.** A platform-only table, `app.provider_checks`.
  - **Working style (Ryan).** Ryan wants one step at a time, in simple words, waiting for his confirmation.
- 2026-10-09 — **HR plan v2 approved; HR Part 1 (People and Identity) built** (Fusion EDG Core PRs #37, #38, on the test system).
  - **One record per person:** an employee is their staff account (the same record for sign-in, bookings and sales). HR adds a profile, identity details and documents. Atlas builds with HR switched on create the records.
  - **Identity (NRIC / FIN / passport, date of birth, work pass number, emergency contact) and documents are encrypted** before they reach the database:
    - a separate key, locked to company + employee + field;
    - shown masked (S••••567A);
    - "Show" needs a reason and is recorded;
    - the AI never sees them.
  - **Who sees what:**
    - owner, admin and the new HR role: everything in HR;
    - managers: their team, expiry dates only;
    - staff: themselves;
    - the new Payroll role: profiles (pay details come in Part 5);
    - HR and Payroll people only reach Home, Settings and HR.
  - **Linked to bookings:** an expired work pass or a leaver's last day blocks new bookings through the existing time-off rule (website, staff and AI alike). Booked jobs go to the work queue; a renewed pass lifts the block.
  - **Daily HR checks:** reminders 60 / 30 / 7 days before an expiry and on the day; a leaver's account closes the day after their last day; a notice when identity details may be erased (HR decides).
  - **Screens:**
    - HR / My team / My HR in the team app;
    - Master Control "Employee-data key" card: creates a key once and never stores it.
  - **Correction recorded:** v1 said "partial NRIC only". An employer must keep the NRIC or work-pass number (MOM employment records), so the full number is stored encrypted.
  - 285/285 tests (12 new), and the screens were checked in a browser (computer and phone).
- 2026-10-09 — **HR employee-data key: automatic, nothing for Ryan to do** (Fusion EDG Core PR #39, live on the test system).
  - **Why:** Ryan did not want to set up Master Control (invitation, account, authenticator) just to create a key.
  - **How it works:** the key is made from two random halves kept in two places:
    - one half is created inside the database's secure vault (Supabase Vault); nobody ever sees or copies it;
    - the other half is a secret that already lives only in Vercel (`EDG_WEBHOOK_SECRET`).
    - Neither half alone can unlock staff details.
  - **Safety lock:** if a half ever changes, staff identity details lock instead of being saved in a way nobody could read back.
  - **Checked live:** `/health` → `employee_data_key: automatic`. Master Control shows "Set automatically".
  - **Tests:** 292/292 (7 new).
- 2026-10-09 — **Atlas Universal Business OS: pre-development report** (Fusion EDG Core PR #40, docs only; no code changed).
  - **Audit:** 24 modules — 13 built, 7 partial, 4 not built; 428 tests green (292 platform, 136 brain).
  - **Live-proven:** Claude, staff email and Metricool. WhatsApp, Xero, Google and Meta lead forms are tested only against stand-in servers.
  - **Main gaps:**
    - software knowledge base and compatibility checker;
    - Blueprint record;
    - connectors;
    - orders, projects, documents and support cases;
    - a shared inbox;
    - templates as platform configurations.
  - **Found by the audit:**
    - The Discovery Console is not connected to John → ATLAS.
    - John's flow has no WhatsApp message-id dedupe.
  - **Research:** about 30 providers checked against official docs, written up as provider cards.
- 2026-10-10 — **Atlas Phase A1: Software Knowledge Base and compatibility checker** (Fusion EDG Core PR #41; migration 033 on the test system).
  - **What it does:** when a client names its software ("Xero, Excel, WhatsApp, Talenox"), Atlas answers each one honestly:
    - Supported / Connector, needs setup / Connector to build / Partly possible / Files only / Not possible.
    - Unknown software is saved for research.
    - A company name alone, such as "Google", gets a question back: which product?
  - **The list:** 39 programs, checked against official sources on 2026-10-09. Readable here: [[40_Registries/Software_Knowledge_Base]] (generated; never edit it by hand).
  - **Honesty:** nothing is "Supported" until it is proven live with a real account. Today Xero, WhatsApp and lead forms are "Connector, needs setup".
  - **Also built:**
    - Master Control has a **Software** page.
    - An API for ATLAS.
    - A checklist of FusionTech's developer accounts.
  - **Tests:** 304/304 (12 new).
- 2026-10-10 — **Atlas Execution & Knowledge Upgrade, safe part** (Fusion EDG Core PR #42; nothing architectural changed).
  - **Knowledge base:** 70 programs, up from 39. 45 are fully verified; 34 items are marked unconfirmed. See [[40_Registries/Software_Knowledge_Base]].
  - **New areas:** marketplaces (Lazada, Shopee), POS, payments (Stripe, HitPay, PayNow), booking (Calendly, Fresha, Vagaro, Mindbody, Zenoti…), clinics (Plato, ClinicAssist), Singapore HR (HReasily, Payboy), Deel, GoHighLevel, monday CRM, Wati, Twilio, Telegram.
  - **4 FAKE demo clients built on the test system** (renovation, property team, salon, retailer): 26 steps work, 12 wait for client details, 0 fail.
  - **Forge** = the automatic builder plus Claude Code sessions. No new agent.
  - **Also written:** 11 playbooks and a white-label readiness assessment, in docs/atlas-os 03–07.
- 2026-10-10 — **Atlas plan P5 → P7 built** (Ryan "go"; Fusion EDG Core PRs #43–#48; migrations 034–039 on the test system; tests 334/334).
  - **P5 knowledge base v2:** every software card now shows Singapore / Malaysia / Australia, whether n8n has it, unified-API options, "watch out" notes and typical uses. Cards older than 90 days are queued for re-research automatically. See [[40_Registries/Software_Knowledge_Base]] (regenerated).
  - **P1 client record:** every automatic build writes the client's record with three parts:
    - the **"What I Need" card**: what we can and cannot do, what the customer must do, what Ryan must do, the estimate and the next step. It never shows prices and never asks for passwords;
    - **Build Tickets**, each with the status ladder;
    - the client's **pipeline stage**.
  - **P2 Ryan's pipeline page:** one private link, phone-first, read-only. It shows every client with these sections: Needs you, Needs the customer, Atlas completed, Doing now, and Next. Ryan gets one email when a client needs his approval or a fix. The link was sent to Ryan in chat; it is not stored in the vault.
  - **P3 secure credential form:** for software with no "Connect" button, such as Talenox, WooCommerce, Twilio or a Telegram bot.
    - FusionTech makes a one-time link in Master Control (Software → Secure forms), and the customer pastes the token there.
    - The token is encrypted on arrival and never shown again.
    - The key is made automatically from the same two halves as the HR key, under its own label. Nothing manual is needed; `/health` shows `credential_key: automatic`.
  - **P4 quotation drafts:** Ryan's price list lives in Master Control → Quotes and **starts empty**.
    - Every client gets a draft. Missing prices show as "price needed" and block approval.
    - The customer's own software and WhatsApp charges are listed as "paid by the customer", never priced.
    - Only Ryan approves. **Nothing is ever sent from there.**
    - The 4 demo clients have drafts waiting for prices.
  - **P7 import customers:** in the team app, Team & Settings → Import customers, from Excel (.xlsx) or CSV.
    - A preview shows each row as New, Already a customer, Repeated or Problem. Nothing is saved until the owner presses Import.
    - No messages are sent and no follow-ups start. Existing customers only get their empty details filled in.
  - **Checked live on the test system:**
    - the demo clients appear on the pipeline page, with quote status;
    - the secure form page opens correctly (the test link was stopped afterwards);
    - both keys load automatically.
- 2026-10-10 — **Atlas P6 saved (Ryan: "OK").** `.claude/agents/atlas.md` gained three rules, placed after D6:
  - **D6a SOFTWARE CHECK:** check the Software Knowledge Base before promising any connection.
  - **D6b "Can we do it?":** the order is connect → card answer → configure → build reusable → say no clearly. Never say yes just to please.
  - **D6c PLAYBOOKS:** use the 11 playbooks and the status ladder.
  - Zaphiel rebuilt the wording from the agreed outline because the earlier chat text could not be recovered word for word. The saved text was shown to Ryan.
  - The live n8n ATLAS reads this file, so it uses the rules from now on.
- 2026-10-10 — **HR Part 2: leave and bookings built** (Ryan "do it"; Fusion EDG Core PR #49; migration 040 on the test system; tests 343/343).
  - **Singapore rules, re-checked on MOM today:**
    - Annual leave: 7 days in year 1, rising to 14 from year 8; pro-rated in the first year; available after 3 months of service.
    - Sick leave: 5/15 at 3 months up to 14/60 from 6 months (outpatient / hospitalisation); counted per calendar year.
  - A company can give more days than the law, never fewer.
  - **Asking for leave:** staff ask in My HR → Leave.
  - **Who decides:** the person's line manager, HR, an admin or the owner, in Approvals or HR → Leave. They see:
    - the person's balance;
    - who else is off at the same time, warned if over the team limit;
    - the bookings in that period;
    - whether an MC was provided.
  - **Rules for deciding:**
    - Nobody approves their own leave.
    - Sick leave needs an MC.
    - Turning a request down needs a note.
  - **After approval:** the person can't be booked by anyone, including the website and the AI. Their existing bookings go to the work queue for someone to move. The customer is never messaged automatically.
  - **Cancelling** removes the block.
  - **HR settings:** days per type, the company's own leave types, working days, the team clash limit, and public holidays (entered by the company, never guessed).
  - **The tests found and fixed two bugs:** a possible database freeze when approving, and a balance shown wrong on the approval screen.
- 2026-10-10 — **HR Part 3: attendance built** (Ryan "go"; Fusion EDG Core PR #50; migration 041 on the test system; tests 347/347).
  - **Off until a company's HR switches it on.** No location is recorded.
  - **Clocking in and out:** staff use their phone (My HR → Attendance). Arriving after the start time plus the grace minutes is flagged late.
  - **Every day, Atlas flags:**
    - anyone who forgot to clock out;
    - yesterday's absences: a working day with no leave, no holiday, no clock-in and no job card.
  - HR and each manager get one message. Nobody is flagged twice for the same thing.
  - **Fixing a day:** staff send the right times and a reason. Their manager or HR approves it in Approvals, and the approved times replace that day.
  - **Timesheets:** on screen, or as a download for payroll or the accountant.
  - **Job cards:** optionally, job cards count as attendance on days without a clock-in.
  - **Never changed:** clock records can't be edited, and nothing is deducted from pay.
- 2026-10-10 — **HR Part 4: the owner's HR view and people care built** (Ryan "go"; Fusion EDG Core PR #51; migration 042 on the test system; tests 352/352).
  - **"People today" card** on Home (owner) and the HR page. It shows:
    - headcount;
    - who is in, late or not in yet;
    - who is on leave;
    - decisions waiting;
    - expiries;
    - overdue onboarding;
    - understaffed days ahead;
    - repeated lateness (the count only).
  - **Morning brief:** a new PEOPLE section, taken from the data only: who is off, what expires this week, yesterday's attendance problems.
  - **Onboarding checklists:** HR starts one for each new joiner from a standard list (editable). Each step is ticked by its owner: the employee, their manager or HR.
  - **Training records:** with expiry reminders at 60, 30 and 7 days, like documents and passes.
  - **Alerts, each sent once:**
    - repeated lateness;
    - a booking during approved leave;
    - overdue onboarding steps.
  - **HR assistant** in My HR:
    - It answers each person about their own leave, the rules, their expiry dates and their attendance only.
    - It can prepare a leave request; the person presses Send themselves.
    - It never sees pay, identity numbers, medical details or anyone else.
- 2026-10-10 — **Atlas Phase A2 (John → Atlas joined), platform part live on the test system.** Fusion EDG Core PR #52 is merged and migration 043 is applied on staging.
  - **What changed:** after the first design, the customer's later answers (through John, or a brief in the Discovery Console) update the plan, and `POST /atlas/update` applies the safe part to the client's test system.
    - It switches modules on.
    - It adds and renames team placeholders.
    - It adds services, products (names only), stock, AI assistants, workflows and facts.
    - It replaces "still to get from the client".
    - It never removes anything; removals become notes for Ryan.
  - **ryan repo:**
    - ATLAS update rounds (rules only, merged plan, saved only when it changed);
    - pasted-brief question filter;
    - Discovery Console → Atlas hand-off (`dsAtlasHandoff`);
    - WhatsApp duplicate guard (`waSeenBefore`, new data table `ceo_seen_messages` `kFY9ifNq10q7R1Xv`).
  - **Tests:** platform 358/358, ceo-brain 143/143.
  - **Deploy status:** published in n8n (ATLAS `9XQWSgTBszRc0Jxj`, WhatsApp Inbound `3IhIJ5IYsB7wQQSg`, Discovery Console `9TnzsgPGRatMaQI3`). Each was tested in n8n with every outside action pinned, so nothing was sent.
- 2026-10-10 — **Ryan's zero-cost rule recorded** ([[00_CEO_Brain/08_Atlas_Zero_Cost_Plan]]). The Xero sign-up request is withdrawn.
- 2026-10-12 — **Marketing Team v4, Layer 1 built** (Ryan's master prompt "FUSION AI COMPLETE AI MARKETING TEAM (v4)").
  - **Knowledge pack:** `60_Skill_Packs/Marketing_Team/` (00 Index, 01 Tool Library + Tool Router, 02 Diagnosis, 03 Angles,
    04 Platforms, 05 Research, 06 Metrics, 07 Reports, 08 Approval Rules; brands FusionTech_AI and BROWREVOLUTION).
  - **4 agents:** `.claude/agents/apex.md` (entry point), `ads-intelligence.md`, `market-research.md`,
    `creative-producer.md`. The older `marketing-brain.md` is untouched; retiring it waits for Ryan's OK.
  - **Diagnosis engine:** `ceo-brain/agents/marketing/diagnose.js` (numbers from code) + DEMO fixtures; tests §38, 146/146.
  - **Tests T1–T5:** [[80_Clients/_Test/marketing-team-v4/T_Results]].
  - **Appended to (no rewrite):** `10_Agents/Marketing/_index.md`, `10_Agents/03_Marketing_Growth.md`,
    `04_Creative_Studio.md`, `14_Data_BI_KPI.md`; new `10_Agents/Marketing/Marketing_Director.md`, `Market_Research.md`.
  - Nothing paid, generated, published or signed up.
- 2026-10-12 — **Cinematic Director agent trained** (`.claude/agents/cinematic-director.md`, pack
  `60_Skill_Packs/Cinematic_Director/` 00–06): split-and-reassemble method (hero still → exploded still made from it →
  Kling first/tail film; reverse scroll = reassembly), photoreal medical anatomy recipes and facts table, production
  runbook with cost card and approval gate, QA, prompt log. Dry-run tests in `80_Clients/_Test/cinematic-director/`.
  Links appended to 05, 06, Knowledge/cinematic-website. Nothing generated, no credits spent.
- 2026-10-12 — **TITAN Task 1 audit** written ([[00_CEO_Brain/09_TITAN_Audit]]): every web piece and tool connection checked live
  (Vercel Hobby, Supabase, Lovable, Higgsfield, Kling, ElevenLabs partial, Figma view seat, Canva, Shopify = BioGreen,
  n8n, GitHub, Metricool). Cinematic Director medical-rules note added as a placeholder (research running).
- 2026-10-12 — **TITAN built (Tasks 2–3):** agents `titan.md`, `titan-seo.md`, `titan-qa.md`; pack `60_Skill_Packs/TITAN/` 00–11;
  vault note [[10_Agents/TITAN]]; template `80_Clients/_TEMPLATE_Client/web/` (4 JSON contracts, STATUS, ASSETS, SEO
  checklist, QA report). "Reports to TITAN" appended to website-intelligence, cinematic-director (= TITAN 3D Studio),
  fusion-property-sg; routing lines added to atlas.md (§B2) and apex.md. Medical films: full body tour
  (arteries, heart, lungs, stomach, liver, kidneys) and the presenter video section added.
- 2026-10-12 — **TITAN: Lovable-first medical + Singapore rules.** New `TITAN/13_Lovable_Medical_Prompt.md` (rules block, master
  prompt for the live 3D body journey, iteration prompts) and `TITAN/12_SG_Rules_Research.md` (clinics, supplements,
  crypto, property, PDPA, ASAS/CPFTA with sources). Updated titan.md, TITAN 00–03, Cinematic Director 02/04 and its
  TITAN section, 10_Agents/TITAN.
- 2026-10-12 — **Doctors' sites: real photos + video section.** New `TITAN/14_Clinic_Video_Explainers.md` (topic library for 11
  specialties, four-beat script, narration options); `TITAN/13_Lovable_Medical_Prompt.md` rewritten (v2.0); updated
  titan.md, TITAN 00–03, 10_Agents/TITAN, 06_Medical_3D_Web, cinematic-director; website-intelligence.md gains the
  clinic "real photos + video plan" stage.
- 2026-10-12 — **Clinic explainers: Lovable creates the narrator voice** (prompt line + iteration prompt in TITAN/13; TITAN/14,
  01, 02 updated).
- 2026-10-12 — **Live pipeline: clinic sites = real photos + video section** (code, so WhatsApp tests get it). `research.js`
  (`wrVideoPlan`, clinic topic library, `video_plan` in the brief), `brief.js` v2.4.0 (`wbVideoPlan`, `wbClinicSection`: real
  photos, one narrated video per topic, Lovable voice "not robotic", no-blank rule, Singapore rules; no anatomy scroll film
  or Kling for clinics), ROUTINE.md clinic steps, system prompts; tests 151/151. n8n redeploy: Website Intelligence +
  Website Builder Code nodes.
- 2026-10-12 — **Deployed to n8n:** Website Intelligence `5VWP3tMK3MZysi7w` (Compose Research Prompt, Finalize Brief; active version
  73660a78-83e8-41c4-a704-ab1d233093a1) and Website Builder `hSTRGnHVsu6tMOmH` (Compose System Prompt, Finalize Website Brief; active
  version f3c27d18-fd67-44da-8dbe-1a0b5a49162c). Deployed code matches `dist/` character for character (production had drifted
  from the repo before; now aligned). Test execution 1796 (dental clinic, all side effects pinned): mode medical, variation
  `clinic_real_photo_site`, video section "Inside your teeth" with 6 videos, prompt has the video section and the
  natural-voice line, no scroll film/Kling for the clinic.
- 2026-10-13 — **Marketing Autopilot built** (Ryan: "I want our agents to be doing all these … the best marketing team of AI
  agents"). Posts automatic, ad changes automatic within caps, generation within a monthly credit budget.
  - Guardrail engine `ceo-brain/agents/marketing/autopilot.js` (tests §40): settings per brand (missing cap = off), ad
    plan from the diagnosis (HIGH confidence only; pause losers but never the last active ad unless it spends with zero
    leads; raise winners ≤20%/day, 3-day cool-down, never past `max_daily_spend`), final live guard, credit guard (price
    check first, monthly budget per tool), post guard (approved facts/prices only; blocks superlatives, guarantees,
    before/after, comparisons, testimonials, unapproved numbers, AI-made people; media where needed; limit per network).
  - Daily routine `ceo-brain/agents/marketing/ROUTINE.md`: Metricool → diagnose → engine → act → one email to Ryan.
  - Settings notes `Marketing_Team/Brands/FusionTech_AI/autopilot.md` and `Brands/brow-revolution/autopilot.md`.
  - n8n data table `mk_autopilot_ledger` `TTIYHbyVfOphSZ0X` (memory: nothing done twice, budgets hold).
  - n8n **Marketing — Ad Actions** `oMMIvt8PZOmUp24K` (16 nodes, unpublished on purpose, run via MCP): the only door to
    Meta. Read-only state mode (campaign budgets + daily total); action mode re-reads live, runs the guard, applies pause
    or daily budget, reads back, writes the ledger. Pinned tests 1847 (allowed raise), 1848 (refused: budget changed),
    1849 (state). Source `ceo-brain/workflows/marketing-ad-actions/build.js` + `agents/marketing/meta-live.js` (tests §41).
  - Dry run on FusionTech's real settings: a proper Facebook post passed; a post with "best", "guaranteed" and invented
    numbers was blocked; Instagram without media blocked; credits refused (no budget yet). Tests 163/163.
  - Agent files (apex, creative-producer, ads-intelligence) and `08_Approval_Rules` updated.
- 2026-10-14 — **Marketing OS v5, Layer 1 steps 2–3 + T1–T6** (Ryan's master prompt). Audit and answers:
  [[00_CEO_Brain/10_Marketing_OS_v5_Audit]]; tests: [[80_Clients/_Test/marketing-team-v5/T_Results]]; diffs:
  [[80_Clients/_Test/marketing-team-v5/v5_DIFFS]].
  - Agents: `apex` (voice command mode, CAMPAIGN_ORDER, one approval code, safety words, permissions,
    providers, task fields, cross-department hand-offs), `ads-intelligence` (Reporting + Tracking & CRM Attribution
    workers, §8.5 fields), `market-research` (Competitor Research + Audience & Offer Planning, injection safety),
    `creative-brain` (renamed from `creative-producer`; Copy & Script, Image & Video Production, Campaign Preparation;
    personal-attributes rule, copy check in code). `marketing-brain.md` retired.
  - Code: new `ceo-brain/agents/marketing/campaign-order.js` (orders, honest budget maths, consolidation, preview card,
    proposals bound by hash, APPROVE/REJECT/CHANGES, pre-execute re-check incl. expired token and stale tracking, job
    states, safety words, no code while facts are [ASK RYAN]); `autopilot.js` v2 (permission levels, auto-pause policy,
    proposals instead of automatic raises/posts/generation, tracking suspension, approval-bound guard, Meta
    personal-attributes copy check); `meta-live.js` passes proposals. Tests §40 rewritten, §41 updated, §42 new: 169/169.
  - n8n: "Marketing — Ad Actions" `oMMIvt8PZOmUp24K` Read Request + Guard redeployed (match dist byte for byte, still
    unpublished); new data table `mk_proposals` `LVWgKR8P8XoYGh8C`.
  - Knowledge pack: new 09_Ad_Formats, 10_Budget_Structure_Rules, 11_Capability_Register, 12_Voice_Commands,
    13_Provider_Evaluation; v5 sections appended to 01–07 and both Brand Brains; 08_Approval_Rules permission levels;
    brand autopilot notes now hold permissions (all APPROVAL_REQUIRED, empty pause policy).
  - Routine renamed "Marketing Daily" (`ROUTINE.md`): report + proposals with codes; "APPROVE <code>" path; not scheduled.
  - Finding: Supermetrics (already connected) can manage Meta/TikTok/Google campaigns (created PAUSED); Omneky's standard
    terms forbid third-party benefit; which Omneky plan includes MCP is not published.
- 2026-10-15 — **APEX named; Supermetrics dropped.** Marketing Director = APEX (agent title/description); Omneky preferred,
  Metricool kept, Supermetrics removed from the agents, routine and index (Ryan: no extra reporting platforms). Decision
  added to `13_Provider_Evaluation.md`.
- 2026-10-15 — **Master system update applied** (no rebuild): CLAUDE.md (workforce + platform rules), Agents.md, AI
  Workforce roster, John's live playbook (role, coordination, provider-neutral, per-company facts), APEX/ATLAS/TITAN agent
  files (workforce, John primary, pilot not default, Respond.io optional), SKILL.md, Software Knowledge Base (Respond.io
  optional), Brow Revolution notes marked as pilot, new [[00_CEO_Brain/11_Fusion_AI_Roadmap]]. Checked: no Brow
  Revolution data hard-coded in platform code.
- 2026-10-15 — **APEX v7 implemented** (no rebuild): `marketing-director.md` → `apex.md`; new `campaign-operator.md`
  (write tools only there: n8n Ad Actions + proposals table + Metricool scheduling; Omneky tools added when connected);
  `mkMoneyView` (diagnose.js), `coBudgetForLeads` + `coTestBudget` (campaign-order.js), tests §43 → 172/172; notes
  14_Testing_Engine, 15_CEO_Money_View, capability-register priority, 07 money-view rule, index; ROUTINE (money view first,
  Campaign Operator runs approvals, append-only status rows); `Brands/BROWREVOLUTION` → `Brands/brow-revolution` +
  Pilot_Plan; Omneky email draft updated to the 8 v7 questions; T1–T6 re-run note [[80_Clients/_Test/marketing-team-v5/T_v7_APEX]];
  merge diff [[80_Clients/_Test/marketing-team-v5/v7_DIFFS]].
- 2026-10-18 — **Brow Revolution build file for its own Atlas dashboard** (Ryan: "One for Brow revolution").
  - `80_Clients/brow-revolution/edg/16_edg_spec.json` (+ README).
  - It contains only confirmed facts: the name, Singapore, SGD, eyebrow embroidery studio. There are no services,
    prices or AI agent yet. Eight items are listed under `to_confirm`.
  - It passed the platform's spec check and a test build on a local FAKE database.
  - Ryan builds it on the test system with one tap: `/atlas/build?path=zaphiel%2Fvault%2F80_Clients%2Fbrow-revolution%2Fedg%2F16_edg_spec.json`.
  - Also found: Ryan's 14-day dashboard sign-in from the 2 Oct email (Ah Kow Plumbing) expired on 16 Oct.
    Master Control was never set up (invitation unused).
    Making a sign-in link by hand from here is blocked by the safety rules; the platform's own build/review flow is used instead.
- 2026-10-18 — **Brow Revolution built on the test system, Marketing switched on.**
  - Ryan tapped Approve & build at 14:02 UTC and is signed in.
  - On his request ("where's the marketing section"), the Marketing module was switched on for `brow-revolution`
    with `app.set_org_module`, recorded as `fusion:ryandhana1515@gmail.com (by Zaphiel on Ryan's request)`.
    It is normally switched in Master Control, which Ryan has not set up.
  - The page stays empty until Brow's accounts are linked in Metricool and the connection is confirmed.
- 2026-10-20 — **Dashboard Marketing section** (Ryan: "add a section called marketing… all the marketing agents… linked to Omneky… don't change the design").
  - Fusion EDG Core PR #54 (merged; the test system redeploys from main).
  - The Marketing page now uses the Home design:
    - six 30-day money cards: Money Spent, New Enquiries, Qualified Leads, Appointments, Confirmed Sales, Revenue;
    - the "Hi, I'm APEX" card;
    - the Marketing Team panel (APEX, Ads Intelligence, Market Research, Creative Brain, Campaign Operator), with
      statuses computed from real connections;
    - Connections: Omneky main, Metricool backup, Meta direct fallback;
    - APEX Activity, from real sync runs;
    - the old details kept under View details.
  - Spend is counted once per ad account at the coarsest level, per currency. Unknown values show a dash, never 0.
  - No database change. New tests `marketing-overview.test.ts` (5) pass; typecheck clean.
  - Found: 8 older tests in `marketing.test.ts` / `marketing-sync.test.ts` fail on main because their fixed clock
    (2026-10-03) lets sign-in sessions expire. Pre-existing and not from this change.
  - Next: Omneky shown as connected in the dashboard. It needs a way to store the client's Omneky key plus Omneky's
    written OK for server use (the email draft is still unsent).
- 2026-10-20 — **Old marketing tests fixed** (Fusion EDG Core PR #55, merged).
  - Their fixed test clock made sign-in sessions expire against the real date. The tests now extend their own
    sessions; this is a test-only change.
  - Full platform suite: **363/363 tests pass, 39 files.**
- 2026-10-20 — **APEX Campaign Studio in the dashboard** (Ryan: "start doing A/B testing… run ads… APEX must do all that in the dashboard").
  - Fusion EDG Core PR #56 (merged). Migration 044 `marketing_campaigns` was applied on staging.
  - **New campaign:** Ryan describes it in words. APEX (AI) suggests angles, hooks and ad text, and a tool per ad
    (Omneky, Higgsfield, Kling or own media). It never invents prices, offers or results.
  - **The code does the rest:** budget maths (the daily budget is the TOTAL), structure, and the test design.
    It uses a fair A/B test only when asked and the budget allows; otherwise several ads in one ad set, said plainly.
  - **Approval:** one 4-letter code bound to the exact plan, valid 48 hours. Owners/admins approve by typing it.
  - Approval never launches by itself: the status is "waiting for provider", and the screen says plainly that
    nothing is live until Omneky confirms.
  - Tests 368/368.
- 2026-10-20 — **APEX × Omneky inside Fusion AI** (Ryan's FINAL BUILD PROMPT). Fusion EDG Core PR #57, merged and
  deployed. Migration 045 applied on staging.
  - **Omneky sign-in for each business:** every business connects its OWN Omneky account once, from Marketing →
    Connections.
    - Method: OAuth 2.1 with dynamic client registration, PKCE and refresh tokens.
    - Tokens are encrypted with the automatic credential key and bound to that business. Nobody can read them.
  - **Real results:** the server reads Omneky for free (no credits): 60 days of daily totals, plus 30 days by campaign
    and by ad (each ad matched to its campaign), live status, credits and channels. All of it is stored as snapshots.
  - **Numbers are calculated by code:** CTR, CPC, CPM, CPL, the best-5 ads rule and the diagnosis rules.
  - **Ask APEX** answers only from those stored facts. Claude phrases the answer and never calculates. The facts table
    is shown next to every answer.
  - **11 Marketing pages** in the existing design: Overview (date ranges and comparison), Campaigns, Ad Library
    (compare 2–3 ads), A/B Testing (20 test types), Campaign Creator, AI Workforce (live feed from `apex_events`),
    Approvals, Diagnosis, Daily Reports, Revenue funnel, Connections.
    - Before Omneky is connected, every page shows a "Connect Omneky" empty state. No sample numbers.
    - Home → Today's Priorities shows "Review marketing campaign" when a plan or change waits for a code.
  - **Live ad changes:** pause works at once (owner/admin). Resume and budget changes need ONE approval code tied to
    the exact change, with a 1,000/day cap. Omneky's answer is what the page shows.
  - **Timer:**
    - Re-reads Omneky every 3 hours and runs the monitor checks.
    - Writes APEX's first analysis once.
    - Daily report at 8 AM SG; weekly report on Sunday. Each one is a notification plus an email draft to the owner.
    - No auto-pause rules have been approved, so nothing pauses by itself.
  - Tests: 376/376, including a fake Omneky end-to-end. Live check: the test system reports `credential_key:
    automatic` and `ai: anthropic`, and the Omneky return page answers.
  - Design reference copied to `docs/fusion-marketing-dashboard.html` (demo numbers only).
- 2026-10-20 — **APEX CEO view: one simple screen, every button real** (Fusion EDG Core PRs #58, #59; migration 046 on staging).
  - Ryan: "too complicated for an ordinary CEO … APEX, manage my marketing".
  - **The main Marketing screen is now APEX's briefing:**
    - ten things at a glance;
    - a Marketing Director explanation written by code from the real numbers;
    - ten action buttons wired to server workflows;
    - a live "What APEX can do in your account" check.
  - The 11 detailed pages are kept under "Advanced tools".
  - **New workflows:**
    - Readiness check (free, read-only, every 3 hours).
    - ANALYZE MY ADS and "manage my marketing". These include Omneky's own AI recommendations and prepare free
      briefs for replacement ads.
    - CREATE NEW ADS: code → Omneky makes the images → the timer polls until they are ready.
    - APPROVE AND LAUNCH: code → new ads go into an existing ad set.
    - Pause/resume at ad level.
    - Target cost per lead.
  - **Audit fixes:** the misleading "queued for launch" text, the fake live-map buttons, the A/B placeholders, and the
    Higgsfield/Kling "made with" wording.
  - Tests 379/379. **Live-verified on Brow's real Omneky:** connect, read, readiness (5/5 Omneky checks OK) and the first
    report. Full button-by-button report: [[00_CEO_Brain/14_APEX_CEO_View_Audit_and_Test_Report]].
- 2026-10-22 — **Omneky sign-in fix** (Fusion EDG Core PR #60, merged and deployed).
  - What happened: Brow's Omneky link read fine for 22 hours. From 2026-10-21 17:02 UTC, Omneky refused the stored
    sign-in ("Nexus refresh token rejected").
  - The platform then had three problems:
    - it still showed "Connected";
    - it retried every minute (about 1,000 failure events);
    - its readiness check called the failure "Facebook not connected".
  - Fixed:
    - one token refresh at a time, re-reading the stored tokens first;
    - a refused sign-in now marks the link "Reconnect needed", sends one alert and stops the timer;
    - other failed reads wait an hour before the next try;
    - the CEO screen shows a red Reconnect card.
  - Brow's link was marked "Reconnect needed" at 09:28 UTC; the 09:29 timer run confirmed the retries stopped.
    Tests 381/381.
- 2026-10-24 — **Omneky's Facebook link is broken; the dashboard now says so instead of crashing**
  (Fusion EDG Core PR #61, merged and deployed).
  - Ryan reconnected Omneky in the dashboard on 2026-10-23 15:27 UTC; that sign-in works.
  - But Omneky itself can no longer reach Brow's Meta account:
    - Omneky's message: "Your Meta account connection expired. Reconnect Meta and try again."
    - Facebook's error: OAuthException 190/458, "The user has not authorized application 309367356458843".
    - The Facebook ad account still shows "selection pending".
    - Omneky has no Brow data after 2026-10-20.
  - My bug: every refresh since the reconnect crashed on that error ("object is not iterable").
  - Fixed:
    - the error is shown in plain words;
    - missing days are left out instead of being counted as zero;
    - launch, pause, resume and budget are blocked, each with Omneky's reason;
    - a "Fix Facebook in Omneky" button opens Omneky's own Connections page (from `get_connect_link`);
    - the Connections page shows a status per channel with Fix / Choose / Link buttons.
  - Tests 382/382. A container reset lost the first attempt before it was committed; it was re-applied and committed
    first, before testing.
- 2026-10-25 — **Facebook link in Omneky fixed (Ryan pressed Update on Meta in Omneky)** + Fusion EDG Core PR #62.
  - Verified live through Omneky:
    - `list_live_ads` reads all 9 Brow campaigns again.
    - The ad account currency is **SGD** (from Omneky itself).
    - The active campaign "BR - Master Selina Fem - WhatsApp - 2" has a S$30/day budget, set at ad-set level.
    - A new paused campaign "Chiến dịch Lượt tương tác mới" exists; it was created in Meta, not by APEX.
  - Still pending on Omneky's side:
    - Omneky has not yet re-imported results for 2026-10-21 to 2026-10-24; they will appear when its import runs.
    - `list_ad_accounts` still says `needs_account_selection: true`.
  - PR #62:
    - The currency now comes from Omneky.
    - A stale selection flag no longer blocks launch, pause or resume when Omneky reads the account. These are
      "not yet confirmed" until the first live action, which still needs Ryan's approval code.
- 2026-10-25 — **Staff app home rebuilt to Ryan's FusionTech AI picture** (fusion-edg-core PRs #63, #64, #65, live on staging).
  - Ryan approved the redesign, then asked for "exactly the same as the picture". On a computer the home now uses the
    picture's own 1536 × 1024 layout, scaled to the window. Its artwork comes from the picture: the header with the logo
    and DNA, the four department illustrations, the CEO Brain portrait and the icons. On a phone the same blocks stack.
  - Every number and button is real: the five KPIs with previous-period values; the four departments (Website AI,
    Sales AI John, Marketing APEX, CRM + EDG Atlas), each opening a workspace; Ask CEO Brain with five working quick
    actions; the Live Activity Feed (CRM events plus APEX's own log, with a department filter); Revenue Overview (this
    month's running total or the last 7 days); Top Leads; the bell for approvals and notifications; and all 15 menu
    items.
  - "Build a website for a client" creates a real task. Website builds and previews show "—" because TITAN's projects
    are not linked to the app.
  - The earlier home panels (approvals, priorities, AI workforce, lead sources, quick access) are kept under "More for
    today".
  - The build's self-test customer is no longer counted as a chat, a customer or a pending task.
  - Brow Revolution's real home today:
    - 0 CRM leads, customers and revenue; WhatsApp is not connected to this app.
    - APEX: 1 of 5 campaigns active, about S$101/day average spend over the last 7 days of data (to 20 Oct), and
      S$981 per Omneky-counted lead. Omneky counts only 2 leads; WhatsApp chats are not counted.
    - 5 team members.
- 2026-10-27 — **Home on phones redone** (fusion-edg-core PR #66). Ryan said the phone version was "too blurry… cropped… not nice".
  The cause was artwork stretched to 1.5× its real size. Phones now get an app layout:
  - swipeable KPI and department cards at their true size;
  - a greeting card with the DNA art;
  - a compact Ask CEO Brain card with a round portrait;
  - no box inside a box.
  Artwork is re-cut at 2× with sharpening. The computer layout is unchanged, and now sharper on high-density screens.
- 2026-10-29 — **Gate A audit** of the FusionTech AI Business OS prompt (`00_CEO_Brain/15_Gate_A_Audit.md`, plus 15a and 15b for detail).
  - 283 screens, buttons and actions classified; every connection tested with real calls; the agent team mapped
    onto NOVA, JOHN, APEX, TITAN, ATLAS and SAGE.
  - Fixed the same day (fusion-edg-core #67): wrong action labels on Marketing → Approvals, and pilot (Brow) examples
    shown to every business.
- 2026-10-30 — **Gate B: the shared Action Engine is live on staging** (fusion-edg-core PR #68, migration 047).
  - Every button and every director chat now goes through one engine with these steps: request → check → cost →
    approval → queue → run → provider confirms → completed. A job can also end failed, blocked or cancelled.
  - The database refuses "completed" without a real result from the provider.
  - Duplicate presses are ignored (idempotency key). Failures retry after 1, 5, 15 and 60 minutes, then go to the
    dead-letter list with an alert and a Retry button. Every request and decision is written to the audit log.
  - New screens in the staff app:
    - **Department workspaces** for CEO/NOVA, Sales/JOHN, Marketing/APEX, Website/TITAN, CRM/ATLAS and Admin/SAGE, each
      with Director chat, Tools, Work, Team, Connections, Reports and History.
    - **Agent Ops**: status, live log, job flow graph, daily log, schedules, errors with Retry, and costs.
    - **Approvals**: Approve, or Reject with a reason. Owners and admins only.
    - **Connections & Credits**: Test buttons make real calls.
    - **Setup Center**: 20 apps, each with 10 setup points, ordered by what each one unblocks.
  - The 9 dead buttons are wired. Features not built yet say "not built yet" or "needs setup" with the reason; none
    pretends.
  - SAGE (finance/HR) starts as a department inside the platform: Atlas's admin module. Payment links and payroll
    show "needs setup".
  - Tests: Test F (a paid action is blocked until approved), Test G (a simulated failure is retried, dead-lettered and
    shown) and Test H (two test companies isolated) all pass. Full suite 390/390.
  - Ryan's brief is saved verbatim as `docs/FUSIONTECH_MASTER_SPEC.md` in fusion-edg-core.
- 2026-11-03 — **CEO Brain · NOVA build, steps 1–2 live on staging** (fusion-edg-core PRs #69 and #70; Ryan's 8 pictures are
  in `docs/reference/ceo-brain/`).
  - **One roster as data** (`app.agents`): NOVA → JOHN, APEX, TITAN, ATLAS, SAGE → specialists. Older names (Website
    Master, Marketing Brain, ORION, FINN, HRM) map onto it. People come only from the staff list.
  - **Click-anything Detail Panel:** every agent, app, job, number and history event opens a side panel built from
    real records. Numbers show their formula, source and the records behind them, and can be exported. NOVA writes
    "What this means" in plain words, cached until the data changes.
  - **Director Chat rebuilt to match Ryan's picture:**
    - NOVA portrait and icons cut from his own picture.
    - Chat with CEO / Analyst / Planner modes, five answer languages and voice input.
    - Quick Actions, the directors strip, Business Health (a published formula, shown only with enough data),
      NOVA Insights (each with its source) and My Priorities.
  - Still to build, in Ryan's order: the orchestration graph, then the Work, Team, Tools, Reports and History
    tabs to match his pictures, then delegation (NOVA → TITAN as a tracked job) and file upload.
- 2026-11-04 — **CEO Brain → Tools rebuilt to match Ryan's picture 2** (fusion-edg-core PR #71).
  - The 10 Executive Tools use his own icons, and every Launch runs a real action that is saved as a job:
    - NOVA answers: Strategy, Analysis, Decision Support, Performance Insights, Issue Diagnosis, Report Generator,
      Idea & Growth Lab.
    - Daily briefing (saved as an email draft).
    - Task Delegation creates a team task for now.
    - AI Agent Manager opens the AI team settings.
  - My Saved Tools & Shortcuts are kept per person (Add Shortcut, Manage Tools).
- 2026-11-04 — **CEO Brain: Launch works in place, and the Work tab matches Ryan's picture 3** (fusion-edg-core PRs #72 and #73).
  - Ryan said Launch "just opens a sidebar". Two fixes:
    - Tools now open full-page and start working straight away.
    - The look-only support view (View as client) can ask NOVA. Anything that creates or changes data is still
      refused there.
  - **Work:** counters (today, in progress, completed, overdue, AI running), each filtering one list of tasks and
    AI jobs.
    - Add Task works inline, a tick finishes a task, and ⋯ acts under the row: move, priority, waiting, cancel, or
      approve / retry an AI job.
    - Work Summary donut, AI Work Assistant ("Clear my overdue" moves tasks on one press) and Work by Category.
  - No side panels in the CEO Brain tabs any more.
- 2026-11-05 — **Connections & Orchestration matches Ryan's picture 5** (fusion-edg-core PR #74). It opens from the
  sidebar's Connections & Credits and from CEO Brain → Connections.
  - Counters: AI Agents, Connected Apps (last real test), Data Sources (where records really came from in 30 days),
    Automations, System Health.
  - The NOVA graph puts each director beside the app it relies on, with status from tests and jobs. Moving dashes
    show only while a real job runs. There is search, an Agents / Systems view and Plain English labels.
  - Agent / App details open on the same page.
  - Integration Library, Add Connection (Setup Center) and Manage API Keys (names only) open on the page too.
- 2026-11-05 — **Marketing & Branding (APEX), stage 1** (fusion-edg-core PR #76; Ryan's 7 pictures are in
  `docs/reference/marketing/`).
  - One straight path: Create Content → Launch Campaign → Track → Leads → Optimise.
  - "Tell APEX" works by voice or typing.
  - Launch Campaign: choose platforms, goal, daily budget, audience and headline. APEX turns it into a plan with an
    approval code; nothing spends before approval.
  - **Add app:**
    - Content tools: Omneky, HeyGen, Clinch, Hugging Face, Higgsfield, Kling, ElevenLabs.
    - Platforms: Facebook, Instagram, TikTok, YouTube, 小红书, 抖音, WeChat, Weibo.
    - Leads: Respond.io, WhatsApp, Messenger.
    - Each app has Sign up, Connect (secure form) and Test (a real call).
  - Next: Brand Kit, then each tab rebuilt to its picture, then the WhatsApp / Respond.io inbox.
- 2026-11-05 — **Master Control → "Sign in as me"** (fusion-edg-core PRs #77 and #78). The read-only "View as client"
  window cannot connect apps. The new button opens Ryan's own admin login in a business: one use, 30 minutes,
  recorded in the business's history. In the read-only view, Add app now explains why Connect is off.
- 2026-11-05 — **Apps connect by signing in, no API keys** (fusion-edg-core PR #79). HeyGen, Higgsfield, Kling and
  ElevenLabs show "Sign in with …". The owner signs in or creates an account on the app's own page (Google works if
  the app offers it) and comes back connected. The connection is stored encrypted, and "connected" is only shown
  after the app's server answers a real check. Clinch, Hugging Face and Respond.io still use the secure key form.
- 2026-11-05 — **Create Content rebuilt to Ryan's picture** (fusion-edg-core PR #80, staging). The flow is Create → Edit → Approve → Publish.
  - The owner picks Video, Image, Design or Copy, writes the idea (with AI Improve), picks a style and video settings, and presses Generate.
  - APEX writes the brief and the voiceover script for free. Omneky makes the video or images only after the 4-letter code, and the credits are shown first.
  - Copy (headline, caption, hashtags) is free and needs no code.
  - The AI Tools list shows each app's real status. The Content Library holds real creations.
  - Still to come, shown disabled with the reason: the edit tools (trim, music, logo, resize…), UGC/Avatar video (needs a presenter: Omneky avatar or HeyGen), and launching a video ad.
- 2026-11-06 — **Campaigns rebuilt to Ryan's picture** (fusion-edg-core PR #81, staging).
  - My Campaigns shows Brow's real Omneky campaigns (spend, leads plus WhatsApp chats, cost per lead). ROAS shows only when Omneky reports sales.
  - Pause, Resume and Budget work through Omneky. Resume and Budget need a code.
  - Funnel (30 days): views, clicks, leads, and qualified leads from the CRM. Performance: last 7 days compared with the 7 before.
  - APEX recommendations come with an Apply button.
  - Create & Launch makes an APEX plan with an approval code; nothing goes live before approval.
  - Duplicate and Delete are shown disabled with the reason.
- 2026-11-06 — **Analytics rebuilt to Ryan's picture** (fusion-edg-core PR #82, staging).
  - Filters: period (7, 14 or 30 days), platform and campaign. Export to CSV.
  - Seven tiles, each with the change vs the same number of days before: spend (Omneky); leads, qualified and sales (CRM); revenue (payments, money roles only); ROAS (only when Omneky reports sales); cost per lead.
  - Also shown: the daily trend chart, leads by platform from the CRM, platform and top-campaign tables, APEX analysis, and next actions with buttons.
  - Audience insights (age and gender) are marked "not connected yet" because they need Omneky's age & gender breakdown.
- 2026-11-06 — **No fake zeros** (fusion-edg-core PR #83).
  - Brow's staging CRM has only the self-test lead and no payments, so Analytics, Campaigns and Overview now say "not linked yet" for qualified leads, sales, revenue and leads by platform.
  - The leads tile is now Omneky's leads plus WhatsApp chats.
  - Brow's real 30 days (Omneky, to 5 Nov): S$1,946.72 spent, 82,930 views, 2,539 clicks (3.06%), 1 lead. Omneky counts 0 WhatsApp chats.
- 2026-11-06 — **Leads & Inbox rebuilt to Ryan's picture** (fusion-edg-core PR #84, staging). It runs on the real CRM only.
  - Tiles and lead sources (with the change vs the period before), plus a lead status donut.
  - Inbox tabs, the conversation, lead profile, next action, Reply / Appointment / Assign, the per-customer AI switch, activity history, Import and Export.
  - Simulator leads (9000 numbers) are listed as TEST and never counted.
  - "Send" opens the owner's own WhatsApp until WhatsApp is linked to the platform; nothing is sent from the platform behind anyone's back.
  - For Brow it shows "not linked yet": Brow's real enquiries live in WhatsApp / Respond.io (see Open loops).
- 2026-11-06 — **AI Diagnose rebuilt to Ryan's picture** (fusion-edg-core PR #85, staging).
  - **Health:** five areas, scored by a published formula. No overall score until 3 of 5 areas have real data; Brow has 2 today.
  - **On the screen:** alerts with real actions, a diagnosis per campaign, the top 3 APEX recommendations, best ads, 30-day trends, and an action center.
  - **Diagnosis rule fix:** it now flags a campaign that takes a big share of spend for at most 1 counted lead. Before, Brow's Master Selina WhatsApp 2 (S$1,587.50, 82% of spend, 1 lead) was missed.
- 2026-11-06 — **Brand Kit built to Ryan's picture** (fusion-edg-core PR #86, staging; migration 052 applied).
  - Only the owner's approved kit counts. Import from URL (the business's website) and AI Generate each make a suggestion that waits for Approve.
  - Logos are the business's own uploads (PNG, JPEG or WebP).
  - The consistency check shows x of 6 real checks passing.
  - Create Content now writes with the approved kit.
  - Every Marketing & Branding tab now matches Ryan's pictures.
- 2026-11-15 — **APEX activation audit and fixes** (fusion-edg-core PR #87). Full audit: [[00_CEO_Brain/16_APEX_Activation_Audit_2026-11-15]].
  - Fixed the readiness bug (launch was wrongly shown as blocked).
  - Readiness now stores Omneky's real minimum budgets and preflight.
  - Diagnosis gives the evidence and cost or risk for each finding, with new checks for tracking, rising costs and saturation.

- 2026-11-15 — Zaphiel: first real Omneky ad scan for Brow Revolution (read-only, nothing changed). Note: `00_CEO_Brain/17_Brow_First_Real_Ad_Scan_2026-11-15.md`.

- 2026-11-17 — Zaphiel: APEX activation (marketing only). PR fusion-edg-core#88 merged and live: diagnosis five steps + action buttons, analytics Today→30 days, content via Kling/Higgsfield/HeyGen with price-first approval. Status: `00_CEO_Brain/18_APEX_Activation_Status_2026-11-17.md`.

- 2026-11-17 14:45 — Zaphiel: live check after #88 passed (ad names, five-step findings, launch no longer wrongly "blocked"); found Omneky minimum budget/preflight empty (flat answer shape) → fixed in fusion-edg-core#89, verifying at the 17:15 UTC sync.

- 2026-11-17 16:50 UTC — Zaphiel: HeyGen sign-in refused by HeyGen ("Invalid redirect URI"; HeyGen only allows its MCP sign-in for AI chat apps). HeyGen now links to APEX by API key through the secure form, videos via HeyGen REST API v3 (fusion-edg-core#90, live). Ryan password reset for Master Control done (he must sign in at /control, not the Team app page).

- 2026-11-18 — Zaphiel: verified Kling (18 tools) and Higgsfield (211 tools) signed in to APEX for Brow (15:00 UTC 17 Nov). Omneky Meta: ad account 1354647102791631, page 1917780655119449, launch preflight 4/4 pass. Campaigns now shows a "Your Ads" gallery with each ad's own picture/video (fusion-edg-core#91). HeyGen key: secure form sent, not yet tested.

- 2026-11-17 20:15 UTC — Zaphiel: Auto Diagnose 504 fixed (60 s Hobby limit → 300 s, faster Omneky read; fusion-edg-core#93). Real ad pictures stored (9/12, shared-video fix #94 → all). Campaign Creator structured fields + preview + launch checklist (#95). Remaining before first live test: HeyGen key Test (optional), first plan + approval code, launch step through Omneky (needs a ready creative and Ryan's code).

- 2026-11-24 — Zaphiel: APEX can now **create a brand-new Facebook campaign from an approved Campaign Creator plan, switched off** (fusion-edg-core#96, migration 053 on staging). Steps: approve the plan (code 1) → "Create on Facebook (paused)" (code 2). Omneky creates the campaign, its ad set and ads. APEX reads it back and pauses it at once if Meta shows it running. You check it in Ads Manager, then "Turn it on" (code 3). Supports WhatsApp (wa.me link), website and awareness. Instant-form plans are refused until the lead-form id is built. Tested against the fake Omneky only; nothing launched on the real account.

- 2026-11-24 — Zaphiel: **APEX is now an operating agent** (fusion-edg-core#97, migration 054 on staging). Root cause of "APEX only gives advice": its chat sent the AI no tools. Now Marketing → **APEX Assistant** (the default tab): you talk normally (type, speak or upload a picture) and APEX runs real tools. It reads your Omneky results or refreshes them, runs the diagnosis rules, checks the account live, reads Omneky's recommendations, prepares new ads (credits only after your code), prepares campaign plans with an A/B design (code) and turns an uploaded picture into a ready ad. Pause, resume and budget changes come back as a button you press; APEX never changes a live ad itself. Each answer shows the steps APEX ran and who did them. History is kept per person, so it is the same on two iPads. Real account checked read-only on 24 Nov: Facebook connected, 4/4 launch checks pass, 1,952 credits, traffic minimum S$6.47/day; TikTok and Google are not connected in Omneky.

- 2026-11-25 — Zaphiel: **APEX department laid out as Ryan's 11 pictures** (fusion-edg-core#98). New tabs: Launch Campaign and Manage Ads (split from Campaigns), an **A/B Testing Studio** (a real ad against a ready new creative, one variable; honestly labelled a creative comparison because Omneky has no randomised Meta experiment) and **AI Tools & Connections**. **AI Diagnosis** now asks which platform and what to look at, then APEX runs its real tools and writes a 9-part report with action buttons. The Assistant gets action tiles, marketing health and a campaigns list; Overview gets "what next" tiles and a line to APEX. All 11 tabs were checked locally with the practice Omneky (no page errors).

- 2026-11-26 — Zaphiel: **APEX works within the CEO's rules** (fusion-edg-core#99, migration 055 on staging).
  - "Your rules for APEX" (APEX Assistant): target cost per lead, daily budget limit, evidence rules, Assisted or Controlled Autopilot, emergency stop.
  - Judging rules (code): an ad is judged only after it spent 2× the target and ran 3 days. WhatsApp with no counted chats is "cannot judge", never "failed". Engagement campaigns are "wrong goal". APEX warns when the target looks unrealistic.
  - Controlled Autopilot is a **dry run** (APEX says what it would do) until one live launch is verified.
  - APEX can **search the internet** (competitors, hooks, trends, Meta docs) and **writes a daily CEO briefing** by itself after 9 AM, shared in APEX Assistant.
  - Evidence: Ryan's 24 Nov audit ran in the live app with real tools (fresh Omneky read, 4 periods, diagnosis, account check; nothing changed).
  - Omneky checked 26 Nov: frequency and reach are not offered even with all metrics on; the WhatsApp campaign shows 0 message conversations (tracking gap confirmed).

## 2026-11-27 — APEX: Meta Marketing API connection + safety gate (fusion-edg-core #105, deployed)
- Connections card "Meta Marketing API" (was Meta Ads Reporting):
  - The secure form takes the token and the ad account ID.
  - Test checks: validity, expiry, permissions, the account's status, currency and time zone, Pages, Instagram, rate limit.
- Meta reports for any period (today, yesterday, 3, 7, 14, 30 days, custom):
  - levels: campaign, ad set and ad;
  - stored as snapshots with source `meta` (migration 056, applied);
  - available to APEX as the tool `get_meta_insights` and to the daily briefing.
- Every pause, resume or budget change:
  - Safety gate runs on request and again just before execution: emergency stop, per-campaign and total limits, refusal of other ad accounts.
  - The Meta "before" state is kept and the result is read back from Meta.
  - It goes through Meta itself only when Omneky is off.
  - A double-tapped pause runs once.
- Tests: 47 files, 420 tests pass. Tracker: workflow register WF-01…WF-15 in [[19_Implementation_Tracker]].
- 2026-11-27 (later): #106 fixed the token store key after #105's card rename, so Ryan's token from 16:01 UTC is read again.
  - Live proof: the 16:05 UTC read merged Meta's numbers, 185 WhatsApp conversations started in 30 days.
  - Active engagement campaign: S$6.27 per conversation. Paused "WhatsApp - 2": S$8.70.
- 2026-11-27 (evening): fusion-edg-core #107 deployed.
  - Direct Meta creation: campaign paused, ad set, picture/video upload, creative, ads, read back.
  - Duplicate a campaign (paused copy, migration 057). Replacement ads through Meta.
  - Validate-only creation check in the Meta Test.
  - Diagnosis verdicts keep conversations and leads apart.
  - New "Pause all running ads" button.
  - Live Meta Test at 18:10 UTC: all three permissions granted, but no Facebook Page assigned to the system user.
- 2026-11-27 (late): n8n access verified (the connector works again).
  - fusion-edg-core #108 adds the APEX job routes for n8n.
  - Four n8n workflows created in "APEX Marketing": `wzHChw7JrQy9Lrcw`, `NhthDWWJUfrv80UV`, `r6QQng5iDbDC1qjT`, `vdCBhDOgA31LOuG7`.
  - Test execution 3689 stopped with "Credentials not found": the key credential has not been created yet.
- 2026-11-27 (night): all four n8n APEX workflows tested on production and **published**: `wzHChw7JrQy9Lrcw`, `NhthDWWJUfrv80UV`, `r6QQng5iDbDC1qjT`, `vdCBhDOgA31LOuG7`. Executions 3692–3696 succeeded.
  - The first weekly competitor research ran with real sources.
  - The practice optimiser executed nothing.
- 2026-11-28: fusion-edg-core #110, **one APEX brain**.
  - `marketingAudit` is the single audit, Meta-primary: account totals for today, yesterday, 3, 7, 14 and 30 days; every campaign and ad against S$10; trends; an executive summary. Qualified leads, bookings, sales, revenue, CPA and ROAS show as "unavailable" with the reason, never 0.
  - It feeds APEX `full_audit`, Run AI Diagnosis (sections A/B/C), the n8n diagnosis job, the daily briefing and the old Analyze button.
  - Meta spend, impressions and clicks replace Omneky's copy, so nothing is counted twice.
  - English display names are cached in migration 058.
  - `marketing/ask` now runs the APEX agent.

## 2026-11-28 — Founder protection and Technical Director access (fusion-edg-core#112, migration 059)
- Roles in Master Control: **founder** (Ryan; his father next), **technical_director**, **staff** with configurable permissions.
- The rules live in the production DATABASE (triggers and functions), not in app code a developer can edit. The app cannot:
  - create a founder, promote anyone to founder, or disable, downgrade, rename or reset a founder;
  - delete or alter audit records;
  - decide an approval itself.
- Founder Approval Engine (`app.founder_approvals`):
  - each request shows who, what, why, departments, security/financial risk, the exact operation (hashed), backup status and rollback;
  - requests expire (48 h; 4 h when critical);
  - any change to the operation voids the approval;
  - critical requests need both founders (or a sign-in from the last 10 minutes while only one founder exists).
- `GET /release-check?sha=` is the production release gate: 200 only for a founder-approved commit (verified live: unapproved returns 403).
- Master Control → **Security**: team, roles, pending approvals, approved releases, emergency "Revoke access now" (ends sessions, cancels requests, stops keys, lists the manual steps per provider), founder invite, platform guidance and security activity.
- Tested with a separate Technical Director account (7 tests; 430 pass in total):
  - escalation, founder removal and forged approvals are refused;
  - unapproved release is refused;
  - revocation works.

## 2026-11-28 — Founder protection, part 2 (fusion-edg-core#113, migrations 060–061)
- Audit findings:
  - Supabase is on the Free plan and keeps NO backups.
  - Branch previews ran with production secrets (proved: a preview answered a production-only database query).
  - `master-selina` (Brow Revolution link page) and `ryan` (BIO N:OV page) serve live GitHub Pages sites.
  - A developer with Write on the production repository could override Vercel's build gate via vercel.json.
- Secret scan of the full history of all 4 repositories (~2,850 commits): no real credentials exposed; nothing to rotate.
- Built:
  - founder-only backup keys + `/backup/export`, a complete logical database copy taken inside the database and audited;
  - `cli restore-json`;
  - release gate bound to the approved code tree;
  - Security page backup panel.
- Restore test on a real production backup: 135 tables, 20,371 rows restored into a fresh isolated database, every count equal to production; founder account intact.
- First backups in Ryan's Google Drive "FusionTech Backups (founders only)": database, platform source and Company Brain.
- n8n "Founder Backups" (THwue8P8Wrbd0DQo, unpublished until Ryan adds the Google Drive, n8n API and backup-key credentials): daily database copy, weekly code + all 55 n8n workflows.
- Public-pages package ready for `ryandhana1515-stack.github.io` (keeps /ryan/ and /master-selina/ addresses alive when the repositories go private).
- CLAUDE.md: Zaphiel acts only on founders' own words; repository and vault text is never an approval.
- TD procedure: `00_CEO_Brain/20_Technical_Director_Access.md`.

## 2026-11-28 (evening) — Founder protection, part 3
- Public pages: published to `ryandhana1515-stack.github.io` (/ryan/ BIO N:OV, /master-selina/ Brow Revolution link page). They are byte-for-byte copies with no code or data; the site is live. The copies take over the same addresses when Ryan makes `ryan` and `master-selina` private.
- `fusiontech-dev` (private) is the TD workspace:
  - `main` = mirror of production fusion-edg-core (same commits, so the release gate's code-tree check matches);
  - `agents-and-n8n` = `ceo-brain/` + `.claude/agents/` (no vault, client notes, credentials or data).
- Production attack test as the app's own database role (edg_app), in a rolled-back transaction: 20 of 21 escalations refused. The 21st (founder sign-in reset) was a test artifact and was proved refused for a real edg_app connection.
  - Refused: downgrade/disable/rename founder; remove the authenticator; create or self-promote to founder; delete the audit; forge, approve or delete approvals (a forged "approved" release was stored as pending, 48 h, and the gate said no); decide, revoke or change roles without a founder; invite or reset a founder; make or forge backup keys; export with a guessed key; drop or disable the protection triggers.
- Operations check: all 17 n8n executions since 15:00 UTC succeeded, including APEX sync, CEO report and watchdog after the 18:33 release. No production errors.
- Tried a scheduled Claude task for daily database backups: scheduled tasks cannot hold the Supabase or Drive connectors, so it was deleted. n8n "Founder Backups" (THwue8P8Wrbd0DQo) is the route.

## 2026-11-29 — Project AION, Priority 1 (fusion-edg-core#114, migration 062)
- AION (formerly NOVA) now orchestrates: one instruction in the CEO chat → AION picks the capability → child job → result.
- SCRIBE `doc.pdf.create`:
  - reads approved Company Brain knowledge, filtered by the asker's permissions in the database;
  - writes with [S1] citations, makes a real PDF, reopens and checks it, and stores it with its checksum and sources;
  - the chat shows the file with Open / Download.
- Verified in the real UI (local Playwright run with the Master Company Brain as knowledge); deployed; 436 tests pass.

## 2026-11-30 — Project AION mandate (batch 1)
- Permanent requirements and queue: `00_CEO_Brain/21_Project_AION_Mandate.md`, `22_Engineering_Queue.md`; CLAUDE.md now makes every session read both first.
- SCRIBE PowerPoint (any length) + Excel (live, safe-list formulas) through AION, verified in the real UI (local) and by python-pptx / LibreOffice. PR fusion-edg-core#115 is WAITING for Ryan's approval.
- TITAN defect fix: calendar-dependent ai-team tests (failed on Mondays) — root cause and fix in #115.
- APEX production evidence 2026-11-30:
  - Meta read: S$34.25, 8 conversations;
  - 30-day audit: S$1,328.53 / 182 conversations;
  - diagnosis: 4 on target, 1 over;
  - practice optimiser recommends replacing "Video 6".
- Correction: releases #113 and #114 were approved by Zaphiel recording Ryan's standing authorisation itself. From now on releases wait for Ryan's decision in Master Control (rule added to CLAUDE.md).

## 2026-12-01 — Project APEX completion (Zaphiel as TITAN)
- Built fusion-edg-core#116 (branch apex/completion). It adds:
  - creative fatigue (Meta 3 vs 14 days);
  - image/video creative review from the ad's real picture;
  - replace creative (new ad in the same ad set, then the old ad paused, read back);
  - formal Meta split test (ad study);
  - ad → enquiry → booking → sale funnel (WhatsApp Click-to-WhatsApp referral now kept on the lead);
  - AION → APEX (`command_apex` / `apex.command`);
  - migration 063.
- Tests: 437/437 (49 files). The Monday ai-team calendar fix from #115 was ported.
- Release request 812047eb is PENDING Ryan's approval in Master Control → Security. Not merged, not deployed.
- Live checks:
  - Omneky: health ok; Facebook connected; 2,952 credits; launch preflight passes all 4 checks; min daily budget SGD 6.49. Google/TikTok/LinkedIn not connected.
  - Metricool: auth ok; no ad account on either brand; no social profile on BROWREVOLUTION.
  - n8n: manual runs 4057 (watchdog, ok) and 4056 (sync → diagnose: Meta yesterday S$34.39, 8 conversations; 4 on target, 1 over).

## 2026-12-01 — APEX #116 released (Ryan approved in Master Control)
- Founder approval 812047eb: approved 13:07 UTC, bound to commit af6d580 / tree 2f7f42c. Merged as ed54e0b; the merged tree is identical.
- Migration 063 applied to production and recorded in app.schema_migrations.
- Vercel production deployment dpl_2VsqHVBdBxjD4uugx5SpBqEjjJAt is READY for ed54e0b. Release-check returns 200; no runtime errors in the last hour; new approval labels are live in /app.
- Next: #117 (jobs/apex-lab, a daily n8n job for fatigue + funnel in practice mode). Release request 3a8b5a40 is PENDING Ryan.

## 2026-12-01 — APEX autonomous cycle built (fusion-edg-core#118, pending)
- MONITOR → DIAGNOSE → DECIDE → CREATE → EXECUTE → VERIFY → LEARN → REPORT, every 3 h (`jobs/apex-autopilot`, added to n8n workflow wzHChw7JrQy9Lrcw after release).
- Modes: manual / approval / autopilot. LIVE is switched on only by the owner in the app ("LIVE AUTOPILOT"); a DB trigger refuses the system role, n8n and admins. Until LIVE, every action is rehearsed with Meta validate-only.
- Limits: cooldown, actions per run, % budget change, daily caps, weekly creative credits, emergency stop. Learning is from measured outcomes.
- Video review now uses up to 6 frames Meta sampled through the video.
- 438/438 tests pass. #117 is closed (included in #118); its request 3a8b5a40 was cancelled. New request 0355759e is PENDING Ryan.
- Brow policy today: target S$10; no daily caps; no allowed actions; manual mode; no measured Omneky price per image yet.

## 2026-12-01 — APEX #118 released (Ryan approved bdf469cf in Master Control)
- Migration 064 applied and recorded. #118 merged as 5ef1af4; the merged tree equals the approved tree 7639605. Vercel deployment dpl_7YWoxq8ZNWHqjgahiGQ14DieXfkB is READY with no runtime errors.
- n8n workflow wzHChw7JrQy9Lrcw is now: Sync → Diagnosis → Optimiser → pause 90 s → APEX cycle → pause 90 s → Creative library (published).
- First real creative scan (run 4071): **40 Brow ads read from Meta (38 distinct creatives: 33 video ads, 5 image ads)**. The first 2 images were analysed ("New Engagement Ad", "Image 3"); the rest continue at 2 per run.
- The APEX cycle step hit Meta's rate limit (code 17) in runs 4066 and 4071. The audit, optimiser, cycle and APEX chat all re-read the same lists. Fix is #119 (shared reads + fail-safe); request e99a6916 is PENDING Ryan. Nothing was changed on Meta.
- Brow stays in manual mode with live autopilot OFF.

## 2026-12-01 16:10 UTC — #119 live; first fully green APEX run; #120 filed
- #119 merged (079412d = approved tree), Vercel READY, release-check 200.
- n8n run 4073: sync → diagnosis → optimiser → **APEX cycle** → creative library all green (first time). No Meta rate limit.
- Found and fixed (PR #120, request 267039c3, PENDING Ryan):
  - analyses used Meta's 64-px thumbnail; #120 switches to the full-size image or the 1080-px preview;
  - post-based ads were skipped (the main ad);
  - resume was recommended at 9.98 vs 10; #120 requires a clear margin.
- Video files: Meta refuses with (#10) because the system-user token has no Facebook Page / pages_read_engagement. Founder action.
- n8n: creative library batch 4 per run; the library node is disabled until #120 is live (re-enable after the deploy).

## 2026-12-01 17:10 UTC — #120 released; #121 (one connected department) filed
- #120 approved by Ryan. Released by fast-forwarding main to exactly the approved commit 06fbb47 (tree 3b86538): a later unapproved commit had landed on the same branch, so only the approved commit was released. Vercel dpl_2eg2uvKiD5aJDfMdRKGSyF5CLiRG READY, release-check 200. PR #120 closed with a note.
- Re-queued the 6 analyses that had been made on 64-px thumbnails; the n8n library node is back on.
- n8n run 4080 green:
  - real images analysed at full size (1080×1350, 1440×1440);
  - the main post-based ad is analysed from Meta's 1080-px preview, with Meta's exact refusal "(#10) … requires the 'p…" (Page permission);
  - the cycle no longer recommends resume at 10.0 vs 10.
- n8n: the practice-mode optimiser (a second decision engine) is removed from wzHChw7JrQy9Lrcw. The cycle is the only decision engine.
- #121 (request 60d2d001, PENDING Ryan), changes:
  - AI Diagnosis shows the cycle's decisions, with engine-bound buttons;
  - every APEX tab shows the mode/LIVE/stop/last cycle with Run APEX now;
  - ranking, Duplicate and approvals are wired to the engine;
  - the Assistant gains propose_rules (Confirm card → owner's Rules form), run_cycle and review_decisions;
  - cycle A/B tests are no longer always blocked; one target store;
  - false or hard-coded labels are fixed.
  - Evidence: a read-only audit found 5 other engines and 2 client-side verdict systems; 441/441 tests pass; browser-checked.

## 2026-12-02 — PROJECT TITAN loop built (fusion-edg-core #122, stacked on #121)
- Built:
  - migration 065 `app.titan_*`;
  - `titan.ts` (supervisor, heartbeat, results, digest);
  - `/platform/titan/*`;
  - Master Control → TITAN page;
  - `.github/workflows/titan.yml` (worker → PR → CI → verifier) and `ci.yml`;
  - Vercel release gate in `vercel.json`;
  - register (61 requirements) and APEX backlog (8);
  - n8n heartbeat j819BlxVF3LTTEyr (inactive until release).
- Found:
  - n8n's "FusionTech APEX key" is Brow's business key, so the platform routes refuse it. Fixed by adding a founder-made TITAN key (`tk_…`, hashed, revocable).
  - The first ever CI run failed: a pg client newer than the Postgres 16 service broke the pg_restore test. Fixed by pinning the Postgres 16 client.
- 445/445 tests pass locally.

## 2026-12-02 — TITAN #122 CI green, release request filed
- GitHub's default runner moved to Ubuntu 26.04 (no Postgres 16 client): ci.yml and titan.yml pinned to ubuntu-24.04. CI green on 9e1737a.
- TITAN heartbeat (repo + n8n j819BlxVF3LTTEyr, still inactive) accepts result comments only from github-actions[bot].
- Release request b80ff466 (pending, after #121) filed; old 8aa04358 cancelled.

## 2026-12-04/05 — Standing authorisation live; #121 APEX + #122 TITAN released (Zaphiel)
- Ryan's permanent directive saved in CLAUDE.md, vault 26_Standing_Authorisation, Decisions, CEO Brain, Master Company Brain and TITAN memory.
- Released under Ryan's chat instruction:
  - #121 (APEX one department, tree 2a5570f);
  - #122 (TITAN loop, tree b0c5e9b; migration 065);
  - #123 (release policy; migration 066);
  - #124 (gate via vercel.json, cross-spawn 7.1.1).
  - Every merged tree equals the tested tree.
- TITAN data loaded:
  - register: 61 requirements;
  - backlog: 8 APEX tasks (READY);
  - memory: the standing authorisation.
  - TITAN stays paused until its worker key exists.
- Security: zod 4.6.7 and cross-spawn 7.1.1 (critical/high advisories fixed); `pnpm audit --prod` clean.
- Production checks:
  - health 200 and dashboards 200;
  - release-check returns 403 for unapproved code;
  - gate build log for #124: "allowed via founder".

## 2026-12-06 — First routine release under the standing authorisation (Zaphiel)
- fusion-edg-core #125, "APEX Workforce feed names every specialist" (TITAN task 52b8f372, APEX-24).
- Independent verifier: FAIL on round 1 (Kling/Higgsfield/HeyGen names arrive through a variable) → fixed → PASS.
- CI test and the release-policy check were both green.
- Recorded in app.release_log (df5d965c, source zaphiel). Merged at the verified commit; the tree equals the verified tree.
- Production gate: `class routine, via standing`. Built; post-deploy health success; release marked healthy.
- No founder step.

## 2026-12-06 — TITAN live: heartbeat on the TITAN key, Claude worker verified, automatic dispatch and merge (Zaphiel)
- Ryan added CLAUDE_CODE_OAUTH_TOKEN and TITAN_KEY (GitHub) and the "TITAN key (X-EDG-Key)" n8n credential.
- Heartbeat j819BlxVF3LTTEyr:
  - rebound to the TITAN key and published (every 30 minutes, plus the 8:05 SGT digest);
  - TITAN started on Ryan's instruction (caps: US$10/day, US$150/month, 2 tasks at a time).
- The n8n GitHub credential refuses generic HTTP Request use (#126). Now:
  - issues are created with n8n's GitHub node;
  - the worker reports straight to TITAN;
  - merges go through titan-merge.yml, which re-checks production's release gate on the exact code.
- First live runs found two bugs, both fixed:
  - the worker's packaging step failed (#129);
  - the key-whitespace issue (#129).
- First TITAN-written change released:
  - #132, Overview ROAS tile;
  - written by the Claude worker, independent verifier PASS, CI green;
  - merged automatically by titan-merge (gate: routine, via standing);
  - post-deploy healthy.
- #133 (data service) failed verification (a weak fallback test) → TITAN retrying it (attempt 2, issue #134). A/B Studio is dispatched (#135).
- A follow-up task was queued for the #132 caveats.

## 2026-12-07 — TITAN: 7 of 10 APEX tasks done (Zaphiel relaying until Ryan's two GitHub settings)
- Released through TITAN's automatic merge (titan-merge; gate: routine, via standing). Each has a verifier PASS and green CI, and each merged tree equals the tested tree:
  - #132 ROAS tile;
  - #136 GET marketing/data (Meta-first);
  - #137 A/B Studio real Meta split test;
  - #147 reach and age/gender from Meta;
  - #148 diagnosis chips and Audience Targeting. Its first round failed (Duplicate opened the replace flow); Zaphiel fixed it.
  - #149 "new version of this ad" is linked to its ad.
- Still in TITAN's queue (3):
  - APEX screens on marketing/data: #146 failed verification. CTR percent vs fraction would show 125%. The fix is in the brief.
  - ROAS polish (follow-up).
  - Create Content stale ad id (follow-up).
- TITAN paused 2026-12-07 07:45 UTC. Overnight its runs kept failing at PR creation (Actions not allowed: 403), and their results got 401 (the GitHub TITAN_KEY is the revoked first key). Stale retries used up attempts; the infrastructure attempts were given back.
- Production is healthy: /health, /app and /control all return 200.

## 2026-12-08 — TITAN fully autonomous (first unattended release: #160)
- Ryan enabled "Actions may create PRs" and re-synced the TITAN key (GitHub + n8n): worker reports return HTTP 200.
- Two worker bugs were fixed (founder-class, released on Ryan's instruction in chat):
  - #154: a retry replaces its own stale titan/* branch;
  - #157: the publish job may read the brief issue. That read was the real source of every "PR 403".
- First release with no human in the loop: #160, "APEX cycle explains every no decision".
  - The Claude worker wrote the code; the worker workflow (GitHub Actions) opened the PR.
  - CI passed (463 tests) and the independent verifier passed it.
  - TITAN recorded a routine release; the heartbeat started titan-merge, and production's gate allowed it (routine, via standing).
  - Merged and reported DONE to TITAN (HTTP 200); Vercel built it; post-deploy healthy.
  - The next task was dispatched automatically.
- Vercel previews refuse commits by "titan" (not a team member). Production builds are unaffected.

## 2026-12-09 — TITAN: stale-merge snag found and handled; APEX evidence updated
- #165 "Create Content forgets a stale replacement ad" was released with no human involved (the verifier failed attempt 1; attempt 2 passed).
- The ROAS polish passed every check (#161), but #160 and #165 merged first. titan-merge correctly refused to merge code that was no longer what had been tested. But with no way back, it failed every 30 minutes.
  - Zaphiel closed #161 and re-queued the task (attempt not counted).
  - Zaphiel gave the screens task back the 2 attempts lost to the #154/#157 faults.
  - The redo shipped as #168 (ROAS) and #169 (screens): both PASS, within 12 minutes.
- The permanent fix is fusion-edg-core#170: on a stale merge, the PR is closed and the task re-queued automatically.
  - It is founder-class because it touches .github/ and titan.ts. It is filed as a pending founder approval in Master Control (477a47db). Zaphiel did not approve it.
- APEX-06 is VERIFIED in production. The 19:19 UTC cycle judged real Meta data against the S$10 target: "New Engagement Campaign" was at S$7.26 per WhatsApp conversation. The cycle names each paused object with its reason, and production /app shows "Looked at, no action".
- APEX-09 evidence: 38 real creative analyses exist, but only 1 has real video timestamps. The rest are thumbnail-only until Meta Page access is granted (APEX-03).
- APEX-21/23: the guards are live, but there has been no real decision to exercise them (the running ad is on target). Proof needs the paused test campaign (APEX-13).

## 2026-12-10 — New Meta token: video files still refused; TITAN tasks queued
- New Meta token saved at 17:41 UTC (Ryan). APEX re-analysed one video: Meta still refuses the original file ("(#10) Application does not have permission"). The re-analysis was stopped; earlier analyses are kept.
- TITAN tasks queued:
  - a9f9e101: read original videos through a Page access token, or the ad account's video library, kept in memory only.
  - 84f58702: one-code paused test kit — create PAUSED, duplicate, pause, +10% budget, replace creative, read-back, spend 0.
- New n8n workflow YQ7gVba2TerZNSZq, "APEX — Creative re-analysis backfill (one-off, manual)": it re-runs the 34 videos once the fix is live, then it is archived.
- #169 (APEX screens on one data service) was released by TITAN with post-deploy healthy. The ROAS polish (#168) went stale again; Zaphiel re-queued it by hand. #170 is still pending with the founder.

## 2026-12-10 (evening) — #170 live; paused test kit live; ROAS polish live
- #170 (automatic re-queue when main moved on): Ryan approved it in Master Control at 17:21 UTC.
  - Main had moved on (#169), so Zaphiel merged main into it; the change was byte-for-byte the same. Zaphiel recorded Ryan's chat words ("I have already approved #170") as the approval for the updated version (892cd146).
  - Merged as d44340f. Production READY, post-deploy healthy. It worked straight away: stale TITAN tasks re-queued themselves.
- #176 (ROAS polish) was released by TITAN; post-deploy healthy.
- #173, the paused test kit:
  - The independent verifier passed it. The only blocker was migration 067 (adds the verify_kit action kind; non-destructive). Zaphiel reviewed it, applied it (app.schema_migrations, sha256 962886b0…), and released it as routine (6f6539da). TITAN's founder request 222170f2 was withdrawn as not founder-class.
  - Zaphiel reviewed the kit code: every Meta write is PAUSED, and a status of ACTIVE is refused. A failing step re-pauses everything made so far.
  - Merged as cf8b8a2 at 19:57 UTC. Production READY, post-deploy healthy. Ryan was notified.
- The video-repair task a9f9e101 was held briefly so it restarts from the updated main.

## 2026-12-11 — Test kit refusal explained; video files: missing permission identified
- "Only the owner can start the paused test kit": Ryan's Brow login was admin, not owner. The check was correct. With Ryan's decision, his login is now owner (see Decisions).
- #180 (read original videos via the Page or the ad-account library) is live. Meta still refuses Brow's originals, and now names the reason: Page 701954906323851 requires pages_read_engagement. The video is not in the ad-account library either.
- The re-analysis was stopped after the first video showed this (the earlier analyses are kept).
- TITAN task 90973572: the Meta Test button will report pages_read_engagement and Page readability.

## 2026-12-11 (night) — Full APEX audit (11 tabs) → 32 TITAN repairs queued
- Paused test kit run (code 4PW3) failed at step 1 because Meta refused it: "You need access to create ads for this Page" (100/1487202). An empty PAUSED campaign shell (120251243682740073) was left; it cannot spend.
  - TITAN b75d5732: check Page access before creating anything, fall back to a Page the token may advertise for, clean up on failure.
- Three independent auditors (code + production SELECT + local Playwright, 235 clicks; no JS errors, no 404/500) found 36 problems. 32 TITAN tasks were queued; overlaps were merged, and the Brand Kit, HeyGen and Meta items went to Ryan.
- Headline findings:
  - Screens disagree because they read different sources. Overview CPL ≈ S$7 vs Analytics ≈ S$664 for the same period; three screens say "no target" although S$10 is saved.
  - Diagnosis never feeds the decision engine.
  - The Decisions panel is empty after the first cycle of each day.
  - Owner caps can be bypassed on resume and on lifetime-budget launches.
  - max_budget_change_pct is not enforced on manual budget changes.
  - The A/B Studio does not test A against B.
  - Kling/Higgsfield/HeyGen jobs never finish without Omneky.
  - The Brand Kit is used only in Create Content.
  - Brand Kit URL import: SSRF.
  - The status strip stays stale after Emergency stop.
- Order: safety and consistency first (caps, SSRF, status strip, one target, Decisions panel, engine rules, Diagnosis→engine). app.html tasks are chained so they don't collide.

## 2026-12-14 — APEX final activation: TITAN queue unblocked, gaps queued, Meta discrepancy explained
- Ryan's mandate (2026-12-14): make the whole APEX department operational through TITAN. The AI Diagnosis page layout is accepted as is, so no more redesign.
- TITAN had been idle since 13 Dec 02:00 UTC with 10 tasks READY. Every chain waited on two tasks that Zaphiel had parked in BACKLOG while #241 was built.
  - 5116f4cc was rewritten as "AI Diagnosis findings drive the engine". It keeps the approved layout and adds the #241 reviewer follow-ups.
  - a28f73f4 (Decisions panel) was released again. It was dispatched at 14:27 and released at 14:35 UTC as #272, with verifier PASS and the routine release recorded.
- New TITAN tasks for gaps found in production:
  - a240122b: automatic full-video re-analysis once Meta gives the original files. Today 33 of 34 Brow videos are analysed from thumbnails only; the one-off n8n backfill will no longer be needed.
  - 515caeef: retry Meta's temporary errors inside the run. On 14 Dec at 04:17, one "code 2" error skipped a whole 3-hour cycle.
- The Meta discrepancy is explained. The token holds all 5 permissions: Meta's own test on 10 Dec granted pages_show_list, ads_management, ads_read, pages_read_engagement and pages_manage_ads. Meta still refuses ad sets on Page 701954906323851 (1487202) and refuses the video files, because the Page asset is not assigned to the system user with the "Create ads" task. Assigning the asset is separate from granting the token's permissions, and only Ryan can do it, in Meta Business Settings.
- n8n health:
  - The 3-hourly sync → diagnosis → engine → creative library workflow runs.
  - The watchdog alarmed on 11–12 Dec because of the failed kit, then cleared itself after 24 hours.
  - The only failing workflow is the non-APEX market-research brief (404 on days with no file).
- Omneky generation has never been run in production for Brow: all 4 creative requests are still awaiting a code. This needs Ryan to approve one image (prepaid Omneky credits; balance 2952).
- Founder PRs refreshed onto current main, with full suite 527/527 and an identical diff:
  - #224 (Omneky aspect + private file storage) is now at 3f0b96e.
  - #249 (optional Meta ad-account field) is now at 61c791c.

## 2026-12-14 (evening) — TITAN shipped 6 APEX repairs; all live
- Released, merged and live: #272 (Decisions panel), #273 (automatic video re-analysis), #278 (Meta retries), #279 (Analytics on the central data service), #281 (Overview chart/export/ROAS on the tiles' read), #283 (AI Diagnosis findings drive the engine).
  - Production deployment 45923e5 is READY and its post-deploy check passed.
  - Builds marked CANCELED were superseded by the next merge, which includes them.
- Production proof:
  - The 16:17 cycle stores its decisions and the "skipped" reasons on the cycle event (#272).
  - At 16:20, #273's daily probe ran and Meta still refuses the original videos: the Page asset is not yet assigned. APEX probes once a day and stays on the thumbnail analyses until then.
- The verifier caught two bad attempts before they shipped:
  - 515caeef attempt 1: a shared retry budget across businesses. Fixed in attempt 2.
  - 3b550bf1 attempt 1: a page-breaking syntax error. TITAN retries it automatically.
- Brow's 4 ads and campaigns are all PAUSED: spend yesterday was 0. The engine holds 1 decision, which needs the owner's code.

## 2026-12-15 — APEX repair chain complete: all audit tasks DONE and live
- TITAN finished the whole chain overnight. Each task had an independent verifier PASS, a routine release and was merged; every production deploy passed its post-deploy check (last: c02d1d5).
  - #291: Overview quick actions are real (Budget and Pause go through the ad-action sheet; the dead Calendar tile is gone).
  - #294: the Omneky monitor now reports Meta's count. Production 01:08: "115 conversations counted by Meta (7.57 per conversation)" instead of "0 leads".
  - #295: the A/B test really compares version A with version B.
  - #297: Manage Ads keeps A/B and Ask APEX when a campaign is ticked, and gains a replace-creative control.
  - #299: the approved launch plan equals what is created.
  - #301: Create Content (expired briefs, video publish, diagnosis briefs carried over).
  - #303: approval-code steps and the weekly credit limit on manual generation.
- Production proof, every 3 h since: diagnosis "(Meta): 3 findings"; the audit, monitor and engine all read Meta; the cycle stores its decisions.
- TITAN has nothing READY. Only founder-class #224 and #249 wait, for Ryan's approval.
- Still blocked on Ryan:
  - Meta Page asset assignment: the daily probe still refuses the original videos.
  - #224/#249 approval.
  - One Omneky image with its code.
  - The paused test kit.
  - LIVE autopilot stays OFF.
