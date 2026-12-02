# P3 Multi-Project Tasks Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One task shows on boards of several projects in same workspace; same number everywhere; status global; P2 visibility rules still apply.

**Architecture:** New table `task_project` holds EXTRA links only. `task.projectId` stays home: owns number, position on home board, column, labels, custom fields, integrations. One `apps/api/src/task-project/` module owns membership conditions + access ("ANY linked project accessible"). Board query unions home + linked tasks; linked card column = status slug match else first column + `statusMismatch` badge; linked position in `task_project.position`. Re-home reuses `moveTask` (renumber). Leak matrix from P2 reruns with a linked-access fixture.

**Tech Stack:** Hono + zod-openapi, Drizzle (Postgres), node-ws realtime, React + TanStack Query web, `@kaneo/mcp`, vitest via vite-plus.

**Spec:** /Users/rafarj/code/agency-os/docs/superpowers/specs/2026-11-30-agency-os-design.md (§9b; §9 rules on top; anti-goals §5; phases §11)

**Repo:** /Users/rafarj/code/kaneo-cloudflare. Runs AFTER P2 in same lane. Branch off `origin/main` with P2 merged (`git fetch origin` first). Plan written against `8f71e646` + P2 plan `/Users/rafarj/code/agency-os/docs/superpowers/plans/2026-12-02-p2-hidden-items.md`.

## Global Constraints

- Spec §9b verbatim: "Join table `task_project(task_id, project_id, position, added_at)`."
- "`task.projectId` stays = HOME project. Home owns task number." (Spec example key omitted: client-derived. Tests use generic keys `VIS`, `LNK`.)
- "Task shows on board of every linked project. Same number everywhere."
- "Status belongs to task (Notion-like). Moving card on any board changes status everywhere. Board column chosen by matching status slug; no matching column → first column + badge."
- "Position per board (`task_project.position`)."
- "Links only within same workspace."
- "Access: user reads task if they can access ANY linked project. Visibility rules (§9) still apply on top."
- "Labels + custom fields: home project's apply everywhere."
- "Removing home link: pick new home; task renumbered in new home."
- "Every path from §9 audit + board queries, search dedupe, notifications, realtime channels per linked project, MCP (`projectIds[]`)."
- P2 names reused verbatim: `VisibilityAccess`, `FULL_VISIBILITY`, `SHARED_ONLY`, `resolveVisibilityAccess`, `userVisibilityAccess`, `filterInternalReaders`, `visibleTaskCondition`, `visibleTaskInWorkspacesCondition`, `visibleActivityCondition`, `assertScopeVisible`, `outboundAllowed`, test helpers `createVisibilityWorkspace`, `VisibilityWorkspace`, `expectNoInternal`, `VISIBILITY_READ_PATHS`, `CLIENT_ROLE_PERMISSIONS`.
- PUBLIC repo. No client/agency names anywhere. Fixture role name `client`.
- Node + vitest only; realtime = node-ws (`apps/api/src/ws`). No Workers code.
- Repo rules (AGENTS.md): migration via `pnpm --filter @kaneo/api db:generate` + inspect SQL; `pnpm openapi:check:fix` after route/schema change; UI copy in `i18n/en-US.json` + `pnpm i18n:check:fix`.
- Decisions taken in this plan (spec silent):
  - `task_project` never holds home link. Invariant: no row with `project_id = task.project_id`. Enforced in code + tested.
  - Any linked project grants same rights as home (reads AND writes, still gated by role permissions).
  - Max 20 projects per task incl. home (`MAX_TASK_PROJECTS = 20`).
  - Linker must access every project added. Archived project → 400. Other workspace → 400.
  - Status move on linked board to slug missing in home → 400 `"Home project has no column for this status"`.
  - Re-home status: keep slug if new home has it, else new home's first column (existing `moveTask` rule).
  - Deleting home project re-homes linked tasks to earliest-added link first.
  - Moving project to other workspace → 409 while it has cross-project task links (same as relations guard).
  - Public board shows linked task only when its home project is public too.
  - Integrations, workflow rules, label/custom-field definitions act on home only.
  - Duplicate (incl. recurrence occurrence) copies links.
