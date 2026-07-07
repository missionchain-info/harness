# QA Agent Design Guide

A guide to reference when including a QA agent in a build harness. Based on bug patterns discovered in a real project and analysis of their root causes, it provides a verification methodology for systematically catching defects that QA tends to miss.

---

## Table of Contents

1. Patterns of defects QA agents miss
2. Integration Coherence Verification
3. QA agent design principles
4. Verification checklist template
5. QA agent definition template

---

## 1. Patterns of defects QA agents miss

### 1-1. Boundary Mismatch

The most frequent defect. Two components are each implemented "correctly," but the contract breaks at the point where they connect.

| Boundary | Mismatch example | Why it is missed |
|--------|-----------|-----------|
| API response → frontend hook | API returns `{ projects: [...] }`, hook expects `SlideProject[]` | Each verifies fine individually; no cross-boundary comparison |
| API response field name → type definition | API returns `thumbnailUrl` (camelCase), type is `thumbnail_url` (snake_case) | Casting with a TypeScript generic hides it from the compiler |
| File path → link href | Page lives at `/dashboard/create` but the link points to `/create` | File structure and href are not cross-compared |
| State transition map → actual status update | Map defines `generating_template → template_approved`, but the transition is missing in code | Only the map's existence is checked; not every update site is traced |
| API endpoint → frontend hook | API exists but has no corresponding hook (never called) | API list and hook list are not mapped 1:1 |
| Immediate response → async result | API returns `{ status }` immediately, frontend accesses `data.failedIndices` | Only the type is checked, without distinguishing sync/async responses |

### 1-2. Why static code review does not catch this

- **Limits of TypeScript generics**: `fetchJson<SlideProject[]>()` — compiles even if the runtime response is `{ projects: [...] }`
- **`npm run build` passing ≠ correct behavior**: with type casting, `any`, or generics, the build succeeds but fails at runtime
- **Existence check vs. connection check**: "Does the API exist?" and "Does the API's response match the caller's expectation?" are entirely different verifications

---

## 2. Integration Coherence Verification

The **cross-boundary comparison** verification area that a QA agent must include.

### 2-1. API response ↔ frontend hook type cross-verification

**Method**: Compare each API route's `NextResponse.json()` call site against the corresponding hook's `fetchJson<T>` type parameter.

```
Verification steps:
1. Extract the shape of the object passed to NextResponse.json() in the API route
2. Check the T type of fetchJson<T> in the corresponding hook
3. Compare whether the shape and T match
4. Check for wrapping (if the API returns { data: [...] }, confirm the hook extracts .data)
```

**Patterns to watch especially:**
- Pagination API: `{ items: [], total, page }` vs. frontend expecting an array
- Mismatch across snake_case DB field → camelCase API response → frontend type definition
- Shape difference between the immediate response (202 Accepted) and the final result

### 2-2. File path ↔ link/router path mapping

**Method**: Extract the URL path of page files under `src/app/`, and compare against every `href`, `router.push()`, and `redirect()` value in the code.

```
Verification steps:
1. Extract the URL pattern from page.tsx file paths under src/app/
   - (group) → removed from the URL
   - [param] → dynamic segment
2. Collect every href=, router.push(, redirect( value in the code
3. Confirm each link matches an actually existing page path
4. Watch for the URL prefix of pages inside a route group (e.g. under dashboard/)
```

### 2-3. State transition completeness tracing

**Method**: Extract every `status:` update from the code and compare against the state transition map.

```
Verification steps:
1. Extract the list of allowed transitions from the state transition map (STATE_TRANSITIONS)
2. Search for the .update({ status: "..." }) pattern in every API route
3. Confirm each transition is defined in the map
4. Identify transitions defined in the map but never executed in code (dead transitions)
5. In particular: confirm the transition from an intermediate state (e.g. generating_template) to a final state (template_approved) is not missing
```

### 2-4. API endpoint ↔ frontend hook 1:1 mapping

**Method**: List every API route and frontend hook to confirm they pair up.

```
Verification steps:
1. Extract the endpoint list per HTTP method from route.ts under src/app/api/
2. Extract the fetch call URL list from use*.ts under src/hooks/
3. Identify API endpoints not called by any hook → flag as "unused"
4. Judge whether "unused" is intentional (e.g. admin API) or not (a missing call)
```

---

## 3. QA agent design principles

### 3-1. Use the general-purpose type, not the Explore type

If the QA agent is the `Explore` type, it can only read. But effective QA requires:
- Searching for patterns with Grep (extracting every `NextResponse.json()`)
- Automatic comparison via script execution (API shape vs. hook type)
- The ability to make fixes when needed

