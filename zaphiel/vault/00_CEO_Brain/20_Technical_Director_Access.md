# Technical Director access, founder protection and recovery

Owner: Ryan (founder). Built by Zaphiel 2026-11-28 (fusion-edg-core#112, #113, migrations 059–061).

## The idea in one line
The Technical Director (TD) can build, repair and test everything freely in development. Anything that touches
production, customer data, credentials, spending, ownership or security reaches production only after a founder
approves that exact change. Ownership, billing, recovery and backups stay on the founders' accounts.

## Who can do what

| Area | Founders (Ryan, father) | Technical Director | Future staff |
|---|---|---|---|
| Master Control | Everything; approve; team; revoke | Sees everything; files approval requests; cannot approve, change roles, keys, clients, prices or marketing launch controls | Roles/permissions set by a founder |
| Founder accounts | Protected in the database | Cannot create, promote, disable, downgrade, rename or reset a founder (enforced by database triggers) | Same |
| Production code (GitHub `fusion-edg-core`, `ryan`) | Owner; Zaphiel writes for the founders | **No access.** Works in his own private copy `fusiontech-dev` (Write) | Per role |
| Production releases (Vercel) | Approve the exact code in Master Control → Security | Requests approval with the commit and code tree | — |
| Database | Owner (production) | Local development database only (`scripts/dev-db.sh`); production changes = approval request | — |
| n8n | Owner; live workflows + credentials in the founder's personal project | Member, works in the "FusionTech Dev" team project; cannot see, change, run or read the founder's workflows or credentials | Member |
| Meta, Omneky, creative tools, Google, domain | Founders own logins, billing and recovery | Partial "Employee" access only if a task needs it; never Admin; never sees tokens | — |
| Backups (Google Drive "FusionTech Backups (founders only)") | Only founders | No access | No access |
| Audit log | Read | Read | — |

## Founder approval engine (Master Control → Security)
- Needed for: production deploys, production database changes, destructive operations, deleting live workflows,
  replacing credentials, new paid services, exporting sensitive data, granting external access, live ad spend,
  customer data changes, security policy and ownership changes.
- Each request shows who, what, why, departments, security and financial risk, the exact operation (hashed),
  backup status and rollback. It expires (48 h; 4 h when critical). If anything changes, the approval is void.
- Critical requests (security, ownership, external access, data export) need both founders; while only Ryan is a
  founder, a sign-in from the last 10 minutes.
- Release gate: Vercel builds production only for code a founder approved (`/release-check?sha=&tree=`), once Ryan
  has pasted the Ignored Build Step command (Vercel → fusion-edg-core-api → Settings → Git).

## Onboarding the Technical Director (in this order)
1. Founder signs the TD's NDA / IP-assignment agreement (company owns all work; no copying; return/delete on exit).
2. The TD turns on 2-step verification on his own GitHub and Google accounts.
3. GitHub: Ryan → `fusiontech-dev` → Settings → Collaborators → Add people → the TD's username (Write).
   Nothing on `fusion-edg-core`, `ryan` or the site repositories.
4. n8n: Ryan → Settings → Users → Invite → the TD's email, role **Member**; then add him to the "FusionTech Dev"
   project (Projects → + → name it, Members → add). Never share the founder's credentials with that project.
5. Master Control: Security → Invite → the TD's name and email, role **Technical Director** → send him the link
   privately. He sets his own password and authenticator.
6. Development database: he runs `bash scripts/dev-db.sh` on his own machine (no production data). Fake data only.
7. Meta / creative tools: only if a task needs it, Employee with partial access; never share passwords.
8. Zaphiel records the onboarding in Change log and Open loops.

## His daily workflow
Develop in `fusiontech-dev` → run the tests → file a "Production release" request in Master Control with the commit
and code tree → a founder approves → Zaphiel promotes that exact code into production → Vercel builds it (the gate
checks the approval) → Zaphiel checks production and reports. Rollback: Vercel → Deployments → previous → Promote.

## Emergency offboarding (founder only, 5 minutes)
1. Master Control → Security → Team → **Revoke access now** → give the reason. This immediately disables his
   account, ends his sessions, cancels his pending/approved requests and stops the business keys he created; the
   audit records it.
2. Follow the manual steps shown on screen: remove him from GitHub `fusiontech-dev` (GitHub deletes his private forks),
   n8n (delete user, transfer his workflows to you; remove from "FusionTech Dev"), Vercel/Supabase if ever added,
   Meta Business (People → Remove), creative tools (change passwords if he ever used company logins).
3. Rotate anything he saw (Master Control keys, n8n credentials he created, Meta system-user token if shown).
4. Nothing in production depends on him: code, database, live workflows, backups and all accounts are founder-owned.

## Backups and recovery
- Database: complete copy daily (n8n "Founder Backups", 02:20 SGT) to Google Drive "FusionTech Backups (founders only)".
  Supabase's Free plan keeps no backups of its own. First copy taken and restore-tested 2026-11-28: 135 tables,
  20,371 rows restored into a fresh database, every count matching production.
- Code + Company Brain + n8n workflows: weekly (Sundays) to the same folder; GitHub keeps full history too.
- Restore: fusion-edg-core `docs/runbook.md` → "Restore a founder backup".

## Limits we cannot remove (honest)
- Anyone who can read code can copy it; the controls reduce and record access, they cannot make copying impossible.
- GitHub Free has no protected branches on private repositories; that is why the TD works in a separate repository.
- The database owner (founders, and Zaphiel acting for them) can change the protections with a migration.