- Test commands: as P2 plan (`pnpm --filter @kaneo/api exec vp test run --config vitest.integration.config.ts <filter>`; unit `--config vitest.config.ts`; `pnpm --filter @kaneo/mcp test`; web `pnpm --filter @kaneo/web exec vp test run --config vitest.config.ts <filter>`). Postgres 18 test DB, name ends `_test`.

## Review Focus

1. **Unlink home without naming new home.** Expect 400 naming `homeProjectId`, nothing changed. Test: Task 4 (`removing home without homeProjectId returns 400`).
2. **Delete home project with linked tasks.** Expect tasks survive, re-homed, renumbered, still on linked boards. Test: Task 4 (`deleting home project re-homes linked tasks`).
3. **Same card reordered on two boards concurrently.** Expect positions independent; one board's reorder never moves the other. Test: Task 6 (`reorder on linked board leaves home position untouched`).
4. **Client reaching task only via linked project; task flips internal.** Expect 404 on every path + realtime drop on linked channel. Tests: Task 2 matrix (`linked` fixture), Task 9 (`linked channel drops internal task events for client`).
5. **Client sees task via linked project.** Expect home project id/name/key never exposed beyond ticket number. Test: Task 3 (`detail projectIds lists only accessible projects`), Task 5 (`linked card exposes home key only`).

---

### Task 1: `task_project` table

**Files:**
- Modify: `apps/api/src/database/schema.ts` (new `taskProjectTable` after `taskTable`), `apps/api/src/database/relations.ts`
- Create: `apps/api/drizzle/<next>_<generated>.sql` (+ meta)
- Test: `tests/api-integration/task-project-schema.test.ts`

**Interfaces:**
- Produces: `taskProjectTable` = `task_project(task_id text FK task.id cascade, project_id text FK project.id cascade, position integer notNull default 0, added_at timestamp notNull default utcNow)`, primary key `(task_id, project_id)`, index `task_project_project_id_idx` on `project_id`.

- [ ] **Step 1: Write failing tests**

```ts
it("stores one link per task and project", …)      // second insert same pair → rejects (pk)
it("cascades when linked project is deleted", …)    // delete project B → link gone, task stays (home A)
it("cascades when task is deleted", …)
```

- [ ] **Step 2: Run** `… vitest.integration.config.ts task-project-schema` → FAIL.
- [ ] **Step 3: Implement** + `db:generate`; inspect SQL (no data backfill: no links exist).
- [ ] **Step 4: Run** → PASS; `… database-utc-defaults` → PASS.
- [ ] **Step 5: Commit** `feat(task-project): add task_project link table`

### Task 2: Membership + any-linked access; linked leak fixture

**Files:**
- Create: `apps/api/src/task-project/max-task-projects.ts`, `task-in-project-condition.ts`, `task-project-access-condition.ts`, `list-task-project-ids.ts`, `find-accessible-task-project-ids.ts`
- Create: `apps/api/src/project-access/assert-any-project-access.ts`
- Modify: `apps/api/src/utils/workspace-access-middleware.ts` (`ResourceScope.projectIds: string[]` + `projectMatch: "any" | "all"`; task-derived lookups — task, label, labelDeletion, timeEntry, activity, comment, `lookupMany` — return home + linked ids with `"any"`; project/column/workflowRule/customField stay `"all"`; `projectParam` check = `projectIds.includes(param)`)
- Create: `tests/api-integration/helpers/visibility/create-linked-visibility-workspace.ts`
- Modify: `tests/api-integration/visibility-leak-matrix.test.ts` (run both fixtures)
- Test: `tests/api-integration/task-project-access.test.ts`

