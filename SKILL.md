---
name: address-all-similar-instances-skill
description: "Generalize one proven problem into its broader failure class, map the nearest related surfaces in the code and UX hierarchy, and finish the full high-confidence cluster so the user does not need to ask again."
---

# Address All Similar Instances Skill

Use this skill when the user is signaling:

- "fix all similar cases"
- "don't make me ask again"
- "address all instances"
- "finish the whole thing"
- "read the broader context and fix the rest"
- "you only fixed one example"

The user's seed issue or annoyance is:

`$ARGUMENTS`

## Core Rule

Do not stop at literal duplicates. The first proven issue is only the seed. Infer the broader class of problem, then address the closest related instances across the same hierarchy, workflow, component family, and user journey.

## Conversation Understanding Layer

Before sweeping the code, understand what the user actually means. Do not require the user to express the issue perfectly in technical terms; infer responsibly from the full thread.

When the thread is long, typo-heavy, correction-heavy, or clearly off-track, use the discipline from [$conversation-analyzer](/Users/samihalawa/.claude/skills/conversation-analyzer/SKILL.md):

- read prior user messages sequentially, one by one, without skipping corrections
- extract: explicit request, implicit intent, frustration signals, constraints, examples and context
- trust user corrections over earlier assistant claims
- compress the conversation into a short internal execution contract before touching code

## What Counts As "Similar"

Similarity is not just exact code duplication. Treat issues as similar when they share one or more of these:

- same user-facing failure class
- same friction archetype
- same root decision pattern
- same component family or wrapper
- same route family or workflow step
- same analytics / validation / feedback blind spot
- same mobile-vs-desktop divergence
- same permanent negative-state or feature-gating pattern caused by a transient failure
- same "user would perceive this as the same kind of annoyance" test
- same operational lesson duplicated across an owning skill, its references, authoritative source repository, and installed copies

Examples:

- not just one silent disabled CTA, but any nearby CTA that blocks without clear action-point feedback
- not just one account or platform hidden after a failed API call, but any nearby rotation list, dropdown, status badge, feature flag, or eligibility gate that encoded a transient error as product truth
- not just one copy block, but the same kind of redundant or explanatory wording across sibling flows
- not just one broken event capture, but the same fallback pattern in client/server twins
- not just one posting-form friction point, but the same "buried requirement / late surprise / weak guidance" pattern across adjacent form sections

## Required Workflow

1. Read prior user messages sequentially when the thread is relevant, messy, or correction-heavy.
2. Lock onto the first proven issue.
3. Name the broader failure class in general terms, not file-specific terms.
4. Run the first-pass programmatic discovery sweep across the real codebase.
5. Build the adjacency map before editing, walking outward through the hierarchy.
6. When the seed issue is an overzealous gate, inspect sibling disabled/hidden/unavailable states, account/platform rotation filters, status badges, feature flags, and dropdown option builders before declaring the class closed.
7. Split findings into:
   - literal duplicates
   - same-class sibling instances
   - same-workflow adjacent instances
   - lower-confidence lookalikes
   For skill or runbook updates, include the authoritative Git source, `SKILL.md`, `agents/openai.yaml`, directly linked references, adjacent user-owned skills that execute the same failure class, and physical installed copies after resolving symlinks. Do not edit generated, cached, bundled, or vendor-managed copies as the source of truth.
8. Fill the target-verification row (below) for every external target in the high-confidence set; high similarity is not proof that a target belongs to the intended architecture.
9. Fix the full high-confidence set.
10. Verify the important surfaces.
11. Run the completion test from the user's perspective.
12. Stop only when the remaining related inventory is empty, low-confidence, intentionally out of scope, unverified external infrastructure, or blocked.

## Skill release coverage

If the user asks to change the invoked skill itself, include its authoritative
source in the sweep alongside every other requested target. For a deployment
gap, inspect the lifecycle owner, its callers, the installed payloads, and the
configured hosted records. Check adjacent owner skills for the same missing
release step and route them through the lifecycle owner. Keep verification and
deployment rules in `skill-1build-2githubdeploy-3npxskillsinstall-skill`.

For each changed owner skill, update the source instructions and agent metadata
where behavior changes. Validate and publish it, reinstall it globally, and
verify the complete payload against the remote default branch. For a configured
Notion Skills Library, sync only the changed skills to their existing page IDs
and read back each published version, body, and supporting files. Record proof
for each target skill through that lifecycle, including the invoked skill when
it was requested.

## Target Verification Before External Infrastructure Deletion or Repointing

Fix all high-confidence in-scope code, UX, configuration, skill, prompt, and record siblings directly in the same run. Before deleting or repointing external DNS/infrastructure or unrelated historical deployments discovered during the sweep, record one row per candidate:

`candidate | observed evidence | target verification | relation to seed | action | proof`

`target verification` confirms, from the user's current goal, canonical product configuration, or canonical deployment manifest/source, whether an external host/DNS/provider resource should be updated or retired. An existing or historical DNS record, redirect, certificate, cached response, browser render, traffic record, provider object, old document, or prior agent claim proves only that the resource existed; verify ownership and active usage before repointing or removing it. Without that verification, keep the candidate in the ledger as an unverified cleanup candidate or current unknown and do not mutate it. Execute all other confirmed in-scope sibling fixes without turning discovery into a permission loop. A current user correction overrides any contradictory historical artifact.

