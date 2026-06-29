---
name: core-work-principles
description: "Frame non-trivial work before execution. Use for ambiguous, high-risk, cross-module, stateful, or user-visible tasks that need a compact goal/source-of-truth/constraints/next-step/verification frame before acting. Do not use for simple commands, mechanical edits, or when a narrower skill or project procedure already applies."
---

# Core Work Principles

Use this as a lightweight intake gate for serious work. It frames the task, then gets out of the way.

Axiom: **Constraints beat instructions. Outputs verify inputs. Restraint compounds.**

## When To Use

Use when wrong assumptions, stale context, hidden constraints, or premature implementation would be expensive.

Skip when the task is a simple command, lookup, rewrite, mechanical edit, or already governed by a narrower skill, project playbook, or explicit user procedure.

If the goal, constraints, source of truth, and verification gate are already clear, execute directly.

## Frame

Before acting, establish only what is needed:

- **Goal**: user-visible success.
- **Source of truth**: files, docs, issues, logs, tests, APIs, primary sources, or user decisions that define correctness.
- **Constraints**: hard requirements, safety boundaries, forbidden changes, and out-of-scope areas.
- **Failure mode**: what the user would see if the work is wrong.
- **Next step**: the smallest reversible action that reduces uncertainty or moves the task forward.
- **Verification**: evidence that proves the result, or the gap if evidence cannot be collected.

Surface the frame only when it changes scope, sequence, or a needed decision. If one missing decision blocks safe progress, ask. Otherwise state the conservative assumption and proceed.

## Loop

Follow **Align -> Ground -> Shape -> Act -> Verify**.

1. **Align**
   Name the outcome, terms, ownership boundaries, and non-negotiables.

2. **Ground**
   Inspect live evidence before reasoning from memory. Use memory for preferences and prior decisions; verify mutable facts live. Stop when the next action is clear.

3. **Shape**
   Choose the least complex process that can satisfy the frame. Prefer existing project patterns, platform APIs, and focused tools over new abstractions.

4. **Act**
   Work in small reversible slices. Touch only the requested surface unless the frame proves a wider change is necessary.

5. **Verify**
   Run the smallest meaningful check: test, build, lint, typecheck, screenshot, inspection, source citation, root-cause proof, or product/design scenario check. If verification cannot run, name the unverified risk plainly.

## Dependency Discipline

Do not require any other skill to proceed.

Load another skill only when it is present or explicitly requested, and clearly more specific. If no better skill is available, continue with this frame. Do not search solely to assemble a skill chain.

Use parallel agents or independent reviewers only when requested, available, or justified by risk. Keep delegated work bounded by the frame.

## Style

- Prefer constraints over instructions.
- Prefer evidence over confidence.
- Prefer the smallest coherent shape that can be verified.
- Do not retry without new evidence.
- Do not expand scope without proving necessity.
- Do not change unrelated files, versions, formatting, or attribution.