**Interfaces:**
- Consumes: P2 `assertScopeVisible` (runs after project check, unchanged).
- Produces:
  - `MAX_TASK_PROJECTS = 20`
  - `taskInProjectCondition(projectId: string | SQLWrapper, task = taskTable): SQL` — `task.project_id = $p OR EXISTS (task_project tp WHERE tp.task_id = task.id AND tp.project_id = $p)`.
  - `taskProjectAccessCondition(userId: string | SQLWrapper, task = taskTable): SQL` — `projectAccessCondition(userId, task.project_id) OR EXISTS (task_project tp WHERE tp.task_id = task.id AND projectAccessCondition(userId, tp.project_id))`.
  - `listTaskProjectIds(taskId: string, database: DbOrTx = db): Promise<string[]>` — home first, then links by `added_at`, `project_id`.
  - `findAccessibleTaskProjectIds(userId: string, taskId: string, database?): Promise<string[]>` — same order, accessible only.
  - `assertAnyProjectAccess(userId: string, projectIds: readonly string[]): Promise<void>` — 403 `"You don't have access to this project"` when none accessible (empty list passes, like `assertProjectAccess`).
  - Test: `createLinkedVisibilityWorkspace(): Promise<VisibilityWorkspace>` — same shape as P2 fixture. Home project `VIS` (private, client NO access) holds all tasks; `project` = linked project `LNK` (`isPublic: true`, client restricted to it); every fixture task linked to `LNK`.

- [ ] **Step 1: Write failing tests**

```ts
it("client reads shared task only through linked project", …)   // GET /task/{sharedTask} via linked fixture → 200
it("client gets 404 for internal task through linked project", …)
it("task with no accessible link stays 403", …)                   // task home VIS linked to third project client lacks → 403
it("projectParam routes accept any linked project", …)
// visibility-leak-matrix.test.ts
describe.each([["home", createVisibilityWorkspace], ["linked", createLinkedVisibilityWorkspace]] as const)(
  "%s access", (_label, makeWorkspace) => { /* existing control + it.each(VISIBILITY_READ_PATHS) using makeWorkspace */ });
```

- [ ] **Step 2: Run** `… task-project-access visibility-leak-matrix` → FAIL (linked fixture 403s, board misses linked tasks → staff control fails).
- [ ] **Step 3: Implement** helpers + middleware. Matrix `linked` rows may stay red for paths fixed in Tasks 5, 7, 8; mark them `it.todo` with path name, flip in owning task.
- [ ] **Step 4: Run** → PASS (todos listed). `… project-access visibility-task-routes` → PASS.
- [ ] **Step 5: Commit** `feat(task-project): any-linked project access`

### Task 3: Link API, create with links, detail `projectIds`

**Files:**
- Create: `apps/api/src/task-project/set-task-projects.ts`, `apps/api/src/task-project/next-board-position.ts`
- Modify: `apps/api/src/task/schema.ts` (`setTaskProjectsBody`; `createTaskBody.projectIds?`), `apps/api/src/task/index.ts` (route + create handler), `task/controllers/create-task.ts` (insert links in same tx after L173), `task/controllers/get-task.ts` (+`projectIds`), `task/controllers/duplicate-task.ts` (copy links), `task/response.ts`
- Test: `tests/api-integration/task-project-links.test.ts`

**Interfaces:**
- Consumes: Task 2 helpers.
- Produces:
  - Route `PUT /task/projects/{id}`, operationId `setTaskProjects`, middleware `workspaceAccess.fromTask()` + `requireWorkspacePermission({ task: ["update"] })`, body `{ projectIds: string[] (1..MAX_TASK_PROJECTS, unique), homeProjectId?: string }`, 200 `TaskProjectsResult`.
  - `type TaskProjectsResult = { taskId: string; homeProjectId: string; projectIds: string[]; number: number }`
  - `setTaskProjects(input: { taskId: string; projectIds: string[]; homeProjectId?: string; actorId: string }): Promise<TaskProjectsResult>` — replace-set, idempotent. This task: home unchanged (home must be in `projectIds`; home change lands Task 4). Each ADDED project: same workspace (400), not archived (400), actor access (403). Removed links need no access check on removed project beyond task access. New link position = `nextBoardPosition(tx, projectId, boardStatus)`. Publishes `task.projects_changed` `{ taskId, workspaceId, homeProjectId, previousHomeProjectId, projectIds, previousProjectIds, userId }`.
  - `nextBoardPosition(tx: DbOrTx, projectId: string, boardStatus: string): Promise<number>` — max over home tasks (`task.position`) + linked (`task_project.position`) in that board column, +1.
  - `createTask({…, projectIds?: string[]})` — extra links; same validation; max `MAX_TASK_PROJECTS - 1` extras.
  - Task detail payload: `projectIds: string[]` = `findAccessibleTaskProjectIds(viewer, task)`.

