# P2 Hidden Tasks + Internal Comments Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tasks + comments carry `visibility` (`shared` | `internal`); callers lacking `task:read_internal` / `comment:read_internal` never see internal items on any read path.

**Architecture:** One `apps/api/src/visibility/` module owns vocabulary, access resolution, SQL conditions. Choke point: per-resource lookup middleware (`workspace-access-middleware.ts`) returns 404 for hidden items. List queries add `visibleTaskCondition` / `visibleActivityCondition` beside existing `projectAccessCondition`. Outbound paths (notifications, plugins, realtime) gate per recipient or suppress. One table-driven leak matrix proves every read path with a client-role fixture user.

**Tech Stack:** Hono + zod-openapi, Drizzle (Postgres), better-auth access control (`packages/permissions`), node-ws realtime, React + TanStack Query web, vitest via vite-plus.

**Spec:** /Users/rafarj/code/agency-os/docs/superpowers/specs/2026-11-30-agency-os-design.md (§9; anti-goals §5; phases §11)

**Repo:** /Users/rafarj/code/kaneo-cloudflare. Branch off `origin/main` (`git fetch origin` first). Plan written against `8f71e646`.

## Global Constraints

- Spec §9 verbatim: "`task.visibility`: `shared` | `internal`."
- "New permission `task:read_internal`. Built-in owner/admin/member get it. Client role does not."
- "Project setting `defaultTaskVisibility`. System default `internal` (fail closed)."
- "Subtask of internal task inherits internal."
- "Time entries never visible to client role."
- "Comments: per-comment `visibility` (`shared` | `internal`). Staff composer defaults `internal`; one click flips. Client-written comments always `shared`. New permission `comment:read_internal`."
- "Test per path. Client-role fixture user. Internal item invisible incl. counts. Hidden item → 404, not 403."
- Anti-goal §5: internal task, comment, time entry leaks to client role on ANY read path = failure.
- PUBLIC repo. No client/agency names in code, tests, fixtures, commits, docs. Fixture role name: `client`.
- Runtime Node + vitest only. Realtime = existing node-ws path (`apps/api/src/ws`). No Workers code (P1 lane). DO realtime = P10.
- Repo rules (AGENTS.md): schema in `apps/api/src/database/`; migration via `pnpm --filter @kaneo/api db:generate`, inspect SQL, keep existing installs working; after route/schema change run `pnpm openapi:check:fix` (commits `apps/docs/openapi.json`); UI copy in `i18n/en-US.json`, then `pnpm i18n:check:fix`.
- Decisions taken in this plan (spec silent):
  - `viewer` built-in role gets NO `read_internal`.
  - Existing rows backfill `shared` (tasks + comments). New rows default `internal`.
  - Time entries gated by `task:read_internal` (read + write).
  - Comment write = `task:update` OR new `comment:create` (client role can comment without editing tasks).
  - Visibility changes only via dedicated routes. Full-body `PUT /task/{id}` never touches it.
  - Public project links + ICS feeds never include internal items (no viewer identity).
  - ALL outbound plugins (chat, generic webhook, GitHub/Gitea/GitLab sync, plugin-host) skip internal tasks + internal comments.
  - Inbound/imported tasks fall to DB default `internal`; inbound/imported comments set `internal`.
- Test commands (Postgres 18 test DB; `DATABASE_URL` db name must end `_test`; port 5432 may be busy locally, pick free port):
  - API integration: `pnpm --filter @kaneo/api exec vp test run --config vitest.integration.config.ts <file-filter>`
  - API unit: `pnpm --filter @kaneo/api exec vp test run --config vitest.config.ts <file-filter>`
  - Packages: `pnpm --filter @kaneo/permissions test`, `pnpm --filter @kaneo/mcp test`, `pnpm --filter @kaneo/web exec vp test run --config vitest.config.ts <file-filter>`
- Commits: conventional (`feat(visibility): …`), caveman body. Do not push unless coordinator asks.

## Review Focus

1. **Flip shared→internal after client loaded data.** Expect card gone on next refetch, realtime drops it, old notifications of that task vanish from client list. Tests: Task 11 (`notification list drops task later made internal`), Task 14 (`flip to internal sends TASK_DELETED to non-readers`).
2. **Role edited mid-session** (admin removes `task:read_internal` from a custom role). Expect next request 404; nothing cached. Test: Task 4 (`role losing read_internal gets 404 on next request`).
3. **Scoped API key on staff user** (`{task:["read"]}` key, e.g. agent token). Expect shared-only (fail closed). Tests: Task 3 (`scoped key without read_internal resolves shared-only`), Task 15.
4. **Full-body task PUT without `visibility`** (MCP `update_task`). Expect visibility unchanged. Test: Task 6 (`full PUT keeps internal visibility`).
5. **Client edits own comment / tries visibility field.** Expect 403 on `visibility`; comment stays `shared`. Test: Task 10 (`client cannot set comment visibility`).

---

### Task 1: Permission vocabulary + capabilities

**Files:**
- Modify: `packages/permissions/src/index.ts` (statement, roles)
- Modify: `packages/permissions/src/capabilities.ts`
- Test: `packages/permissions/src/index.test.ts`, `packages/permissions/src/capabilities.test.ts`

**Interfaces:**
- Produces: `statement.task` = `["create","read","update","delete","assign","read_internal"]`; `statement.comment` = `["create","read_internal"]`. `member`/`admin`/`owner` get `task:read_internal`, `comment:create`, `comment:read_internal`. `viewer` unchanged. `defaultRolePayloads` follow automatically. Capabilities `readInternalTasks: {task:["read_internal"]}`, `readInternalComments: {comment:["read_internal"]}`, `createComments: {comment:["create"]}`.

- [ ] **Step 1: Write failing tests**

