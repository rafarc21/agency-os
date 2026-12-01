# Agency OS — design

Date: 2026-11-30. Owner: Rafa (Rafael Jeille). Status: draft for approval.

## 1. Intent

Rafa runs small agency. Also works white-label inside client agency HM3.
Needs one system for:

- task management, shared with clients in portal;
- client requests feeding tasks;
- proposals: create, send, accept;
- billing portal: what is owed, what is next, invoices.

All data in ONE database. Any agent reaches it through ONE door (MCP).
Infra must stay cheap: Cloudflare Workers Paid ($5/mo) + Neon free.

Base: Kaneo (https://github.com/usekaneo/kaneo, MIT). Rafa prefers it over Seeder.
Directus Agency OS rejected.

## 2. Who uses it

Two workspaces, one deployment.

| Workspace | Brand shown | Staff | Clients (projects) | Issuers |
|---|---|---|---|---|
| Rafa | Rafa's brand | Rafa, his team | HM3, TheSummerHunter, Arvios | Yangflow LLC (USD, Mercury); Samanta MEI (BRL, Pix → Nubank) |
| HM3 | HM3 only | Rafa (as HM3 staff, @hm3.com) | Pahi, Brown Butter Cookie, Wicked White | none in v1 |

Facts (from email + rafarjeille.com repo, 2026-11-30):

- Brown Butter Cookie = HM3 end client. Rafa bills HM3 for it (INV-020131, $875/mo, Mercury).
- TheSummerHunter billed BRL by Samanta MEI via Pix (SMG-2026-001). Not Mercury.
- HM3↔Yangflow MSA v3 (2026-08-19): SOW per job; retainer; out-of-scope $80/h in 30-min steps, written approval first; one named approver per SOW; requests acknowledged within 2 business days.
- Arvios billing setup: unknown.
- HM3 adoption = Rafa's PITCH, not agreed. v1 HM3 workspace: tasks, requests, proposals. Run by Rafa. HM3 billing to its clients deferred until HM3 adopts.

v1 HM3 workspace users: Rafa + his team only. MY CALL. Reason: inviting HM3 end clients needs HM3's agreement, and HM3 has not agreed. HM3 staff and end clients join after adoption. Existing boards (https://pahi.hm3.com/cro/, https://brownbutter.hm3.com, Pages + KV in rafarjeille.com repo) keep running side by side until then. HM3 workspace doubles as pitch demo.

## 3. Goals

1. Client logs in. Sees only shared tasks, own requests, own proposals, own invoices.
2. Internal cards live on same board as shared cards. Flagged internal. Never leak.
3. Client submits request. Team acknowledges, estimates, client approves in portal, request becomes task.
4. Proposal written in OS, sent by link, accepted in portal. Acceptance = signed SOW.
5. Billing portal per client: open balance per currency, upcoming charges, invoice history, pay link.
6. Agents read/write all of above via one MCP server, under normal permissions.
7. Each workspace shows its own brand. HM3 workspace shows HM3 only.

## 4. Non-goals (v1)

- HM3 billing its own clients (Pahi etc.). Deferred until HM3 adopts.
- Creating Mercury invoices from the OS. See §10.6.
- Brazilian payment gateway. Pix shown as key + QR, paid status marked by hand.
- Stripe direct integration, subscriptions engine.
- Importing or syncing existing tasks. OS starts empty. MY CALL. Arvios engineering tasks stay in GitHub Projects (arvios-hq/arvios-os, project #4), since fleet tooling reads them there. Arvios in OS = proposals, requests, billing only.
- E-signature provider. Typed-name acceptance is enough.
- Accounting, taxes, payroll.

## 5. Anti-goals (failure even if it works)

- Any internal task, comment, time entry or price leaks to client role. Any read path.
- HM3 workspace shows Yangflow, Rafa's brand or wholesale prices ($80/h to HM3, $875 to HM3). Anywhere: UI, emails, PDFs, page titles, MCP output.
- Monthly infra bill grows past ~$5 + usage cents.
- Public port repo carries Rafa's private agency code or client data.

## 6. Constraints

- **Runtime:** Workers Paid, `nodejs_compat`. Free plan 10 ms CPU breaks password hashing. Containers rejected (cost).
- **DB:** Neon free. 1 GB/project, 100 CU-h/month/project, scale-to-zero after 5 min idle. Scheduled jobs must not poll faster than ~hourly, or DB never sleeps and CU-h runs out.
- **Bundle:** 10 MB gzip limit. Spike measured 3.87 MB (37%).
- **Mercury:** read-write API tokens require IP allowlist. Workers have no static egress IP. So Worker holds READ-ONLY Mercury token only. AR (invoices) API is beta; access on Rafa's plan unverified (release note 2026-08-31 says all plans; docs page conflicts).
- **Mercury plans:** cards on Mercury invoices work via connected Stripe (~2.9% + 30¢), no Pro needed. Recurring invoices + ACH debit need Plus (~$35/mo). Not in v1.
- **Secrets:** Infisical project `agents`, read with `secrets` CLI. Never in repo.

## 7. Approaches

| | What | Win | Cost |
|---|---|---|---|
| **A (picked)** | Private downstream copy of port in rafarc21/agency-os. Agency features native: real tables, API routes, web pages, MCP tools. | Real tables. One app, one login. One MCP door. | Upstream updates flow two hops. Agency code mostly new files, so conflicts small. |
| B | Kaneo plugin (`@kaneo/plugin-sdk`). | Port untouched. Easy upstream. | Plugin storage = JSON key-value only (billing totals clumsy). Plugins cannot add MCP tools. Plugins load at runtime from npm; Workers cannot, loader needs rewrite. |
| C | Separate portal Worker, own tables, same Neon DB. | Full freedom. Port clean. | Two apps, glued logins. Client hops between board and billing. |

Rafa picked A, 2026-11-30.

## 8. Architecture

### 8.1 Repos (three tiers)

```
usekaneo/kaneo            upstream, MIT
  └─ rafarc21/kaneo-cloudflare   PUBLIC. Cloudflare port + hidden tasks. Generic. Upstreamable.
       └─ rafarc21/agency-os      PRIVATE. Agency features. Branding. Deploy config.
```

- Port repo: no client names, no agency code. README states clearly: unofficial Cloudflare port.
- Hidden tasks (§9) live in PORT repo. Generic feature. Offer upstream later.
- agency-os merges port `main` regularly. Agency code in new dirs (`apps/api/src/agency/`, `apps/web/src/agency/`, `packages/mcp/src/agency/`). Edits to existing files kept to route/menu registration.

### 8.2 Runtime

| Concern | Cloudflare piece | Spike status |
|---|---|---|
| API (Hono) | Worker, `nodejs_compat` | proven |
| Web SPA (Vite) | Worker static assets | not built yet |
| DB | Hyperdrive → Neon Postgres | proven locally; prod pooling unverified |
| Files | R2 (replaces S3 client) | todo |
| Realtime | Durable Objects (replaces node-ws + Redis) | stubbed (501) |
| Scheduled jobs | Cron Triggers (replaces croner, 8 jobs) | stubbed |
| Webhook delivery | Queues (replaces setInterval worker) | skipped |
| Errors | @sentry/cloudflare | no-op |
| Email | existing Kaneo email path, provider TBD by builder | unverified |

Spike evidence: https://github.com/rafarc21/kaneo-cloudflare/pull/3, `docs/cloudflare/SPIKE.md`.

### 8.3 One database

- One Neon project. Kaneo tables in `public` schema (unchanged).
- Agency tables in Postgres schema `agency`. FKs to Kaneo `workspace`, `project`, `task`, `user`.
- Migrations: Drizzle, one ordered chain run from CI/Node (spike moved migrations out of Worker boot).

## 9. Hidden tasks (port repo)

Rafa decision 2026-11-30: option B. One board. Card flagged internal. Every read path filters it.

- `task.visibility`: `shared` | `internal`.
- New permission `task:read_internal` in `packages/permissions` statement. Built-in roles owner/admin/member get it. Client role does not.
- Project setting `defaultTaskVisibility`. System default `internal` (fail closed). MY CALL. Reason: forgetting a flag must hide, never expose.
- Subtask of internal task inherits internal.
- Time entries never visible to client role, on any task. MY CALL (fail closed). Clients see billed hours only as invoice lines.
- Comments: per-comment `visibility` (`shared` | `internal`). Rafa decision 2026-12-01. Staff composer defaults to `internal` (fail closed); one click flips to shared. Client-written comments always `shared`. New permission `comment:read_internal`; client role lacks it.
- Internal comments filtered on same paths as internal tasks: comment lists, comment counts, activity, notifications (in-app + email), search, realtime, MCP, webhooks.
- **Leak audit — every path must filter:** board/list/calendar views, task detail by id/number, search, activity feed, notifications (in-app + email), comments, time entries, assets/attachments, task relations + subtask counts, calendar ICS feed, exports, public project links, webhooks, MCP tools, realtime broadcasts (DO).
- Test: one automated test per path. Client-role fixture user. Asserts internal task invisible, including counts and 404 vs 403 shape (404, so existence not revealed).
- Estimate: ~4-5 days incl. audit (tasks ~2, comments ~2).

## 10. Agency features (agency-os repo)

### 10.1 Roles + tenancy

- Kaneo workspace = agency brand. Kaneo project = one engagement or client stream.
- Custom workspace role `client` (Kaneo `workspace_role` rows): task read (shared only), task comment, request create, proposal read/accept, invoice read. No `task:read_internal`.
- Client user scoped to their projects via Kaneo project access mode `selected`.
- `agency.client` row groups projects + users of one client company. Billing + proposals hang off it.
- One `approver` user per client (per SOW). Only approver can approve estimates and accept proposals.

### 10.2 Data model (schema `agency`)

| Table | Key fields |
|---|---|
| `client` | workspace_id, name, logo, default_currency, default_issuer_id, approver_user_id |
| `client_project` | client_id, project_id |
| `issuer` | workspace_id, legal_name, currency, rail (`mercury` \| `pix_manual` \| `manual`), rail config (pix key, Mercury account id — no secrets) |
| `engagement` | client_id, proposal_id, pricing_model (`retainer` \| `milestone` \| `hourly`), amount, rate_cents, currency, starts_on, ends_on, status |
| `schedule_item` | engagement_id, due_on, amount, currency, label, invoice_id (null until invoiced) — drives "what's next" |
| `proposal` | workspace_id, client_id or prospect (name, email), brand, lang (`en` \| `pt`), title, body_md, line_items json, currency, status, share_token, version, accepted_name, accepted_at, accepted_ip |
| `invoice` | issuer_id, client_id, number, currency, total_cents, due_on, status, source (`mercury` \| `manual`), external_id, pay_url, pdf_asset_id, line_items json |
| `payment` | invoice_id, amount_cents, paid_on, method, source |
| `request` | client_id, project_id, title, body, status, acknowledged_at, scope (`in` \| `out`), estimate_minutes, rate_cents, approved_by, approved_at, task_id |
| time | reuse Kaneo `time_entry`; add `billable`, `billed_invoice_id` via side table `agency.time_billing` (keeps Kaneo table untouched) |

Money: integer cents + ISO currency. No float. No FX conversion; totals grouped per currency.

### 10.3 Branding + white-label

- Brand per workspace: logo, name, colors, email sender name, PDF header, page title.
- Host → workspace brand map. Each brand gets own hostname. Login page shows brand from hostname.
- HM3 hostname under hm3.com + HM3 email sender (SPF/DKIM on hm3.com): deferred until HM3 adopts. v1 HM3 workspace runs on Rafa's hostname with HM3 brand.
- When built: builder verifies which Cloudflare account holds hm3.com zone (Infisical `/hm3` has HM3-scoped CF token; existing hm3.com Pages deploy via wrangler). Then picks Cloudflare for SaaS custom hostname or thin proxy Worker.
- Hide "Kaneo"/"Yangflow"/Rafa strings in HM3 brand: UI chrome, emails, PDFs, OpenGraph, MCP server name.
- Test: render every client-facing page + email under HM3 brand. Grep output for forbidden strings list. Fails CI on hit.

### 10.4 Requests

Flow mirrors HM3 MSA:

1. Client (any client user) submits request in portal. Status `new`.
2. Staff acknowledges. SLA 2 business days. Cron flags overdue to staff.
3. Staff marks scope.
   - `in`: becomes shared task. Done.
   - `out`: staff enters estimate (minutes, 30-min steps) × rate. Status `estimated`.
4. Approver approves in portal. Name + timestamp stored = written approval. Status `approved`.
5. Task created (shared), linked. Time tracked on task.
6. Billable time rolls into next invoice draft for that client.

### 10.5 Proposals

- Replaces files at rafarjeille.com/proposals/<slug>. 14 exist. Imported once.
- Document schema = existing Zod schema in rafarjeille.com `src/content.config.ts`. MY CALL. Covers: client, meta, lang (`en` \| `pt`), brand (`rafael` \| `hm3`), executive summary, deliverables, phases + timeline, pricing (`hourly` \| `fixed` \| `retainer` \| `launch`), add-ons, pick groups, tiers, about, testimonials, CTA. Stored as JSON in `proposal.doc`, validated by same schema.
- Look matches current pages. Builder ports renderer from Astro to OS stack.
- Editor v1: structured form per section. Agents write full documents via MCP (they already write these files today).
- Old rafarjeille.com/proposals links stay up unchanged. New proposals live in OS only.
- Send: share link with token. Prospect needs no account.
- Accept: approver (or prospect) types full name, ticks terms, submits. Store name, time, IP, proposal version. Accepted version frozen.
- Accept records client's picks: tier, add-ons, pick-group choices. MY CALL.
- On accept: create `client` (if prospect) + `engagement` + project + `schedule_item`s from PICKED pricing. Invite approver as client user.
- cal.com stays for calls. Not acceptance anymore.
- Agents draft proposals via MCP. Human sends.

### 10.6 Billing

**USD via Mercury (Yangflow LLC).**
- Rafa creates invoices in Mercury (web app, or local Mercury MCP on his Mac).
- Worker cron (≤ every 6 h, plus manual "refresh" button) pulls AR invoices with READ-ONLY token. Upserts `invoice` + `payment`. Matches client by Mercury customer id stored on `client`.
- Portal shows Mercury hosted pay link (ACH; card via Mercury's Stripe connection).
- OS builds monthly "to invoice" list per client: due schedule items + approved billable time. Rafa copies into Mercury. Cuts manual work without needing write access.

**BRL via Pix (Samanta MEI).**
- Invoice created in OS (`source=manual`). PDF from OS, styled like current rafarjeille.com/invoices generator.
- PDF + portal show Pix key + static Pix QR (BR Code payload, no gateway).
- Staff marks paid. Creates `payment`.

**Portal view per client:**
- Open balance, per currency.
- Next charges (schedule items, next 90 days).
- Invoice history with PDF + pay link + status.

**HM3 → Pahi billing:** not in v1.

### 10.7 Billing HM3 for work done inside HM3 workspace

MY CALL, whole section.

- Rafa's team works HM3 clients inside HM3 workspace (white-label). Yangflow bills HM3 from Rafa's workspace (HM3 = client there).
- Staff-only rollup: time by Rafa's team on HM3-workspace tasks → "to invoice" list for client HM3 in Rafa's workspace. Retainer ($875/mo) from HM3 engagement schedule. Out-of-scope at MSA rate ($80/h, 30-min steps).
- Rollup rendered ONLY in Rafa's workspace, to its staff. Never in HM3 workspace UI, emails, PDFs or MCP output scoped to HM3 workspace.
- Out-of-scope request from HM3: lives in Rafa's workspace under client HM3. HM3 approver approves at $80. Until HM3 staff log in, Rafa records approval from email (note + attachment). Resulting task created in HM3 workspace project; `request.task_id` may point across workspaces.
- End-client approval at HM3's retail rate: deferred with HM3 billing.
- Leak test: render HM3 workspace output; assert no "$80", "Yangflow", Rafa brand, wholesale amounts.

### 10.8 Agents' single door (MCP)

- Kaneo MCP (`packages/mcp`) calls HTTP API with user/API-key token. Permissions apply automatically.
- Add agency tools: clients, proposals (list/get/create draft/update), requests (list/get/ack/estimate), invoices + payments (read), schedule (read), "to invoice" list.
- Agent tokens = Kaneo API keys bound to a staff user. Internal tasks visible to staff tokens only.
- No raw DB access for agents. MY CALL. Reason: MCP keeps white-label + hidden-task filters in force.

## 11. Phases

MY CALL on order: ship usable slices early; realtime last.

| # | Phase | Repo | Estimate |
|---|---|---|---|
| P1 | Core port: Hyperdrive pooling, R2, Sentry, static web, env layer, cron triggers, deploy pipeline, README "unofficial Cloudflare port". Web polls instead of WebSocket. | port | 6-10 days |
| P2 | Hidden tasks + internal comments + leak-audit tests | port | 4-5 days |
| P3 | agency-os downstream: client role, `agency` schema, branding + hostnames, requests flow | agency-os | 4-6 days |
| P4 | Proposals: structured schema, renderer port, form editor, share link, acceptance with picks, import 14 existing | agency-os | 6-8 days |
| P5 | Billing: Mercury read sync, BRL invoices + Pix QR + PDF, portal view, "to invoice" list, HM3 cross-workspace rollup | agency-os | 5-6 days |
| P6 | MCP agency tools | agency-os | 1-2 days |
| P7 | Realtime via Durable Objects; Queues for webhooks | port | 4-6 days |

Total ~30-43 dev-days. Spike port estimate (11-17) is inside P1 + P7.

**Gate before P5:** verify Mercury AR read API works on Rafa's plan with read-only token. One curl. If not: P5 falls back to manual invoice entry for USD too.

## 12. Cost

| Item | Monthly |
|---|---|
| Workers Paid | $5 |
| Neon free | $0 (watch CU-h) |
| R2 | $0 under 10 GB |
| Hyperdrive, Queues, DO, Cron | inside Workers Paid allowances at this scale |
| Mercury | current plan, no upgrade |
| Card fees | ~2.9% + 30¢ per card payment, paid only when client pays by card |

## 13. Risks

1. Prod Hyperdrive pooling unverified. Spike drains pool per request (dev hack). P1 must verify on real deploy.
2. Hidden-task leak via a missed path. Mitigation: path inventory + per-path test + forbidden-string CI check.
3. Mercury AR API access on Rafa's plan unverified (gate above).
4. Neon CU-h exhausted by chatty crons or realtime keeping DB awake.
5. Upstream Kaneo drift. Mitigation: agency code in new dirs; merge port monthly.
6. White-label hostname across two Cloudflare accounts.

## 14. Left to builder

- Email provider for notifications.
- Exact cron cadences inside Neon limits.
- Pix BR Code payload library or own encoder.
- PDF rendering approach on Workers.
- Hostname mechanism for HM3 (SaaS custom hostname vs proxy Worker).
- UI layout of portal pages, within Kaneo's existing design system.
- Test framework choices: match Kaneo's existing (vitest).

## 15. Open questions for Rafa

None. Answered:

1. Private staff comments on client-visible cards → YES (Rafa 2026-12-01). See §9.
