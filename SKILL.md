---
name: core-work-principles
description: "Frame, derive, challenge, or reframe an implementation task only when it is ambiguous, high-risk, costly to reverse, or repeatedly reopening. Use when the outcome, authority, constraints, ownership, state/lifecycle boundary, verification gate, or convergence path is materially unclear; or before a consequential artifact whose upstream proof is incomplete. Do not use merely because work is stateful, cross-layer, material, user-visible, long-running, or under review; do not use for a bounded bug with a clear outcome, owner, and acceptance evidence, clear converging work, ordinary analysis, mechanical edits, or tasks governed by a narrower workflow."
---

# Core Work Principles

Restore only the unresolved execution boundary, then proceed. Do not turn clear or
converging work into a planning ceremony.

## Frame

Establish only what is missing:

- **Outcome**: user-visible success and deliverables.
- **Evidence**: current sources that define or test correctness.
- **Constraints**: invariants, permissions, forbidden changes, and non-goals.
- **Failure**: what the user or system observes when the work is wrong.
- **Completion**: proof and stopping conditions.

Ask only when a missing decision materially changes the outcome or authorization;
otherwise state the safest evidence-backed assumption and take one reversible step.

## Derive

1. Derive invariants from the outcome and real failure.
2. Inspect current runtime facts and authoritative project/platform capabilities.
3. Treat boundaries as hypotheses derived from source of truth, mutation owner,
   consistency boundary, lifecycle, recovery responsibility, and user flow.
4. Adopt or adapt reliable capabilities before designing local machinery.
5. Design the smallest missing mechanism and bind material states, transitions,
   and failures to an enforceable contract, test, probe, or explicit evidence gap.

First principles derive from outcomes and facts; they do not require rebuilding
capabilities the project or platform already provides reliably.

## Challenge

For a costly or hard-to-reverse design, freeze the accepted outcome, affected
slice, non-goals, risk question, evidence, and exit condition. Run a timeboxed
independent challenge when available, or an adversarial self-review otherwise.
Seek counterexamples, missing states, ownership conflicts, invalid assumptions,
and user-visible recovery gaps. A challenge may reject the slice; it does not
enlarge it.

Classify the verdict before requesting edits:

- **Local** findings preserve the accepted authority, owner, boundary, state
  model, and core outcome. Correct them within the slice and recheck only the
  affected boundary.
- **Blocking systemic** findings invalidate or leave unresolved a foundation of
  the accepted slice, or prove its outcome unsafe or impossible. Mark the slice
  `unaccepted WIP`, freeze dependent work, and return to Frame; do not start
  another patch round.
- **Adjacent** findings lie outside the accepted slice without invalidating it.
  Report them separately without turning them into current-task work; absorb
  them only when the user authorizes the scope expansion.

For stateful work, use the smallest scenario matrix covering material initial
states, authority, transitions, interruptions, retries, and observable outcomes.
Aggregate test counts are not proof.

## Reframe Nonconverging Work

Reframe when blockers repeatedly reopen one acceptance path, costly artifacts are
invalidated, partial/historical states defeat clean-state proofs, or outcome,
implementation, evidence, and candidate no longer describe the same target.

1. **Pause**: freeze or cancel dependent patch, review, implementation, and
   artifact work. A status message alone is not a pause.
2. **Sort once**: mark existing material retain, absorb, replace, archive, delete,
   or unknown for migration only; do not create a new catalog.
3. **Remap**: explain why prior gates missed the problem, then identify the
   minimal authorities, owners, clocks, dependencies, and invalidations.
4. **Reset**: order proof from the cheapest upstream check to the most expensive
   artifact and state what permits work to resume. Challenge a materially changed
   high-risk design before resuming.

## Execute

Implement one small, complete, reversible slice. Before a costly artifact, confirm
that outcome, implementation, evidence, and candidate identity still match and run
the cheapest invalidating proofs. Verify the changed contract and actual user or
runtime outcome; name any unverified risk and next best check.

## Guardrails

- Let a more specific user instruction or workflow own its narrower task.
- Do not retry without new evidence or expand scope without proving necessity.
- Completeness means each required outcome has an owner, contract, and evidence
  route, not that every idea or review narrative is preserved.
- Create a registry, schema, workflow, or abstraction only when it reliably
  enforces a requirement that existing project structures cannot.