```ts
it("adds read_internal to task and a comment resource", () => {
  expect(statement.task).toContain("read_internal");
  expect(statement.comment).toEqual(["create", "read_internal"]);
});
it("grants internal reads to member, admin, owner only", () => {
  for (const role of [member, admin, owner]) {
    expect(role.statements.task).toContain("read_internal");
    expect(role.statements.comment).toEqual(["create", "read_internal"]);
  }
  expect(viewer.statements.task).not.toContain("read_internal");
  expect(viewer.statements.comment).toBeUndefined();
  expect(defaultRolePayloads.member.comment).toEqual(["create", "read_internal"]);
});
// capabilities.test.ts
expect(workspaceCapabilities.readInternalTasks).toEqual({ task: ["read_internal"] });
expect(workspaceCapabilities.readInternalComments).toEqual({ comment: ["read_internal"] });
expect(workspaceCapabilities.createComments).toEqual({ comment: ["create"] });
```

- [ ] **Step 2: Run** `pnpm --filter @kaneo/permissions test` → FAIL (missing actions).
- [ ] **Step 3: Implement** statement + role edits + 3 capability bundles. Update existing `statement.task` equality assertion in `index.test.ts`.
- [ ] **Step 4: Run** `pnpm --filter @kaneo/permissions test` → PASS. Run `pnpm --filter @kaneo/api exec vp test run --config vitest.config.ts role-permissions` → PASS.
- [ ] **Step 5: Commit** `feat(permissions): add task/comment read_internal and comment:create`

### Task 2: Schema, migration, default-role backfill

**Files:**
- Modify: `apps/api/src/database/schema.ts` (`taskTable`, `projectTable`, `activityTable`)
- Create: `apps/api/drizzle/0079_<generated>.sql` (+ meta snapshot/journal from `db:generate`)
- Create: `apps/api/src/visibility/visibility.ts`
- Create: `apps/api/src/visibility/grant-internal-read-to-default-roles.ts`
- Modify: `apps/api/src/index.ts:432` (call after `seedDefaultWorkspaceRoles()`)
- Test: `tests/api-integration/visibility-schema.test.ts`

**Interfaces:**
- Produces: `VISIBILITIES = ["shared","internal"] as const`; `type Visibility`; `visibilitySchema` (zod enum, openapi description). Columns: `taskTable.visibility` text notNull default `"internal"`; `projectTable.defaultTaskVisibility` (`default_task_visibility`) text notNull default `"internal"`; `activityTable.visibility` text NULLABLE + check `activity_comment_visibility_check`: `type <> 'comment' OR visibility IS NOT NULL`. `grantInternalReadToDefaultRoles(database = db): Promise<number>` (rows changed).

- [ ] **Step 1: Write failing tests** (`beforeEach(resetTestDatabase)`)

```ts
it("defaults new tasks and projects to internal", …)        // insert w/o visibility → "internal"; project.defaultTaskVisibility → "internal"
it("rejects a comment activity without visibility", …)        // insert {type:"comment", content} → rejects /activity_comment_visibility_check/
it("allows non-comment activity without visibility", …)       // insert {type:"status_changed"} → visibility null
it("grants internal reads to stored member/admin rows once", async () => {
  // seed workspace_role rows: member + admin with OLD payload (no read_internal), viewer, custom "client"
  expect(await grantInternalReadToDefaultRoles()).toBe(2);
  // member/admin JSON now: task ⊇ ["read_internal"], comment = ["create","read_internal"]; viewer + client unchanged
  expect(await grantInternalReadToDefaultRoles()).toBe(0); // marker in data_migration: "visibility-default-roles-v1"
});
```

- [ ] **Step 2: Run** `… vitest.integration.config.ts visibility-schema` → FAIL.
- [ ] **Step 3: Implement.**
  - Schema columns as above (drizzle `check()` from `drizzle-orm/pg-core`).
  - `pnpm --filter @kaneo/api db:generate`. Hand-edit SQL so existing installs keep behavior: task column added `DEFAULT 'shared'` then `ALTER COLUMN visibility SET DEFAULT 'internal'`; activity column added nullable, `UPDATE activity SET visibility='shared' WHERE type='comment'`, then add check. Project column straight `DEFAULT 'internal'`.
  - Backfill fn: advisory lock + `dataMigrationTable` marker (pattern: `apps/api/src/migrations/column-migration.ts`). Parse `permission` JSON per row; skip unparsable rows; only roles `member`, `admin`. Call sits beside `seedDefaultWorkspaceRoles()`; if P1 moved that call, follow it.
- [ ] **Step 4: Run** test → PASS. Run `… vitest.integration.config.ts database-utc-defaults` → PASS (migration chain intact).
- [ ] **Step 5: Commit** `feat(visibility): add visibility columns and default-role backfill`

### Task 3: Visibility access helpers, client fixture, leak matrix scaffold

**Files:**
- Create: `apps/api/src/visibility/read-internal-permissions.ts`, `visibility-access.ts`, `resolve-visibility-access.ts`, `user-visibility-access.ts`, `filter-internal-readers.ts`, `visible-task-condition.ts`, `visible-activity-condition.ts`
- Create: `tests/api-integration/helpers/visibility/client-role.ts`, `create-visibility-workspace.ts`, `expect-no-internal.ts`, `read-paths.ts`
- Test: `tests/api-integration/visibility-access.test.ts`, `tests/api-integration/visibility-leak-matrix.test.ts`

