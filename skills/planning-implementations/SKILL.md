---
name: planning-implementations
description: "Creates, revises or resumes technical implementation plans and task breakdowns, for requests like 'how should we implement this?' or 'plan the fixes for this audit'. Applies to small tasks when a plan is requested. Splits input spanning unrelated areas into ordered plans. Handles 'aside plans': parks out-of-scope or too-big work as stubs in .agents/plans/aside/ and derives plans from them. Not for implementation-only requests, requests to skip planning, or nontechnical planning."
license: MIT
---

# Planning implementations

Turn the request into a grounded, dependency-ordered plan another agent can execute without reconstructing decisions from chat history. Specify the minimum change that satisfies the request, with clear contracts and observable acceptance criteria.

## Mode

Explicit user instructions and higher-priority instructions beat these defaults. Planning does not itself authorize implementation, delegation, commits or external actions.

- **Plan or revise.** Investigate and deliver the plan; do not implement. A small task gets a proportionate plan.
- **Plan and execute.** If the user also asked for implementation, finalize and save the plan, then hand execution to `orchestrating-plans` within that authorization, with no extra approval round unless required. The logical-group question below still applies. A plan cannot start executing while another plan is in `executing/`: the new plan stays in `pending/` and the handoff says it waits.
- **Inspect or resume.** Read the saved plan and the actual progress, wherever it sits among the plan states; for a series, read every plan in it and report which is current. A blocked plan is reported with the reason it is blocked. A status question gets a status report. A request to continue goes to `orchestrating-plans`. Never infer permission from a saved status.
- **Aside.** Park out-of-scope or too-big work as an aside stub, or derive a full plan from an aside stub (see Aside plans).

Executing a plan, dispatching phases, gates, recovery, revisions during execution and commits belong to `orchestrating-plans`; implementing one phase belongs to the `phase-executor` agent.

## Plan states

Every plan is in exactly one state. Its folder under `.agents/plans/` names the state:

- **Pending**: not yet executing, in `pending/`.
- **Executing**: being executed, in `executing/`, with its phase manifests beside it.
- **Blocked**: awaiting something to complete, such as a user interaction or another agent's run, in `blocked/`. The plan names what it waits for and who or what resolves it; a blocked plan never leaves its reason unstated.
- **Completed**: done with nothing left to do, in `completed/`.

At most one plan sits in `executing/`. A plan cannot be executed while another plan is there, so a new plan waits in `pending/`. A blocked plan does not occupy `executing/`. Asides in `aside/` are not plans and sit outside these states.

## Interview

Ground the plan in the user's intent before grounding it in the repository. Work the open decisions as a tree: the root is the request, and each settled decision branches into the decisions that hang off it. Work the tree in rounds. One round asks every question whose prerequisites are already settled (the frontier), numbered, each with your recommended answer, then waits for the replies. A question that depends on an answer still open belongs to a later round, not this one.

- Facts are yours: anything the repository, tools or sources can settle, investigate and cite; never ask the user for it. An investigation still running is an unsettled prerequisite: only the questions downstream of it wait.
- Decisions are the user's: scope, trade-offs, costly or irreversible choices. Put each to the user with a recommendation, worded so agreeing takes one word.
- Skip any question whose answer would change nothing.
- Unattended or dispatched: take the most reasonable reading and record it as an assumption under the plan's `Assumptions and evidence`, with what breaks if it is wrong.

The interview ends when the frontier is empty: nothing left that could change the goal, scope or approach. Record each settled decision under "Decisions and conventions" with its origin: the user, a repository rule, or the planner. Rounds interleave with grounding: investigate facts for the next round while waiting.

## Ground the plan

