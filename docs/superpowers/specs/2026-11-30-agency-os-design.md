# Agency OS — design

Date: 2026-11-30. Revised 2026-12-02 (product + instance per agency + multi-project tasks).
Owner: Rafa (Rafael Jeille). Status: draft for approval.

## 1. Intent

Agency OS = PRODUCT. One codebase. Each agency runs own copy (an "instance").

- First instance: Rafa's own agency. Brand still TBD, so nothing brand-specific in code.
- Later: sell HM3 its own instance. Then other agencies.
- New agency = one config file + one command. No code change.

Each instance gives an agency:

- task management, shared with clients in portal;
- client requests feeding tasks;
- proposals: create, send, accept;
- billing portal: what is owed, what is next, invoices.

All instance data in ONE database. Any agent reaches it through ONE door (MCP).
Infra stays cheap: Cloudflare Workers Paid ($5/mo) + Neon free.

Base: Kaneo (https://github.com/usekaneo/kaneo, MIT). Rafa prefers it over Seeder.
Directus Agency OS rejected.

## 2. Who uses it

### 2.1 Instances in v1

| Instance | Brand | Staff | Clients | Issuers |
|---|---|---|---|---|
| Rafa's agency (real) | TBD, from config | Rafa, his team | HM3, TheSummerHunter, Arvios | Yangflow LLC (USD, Mercury); Samanta MEI (BRL, Pix → Nubank) |
| HM3 demo (pitch) | HM3 | Rafa | seeded demo data shaped like Pahi, BBC, Wicked White | none |

- HM3 adoption = Rafa's PITCH, not agreed (Rafa 2026-11-30).
- Rafa's real HM3 work lives in HIS instance in v1: client HM3, one project per HM3 end client (HM3 · Pahi, HM3 · Brown Butter Cookie, HM3 · Wicked White). MY CALL. Reason: HM3 end clients never log in before HM3 agrees, so white-label not needed yet; billing HM3 stays one database.
- HM3 demo instance proves "new agency from config". Seeded, no real client data.
- On HM3 purchase (later, §11 "Later"): HM3 gets real instance. Rafa's HM3 projects move there. Rafa bills HM3 from his instance by pulling time over API.
- Existing boards (https://pahi.hm3.com/cro/, https://brownbutter.hm3.com, Pages + KV in rafarjeille.com repo) keep running until HM3 adopts.

### 2.2 Facts (email + rafarjeille.com repo, 2026-11-30)

- Brown Butter Cookie = HM3 end client. Rafa bills HM3 for it (INV-020131, $875/mo, Mercury).
- TheSummerHunter billed BRL by Samanta MEI via Pix (SMG-2026-001). Not Mercury.
- HM3↔Yangflow MSA v3 (2026-08-19): SOW per job; retainer; out-of-scope $80/h in 30-min steps, written approval first; one named approver per SOW; requests acknowledged within 2 business days.
- Arvios billing setup: unknown.

## 3. Goals

1. New agency instance from one config file + one command. Brand, domain, issuers, payment details = config or data. Zero agency names in code.
2. Client logs in. Sees only shared tasks, own requests, own proposals, own invoices.
3. Internal cards + internal comments live beside shared ones. Never leak.
4. Task can belong to several projects at once (Notion-style).
5. Client submits request. Team acknowledges, estimates, client approves in portal, request becomes task.
6. Proposal written in OS, sent by link, accepted in portal. Acceptance = signed SOW.
7. Billing portal per client: open balance per currency, upcoming charges, invoice history, pay link.
8. Agents read/write all of above via one MCP server, under normal permissions.
9. Update all instances with one command.

## 4. Non-goals (v1)

- Real HM3 instance, HM3 billing its own clients, hm3.com hostname, HM3 email sender. All wait for HM3 purchase.
- Self-serve signup for agencies. Rafa provisions each instance.
- Admin UI for instance config. Config file is source of truth in v1.
- Creating Mercury invoices from OS. See §10.6.
- Brazilian payment gateway. Pix shown as key + QR, paid marked by hand.
- Stripe direct integration, subscriptions engine.
- Importing or syncing existing tasks. OS starts empty. MY CALL. Arvios engineering tasks stay in GitHub Projects (arvios-hq/arvios-os, project #4); fleet tooling reads them there. Arvios in OS = proposals, requests, billing only.
- E-signature provider. Typed-name acceptance enough.
- Accounting, taxes, payroll.

## 5. Anti-goals (failure even if it works)

- Internal task, comment, time entry or price leaks to client role. Any read path.
- One instance shows another instance's brand, data or prices. Example: HM3 instance shows Yangflow, Rafa's brand, $80/h, $875.
- Agency-specific string, logo, rate or legal name hardcoded in code.
- Monthly infra bill for Rafa's account grows past ~$5 + usage cents.
- Public port repo carries agency code or client data.

## 6. Constraints

- **Runtime:** Workers Paid, `nodejs_compat`. Free plan 10 ms CPU breaks password hashing. Containers rejected (cost).
- **DB:** Neon free, one Neon project per instance. 1 GB/project, 100 CU-h/month/project, scale-to-zero after 5 min idle. Jobs must not poll faster than ~hourly, or DB never sleeps.
- **Bundle:** 10 MB gzip limit. Spike measured 3.87 MB (37%).
- **Mercury:** read-write tokens require IP allowlist. Workers have no static egress IP. Worker holds READ-ONLY token only. AR API beta; access on Rafa's plan unverified.
- **Mercury plans:** cards on Mercury invoices via connected Stripe (~2.9% + 30¢), no Pro needed. Recurring invoices + ACH debit need Plus (~$35/mo). Not in v1.
- **Secrets:** Infisical project `agents`, one folder per instance, read with `secrets` CLI. Never in repo.

## 7. Approaches

### 7.1 Where agency features live — picked A (Rafa 2026-11-30)

| | What | Win | Cost |
|---|---|---|---|
| **A (picked)** | Private downstream copy of port in rafarc21/agency-os. Agency features native. | Real tables. One app, one login. One MCP door. | Upstream updates flow two hops. Agency code mostly new files. |
| B | Kaneo plugin (`@kaneo/plugin-sdk`). | Port untouched. | Plugin storage = JSON key-value only. No MCP tools from plugins. Runtime npm loading impossible on Workers. |
| C | Separate portal Worker, same DB. | Full freedom. | Two apps, glued logins. |

### 7.2 How each agency gets its own OS — picked 1 (Rafa 2026-12-02)

| | What | Win | Cost |
|---|---|---|---|
| **1 (picked)** | Instance per agency: own Worker, own Neon project, own R2 bucket. Same code. Config file + command. | Isolation by construction, not filters. White-label automatic. Each instance fits Neon free. Instance can run in agency's own Cloudflare account. | N deploys per update (scripted). Cross-instance billing = API pull, not join. |
| 2 | One shared app, agencies as tenants. | One deploy. Onboarding = form. | All agencies share one free DB. Kaneo instance settings (name, email sender) global → new tenant layer over everything. Cross-agency leak = new risk class. |
| 3 | Start shared, move to own copy on purchase. | — | Needs both + migration tooling. Dropped. |

## 8. Architecture

### 8.1 Repos

```
usekaneo/kaneo                    upstream, MIT
  └─ rafarc21/kaneo-cloudflare    PUBLIC. CF port + hidden tasks/comments + multi-project tasks. Generic.
       └─ rafarc21/agency-os      PRIVATE. Agency features + instance kit + instance configs.
```

- Port repo: no agency names, no agency code. README: unofficial Cloudflare port.
- Generic features (§9, §9b) live in PORT repo. Offer upstream later.
- agency-os merges port `main` regularly. Agency code in new dirs (`apps/api/src/agency/`, `apps/web/src/agency/`, `packages/mcp/src/agency/`, `instances/`, `tools/instance/`). Edits to existing files limited to registration points.

### 8.2 Runtime (per instance)

| Concern | Cloudflare piece | Spike status |
|---|---|---|
| API (Hono) | Worker, `nodejs_compat` | proven |
| Web SPA (Vite) | same Worker, static assets | not built yet |
| DB | Hyperdrive → Neon Postgres | proven locally; prod pooling unverified |
| Files | R2 bucket (replaces S3 client) | todo |
| Realtime | Durable Objects (replaces node-ws + Redis) | stubbed (501) |
| Scheduled jobs | Cron Triggers (replaces croner, 8 jobs) | stubbed |
| Webhook delivery | Queues (replaces setInterval worker) | skipped |
| Errors | @sentry/cloudflare | no-op |
| Email | Kaneo email path, provider TBD by builder | unverified |

Spike evidence: https://github.com/rafarc21/kaneo-cloudflare/pull/3, `docs/cloudflare/SPIKE.md`.

### 8.3 One database per instance

- One Neon project per instance. Kaneo tables in `public` schema (unchanged).
- Agency tables in Postgres schema `agency`. FKs to Kaneo `workspace`, `project`, `task`, `user`.
- Migrations: Drizzle, one ordered chain, run by instance tool before deploy (spike moved migrations out of Worker boot).

### 8.4 Instance kit

**Config file** `instances/<slug>/instance.config.ts`, typed + validated (Zod). Holds NO secrets. MY CALL on shape:

| Section | Fields |
|---|---|
| `instance` | slug, display name, default locale (`en` \| `pt`), timezone |
| `cloudflare` | account id, worker name, hostnames, R2 bucket name |
| `neon` | project id (filled by `new`) |
| `brand` | name, logo + favicon paths, colors, email sender name + address, PDF header, legal footer |
| `proposalBrands` | list of brands proposals may use (replaces hardcoded `rafael \| hm3`) |
| `issuers` | legal name, currency, rail (`mercury` \| `pix_manual` \| `manual`), non-secret rail ids (Mercury account id, Pix key) |
| `features` | billing on/off, Mercury sync on/off, requests on/off |
| `denylist` | strings that must never render in this instance (other brands, wholesale rates) |
| `secrets` | Infisical folder path for this instance |

**Secrets** per instance in Infisical folder (e.g. `/rafa-agency`, `/hm3`): `AUTH_SECRET`, Neon connection string, Mercury read-only token, email provider key, Sentry DSN. Pushed to Worker as Worker secrets by tool.

**Commands** (`tools/instance/`, run locally via `secrets run`):

| Command | Does |
|---|---|
| `instance new <slug>` | create Neon project (Neon API), Hyperdrive config, R2 bucket, Worker; write ids back to config; run migrations; seed brand, issuers, owner user, default roles |
| `instance deploy <slug>` | validate config → migrate → build with config → push secrets → `wrangler deploy` → smoke check |
| `instance deploy --all` | same for every instance, one by one, stop on first failure |
| `instance check <slug>` | render client-facing pages + emails + PDFs; fail on any `denylist` hit or missing brand asset |

- Build injects config at build time (brand, hostnames) + seeds data rows (issuers, roles) idempotently on deploy.
- Instance may target Rafa's Cloudflare account or agency's own (config `cloudflare.accountId`). Instances in Rafa's account share one Workers Paid plan.
- Default brand in code = neutral ("Agency OS"). No Rafa/HM3/Yangflow strings anywhere in code.

## 9. Hidden tasks + internal comments (port repo)

Rafa decision 2026-11-30: one board, card flagged internal, every read path filters.

- `task.visibility`: `shared` | `internal`.
- New permission `task:read_internal`. Built-in owner/admin/member get it. Client role does not.
- Project setting `defaultTaskVisibility`. System default `internal` (fail closed). MY CALL.
- Subtask of internal task inherits internal.
- Time entries never visible to client role. MY CALL. Clients see billed hours only as invoice lines.
- Comments: per-comment `visibility` (`shared` | `internal`). Rafa decision 2026-12-01. Staff composer defaults `internal`; one click flips. Client-written comments always `shared`. New permission `comment:read_internal`.
- **Leak audit — every path filters tasks AND comments:** board/list/calendar, task detail by id/number, search, activity, notifications (in-app + email), comments + counts, time entries, assets, relations + subtask counts, ICS feed, exports, public project links, webhooks, MCP, realtime (DO).
- Test per path. Client-role fixture user. Internal item invisible incl. counts. Hidden item → 404, not 403.
- Estimate 4-5 days.

## 9b. Multi-project tasks (port repo)

Rafa ask 2026-12-02: task in several projects at once, like Notion relation. Design = MY CALL:

- Join table `task_project(task_id, project_id, position, added_at)`.
- `task.projectId` stays = HOME project. Home owns task number (e.g. PAH-12). Most of Kaneo's ~160 `taskTable.projectId` refs keep working.
- Task shows on board of every linked project. Same number everywhere.
- Status belongs to task (Notion-like). Moving card on any board changes status everywhere. Board column chosen by matching status slug; no matching column → first column + badge.
- Position per board (`task_project.position`).
- Links only within same workspace.
- Access: user reads task if they can access ANY linked project. Visibility rules (§9) still apply on top.
- Labels + custom fields: home project's apply everywhere.
- Removing home link: pick new home; task renumbered in new home.
- Every path from §9 audit + board queries, search dedupe, notifications, realtime channels per linked project, MCP (`projectIds[]`).
- Estimate 4-6 days.

## 10. Agency features (agency-os repo)

### 10.1 Roles + tenancy inside an instance

- Instance usually holds one Kaneo workspace (the agency). Kaneo project = engagement or client stream.
- Custom workspace role `client`: task read (shared only), comment, request create, proposal read/accept, invoice read. No `*:read_internal`.
- Client user scoped to their projects via Kaneo access mode `selected`.
- `agency.client` groups projects + users of one client company. Billing + proposals hang off it.
- One `approver` user per client (per SOW). Only approver approves estimates + accepts proposals.

### 10.2 Data model (schema `agency`)

| Table | Key fields |
|---|---|
| `client` | workspace_id, name, logo, default_currency, default_issuer_id, approver_user_id, mercury_customer_id |
| `client_project` | client_id, project_id |
| `issuer` | workspace_id, legal_name, currency, rail, non-secret rail config; seeded from instance config |
| `engagement` | client_id, proposal_id, pricing_model (`retainer` \| `milestone` \| `hourly`), amount, rate_cents, currency, starts_on, ends_on, status |
| `schedule_item` | engagement_id, due_on, amount, currency, label, invoice_id (null until invoiced) |
| `proposal` | workspace_id, client_id or prospect (name, email), brand, lang, doc json, currency, status, share_token, version, accepted_name, accepted_at, accepted_ip, picks json |
| `invoice` | issuer_id, client_id, number, currency, total_cents, due_on, status, source (`mercury` \| `manual`), external_id, pay_url, pdf_asset_id, line_items json |
| `payment` | invoice_id, amount_cents, paid_on, method, source |
| `request` | client_id, project_id, title, body, status, acknowledged_at, scope (`in` \| `out`), estimate_minutes, rate_cents, approved_by, approved_at, task_id |
| `time_billing` | time_entry_id, billable, billed_invoice_id (side table; Kaneo `time_entry` untouched) |

Money: integer cents + ISO currency. No float. No FX; totals grouped per currency.

### 10.3 Branding + white-label

- Brand from instance config: logo, name, colors, email sender, PDF header, page title, OpenGraph, MCP server name.
- No "Kaneo" in client-facing chrome. Attribution to Kaneo (MIT) stays in license/about page only.
- White-label by construction: instance only knows its own brand. `instance check` enforces `denylist`.
- Custom hostname per instance from config. Agency's own domain: easiest when instance runs in agency's Cloudflare account; else Cloudflare for SaaS custom hostname. Builder picks per instance.

### 10.4 Requests

Flow mirrors HM3 MSA; SLA + increments configurable per engagement:

1. Client submits request in portal. Status `new`.
2. Staff acknowledges. SLA default 2 business days. Cron flags overdue.
3. Staff marks scope.
   - `in`: becomes shared task. Done.
   - `out`: estimate (minutes, 30-min steps) × rate. Status `estimated`.
4. Approver approves in portal. Name + time stored = written approval. Status `approved`.
5. Task created (shared), linked. Time tracked on task.
6. Billable time rolls into next "to invoice" list for that client.

v1 HM3 approvals: HM3 staff not logging in yet → Rafa records approval from email (note + attachment) on request.

### 10.5 Proposals

- Replaces files at rafarjeille.com/proposals/<slug>. 14 exist. Imported once into Rafa's instance.
- Document schema = existing Zod schema in rafarjeille.com `src/content.config.ts`, with `brand` enum replaced by instance `proposalBrands`. MY CALL. Covers client, meta, lang, brand, summary, deliverables, phases + timeline, pricing (`hourly` \| `fixed` \| `retainer` \| `launch`), add-ons, pick groups, tiers, about, testimonials, CTA. Stored as JSON in `proposal.doc`.
- Look matches current pages. Builder ports renderer from Astro to OS stack. Brand styling from instance config.
- Editor v1: structured form per section. Agents write full documents via MCP.
- Old rafarjeille.com/proposals links stay up. New proposals live in OS only.
- Send: share link with token. Prospect needs no account.
- Accept: types full name, ticks terms, submits. Store name, time, IP, version, picks (tier, add-ons, pick-group choices). Accepted version frozen.
- On accept: create `client` (if prospect) + `engagement` + project + `schedule_item`s from PICKED pricing. Invite approver as client user.
- cal.com stays for calls only.

### 10.6 Billing

Driven by `issuers` in instance config.

**`mercury` rail (Rafa: Yangflow LLC, USD).**
- Agency creates invoices in Mercury (web app, or local Mercury MCP).
- Cron (≤ every 6 h, plus "refresh" button) pulls AR invoices with READ-ONLY token. Upserts `invoice` + `payment`. Matches client by `mercury_customer_id`.
- Portal shows Mercury hosted pay link (ACH; card via Mercury's Stripe connection).
- "To invoice" list per client monthly: due schedule items + approved billable time. Agency copies into Mercury.

**`pix_manual` rail (Rafa: Samanta MEI, BRL).**
- Invoice created in OS (`source=manual`). PDF from OS, styled from brand config.
- PDF + portal show Pix key + static Pix QR (BR Code payload, no gateway).
- Staff marks paid → `payment`.

**`manual` rail.** Same as Pix without QR. Bank details text from config.

**Portal view per client:** open balance per currency; next charges (90 days); invoice history with PDF + pay link + status.

### 10.7 Agents' single door (MCP)

- Kaneo MCP (`packages/mcp`) calls HTTP API with API-key token. Permissions apply automatically.
- Add agency tools: clients, proposals (list/get/create draft/update), requests (list/get/ack/estimate), invoices + payments (read), schedule (read), "to invoice" list.
- One MCP endpoint per instance. Agent token = API key bound to staff user.
- No raw DB access for agents. MY CALL. MCP keeps visibility filters in force.

## 11. Phases

MY CALL on order: usable slices early; second instance proves kit; realtime last.

| # | Phase | Repo | Estimate |
|---|---|---|---|
| P1 | Core port: Hyperdrive pooling, R2, Sentry, static web, env layer, Cron Triggers, deploy pipeline, README. Web polls instead of WebSocket. | port | 6-10 days |
| P2 | Hidden tasks + internal comments + leak-audit tests | port | 4-5 days |
| P3 | Multi-project tasks | port | 4-6 days |
| P4 | Instance kit: config schema, neutral default brand, brand injection, `new` / `deploy` / `deploy --all` / `check`; Rafa's instance live | agency-os | 3-5 days |
| P5 | Agency core: client role, `agency` schema, requests flow | agency-os | 4-5 days |
| P6 | Proposals: schema, renderer port, form editor, share link, accept with picks, import 14 | agency-os | 6-8 days |
| P7 | Billing: Mercury read sync, Pix/manual invoices + PDF, portal view, "to invoice" list | agency-os | 4-5 days |
| P8 | MCP agency tools | agency-os | 1-2 days |
| P9 | HM3 demo instance from config + seed script | agency-os | 1 day |
| P10 | Realtime via Durable Objects; Queues for webhooks | port | 4-6 days |

Total ~37-53 dev-days.

**Gate before P7:** verify Mercury AR read API on Rafa's plan with read-only token. One curl. If not: USD invoices entered by hand too.

**Later (on HM3 purchase):** real HM3 instance (Rafa's account or HM3's), move HM3 projects from Rafa's instance (project export/import), cross-instance time pull for billing HM3, hm3.com hostname + email sender, HM3 billing its own clients.

## 12. Cost

| Item | Monthly |
|---|---|
| Workers Paid (Rafa's account, all instances there) | $5 |
| Neon free, one project per instance | $0 (watch CU-h) |
| R2 | $0 under 10 GB |
| Hyperdrive, Queues, DO, Cron | inside Workers Paid allowances at this scale |
| Mercury | current plan, no upgrade |
| Card fees | ~2.9% + 30¢ per card payment, only when client pays by card |
| Instance in agency's own account | agency pays own $5 + own Neon |

## 13. Risks

1. Prod Hyperdrive pooling unverified. Spike drains pool per request (dev hack). P1 verifies on real deploy.
2. Leak via missed path (hidden items, multi-project access). Mitigation: path inventory + per-path tests + `instance check`.
3. Mercury AR API access unverified (gate above).
4. Neon CU-h exhausted by chatty crons or realtime. Neon free limits re-checked at P4.
5. Upstream Kaneo drift. Multi-project tasks touch many files → harder merges. Mitigation: home-project design keeps most code unchanged; merge port monthly.
6. `deploy --all` leaves instances on mixed versions after a failed migration. Mitigation: migrate-then-deploy per instance, stop on first failure, report which instances updated.

## 14. Left to builder

- Email provider for notifications.
- Exact cron cadences inside Neon limits.
- Pix BR Code payload library or own encoder.
- PDF rendering approach on Workers.
- Custom hostname mechanism per instance.
- Instance tool language/runtime (match repo: TypeScript + tsx).
- Portal page layout within Kaneo's design system.
- Test framework: match Kaneo (vitest).

## 15. Open questions for Rafa

None. Answered:

1. Private staff comments on client-visible cards → YES (2026-12-01). §9.
2. Productize; HM3 gets own OS later → instance per agency (2026-12-02). §7.2, §8.4.
3. Tasks in several projects → yes, Notion-style (2026-12-02). §9b.