**Interfaces:**
- Consumes: Task 1 vocabulary, Task 2 columns.
- Produces (P3 reuses these names verbatim):
  - `TASK_READ_INTERNAL: PermissionMap = { task: ["read_internal"] }`, `COMMENT_READ_INTERNAL = { comment: ["read_internal"] }`
  - `type VisibilityAccess = { tasks: boolean; comments: boolean }`; `FULL_VISIBILITY`, `SHARED_ONLY`
  - `resolveVisibilityAccess(c: Context): Promise<VisibilityAccess>` — wraps `workspacePermissionChecker(c)` (`utils/require-workspace-permission.ts`), honors API-key scope + instance admin.
  - `userVisibilityAccess(userId: string, workspaceId: string, options?: { apiKeyPermissions?: PermissionMap | null; database?: Pick<typeof db, "select"> }): Promise<VisibilityAccess>` — non-request callers.
  - `filterInternalReaders(workspaceId: string, userIds: Iterable<string>, permissions: PermissionMap, database?): Promise<Set<string>>` — batch; instance admins included.
  - `visibleTaskCondition(access: VisibilityAccess, visibility: SQLWrapper = taskTable.visibility): SQL | undefined` — `undefined` when `access.tasks`, else `visibility = 'shared'`.
  - `visibleTaskInWorkspacesCondition(readInternalWorkspaceIds: readonly string[], workspaceId: SQLWrapper, visibility: SQLWrapper = taskTable.visibility): SQL` — multi-workspace queries.
  - `visibleActivityCondition(access, visibility: SQLWrapper = activityTable.visibility): SQL | undefined` — non-readers: `visibility IS DISTINCT FROM 'internal'`.
  - `visibleActivityInWorkspacesCondition(readInternalWorkspaceIds, workspaceId, visibility = activityTable.visibility): SQL`
  - Test: `CLIENT_ROLE_PERMISSIONS = { workspace:["read"], project:["read"], task:["read"], label:["read"], comment:["create"] }`
  - Test: `createVisibilityWorkspace(): Promise<VisibilityWorkspace>`; `type VisibilityWorkspace = { workspace; staff; client; project; sharedTask; internalTask; internalChild; sharedComment; internalComment; timeEntry; markers: string[]; asClient: Requester; asStaff: Requester }`. `Requester = (path: string, init?: { method?: string; body?: unknown; headers?: Record<string,string> }) => Promise<Response>` — mocks session via `mockAuthenticatedSession`, calls `projectAccessApi()`.
  - Fixture content: owner + `staff` (role `member`) + `client` (role `client`, `workspace_role` row = `CLIENT_ROLE_PERMISSIONS`, `restrictToProjects` to `project`). `project` slug `VIS`, `isPublic: true`. Tasks numbered 1-3, all `dueDate` = tomorrow: `sharedTask`, `internalTask`, `internalChild` (internal subtask of `sharedTask` via `task_relation` `subtask`). `sharedComment` + `internalComment` on `sharedTask` (DB insert). `timeEntry` on `sharedTask`. Every internal string = unique marker (`INTERNAL-TASK-<uuid>`, `INTERNAL-CHILD-…`, `INTERNAL-COMMENT-…`, `TIME-ENTRY-…`) + internal ids in `markers`.
  - Test: `expectNoInternal(body: string, ctx: VisibilityWorkspace): void` — fails naming first marker found.
  - Test: `type ReadPath = { name: string; path: (ctx: VisibilityWorkspace) => string; clientStatus?: number; staffControl?: boolean; setup?: (ctx: VisibilityWorkspace) => Promise<void> }`; `VISIBILITY_READ_PATHS: ReadPath[]` (starts empty; Tasks 4-14 append; `name` = spec §9 path name).

- [ ] **Step 1: Write failing tests**

```ts
// visibility-access.test.ts
it("resolves full access for owner, admin, member", …)        // userVisibilityAccess → FULL_VISIBILITY
it("resolves shared-only for viewer and client", …)
it("resolves full access for instance admin non-member", …)
it("scoped key without read_internal resolves shared-only", …) // owner + apiKeyPermissions {task:["read"]} → SHARED_ONLY
it("filters internal readers in one batch", …)                // {staff, client} → Set{staff}
it("visibleTaskCondition keeps only shared rows for SHARED_ONLY", …) // select from task where cond → [sharedTask, ...] excludes internal ids
// visibility-leak-matrix.test.ts
it("fixture control: staff sees internal task on board", …)    // asStaff GET /task/tasks/{project.id} body contains internalTask title
it.each(VISIBILITY_READ_PATHS)("$name hides internal items from client", async (p) => {
  const ctx = await createVisibilityWorkspace(); await p.setup?.(ctx);
  const res = await ctx.asClient(p.path(ctx));
  expect(res.status).toBe(p.clientStatus ?? 200);
  expectNoInternal(await res.text(), ctx);
  if (p.staffControl) {
    const staffText = await (await ctx.asStaff(p.path(ctx))).text();
    expect(ctx.markers.some((m) => staffText.includes(m))).toBe(true); // fixture really holds internal data
  }
});
```

- [ ] **Step 2: Run** `… vitest.integration.config.ts visibility-access visibility-leak-matrix` → FAIL (modules missing).
- [ ] **Step 3: Implement** helpers + fixtures. Reuse `rolesAllow`, `splitRoles`, `hasInstanceAdminRole`, `workspacePermissionGrants` (`utils/workspace-permission-grants.ts`) instead of new role parsing.
- [ ] **Step 4: Run** both files → PASS (matrix has only control test).
- [ ] **Step 5: Commit** `feat(visibility): add access helpers and leak-matrix fixture`

### Task 4: Per-resource lookups 404 hidden items; time entries gated

