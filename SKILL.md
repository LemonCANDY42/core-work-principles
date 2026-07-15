---
name: core-work-principles
description: "Frame, challenge, or reframe execution when an ambiguous or high-risk implementation task lacks a clear outcome, source of truth, hard constraints, or verification gate; when a material state, lifecycle, concurrency, data-contract, cross-layer, performance, platform, or release design needs independent challenge before implementation; before such work generates a costly build, deployment, migration, model, release, or external artifact; or when a supposedly closing task repeatedly reopens, invalidates expensive artifacts, or exposes historical or partially completed state failures. Do not trigger merely because work is cross-module, stateful, user-visible, or long-running; not for reviewing or explaining this skill, ordinary analysis or reporting, simple commands, mechanical edits, or work governed by a narrower procedure."
---

# Core Work Principles

Clarify or restore only the unresolved execution boundary, then proceed. Do not
turn a clear or converging task into a planning ceremony.

## Frame

Establish only the missing items:

- **Outcome**: user-visible success and required deliverables.
- **Authority**: current files, docs, issues, logs, tests, APIs, primary sources, or user decisions that define correctness.
- **Constraints**: hard requirements, safety boundaries, forbidden changes, and out-of-scope areas.
- **Failure mode**: what the user would see if the work is wrong.
- **Verification**: evidence that proves the result, or the gap if evidence cannot be collected.

Surface the frame only when it changes scope, sequence, or a needed decision. If
one missing decision blocks safe progress, ask; otherwise state the conservative
assumption and proceed.

When critical evidence is missing, give the safe invariant, the minimum evidence
needed to choose the first action, and one reversible next step. Do not substitute
a speculative end-to-end plan for missing project facts.

## Challenge Material Designs

For a material design part whose failure would be costly, cross-layer, or hard to
reverse, do not treat the first coherent solution as accepted merely because it
sounds complete.

Before implementation:

1. State the proposed shape, assumptions, invariants, important alternatives, and evidence.
2. Run a timeboxed independent challenge from the relevant angles, such as durability/concurrency, product/recovery behavior, test/operability, platform/security, or performance.
3. Ask each challenge to seek counterexamples, missing states, ownership conflicts, and invalid assumptions rather than general agreement.
4. Resolve material findings and revise the frame before implementation. If review is unavailable, perform the same adversarial self-review and disclose that fallback.

For stateful or multi-stage work, turn the design into the smallest useful scenario
matrix. Include materially distinct initial or historical states, source-of-truth
or upstream authority, transition or outcome, and lifecycle interruption or retry.
Map each required case to an executable check, production-safe probe, or explicit
evidence gap; aggregate test counts are not a substitute.

Skip this gate for mechanical or low-risk, no-behavior changes, and do not repeat
it when a narrower procedure already provides an equivalent challenge.

## Gate Expensive Artifacts

Before generating a costly build, deployment, migration, model, release, or
external artifact:

1. Confirm the accepted outcome, current plan, implementation, evidence, and candidate identity still describe the same target.
2. Run the cheapest upstream proofs that could invalidate it, including relevant state, contract, persistence, historical or partial-state, integration, and environment checks.
3. State the evidence that permits generation and the findings that would invalidate the artifact.
4. Do not proceed with unresolved blocking evidence gaps. If required proof can only be collected afterward, label the artifact provisional and minimize dependent work.

## Reframe When Work Stops Converging

Treat these as convergence warnings only when they recur or materially reopen a
supposedly closing task:

- Distinct blockers repeatedly reopen the same acceptance path.
- A costly build, deployment, migration, model, or external artifact is repeatedly invalidated.
- Clean-state tests pass while historical, stale, or partially completed states repeatedly fail.
- The accepted outcome, plan, implementation, evidence, or candidate artifact no longer describe the same target.

Before continuing:

1. **Pause**
   Stop further implementation and expensive artifact generation until the invalidation boundary is understood.

2. **Explain the misses**
   Reconstruct when each blocker appeared and why the prior plan, state model, tests, observability, or review did not expose it earlier.

3. **Remap the system**
   Map dependencies and artifact invalidations. For stateful work, include sources of truth, owners, lifecycle clocks, contracts, and relevant historical or partial states.

4. **Find the root cause before rescoping**
   Separate symptoms from root causes. Classify current blockers and independent findings only after their impact is understood; do not use deferral as a substitute for root-cause analysis.

5. **Reset the gates**
   Reorder verification from the cheapest upstream proof to the most expensive external artifact, and state what evidence permits implementation or artifact generation to resume.

6. **Challenge the revised frame**
   Apply the material-design challenge above before resuming when the revised frame changes a high-risk design.

## Execute

1. **Ground**
   Inspect live evidence before reasoning from memory. Use memory for preferences and prior decisions; verify mutable facts live. Stop when the next action is clear.

2. **Shape**
   Choose the least complex complete solution that can satisfy the frame. Prefer existing project patterns, platform APIs, and focused tools over new abstractions.

3. **Act**
   Work in small reversible slices. Touch only the requested surface unless the frame proves a wider change is necessary.

4. **Verify**
   Run a meaningful check such as a test, build, lint, typecheck, screenshot, inspection, source citation, root-cause proof, or product/design scenario check. If verification cannot run, name the unverified risk plainly.

## Guardrails

- A more specific user instruction, project procedure, or skill owns its narrower workflow.
- Use parallel agents or independent reviewers only when requested or justified by risk, and only when available. Keep delegated work bounded by the frame.
- Do not retry without new evidence.
- Do not expand scope without proving necessity.
- Do not change unrelated files, versions, formatting, or attribution.
- Completeness beats brevity: do not omit required deliverables, evidence, caveats, or next actions to make the process look smaller.