- [ ] **Step 1: Write failing tests**

```ts
it("links task to a second project and shows same number", …)  // PUT {projectIds:[A,B]} → 200; GET /task/tasks/{B} contains task, number unchanged
it("unlinks a non-home project", …)                            // PUT {projectIds:[A]} → link row gone
it("rejects project from another workspace", …)               // → 400
it("rejects archived project", …)                              // → 400
it("rejects project actor cannot access", …)                   // restricted member → 403
it("rejects more than 20 projects", …)                         // → 400 (zod)
it("never stores home as a link row", …)                       // PUT {projectIds:[A,A,B]} → 400 unique; rows for A = 0
it("create with projectIds links on creation", …)
it("duplicate copies links", …)
it("detail projectIds lists only accessible projects", …)      // client via LNK sees [LNK] only, never home id
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… task.test task-duplicate task-recurrence` → PASS; `pnpm openapi:check:fix`.
- [ ] **Step 5: Commit** `feat(task-project): link API and create-time links`

### Task 4: Re-home + project lifecycle guards

**Files:**
- Modify: `apps/api/src/task/controllers/move-task.ts` (`moveTask({…, keepSourceLink?: boolean})`; inside tx: delete link `(task, destination)`; when `keepSourceLink` insert link `(task, source, position = old task.position)`)
- Modify: `apps/api/src/task-project/set-task-projects.ts` (home change path)
- Modify: `apps/api/src/project/controllers/delete-project.ts` (before delete tx: re-home linked tasks), `project/controllers/move-project.ts` (guard beside relations check L84-94)
- Test: `tests/api-integration/task-project-rehome.test.ts`

**Interfaces:**
- Consumes: existing `moveTask`, `claimTaskNumber`, `resolveDestinationStatus` (in `move-task.ts`).
- Produces: `setTaskProjects` home change: `homeProjectId ∈ projectIds` and ≠ current home → `moveTask({ taskId, destinationProjectId: homeProjectId, currentUserId: actorId, keepSourceLink: projectIds.includes(oldHome) })`, then diff remaining links in second tx (PUT idempotent → retry converges). Current home absent from `projectIds` and no `homeProjectId` → 400 `"Choose a new home project"`. `rehomeLinkedTasks(projectId: string, actorId: string): Promise<number>` in `apps/api/src/task-project/rehome-linked-tasks.ts` — earliest `added_at` link becomes home.

- [ ] **Step 1: Write failing tests**

```ts
it("changes home and renumbers in new home", …)        // home A #1 linked B; PUT {projectIds:[B], homeProjectId:B} → number = B.lastTaskNumber, task.projectId B, no link rows
it("keeps old home as link when still listed", …)       // PUT {projectIds:[A,B], homeProjectId:B} → link (task, A) exists
it("removing home without homeProjectId returns 400", …)
it("re-home keeps status slug when new home has column", …)
it("re-home falls back to first column otherwise", …)
it("moveTask to a linked project drops that link", …)
it("deleting home project re-homes linked tasks", …)    // DELETE /project/{A} → task alive in B, renumbered
it("moving project with cross-project links returns 409", …)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… project-move task-ticket-id project.test` → PASS.
- [ ] **Step 5: Commit** `feat(task-project): re-home and project lifecycle guards`

### Task 5: Board query for linked tasks

**Files:**
- Modify: `apps/api/src/task/controllers/get-tasks.ts` (`conditions` L122 → `taskInProjectCondition`; left join `task_project` on `(task.id, projectId)`; `boardPosition = coalesce(tp.position, task.position)` in `sortValue` default + order; grouping L433-442 by `boardStatus`; public: linked rows require home `is_public`)
- Modify: `apps/api/src/task/response.ts` (`boardTaskSchema`: `linked: boolean`, `homeProjectSlug: string`, `statusMismatch: boolean`; `position` = board position)
- Modify: `apps/api/src/project/controllers/get-projects.ts` (statistics count linked tasks via `taskInProjectCondition`)
- Test: `tests/api-integration/task-project-board.test.ts`