**Files:**
- Create: `apps/api/src/visibility/assert-scope-visible.ts`
- Modify: `apps/api/src/utils/workspace-access-middleware.ts` (`ResourceScope`, `lookupScope` task/label/labelDeletion/timeEntry/activity/comment, `lookupMany`, after `c.set("workspaceId")` at ~L169)
- Modify: `apps/api/src/time-entry/index.ts` (every route's `requireWorkspacePermission` adds `task:["read_internal"]`)
- Test: `tests/api-integration/visibility-task-routes.test.ts`; append to `read-paths.ts`

**Interfaces:**
- Consumes: `resolveVisibilityAccess`.
- Produces: `type VisibilityScope = { taskVisibility?: Visibility | null; commentVisibility?: Visibility | null }`; `assertScopeVisible(c: Context, scopes: readonly VisibilityScope[], notFoundMessage: string): Promise<void>` throws `HTTPException(404, { message: notFoundMessage })`. `ResourceScope` gains `taskVisibility` + `commentVisibility`.

- [ ] **Step 1: Write failing tests**

```ts
it("returns 404 for every per-task route of an internal task", …)
// as client, internalTask: GET /task/{id}, /task/{id}/description, /comment/{id}, /activity/{id},
// /label/task/{id}, /external-link/task/{id}, /task-relation/{id}; PUT /task/title/{id};
// PATCH /task/bulk {taskIds:[internal], operation:"updatePriority", value:"high"}
// each → 404, body has no marker
it("returns 404 for an internal comment by id", …)            // PUT /comment/{internalComment.id} as client → 404
it("staff reaches every per-task route of an internal task", …) // same GET list as staff → 200
it("role losing read_internal gets 404 on next request", …)   // custom role "lead" w/ read_internal: 200; update workspace_role row; → 404
it("client cannot list or read time entries", …)             // GET /time-entry/task/{sharedTask.id}, /time-entry/{timeEntry.id} → 403; staff → 200
// read-paths.ts
{ name: "task detail by id", path: (c) => `/task/${c.internalTask.id}`, clientStatus: 404, staffControl: true },
{ name: "time entries", path: (c) => `/time-entry/task/${c.sharedTask.id}`, clientStatus: 403 },
```

- [ ] **Step 2: Run** `… visibility-task-routes visibility-leak-matrix` → FAIL (200s).
- [ ] **Step 3: Implement.** Lookups select `taskTable.visibility` (+ `activityTable.visibility` for comment/activity). Check runs after `validateWorkspaceAccess` + `assertProjectAccess` (project denial stays 403). `lookupMany`: any hidden id → 404 `"No tasks found"`, nothing written.
- [ ] **Step 4: Run** both + `… project-access read-permissions time-entry-duration` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): 404 hidden tasks and comments at lookup middleware`

### Task 5: Project `defaultTaskVisibility`

**Files:**
- Modify: `apps/api/src/project/schema.ts` (`createProjectBody`, `updateProjectBody`: `defaultTaskVisibility: visibilitySchema.optional()`)
- Modify: `apps/api/src/project/response.ts` (`projectSchema` field), `project/controllers/create-project.ts`, `update-project.ts`, `project/index.ts` (handler: changing field requires `TASK_READ_INTERNAL` else 403)
- Test: `tests/api-integration/visibility-project-default.test.ts`

**Interfaces:**
- Produces: project payloads carry `defaultTaskVisibility: Visibility`. `updateProject(..., defaultTaskVisibility?: Visibility)`.

- [ ] **Step 1: Write failing tests**

```ts
it("new project defaults to internal", …)                     // POST /project → body.defaultTaskVisibility === "internal"
it("staff sets default to shared", …)                         // PUT /project/{id} {…, defaultTaskVisibility:"shared"} → 200, persisted
it("role with project:update but no read_internal cannot change default", …) // → 403, unchanged
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… project.test project-detail-payload` → PASS; `pnpm openapi:check:fix`.
- [ ] **Step 5: Commit** `feat(visibility): project default task visibility`

### Task 6: Task visibility writes (create, set, inherit, duplicate, import)

**Files:**
- Modify: `apps/api/src/task/schema.ts` (`createTaskBody.visibility?`, new `updateVisibilityBody`)
- Modify: `apps/api/src/task/controllers/create-task.ts` (insert ~L172), `duplicate-task.ts` (insert L380-394 copies `visibility`), `import-tasks.ts`
- Create: `apps/api/src/task/controllers/update-task-visibility.ts`, `apps/api/src/task/list-subtask-descendant-ids.ts`
- Modify: `apps/api/src/task/index.ts` (create handler; new route), `apps/api/src/task/response.ts` (task + board task schemas: `visibility`), `task/controllers/get-task.ts` + `get-tasks.ts` selections
- Modify: `apps/api/src/task-relation/controllers/create-task-relation.ts` (subtask link under internal parent → child subtree internal)
- Test: `tests/api-integration/visibility-task-writes.test.ts`

**Interfaces:**
- Consumes: `resolveVisibilityAccess`, `visibilitySchema`.
- Produces:
  - `createTask({…, visibility?: Visibility, canReadInternal: boolean})` — rule: `canReadInternal ? input.visibility ?? project.defaultTaskVisibility : "shared"`. Same rule in `importTasks`.
  - Route `PUT /task/visibility/{id}`, operationId `updateTaskVisibility`, middleware `workspaceAccess.fromTask()` + `requireWorkspacePermission({ task: ["update", "read_internal"] })`, body `{ visibility }`, 200 `{ id, visibility, cascadedTaskIds: string[] }`, 409 parent internal.
  - `updateTaskVisibility(id: string, visibility: Visibility, actorId: string): Promise<{ id: string; visibility: Visibility; cascadedTaskIds: string[] }>` — `internal` cascades to all subtask descendants; `shared` → 409 `"Parent task is internal"` when any subtask parent internal. Publishes `task.visibility_changed` `{ taskId, projectId, workspaceId, visibility, previous, cascadedTaskIds, userId }` after commit.
  - `listSubtaskDescendantIds(tx: DbOrTx, taskId: string): Promise<string[]>` — recursive CTE over `task_relation` `relationType='subtask'`, cycle-safe.

- [ ] **Step 1: Write failing tests**

```ts
it("create uses project default when body omits visibility", …)  // default internal → "internal"; set project shared → "shared"
it("create honors explicit visibility for staff", …)
it("create forces shared for caller without read_internal", …) // custom role {task:["read","create"],project:["read"],workspace:["read"]} body internal → "shared"
it("sets visibility via dedicated route", …)                   // PUT /task/visibility/{shared} internal → 200
it("member without read_internal cannot set visibility", …)    // custom role with task:update only → 403
it("internal cascades to subtask descendants", …)              // parent→child→grandchild; cascadedTaskIds has both
it("shared rejected under internal parent", …)                 // → 409
it("linking subtask under internal parent makes child internal", …) // POST /task-relation subtask
it("duplicate copies visibility", …)
it("full PUT keeps internal visibility", …)                    // PUT /task/{id} full body w/o visibility → still "internal"
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… task.test task-duplicate task-mutation-parity task-relation-boundaries` → PASS; `pnpm openapi:check:fix`.
- [ ] **Step 5: Commit** `feat(visibility): task visibility writes and subtask inheritance`

### Task 7: Board/list/calendar, detail, subtask counts, description matches

**Files:**
- Modify: `apps/api/src/task/controllers/get-tasks.ts` (`GetTasksOptions.access`; `conditions` L122; public children revision L404-423; `publicOnly` forces `SHARED_ONLY`)
- Modify: `apps/api/src/task/controllers/get-task.ts` (parent lookup L58-68, counts), `apps/api/src/task/get-subtask-counts.ts` (new `access` param beside `userId`)
- Modify: `apps/api/src/task/description-pages.ts` (`getDeferredDescriptionMatches(projectId, query, after, access)`; `getDescriptionPage` public → shared only)
- Modify: `apps/api/src/task/index.ts` handlers pass `await resolveVisibilityAccess(c)`
- Test: `tests/api-integration/visibility-board.test.ts`; append `read-paths.ts`

**Interfaces:**
- Consumes: `visibleTaskCondition`, `resolveVisibilityAccess`, `SHARED_ONLY`.
- Produces: `getTasks(projectId, options: GetTasksOptions & { access?: VisibilityAccess }, userId?)` (omitted `access` = `SHARED_ONLY`, fail closed); `getSubtaskCounts(db, taskIds, workspaceId, publicOnly, userId?, access: VisibilityAccess = SHARED_ONLY)`.

- [ ] **Step 1: Write failing tests**

```ts
it("board omits internal tasks and counts for client", …)  // GET /task/tasks/{project} as client: ids = [sharedTask]; pagination.total === 1
it("board subtask counts exclude internal children", …)     // client sharedTask.subtaskCounts.total === 0; staff === 1
it("description matches skip internal tasks", …)           // GET /task/description-matches/{project}?query=<marker>
// read-paths.ts
{ name: "board/list/calendar", path: (c) => `/task/tasks/${c.project.id}`, staffControl: true },
{ name: "relations + subtask counts (detail)", path: (c) => `/task/${c.sharedTask.id}?view=board` },
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… task-pagination task-related-pages task-description-pages subtask-counts` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): filter board, detail and subtask counts`