1. Extract goal, requirements, constraints, non-goals and observable success criteria. Keep relevant conversation decisions in the plan. For list input (audit findings, review comments, bug reports) keep each item's original ID.
2. Inspect repository instructions and relevant skills, and the project's domain glossary and architecture records where they exist (`GLOSSARY.md`, ADRs), so the plan uses the project's terms and respects recorded decisions. Establish from evidence the project root, stack and versions, existing patterns, relevant paths and symbols, validation commands and current worktree state; record pre-existing changes.
3. Use available code-navigation or framework tools. For structure, use an installed code-graph skill if there is one, checking index freshness and coverage; otherwise targeted search and source reads. Do not rebuild a valid index repeatedly or enumerate unrelated integrations.
4. Verify interfaces and affected call sites before prescribing changes. Separate existing paths and symbols from proposed ones. Cite paths, symbols, versions or docs; label unverified details.
5. Take blocking unknowns to the Interview (above). State reversible assumptions and their consequences without asking approval for each.

For greenfield work or no source access, produce a provisional plan with explicit discovery tasks and conditional decisions. Do not invent repository facts or call the plan execution-ready while essential contracts are unresolved.

## Logical groups

Run after grounding, before choosing the approach. A group is work that can be planned, executed and verified alone. Typical trigger: an audit, review, bug list or broad request spreading across unrelated areas (models, actions, controllers, separate domains).

1. **Map** each item to the files and symbols it touches. Names and labels are not evidence of relation.
2. **Cluster** by relation: shared write scope, contract or validation means same group; disjoint write scopes and independent validation separate. Use one axis (layer, domain, file set, or kind of change such as schema vs behavior vs tests), the one leaving fewest cross-group dependencies.
3. **Order** by dependency: B follows A when B consumes a schema, contract or behavior A changes. Record each cross-group dependency; independent groups have no order.
4. **Do not split** when one change cuts through layers (use phases in one plan), when fewer than two groups remain, or for a single trivial item (merge it into the nearest group). Aim for 2 to 5 groups.
5. **Assign** each item to exactly one group; an item spanning groups goes to the earliest group that must change, with the contract noted in the later one.
6. **Ask** when two or more groups remain, before writing any plan: show each group's scope and item IDs, the order and a recommendation; offer separate plans in order (recommended), one combined plan, or another grouping. Use the environment's question tool, else ask inline; keep investigating read-only meanwhile. Skip if the user already chose. If asking is impossible (unattended or dispatched), default to the split and record it as an assumption in each plan.
7. **After the answer**, write one plan per group in order. Plans run one at a time; the next starts after the previous gate passes unless the user says otherwise. Re-verify baseline and evidence at the start of each later plan, since earlier ones changed the code.

## Aside plans

An aside is a todo stub for work that should not join the plan in hand: a nice-to-have, a completionist extra, an unrelated change, or a part too big for one plan. It is not a plan. Nothing executes it, and `orchestrating-plans` never reads `aside/`.

**Park work aside** when it lies outside the goal and acceptance criteria, or when it is too big to fit the plan. Never park a requirement the goal needs: keep it in the plan, or raise it in the Interview. Record each parked item under the plan's "Out of scope" with the aside ID.

Write the stub in `.agents/plans/aside/{aside-id}.md` with this template, saved as a plan is saved (draft, then `cp -n`, then `cmp`):

```markdown
# Aside: {title}

- id: {aside-id}
- origin: {plan id, or the request that raised it}
- reason: nice-to-have | completionist | unrelated | too-big
- created: {timestamp with timezone}

## Scope
{Two or three sentences: the work, and the original item IDs it covers.}

## Known facts
- {paths, symbols or constraints verified so far, each with its evidence}

## Open decisions
- {each decision the derived plan needs, with a recommendation}
```

**Derive a plan from an aside** when the user asks for aside plans or names one:
1. List the stubs in `aside/` with their reason. If none exist, say so. If several are plausible and the user did not name one, ask which to derive from, with a recommendation.
2. Check for duplicates. Compare the stub with every plan in `pending/`, `executing/`, `blocked/` and `completed/`, and with the other asides. If a plan already covers the work, delete the stub and tell the user which plan covers it. If another aside overlaps, ask the user before merging the two; a merged stub keeps the older ID.
3. Tell the user which aside the plan derives from, before grounding starts.
4. Treat the stub as a request. Its known facts may be stale, so ground the plan again and interview on its open decisions.
5. Write the full plan to `pending/` as usual, and record the source aside ID under "Scope".
6. After the plan is saved and its `cmp` check passes, read the aside file, delete it, and tell the user the aside was removed and which plan replaced it.