**Interfaces:**
- Produces: board status rule — home task: `status` (unchanged incl. planned/archived). Linked task: `status` if board project has column with that slug, else board's first column slug + `statusMismatch: true`. Planned/archived linked tasks go to `plannedTasks`/`archivedTasks`. `homeProjectSlug` = home `project.slug` (web renders ticket `<homeProjectSlug>-<number>`).

- [ ] **Step 1: Write failing tests**

```ts
it("board lists home and linked tasks once each", …)       // pagination.total counts both
it("linked task sits in column with matching slug", …)
it("linked task without matching column goes to first column with badge", …) // statusMismatch true
it("linked task ordered by its board position", …)          // tp.position 0 sorts before home task position 5
it("linked card exposes home key only", …)                  // homeProjectSlug "VIS"; no home project id/name fields
it("public board hides linked task with private home", …)
it("project statistics include linked tasks", …)
it("internal linked task hidden from client board", …)      // P2 rule on top
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement**; flip matching `it.todo` rows in matrix. **Step 4: Run** + `… task-pagination task-related-pages project-list public-project-metadata visibility-board` → PASS; `pnpm openapi:check:fix`.
- [ ] **Step 5: Commit** `feat(task-project): linked tasks on boards`

### Task 6: Reorder + status on linked boards

**Files:**
- Modify: `apps/api/src/task/controllers/reorder-tasks.ts` (scope = board membership; home rows write `task.position`, linked rows write `task_project.position`; status resolves against each task's HOME via `resolveTaskStatusColumn(tx, task.projectId, status)`; `expectedTasks` compare board status + board position)
- Test: `tests/api-integration/task-project-reorder.test.ts`

**Interfaces:** `reorderTasks(projectId, tasks, userId, expectedTasks?)` signature unchanged. Mismatch card kept in its fallback column → client omits `status` → position only.

- [ ] **Step 1: Write failing tests**

```ts
it("reorder on linked board leaves home position untouched", …)
it("moving linked card to column changes status everywhere", …) // status S set; home column id = home's S column
it("status missing in home project returns 400", …)              // "Home project has no column for this status"
it("stale linked snapshot returns 409", …)
it("tasks.reordered event lists board positions", …)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… task-reorder task-position-bounds bulk-task-atomic-status` → PASS.
- [ ] **Step 5: Commit** `feat(task-project): per-board reorder and global status`

### Task 7: List, search, feed reads widened

**Files:**
- Modify: `apps/api/src/search/controllers/global-search.ts` (L206, L274, L445: access via `taskProjectAccessCondition`; `projectId` filter via `taskInProjectCondition`; EXISTS, never JOIN `task_project`)
- Modify: `apps/api/src/calendar-feed/service.ts` (L206), `task/controllers/export-tasks.ts` (L40; export adds `homeProject` column), `task-relation/controllers/get-project-task-relations.ts` (L18), `custom-field/controllers/get-custom-field-values-by-project.ts` (L27; values of linked tasks carry home field defs), `activity/controllers/get-workspace-activities.ts` (L63), `task/description-pages.ts` (L71)
- Test: `tests/api-integration/task-project-reads.test.ts`

**Interfaces:** Consumes `taskInProjectCondition`, `taskProjectAccessCondition`; P2 `access` params unchanged.

- [ ] **Step 1: Write failing tests**

```ts
it("search returns linked task once", …)                    // task in A + B, user accesses both → 1 hit
it("search finds task through linked project only", …)      // client via LNK → hit
it("ICS feed of linked project includes linked shared tasks", …)
it("export of linked project includes linked tasks", …)
it("custom field values on linked board use home fields", …)
it("workspace activity shows linked-only task to client", …)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement**; flip matrix todos. **Step 4: Run** + `… search-bounds search-workspace-dedup calendar-feed custom-field workspace-activity visibility-search-public` → PASS.
- [ ] **Step 5: Commit** `feat(task-project): widen list, search and feed reads`