### Task 8: Secondary task reads

**Files:**
- Modify: `apps/api/src/task/controllers/get-task-by-ticket-id.ts` (candidates WHERE L76-90; use grants for `read_internal` per workspace)
- Modify: `apps/api/src/task/controllers/get-assigned-tasks.ts` (`openAndMine` L38-49), `export-tasks.ts` (`exportTasks(projectId, access)`)
- Modify: `apps/api/src/task-relation/controllers/get-task-relations.ts`, `get-project-task-relations.ts` (`(projectId, access)`)
- Modify: `apps/api/src/project/controllers/get-projects.ts` (statistics L31-51), `apps/api/src/custom-field/controllers/get-custom-field-values-by-project.ts` (`(projectId, access)`), `apps/api/src/label/controllers/get-labels-by-workspace-id.ts`
- Test: `tests/api-integration/visibility-task-reads.test.ts`; append `read-paths.ts`

**Interfaces:** Consumes `visibleTaskCondition`, `visibleTaskInWorkspacesCondition`. Each controller gains trailing `access: VisibilityAccess` (handler passes `resolveVisibilityAccess(c)`).

- [ ] **Step 1: Write failing tests**

```ts
it("ticket lookup 404s internal task without 409 leak", …)  // GET /task/by-ticket-id/VIS-2 as client → 404
it("assigned list and count skip internal", …)              // assign client to internalTask; GET /task/assigned?workspaceId= → 0; countOnly → 0
it("project statistics count shared only", …)              // GET /project?workspaceId= → client totalTasks 1, staff 3
// read-paths.ts entries
{ name: "task detail by number", path: (c) => `/task/by-ticket-id/VIS-${c.internalTask.number}`, clientStatus: 404, staffControl: true },
{ name: "exports", path: (c) => `/task/export/${c.project.id}`, staffControl: true },
{ name: "relations", path: (c) => `/task-relation/project/${c.project.id}` },
{ name: "project list counts", path: (c) => `/project?workspaceId=${c.workspace.id}` },
{ name: "custom field values", path: (c) => `/custom-field/project/${c.project.id}/values` },
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… task-ticket-id task-ticket-read-permissions assigned-tasks project-list task-relation-project custom-field` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): filter secondary task reads`

### Task 9: Search, public project link, ICS feed

**Files:**
- Modify: `apps/api/src/search/controllers/global-search.ts` (short-id L203-214, text L271-280, activities L409-452; per-workspace grants)
- Modify: `apps/api/src/project/controllers/get-public-project.ts`, `apps/api/src/public-routes.ts` (task description route L126 → 404 internal)
- Modify: `apps/api/src/calendar-feed/service.ts` (task WHERE L204-227: `visibility = 'shared'` always)
- Test: `tests/api-integration/visibility-search-public.test.ts`; append `read-paths.ts`

**Interfaces:** Consumes `visibleTaskInWorkspacesCondition`, `visibleActivityInWorkspacesCondition`, `SHARED_ONLY`.

- [ ] **Step 1: Write failing tests**

```ts
it("search hides internal tasks and comments", …)  // GET /search?q=INTERNAL&workspaceId= as client: no marker; staff finds both
it("public board and task description skip internal", …) // anon GET /public-project/{id}; /public-project/{id}/task/{internal}/description → 404
it("ICS feed omits internal tasks", …)             // insert calendar_feed row; anon GET /calendar-feed/{token}/calendar.ics
// read-paths.ts
{ name: "search", path: (c) => `/search?q=INTERNAL&workspaceId=${c.workspace.id}`, staffControl: true },
{ name: "public project links", path: (c) => `/public-project/${c.project.id}` },
{ name: "ICS feed", path: (c) => `/calendar-feed/${c.feedToken}/calendar.ics`, setup: insertFeed },
```

(`setup` helpers live in `read-paths.ts`; they store `feedToken` on ctx — add optional `feedToken?: string` to `VisibilityWorkspace`.)

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… search-bounds search-workspace-dedup public-project-metadata calendar-feed` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): filter search, public board, ICS`

### Task 10: Comments + activity

**Files:**
- Modify: `apps/api/src/comment/schema.ts` (`createCommentBody.visibility?`, `updateCommentBody.visibility?`), `comment/index.ts`, `activity/index.ts` (`/activity/comment` POST/PUT), `activity/schema.ts`, `activity/response.ts` (+`visibility`)
- Create: `apps/api/src/utils/require-any-workspace-permission.ts`
- Modify: `apps/api/src/activity/controllers/create-comment.ts` (insert L51-65; events carry `visibility`), `update-comment.ts`, `apps/api/src/comment/controllers/get-comments.ts`, `activity/controllers/get-activities.ts`, `get-workspace-activities.ts` (WHERE L60-66 before LIMIT)
- Modify (writers set `visibility: "internal"`): `import/writer/write-import-comments.ts:32`, `github-integration/controllers/import-issues.ts:655`, `gitea-integration/controllers/import-gitea-issues.ts:440`, `gitlab-integration/controllers/import-gitlab-issues.ts:380`, `plugins/github/webhooks/issue-comment-created.ts:64`, `plugins/gitea/webhooks/issue-comment-created.ts:79`, `plugins/gitlab/webhooks/note-created.ts:82`
- Test: `tests/api-integration/visibility-comments.test.ts`; append `read-paths.ts`

**Interfaces:**
- Produces: `requireAnyWorkspacePermission(options: readonly PermissionMap[])` middleware (passes if any map satisfied; same API-key scope rules as `requireWorkspacePermission`). `COMMENT_WRITE_PERMISSIONS = [{ task: ["update"] }, { comment: ["create"] }]` on comment create/update/delete routes. `createComment(taskId, userId, content, { external?, workspaceId, visibility: Visibility })`; handler rule: `access.comments ? body.visibility ?? "internal" : "shared"`. `updateComment(userId, id, content, visibility?)`; `visibility` in body without `comment:read_internal` → 403. `getComments(taskId, access)`, `getActivitiesFromTaskId(taskId, viewerId, limit, access)`. Events `comment.created|updated|deleted` gain `visibility`.

- [ ] **Step 1: Write failing tests**

```ts
it("staff comment defaults internal", …)              // POST /comment/{shared} {content} as staff → visibility "internal"
it("staff posts shared comment", …)
it("client comment always shared", …)                 // as client {content, visibility:"internal"} → "shared"; client role has comment:create only
it("client cannot set comment visibility", …)         // client PUT own comment {content, visibility:"internal"} → 403
it("author flips own comment visibility", …)          // staff PUT {content, visibility:"shared"} → 200
it("comment list and activity feed hide internal comments", …)
it("workspace activity feed returns full page of visible rows", …) // 25 internal + 5 shared → client sees 5, no marker
// read-paths.ts
{ name: "comments", path: (c) => `/comment/${c.sharedTask.id}`, staffControl: true },
{ name: "activity", path: (c) => `/activity/${c.sharedTask.id}`, staffControl: true },
{ name: "workspace activity", path: (c) => `/activity/workspace/${c.workspace.id}`, staffControl: true },
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… comment.test comment-bounds comment-attribution workspace-activity import github-import` → PASS; `pnpm openapi:check:fix`.
- [ ] **Step 5: Commit** `feat(visibility): internal comments and filtered activity`

### Task 11: Notifications (in-app + email)

**Files:**
- Modify: `apps/api/src/notification/resource-access.ts` (`notificationResourceAccess` SQL + grants; `canReceiveResourceNotification` adds `extraRequired?: PermissionMap` and auto-requires `task:read_internal` when task internal)
- Modify: `apps/api/src/notification/controllers/create-notification.ts`, `apps/api/src/notification-preferences/delivery.ts` (re-check L376 passes `extraRequired` from `eventData.commentVisibility`)
- Modify: `apps/api/src/activity/controllers/create-comment.ts` (mention + `task_comment` eventData add `commentId`, `commentVisibility`)
- Modify: `apps/api/src/notification/index.ts` (`time_entry_created` L373-407 requires `TASK_READ_INTERNAL`), `apps/api/src/notification-preferences/resolve-email-task.ts` (column count L85-95 per recipient access)
- Test: `tests/api-integration/visibility-notifications.test.ts`; append `read-paths.ts`

**Interfaces:**
- Produces: `canReceiveResourceNotification(userId, resourceId?, resourceType?, database = db, extraRequired?: PermissionMap): Promise<boolean>`. Notification `eventData` for comment kinds: `{ …, commentId: string, commentVisibility: Visibility }`. `notificationReadAccess` hides rows whose task is internal, or whose `event_data->>'commentId'` is an internal comment, for workspaces lacking the grant.

- [ ] **Step 1: Write failing tests**

```ts
it("internal comment mention does not notify client", …)   // staff POST internal comment with <kaneo-mention id="client"> → no notification row for client
it("shared comment mention notifies client", …)
it("time entry on assigned task does not notify client", …)
it("notification list drops task later made internal", …)   // notify client on shared task; PUT visibility internal; GET /notification → 0
it("email task summary counts shared tasks only", …)        // resolveEmailTask for client recipient → column count excludes internal
// read-paths.ts
{ name: "notifications (in-app)", path: () => "/notification", setup: staffMentionsClientInternally },
// setup posts via API as staff: internal comment with `<kaneo-mention id="${client.id}">` on sharedTask
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… notification-access notification-delivery-events notification-read-permissions notification-workspace` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): gate notifications by task and comment visibility`