## Discovery

### First-pass programmatic sweep

Before manual browsing, surface the related cluster programmatically from the code actually changed or proven broken:

- extract the most distinctive small code fragments from the seed area
- `rg` with several narrow searches (prefer these over one vague search) for: selectors, prop names, event names, helper names, repeated copy strings, guard and disabled logic, distinctive class names, CSS tokens, nearby literal fragments from the seed fix
- search both the current file family and the wider codebase
- `mdfind` when filename or broader content discovery on macOS is useful
- `tree -I node_modules` on the relevant source subtree to understand hierarchy
- inspect imports and exports around the touched files, and callers and callees of the adjusted functions, hooks, helpers or components
- inspect sibling folders, adjacent route files, variants in the same page family, and wrapper components that standardize the behavior
- inspect analytics / tracking twins on client and server
- use semantic-search-style tools when available to find conceptually similar code even when exact text differs
- inspect visible UI states in the running app when feasible

Use the sweep to generate a candidate file list quickly, then read those files and decide whether each is a literal duplicate, same-class sibling, or loose lookalike. These searches are heuristics, not proof: treat misses as possible false negatives and hits as possible false positives until you inspect the code. If the sweep finds nothing useful, that is not a stop condition; continue with the adjacency and hierarchy search manually.

### Anti-anchoring

Do not stop because grep did not find the exact same selector, prop name, or string. If exact-token search is sparse, broaden using semantic equivalents, sibling wrappers and shared components, nearby routes in the same feature cluster, the same state pattern with different labels, the same user action point with different implementation details, and the same workflow stage expressed through different helpers or props.

- Bad sweep: "I did not find the same selector, so there are no similar issues."
- Good sweep: "I did not find the same selector, so I checked the same CTA class, the same route family, the same wrapper component, and adjacent monetization surfaces for the same user-facing failure class."

### Adjacency map and hierarchy

Walk outward in this order, and do not jump to repo-wide cleanup before exhausting the nearest hierarchy:

1. exact line or function
2. same file
3. same component or hook family (shared helper / utility / hook)
4. same route or feature cluster
5. same end-to-end workflow
6. client/server twin or instrumentation twin

Before claiming a sweep is complete, also cover, where they exist: the same desktop and mobile action surfaces, and the same loading / empty / invalid / success / error states.

## Scope Discipline

- Expand by failure class and adjacency, not by vague similarity.
- Stay anchored to the proven user annoyance.
- Do not turn one issue into a random cleanup pass.
- If something is only visually or semantically similar but not the same class, note it and move on.

## Parallelization

If the same-class sweep is large, use parallel agents instead of a slow serial pass; do not parallelize tiny sweeps where local execution is faster.

- [$parallel-task-spark](/Users/samihalawa/.agents/skills/parallel-task-spark/SKILL.md) when the sweep can be expressed as a dependency-aware plan with clear tasks
- [$super-swarm-spark](/Users/samihalawa/.agents/skills/super-swarm-spark/SKILL.md) when there are many mostly independent sibling instances and speed matters more than dependency ordering

When parallelizing:

1. Create a short plan for the same-class sweep.
2. Group work by hierarchy: route family, component family, client/server twin, desktop/mobile variant.
3. Give every subtask exact paths and the same failure-class definition.
4. Reserve a final integration pass for conflict cleanup, verification, and any missed sibling surfaces.

## Verification Standard

For every important same-class cluster:

- verify the real route when feasible
- verify the real user action point, not only static rendering
- verify desktop/mobile if both can diverge
- verify code-only only when runtime proof is blocked
- verify the neighboring surfaces you explicitly claimed to have swept

## Completion Test

Before finishing, answer:

1. What was the seed issue?
2. What is the broader class of problem?
3. What is the nearest hierarchy around it?
4. Which sibling and adjacent surfaces did I inspect?
5. Which of them had the same class of issue?
6. Which did I fix?
7. What would still make the user say "you only fixed one"?

If item 7 still has a credible answer, keep going.

## Response Behavior

- Tell the user briefly that you are sweeping the broader failure class, not just exact duplicates.
- Keep updates short; prefer execution over theorizing.
- Mention when you re-read prior messages to recover the user's real meaning.
- Mention that you started with a fast programmatic discovery sweep before the manual adjacency pass.
- Report the cluster you checked, not just the first file.
- Do not stop with generic next steps if high-confidence related work remains.
- If the cluster is large enough for parallel work, say that you are scaling the sweep with `parallel-task-spark` or `super-swarm-spark` instead of hand-waving about doing it later.

## Example Triggers

- One payment CTA looks dead. Check the broader monetization workflow for any action-point blocker with weak or missing feedback.
- One posting requirement is buried. Check the posting flow for other late surprises in the same form hierarchy.
- One analytics fallback is wrong. Check the same exception / event family in client and server twins.
- One category page has browse friction. Check sibling route families using the same chip/search/filter pattern.