## Choose and bound the approach

Apply YAGNI, then KISS and DRY, then SOLID where existing complexity warrants it. First check whether current behavior already meets the need; otherwise prefer platform features, installed dependencies and project patterns before new code. Propose scope reductions rather than silently dropping requirements.

Keep changes traceable to the request: no adjacent cleanup, speculative abstractions or forced alternatives. Compare options only when a real tradeoff remains. Cover security, compatibility, migration, rollout and rollback when the change makes them relevant. Never omit required handling or tests just to cut lines.

Define the interfaces between phases before splitting ownership. Order phases by real dependencies, preferring independently verifiable outcomes over fixed technical layers. Parallel work needs satisfied dependencies and compatible write scopes and shared resources.

Decide where each phase's behavior is verified before writing phases. A seam is the public boundary a test crosses: an interface, route, CLI command or queue. Prefer an existing seam to a new one, and the highest seam that reaches the behavior; proposing a new seam is a design decision for the Interview, not a quiet one. Record the choices as testing decisions in the plan, one line per phase: the seam and what a test there asserts (observable behavior, never internals).

## Write the durable plan

Use the user's or repository's required location; otherwise a plan is always created in the `pending` folder, never in `executing`, until its execution begins. The header `status` matches the folder: `draft` and `ready` plans sit in `pending/`. Pending keeps proposals and amendments away from the plan under execution, so that plan keeps running while a new one is proposed or amended:
- Plan (not yet executing): `.agents/plans/pending/{plan-id}.md`
- Aside stub (todo, not a plan): `.agents/plans/aside/{aside-id}.md`
- Phase manifests (created during execution by `phase-executor`, beside the plan once it moved to executing): `.agents/plans/executing/{plan-id}/phase-{N}.md`

Use a descriptive kebab-case ID, adding a suffix only to avoid a collision. Revisions keep the ID and increment `revision`; a new linked plan only for a true replacement. Never overwrite an unrelated plan. Amend a pending plan where it is; a plan under execution is revised by `orchestrating-plans` where it lives. For a series use `{series-id}-{order}-{group}` (`audit-fixes-1-models`, `audit-fixes-2-actions`) and set `series`, `group`, `order`, `depends on plans`; plans with no mutual dependency may share an order number; find a series by its ID prefix across `pending/`, `executing/`, `blocked/` and `completed/`.

Save before presenting or dispatching. Draft the plan once as Markdown in a scratch file (the session scratchpad, not the repository), then copy it to the target path with a file-copy tool or `cp`: `cp -n` for a new plan ID so an existing plan is never overwritten, plain `cp` for a revision of the same ID. Confirm the copy with `cmp` against the draft. Write the target with a write tool only as a last resort, when no copy tool or `cp` is available or the copy fails; never re-output a plan that is already saved. If writes are unavailable, deliver the full Markdown inline, name the intended path and say persistence is unavailable. A native planning tool may mirror the file; the Markdown is canonical.

Scale detail to the work, but keep goal, scope, phases, checks and readiness explicit. The orchestrator sends the whole plan with every phase dispatch, so each line is paid once per phase: keep a line only if a reader would get something wrong without it. Leave out a section or field that has nothing to say; do not write "none".

The plan runs from general to specific, so a person who stops reading at any point has the widest picture the text so far can give. Everything above the marker line is for the person who approves the plan; everything below it is the executor's reference. Rules for the prose follow the template.