### Task 12: Assets

**Files:**
- Modify: `apps/api/src/public-asset-routes.ts` (select L79-102 joins task + activity visibility; `isPublicAsset` L19 requires shared task)
- Modify: `apps/api/src/utils/authorize-asset-access.ts` (`authorizeAssetAccess` adds visibility check → 404)
- Modify: `apps/api/src/activity/controllers/create-comment.ts`, `update-comment.ts` (set `asset.activityId` for assets referenced in content; reuse parser behind `deleteOrphanedAssets` in `storage/cleanup-assets.ts`)
- Test: `tests/api-integration/visibility-assets.test.ts`; append `read-paths.ts`

**Interfaces:** `authorizeAssetAccess(…)` returns 404 when: asset task internal + no `task:read_internal`; asset `activityId` internal comment + no `comment:read_internal`; `surface='comment'` with null `activityId` and caller ≠ `createdBy` + no `comment:read_internal` (draft, fail closed).

- [ ] **Step 1: Write failing tests**

```ts
it("client gets 404 for asset of internal task", …)
it("client gets 404 for asset in internal comment", …)
it("anonymous gets 404 for internal task asset on public project", …)
it("comment create links referenced assets to the comment", …) // asset.activityId === comment id
// read-paths.ts
{ name: "assets", path: (c) => `/asset/${c.internalAssetId}`, clientStatus: 404, setup: insertInternalAsset },
// add optional `internalAssetId?: string` to VisibilityWorkspace; no staff control (no object storage in integration DB tests)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + `… asset-read-permissions asset-visibility staged-task-attachments task-image-upload` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): hide assets of internal tasks and comments`

