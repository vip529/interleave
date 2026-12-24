# 001 · Can two successful scans grant entry twice?

**Stage 1 · Prototype evidence.** A separate Turnstile prototype ran under Blood 0.0.22. This repository still contains only the plan and learning material.

## Prediction

A gate can read an available ticket and act on stale information. If scanning and claiming are separate actions, two grants require at least four actions because each gate must scan before it claims.

## Reconstruct the failure

Start with both gates idle. Each scan records eligibility if neither gate has granted entry. A split claim trusts that observation. An atomic claim checks availability and awards entry in one transition. The prototype passed both tests with `blood test`. Its `blood run` output gave this witness, replayed below in gate order A, B.

| Action | Split policy | Atomic policy |
| --- | --- | --- |
| A scans | Ready, idle | Ready, idle |
| B scans | Ready, ready | Ready, ready |
| A claims | Granted, ready | Granted, ready |
| B claims | Granted, granted | Granted, denied |

The third step makes B’s observation stale. The fourth step exposes the bug. The trace meets the four-action lower bound.

## What was checked

A separate exhaustive search of the atomic model covered 10 states and 12 transitions. Neither two grants nor two denials were reachable. Every enabled step advances a gate toward completion, so a maximal execution finishes in at most four steps. A system that could retry forever would need a separate progress argument.

This result assumes one store, one attempt per gate and no crashes. It says nothing about whether a deployed database actually makes the claim atomic.

## Next experiment

Rebuild the model from the [plan](../../PLAN.md) and force every claim to deny entry. Predict which rule still passes and which rule catches the defect. Save the shortest failing trace.