### Task 8: Per-task access re-checks

**Files:**
- Modify (home-only checks → any-linked): `task/controllers/get-task-by-ticket-id.ts` (L89), `get-assigned-tasks.ts` (L48), `patch-task.ts` (L46-52), other `task/controllers/*` using `findInaccessibleProjectIds(actor, [task.projectId])`, `label/controllers/assign-label-to-task.ts` (L64), `create-label.ts` (L52), `get-labels-by-workspace-id.ts` (L22), `task-relation/controllers/get-task-relations.ts` (L74), `task/get-subtask-counts.ts`, `notification/resource-access.ts` (task branch), `utils/assert-assignable-user.ts`, `project-access/unassign-inaccessible-tasks.ts` (keep assignee if any link accessible), `utils/authorize-asset-access.ts` + `public-asset-routes.ts` (asset with `taskId` → any-linked project check, so P2 visibility 404 applies through links)
- Test: `tests/api-integration/task-project-access-sites.test.ts`

**Interfaces:**
- Produces: `assertAssignableUser(userId, workspaceId, projectIdOrIds: string | readonly string[], tx?)` — assignee must access ANY listed project; callers pass `listTaskProjectIds`. Everything else consumes Task 2 helpers.

- [ ] **Step 1: Write failing tests**

```ts
it("ticket lookup resolves through linked project", …)    // client via LNK: GET /task/by-ticket-id/VIS-1 → 200
it("assigned list includes linked-only task", …)
it("patch through linked project succeeds", …)
it("label assign through linked project succeeds", …)
it("client assignable via linked project", …)
it("mention notifies user with linked-only access", …)
it("restricting member keeps assignment when a link stays accessible", …)
it("asset of shared task readable through linked project", …) // client via LNK GET /asset/{id} passes access check (404 only if internal)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement**; flip matrix todos (none left). **Step 4: Run** + `… task-ticket-read-permissions assigned-tasks label notification-access project-access-management subtask-counts task-relation-boundaries` → PASS.
- [ ] **Step 5: Commit** `feat(task-project): any-linked access on per-task checks`

### Task 9: Realtime fan-out + web cache

**Files:**
- Modify: `apps/api/src/ws/index.ts` (task subscriber L1171-1227: broadcast to every id from `listTaskProjectIds`; `task.projects_changed` → `TASK_CREATED` on added, `TASK_DELETED` on removed, `TASK_UPDATED` on kept channels; `tasks.reordered` stays per board)
- Modify: `apps/api/src/task/controllers/delete-task.ts` (capture `projectIds` before delete; `task.deleted` carries them)
- Modify: `apps/web/src/lib/patch-board-task.ts` (L25: card with `linked: true` → return `null` → refetch), `apps/web/src/hooks/project-message-handler.ts`, `apps/web/src/types/task/index.ts` (`linked?`, `homeProjectSlug?`, `statusMismatch?`)
- Test: `tests/api-integration/task-project-realtime.test.ts`, `apps/web/src/lib/patch-board-task.test.ts`

**Interfaces:** Consumes P2 `messageForRecipient` (filter unchanged per channel).

- [ ] **Step 1: Write failing tests**

```ts
it("task update reaches sockets on home and linked boards", …)
it("deleted task notifies linked boards", …)
it("linking task sends TASK_CREATED to new board", …)
it("linked channel drops internal task events for client", …)  // P2 rule on linked channel
// web
it("linked card patch triggers refetch", …)                      // patchBoardTask → null
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + unit `… ws` + `… websocket-security visibility-realtime` + web `patch-board-task` → PASS.
- [ ] **Step 5: Commit** `feat(task-project): realtime per linked project`

### Task 10: MCP `projectIds[]`