### Task 13: Outbound plugins + webhooks

**Files:**
- Create: `apps/api/src/visibility/outbound-allowed.ts`
- Modify: `apps/api/src/plugins/registry.ts` (top of every task/comment subscriber, L39-260)
- Modify: `apps/api/src/plugins/sync/eligibility.ts` (`canSyncTask` false for internal)
- Modify: `apps/api/src/plugin-host/events/event-bridge.ts` (`bridgeInternalEvent` drops internal before `mapInternalEvent`)
- Test: `tests/api-integration/visibility-outbound.test.ts`

**Interfaces:** `outboundAllowed(event: { taskId: string; commentVisibility?: Visibility | null }, database = db): Promise<boolean>` — false if task internal or comment internal.

- [ ] **Step 1: Write failing tests** (stub outbound send as in `tests/api/plugins/generic-webhook/events.test.ts`; publish with `{ waitForHandlers: true }`)

```ts
it("generic webhook skips internal task events", …)       // task.created internal → 0 sends; shared → 1
it("generic webhook skips internal comments", …)          // comment.created {visibility:"internal"} on shared task → 0
it("repo sync treats internal task as not syncable", …)    // canSyncTask(internal) === false
it("plugin-host bridge drops internal events", …)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + unit `… plugins` + integration `… integration-sync-rules provider-board-live-updates` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): suppress internal items in outbound integrations`

### Task 14: Realtime (node-ws)

**Files:**
- Modify: `apps/api/src/ws/project-message-schema.ts` (`taskVisibility?`, `commentVisibility?`, `becameInternal?`), `ws/broadcast-adapter.ts` (fields survive Redis), `ws/project-read-access.ts` (`getProjectReadAccess` also returns `internalTaskReaders`, `internalCommentReaders`), `ws/index.ts` (publishers L1162-1227 add fields; coalesce key L900; delivery loop L818-849; `tasks.reordered` L1239 strips internal ids)
- Create: `apps/api/src/ws/message-for-recipient.ts`
- Test: `tests/api-integration/visibility-realtime.test.ts` (pattern: `tests/api-integration/websocket-security.test.ts`)

**Interfaces:** `messageForRecipient(message: ProjectBroadcastMessage, canRead: { tasks: boolean; comments: boolean }): ProjectBroadcastMessage | null` — internal task msg + non-reader → `null`, except `becameInternal` → `{ type: "TASK_DELETED", projectId, taskId }`; internal comment + non-comment-reader → `null`; `TASKS_REORDERED` → internal ids removed (null if empty). Socket never closed for this.

- [ ] **Step 1: Write failing tests**