**Recommended**: set it to the `general-purpose` type, and specify a "verify → report → request fix" protocol in the agent definition.

### 3-2. Prioritize "cross-boundary comparison" over "existence check" in checklists

| Weak checklist | Strong checklist |
|---------------|---------------|
| Does the API endpoint exist? | Does the API endpoint's response shape match the corresponding hook's type? |
| Is the state transition map defined? | Does every status update site match a transition in the map? |
| Does the page file exist? | Does every link in the code point to an actually existing page? |
| Is TypeScript strict mode on? | Is there type safety bypassed via generic casting? |

### 3-3. The "read both sides at once" principle

To catch boundary bugs, QA must not read only one side. It must always:
- Read the API route **and** the corresponding hook **together**
- Read the state transition map **and** the actual update code **together**
- Read the file structure **and** the link paths **together**

State this principle explicitly in the agent definition.

### 3-4. Run QA right after each module is complete, not after the build

Placing QA only at "Phase 4: after everything is complete" in the orchestrator means:
- Bugs accumulate, raising the cost of fixing them
- Early boundary mismatches propagate into later modules

**Recommended pattern**: perform cross-verification of an API + its corresponding hook immediately when each backend API is complete (incremental QA).

---

## 4. Verification checklist template

An integration coherence checklist for web applications, to include in the QA agent definition.

```markdown
### Integration coherence verification (web app)

#### API ↔ frontend connection
- [ ] Every API route's response shape matches the corresponding hook's generic type
- [ ] Wrapped responses ({ items: [...] }) are unwrapped in the hook
- [ ] snake_case ↔ camelCase conversion is applied consistently
- [ ] The immediate response (202) and the final result shape are distinguished on the frontend
- [ ] Every API endpoint has a corresponding frontend hook that is actually called

#### Routing coherence
- [ ] Every href/router.push value in the code matches an actual page file path
- [ ] Path verification accounts for route groups ((group)) being removed from the URL
- [ ] Dynamic segments ([id]) are filled with the correct parameters

#### State machine coherence
- [ ] Every defined state transition is executed in code (no dead transitions)
- [ ] Every status update in the code is defined in the transition map (no unauthorized transitions)
- [ ] The transition from an intermediate state to a final state is not missing
- [ ] X in the frontend's state-based branch (if status === "X") is actually reachable

#### Data flow coherence
- [ ] The mapping between DB schema field names and API response field names is consistent
- [ ] Frontend type definition field names match the API response field names
- [ ] null/undefined handling for optional fields is consistent on both sides
```

---

## 5. QA agent definition template

The core sections to include in the build harness's QA agent.

```markdown
---
name: qa-inspector
description: "QA verification specialist. Verifies spec compliance, integration coherence, and design quality."
---

# QA Inspector

## Core role
Verify implementation quality against the spec and **integration coherence between modules**.

## Verification priority

1. **Integration coherence** (highest) — boundary mismatches are the primary cause of runtime errors
2. **Functional spec compliance** — API/state machine/data model
3. **Design quality** — color/typography/responsiveness
4. **Code quality** — unused code, naming conventions

## Verification method: "read both sides at once"

Boundary verification must always **open both sides simultaneously** and compare:

| Verification target | Left (producer) | Right (consumer) |
|----------|-------------|---------------|
| API response shape | NextResponse.json() in route.ts | fetchJson<T> in hooks/ |
| Routing | page file path under src/app/ | href, router.push value |
| State transition | STATE_TRANSITIONS map | .update({ status }) code |
| DB → API → UI | table column name | API response field → type definition |

## Team communication protocol

- On discovery, immediately send the responsible agent a concrete fix request (file:line + how to fix)
- For a boundary issue, notify **both** agents on each side
- To the leader: a verification report (distinguishing pass / fail / unverified items)
```

---

## Real cases: bugs discovered in a real project

Everything in this guide is a lesson extracted from the real bugs below:

| Bug | Boundary | Cause |
|------|--------|------|
| `projects?.filter is not a function` | API → hook | API returns `{projects:[]}`, hook expects an array |
| All dashboard links 404 | file path → href | Missing `/dashboard/` prefix |
| Theme image not showing | API → component | `thumbnailUrl` vs. `thumbnail_url` |
| Theme selection not saved | API → hook | select-theme API exists, no hook |
| Create page waits forever | state transition → code | Missing `template_approved` transition code |
| `data.failedIndices` crash | immediate response → frontend | Accessing a background result from the immediate response |
| 404 when viewing slides after completion | file path → href | `/projects/` → `/dashboard/projects/` |