```markdown
# Plan: {title}

## Summary
{At most 40 words, in plain language, with no file paths or code identifiers: what changes for the user, and in how many phases.}

## Review focus
{For the person who approves the plan. At most 120 words, as exactly these four bullets in this order. Separate the items inside a bullet with semicolons; an item has at most 12 words and no reason.
- Decided without asking you: each decision the planner took that the user did not state.
- Not verified: each assumption, with what breaks in parentheses.
- Not doing: each out-of-scope item.
- This block lists what the plan says, not what it leaves out. Check the acceptance criteria against your request.}

## Goal and acceptance criteria
{Two or three plain sentences: what changes and why. Then numbered outcomes AC1, AC2, ... that anyone can observe, covering every requirement. Series plan: the original item IDs covered.}

## Scope
- In scope:
- Out of scope:
- Other groups: {series plans only: what belongs to them}

## Phases
| Phase | Delivers | Depends on | Status | Run notes |
| --- | --- | --- | --- | --- |

Reference for the executor starts here.

## Plan record
- id: {plan-id}
- revision: {integer}
- workspace: {project root or intended workspace}
- baseline: {revision and relevant dirty state, or unavailable/no VCS}
- updated: {timestamp with timezone}
- status: draft | ready | executing | blocked | completed
- execution authorization: {what the user authorized; approval conditions}
- series / group / order / depends on plans: {series plans only}

## Decisions and conventions
{Numbered D1, D2, ...: `decision; origin` (user, repository rule, or planner). Then "All phases:" with each rule that would otherwise repeat in every phase (the same parent actions, acceptance checks, out-of-scope paths or preconditions).}

## Assumptions and evidence
- Assumed: {AS1, AS2, ...: each assumption, and what breaks if it is wrong}
- Blocked: {blocker, and who resolves it}
- Verified: {only a fact that an instruction, contract or check depends on and that the executor cannot see in the files it edits, with path, symbol, version or doc}

## Contracts
{The design in a few sentences. Then every contract used by more than one phase, written once and verbatim in code blocks: the signature, schema or name, then one line per observable behavior and safety property (exact formats, messages, key names, error types, edge cases, invariants). Include contracts consumed from or provided to other plans.}

## Testing decisions
{One line per phase: the seam and what a test there asserts.}

## Phase {N}: {deliverable}
- GOAL: {the deliverable in one sentence}
- ACCEPTANCE CRITERIA: {one line each: `command, from its working directory -> expected result (executor or parent; the AC it serves)`; a manual check as its steps}
- PRECONDITIONS: {checkable claims about existing code this phase relies on}
- FILES IN SCOPE: {exact allow-list of existing and proposed paths, with symbols where they narrow the edit}
- PINNED CONTRACTS: {names of shared contracts ("Contracts: UserDto"); contracts only this phase uses, in full}
- INSTRUCTIONS: {numbered, one command of at most 15 words each; mark a step "not repeatable" if running it twice would do harm}
- EXEMPLARS: {existing files whose style to follow}
- OUT OF SCOPE: {nearby things this phase must not touch}
- PARENT ACTIONS: {commands only the parent may run (installs, migrations, version control) and when}
- RISKS AND RECOVERY: {what can go wrong and how to undo it}

## Integration and completion
{Only a cross-phase check, rollout or rollback that no phase owns.}

## Changes to the plan
{Revision, reason, affected phases.}
```

The first eight phase labels are the fields of the phase brief that `orchestrating-plans` sends, so keep the names exact and let the orchestrator copy the text without rewording. `PARENT ACTIONS` and `RISKS AND RECOVERY` are for the orchestrator and are not sent. Any `PINNED CONTRACTS` entry that names a shared contract is copied in full into the brief. Every phase keeps `GOAL`, `ACCEPTANCE CRITERIA`, `FILES IN SCOPE` and `INSTRUCTIONS`; the executor rejects a phase without them.