```ts
it("internal task events skip client sockets", …)          // fake ws for staff + client on project; task.updated internal → staff.send 1, client 0
it("flip to internal sends TASK_DELETED to non-readers", …)
it("internal comment updates skip client sockets", …)
it("reorder payload strips internal ids for client", …)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** + unit `… ws` + integration `… websocket-security` → PASS.
- [ ] **Step 5: Commit** `feat(visibility): filter realtime project messages`

### Task 15: MCP

**Files:**
- Modify: `packages/mcp/src/tools/register.ts` (`create_task` L300 `visibility?`; `create_task_comment` L458 `visibility?`; new tool `set_task_visibility { taskId, visibility }` → `PUT /api/task/visibility/{id}`)
- Test: `packages/mcp/src/tools/register.test.ts`, `tests/api-integration/visibility-mcp.test.ts`

**Interfaces:** MCP inherits API filters (tools call HTTP API with token). `update_task` full PUT unchanged (Task 6 guarantees visibility kept).

- [ ] **Step 1: Write failing tests**

```ts
// register.test.ts
it("create_task forwards visibility", …)              // body.visibility === "internal"
it("set_task_visibility calls the visibility route", …)
// visibility-mcp.test.ts: registerMcpTools with fetch stubbed to app.request; client API key (CLIENT_ROLE_PERMISSIONS)
it("list_tasks as client hides internal tasks", …)     // result text: expectNoInternal
it("list_task_comments as client hides internal comments", …)
```

- [ ] **Step 2: Run** `pnpm --filter @kaneo/mcp test` + integration `visibility-mcp` → FAIL. **Step 3: Implement.** **Step 4: Run** + `pnpm --filter @kaneo/api exec vp test run --config vitest.config.ts mcp-tools` + `node --import tsx apps/api/scripts/mcp-tool-input-bounds.test.ts` → PASS.
- [ ] **Step 5: Commit** `feat(mcp): visibility params and tool`

### Task 16: Web — task visibility UI, project default, role labels

**Files:**
- Modify: `apps/web/src/hooks/use-workspace-permission.ts` (helpers `canReadInternalTasks()`, `canReadInternalComments()`, `canCreateComments()`)
- Modify: `apps/web/src/types/task/index.ts` (`visibility?: Visibility`)
- Create: `apps/web/src/components/task/task-visibility-badge.tsx` (pattern: `task-recurrence-badge.tsx`), `apps/web/src/components/task/properties/task-visibility-popover.tsx`, `apps/web/src/fetchers/task/update-task-visibility.ts`, `apps/web/src/hooks/mutations/task/use-update-task-visibility.ts`
- Modify: `create-task-modal.tsx` (state ~L240, payload L568-596, chip toolbar L867; default = project `defaultTaskVisibility`), `fetchers/task/create-task.ts`, `hooks/mutations/task/use-create-task.ts`, `properties-rail.tsx` + `property-chips.tsx` (row), `kanban-board/task-card/task-card-content.tsx` (ID row L152-182), `list-view/task-row-body.tsx` (L82-98)
- Modify: `components/settings/project-general/project-details-section.tsx` (after `includeSubtasks` row), `project-form-values.ts`, `use-project-autosave.ts`, `fetchers/project/update-project.ts`
- Modify: `routes/_layout/_authenticated/dashboard/settings/workspace/roles.tsx` (`RESOURCE_LABELS.comment`, `PERMISSION_LABELS` for `task:read_internal`, `comment:create`, `comment:read_internal`)
- Modify: `i18n/en-US.json` (keys `tasks.visibility.{label,shared,internal,internalBadge}`, `settings:projectGeneral.defaultTaskVisibility.*`, `settings:workspaceRoles.resources.comment`, `settings:workspaceRoles.permissions.{task.read_internal,comment.create,comment.read_internal}.{label,description}`)
- Test: co-located `*.test.tsx` for popover, badge, modal, roles

**Interfaces:** Consumes API `PUT /task/visibility/{id}`, task `visibility`, project `defaultTaskVisibility`, capabilities from Task 1. Control hidden when `!canReadInternalTasks()` or while `isCheckingPermissions`.

- [ ] **Step 1: Write failing tests**

```tsx
it("hides visibility toggle without readInternalTasks", …)
it("create modal sends project default, toggle flips it", …)  // createTask called with visibility "internal", then "shared"
it("card shows internal badge only for internal tasks", …)
it("roles page lists comment resource and read_internal labels", …)
```

- [ ] **Step 2: Run** `pnpm --filter @kaneo/web exec vp test run --config vitest.config.ts visibility create-task-modal roles` → FAIL.
- [ ] **Step 3: Implement.** Run `pnpm i18n:check:fix`.
- [ ] **Step 4: Run** tests → PASS; `pnpm --filter @kaneo/web typecheck` → 0 errors.
- [ ] **Step 5: Commit** `feat(web): task visibility controls and badges`

### Task 17: Web — comment visibility UI

**Files:**
- Modify: `apps/web/src/components/activity/comment-input.tsx` (footer L74 toggle; default `internal` when `canReadInternalComments()`, absent otherwise), `fetchers/comment/create-comment.ts`, comment mutation hooks, `components/activity/comment-card.tsx` (marker beside `sourceName` L210; author flip), `components/activity/index.tsx` (`ActivityItem.visibility`)
- Modify: composer gate → `canCreateComments() || canUpdateTasks()`
- Modify: `i18n/en-US.json` (`activity.comment.visibility.{internal,shared,toggle,internalMarker}`)
- Test: `components/activity/comment-input.test.tsx`, `comment-card.test.tsx`

- [ ] **Step 1: Write failing tests**

```tsx
it("staff composer defaults internal and one click flips to shared", …) // mutate called with visibility "internal" then "shared"
it("client composer has no toggle and sends no visibility", …)
it("internal comment shows internal marker", …)
```

- [ ] **Step 2: Run** → FAIL. **Step 3: Implement** + `pnpm i18n:check:fix`. **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** `feat(web): internal comment composer toggle`

### Task 18: Full verification

**Files:** none new (fix-ups only).

- [ ] **Step 1: Matrix completeness check.** `VISIBILITY_READ_PATHS` names cover spec §9 list: board/list/calendar, task detail by id, task detail by number, search, activity, notifications, comments, time entries, assets, relations + subtask counts, ICS feed, exports, public project links. Webhooks, MCP, realtime, email = dedicated tests (Tasks 11, 13, 14, 15). Comment counts: API returns none today (verified at plan time); re-grep `count(` near `activityTable` — any new hit gets a matrix entry. Missing name → add entry, rerun.
- [ ] **Step 2: Run** `pnpm --filter @kaneo/api exec vp test run --config vitest.integration.config.ts` → 0 failures.
- [ ] **Step 3: Run** `pnpm test`, `pnpm typecheck`, `pnpm lint`, `pnpm openapi:check`, `pnpm i18n:check` → all exit 0.
- [ ] **Step 4: Browser pass** (ego-browser): `pnpm dev`; staff creates internal task + internal comment; client user (role `client`, project-restricted) sees neither on board, detail URL (404 page), search, notifications. Screenshots to PR body.
- [ ] **Step 5: Commit** fix-ups `test(visibility): complete leak matrix`; report: paths covered, commands + results.
