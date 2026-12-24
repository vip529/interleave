# Interleave

Find the order of operations that breaks a rule.

Interleave is a planned visual debugger for concurrent workflows. Pick a finite model, ask Blood to explore the possible execution orders, and replay the shortest failure beside a corrected policy.

**Status** · Planning only. [Read the implementation plan](PLAN.md).

## First case · One ticket, two gates

Two gates scan the same ticket. Both see an unused ticket before either writes to the shared store. Does the second gate admit someone?

| Step | Operation | Separate read and write | Atomic claim |
| --- | --- | --- | --- |
| 1 | A scans | Eligible | Eligible |
| 2 | B scans | Eligible | Eligible |
| 3 | A claims | Admit A | Admit A |
| 4 | B claims | Admit B | Deny B |

The comparison explains the bug. A separate exhaustive search checks the corrected model across all its reachable states. The result applies only to the rules and assumptions shown in the model.

The first release will run locally, with curated scenarios and no account or hosted service.

## What you'll learn

Use Blood to model concurrent workflows, find counterexamples and explain exactly what a verification result guarantees.

Explore the [learning goals](docs/learning/README.md) or start with [001 · Can two successful scans grant entry twice?](docs/learning/001-two-gates.md).