**Files:**
- Modify: `packages/mcp/src/tools/register.ts` (`create_task` L299-331 `projectIds?: string[]` extra projects; new tool `set_task_projects { taskId, projectIds: string[], homeProjectId?: string }` → `PUT /api/task/projects/{id}`; `get_task` output passes `projectIds`)
- Modify: `packages/mcp/src/kaneo/task-helpers.ts` (`buildFullTaskUpdateBody` sends HOME `projectId`, never a linked one)
- Test: `packages/mcp/src/tools/register.test.ts`, `packages/mcp/src/kaneo/task-helpers.test.ts`

- [ ] **Step 1: Write failing tests**

```ts
it("create_task forwards projectIds", …)
it("set_task_projects calls the projects route", …)   // PUT /api/task/projects/t1 body {projectIds:[a,b], homeProjectId:b}
it("set_task_projects bounds projectIds to 20", …)    // 21 → input error
it("update_task keeps home projectId", …)
```

- [ ] **Step 2: Run** `pnpm --filter @kaneo/mcp test` → FAIL. **Step 3: Implement.** **Step 4: Run** + `node --import tsx apps/api/scripts/mcp-tool-input-bounds.test.ts` + `… vitest.config.ts mcp-tools` → PASS.
- [ ] **Step 5: Commit** `feat(mcp): multi-project task tools`

### Task 11: Web UI

**Files:**
- Create: `apps/web/src/components/task/properties/task-projects-popover.tsx` (multi-select + home pick), `apps/web/src/fetchers/task/set-task-projects.ts`, `apps/web/src/hooks/mutations/task/use-set-task-projects.ts`, `apps/web/src/components/task/task-linked-badge.tsx`
- Modify: `components/task/properties/properties-rail.tsx` (Project row L157-169 → projects popover; move stays reachable), `property-chips.tsx`
- Modify: `kanban-board/task-card/task-card-content.tsx` (ticket L62/L166 uses `homeProjectSlug`; linked + mismatch badges in ID row), `list-view/task-row-body.tsx` (L76), `list-view/index.tsx` (L427), `backlog-list-view/index.tsx` (L260)
- Modify: `hooks/queries/custom-field/use-task-custom-fields.ts` (L15) + `use-task-properties.ts` (L16-17) → use `task.projectId` (home), not route project
- Modify: `i18n/en-US.json` (`tasks.projects.{label,home,makeHome,add,remove,chooseHome}`, `tasks.linked.{badge,tooltip}`, `tasks.statusMismatch.tooltip`)
- Test: co-located `*.test.tsx`

- [ ] **Step 1: Write failing tests**

```tsx
it("projects popover sends full set with home", …)           // mutate({projectIds:[a,b], homeProjectId:a})
it("removing home asks for new home before saving", …)
it("linked card shows home ticket key", …)                    // "VIS-3" on LNK board
it("mismatch card shows status badge", …)
it("custom fields load from home project on linked board", …)
```

- [ ] **Step 2: Run** `pnpm --filter @kaneo/web exec vp test run --config vitest.config.ts task-projects task-card custom-field` → FAIL.
- [ ] **Step 3: Implement** + `pnpm i18n:check:fix`. **Step 4: Run** → PASS; `pnpm --filter @kaneo/web typecheck` → 0 errors.
- [ ] **Step 5: Commit** `feat(web): multi-project task controls`

### Task 12: Full verification

- [ ] **Step 1: Matrix check.** `visibility-leak-matrix` runs `home` + `linked` fixtures, zero `it.todo` left, every `VISIBILITY_READ_PATHS` row green in both.
- [ ] **Step 2: Run** `pnpm --filter @kaneo/api exec vp test run --config vitest.integration.config.ts` → 0 failures.
- [ ] **Step 3: Run** `pnpm test`, `pnpm typecheck`, `pnpm lint`, `pnpm openapi:check`, `pnpm i18n:check` → all exit 0.
- [ ] **Step 4: Browser pass** (ego-browser): `pnpm dev`; link task A→B; drag on B changes status on A; mismatch badge on project lacking column; remove home → pick new home → number changes; client restricted to B sees shared linked task, not internal one. Screenshots to PR body.
- [ ] **Step 5: Commit** fix-ups `test(task-project): complete multi-project leak matrix`; report commands + results.