Size rules. A plan grows by repetition and by detail no reader needs; the contract is the one part that must stay complete.
- State each fact once, in the section that owns it. Elsewhere refer to it by ID or name (AC2, D3, "Contracts: UserDto"). A phase never restates a contract, a decision or a top-level acceptance criterion.
- A contract carries every behavior the result must show. If a behavior or safety property would appear only in an instruction or a risk, move it into the contract as one line. A contract with one line per function is too thin: the executor guesses the formats, messages and key names it does not state.
- Instructions say what to produce, not how. For a new file write one instruction per file ("Create X implementing <contract>", "Add tests for <contract> in Y"). For an edit to existing code, name the symbol and the change, and state what must stay the same as a contract line or an acceptance check.
- An instruction never lists test cases or implementation steps. Each contract line is a test case, and the executor chooses how to build it. An instruction over 15 words is carrying a behavior that belongs in the contract: move it there.
- A phase that creates files from contracts fits in about 100 words, and a phase that edits existing code in about 150. Past that, look for a restated contract, a listed test case, a how-to step or a field with nothing new to say.
- `PRECONDITIONS` never repeat the dependencies in the `Phases` table. `OUT OF SCOPE` names only a path the executor would plausibly touch; a path every phase must leave alone goes once under "All phases".
- `Verified` is not a record of the investigation, and never describes a file in a phase's `FILES IN SCOPE`: the executor reads those files. Most plans need fewer than five entries, each one sentence. A testing decision is one line of at most 20 words.
- A contract holds its behavior lines and nothing else: no summary sentence, no reason, no restated decision. An acceptance check that every phase shares is written once under "All phases".
- Give a reason only where a reader could undo the decision by improving it, or where the person must judge it. Put it in one clause beside the decision.
- Omit `PRECONDITIONS` that only say a new file does not exist, `EXEMPLARS` when the files are new and the contract shows the style, and `RISKS AND RECOVERY` when recovery is only deleting the new files.

Writing rules. The readers are an executor with no chat history and nobody to ask, and a person who approves the plan and may read only its start.
- Put every decision the executor needs in the plan. If a colleague with no context would ask a question, answer it there.
- Open each section with its conclusion. Put hard stops before routine detail.
- Write one idea per sentence, in the active voice and present tense. Write steps as commands ("Add X to Y") with their articles and verbs. Fragments belong only in table cells, labels, decisions and acceptance checks.
- Name things: path, symbol, command, expected output. Do not write "as needed", "appropriate", "etc." or "similar".
- Use one word per concept. Explain a project term in the sentence where it first appears. Prefer a short nickname to an acronym, and avoid strings of more than three nouns.
- `Summary` and `Review focus` are the one allowed repetition: they repeat, in plain words, items owned by `Scope`, `Decisions and conventions` and `Assumptions and evidence`, because a person who reads only the start of a plan otherwise misses them. Write both without file paths or code identifiers, except commands the person types. Keep the last bullet of `Review focus` word for word. Keep `Summary` within its 40 words and `Review focus` within its four bullets: a person who reads only the first 150 words must still reach the assumptions, and a label repeated per item or a reason beside a decision pushes them out.
- Put a condition before its instruction ("If the table exists, skip step 3").
- Use numbered lists for ordered steps and bullets for the rest. Use a table only to compare items on the same attributes.
- Cut filler, hedging and restated headings. Never cut a fact that changes what the executor does.
- On revision, keep unchanged steps word for word and in order: the executor compares its manifest with the plan's steps.

Rollup statuses: `pending`, `executing`, `waiting`, `failed`, `completed`, `skipped`. `waiting` means the phase awaits a prerequisite, input or another phase. Completed means the phase's gate passed, not that a commit exists. Skipping needs a reason and a replacement for any still-required outcome. Name real commands only when verified, otherwise add a discovery step. A check can be inspection, a build, a test or a manual procedure; do not add a test per bookkeeping action or rerun a suite per step.

## Readiness and delivery

Mark the plan ready only when: every requirement maps to a phase and an acceptance check; for a series, every original item is in exactly one plan and plan dependencies are acyclic; phase dependencies are acyclic with prerequisites and shared interfaces explicit; existing facts are evidenced and proposals labeled; the testing decisions cover every phase with observable behavior, each at a named seam; each phase has its four required fields, with one action per instruction, a check and a runner for every acceptance criterion, and every install, migration or version-control command listed under `PARENT ACTIONS` or the all-phases rules; every behavior an acceptance check or instruction relies on is a line in a contract; no blocker hides as an assumption; `Review focus` lists every decision the user did not state, every assumption and every out-of-scope item; an executor can understand the whole request from the plan and its accessible artifacts.

Open the summary with the `Review focus` items, then give the approach, phase order (and plan order), blockers and saved paths. Planning-only work stops there. For authorized execution continue with `orchestrating-plans`, one plan at a time.
