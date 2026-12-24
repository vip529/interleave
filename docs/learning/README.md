# Interleave learning journal

Use Blood to model concurrent workflows, find counterexamples and explain exactly what a verification result guarantees.

## Learning goals

| Area | Skill to demonstrate |
| --- | --- |
| Blood and systems programming | Represent states and actions with enums and structs. Explain which values are copied, borrowed or owned when saving a trace. Keep transitions deterministic and identify the effects needed to write a report. |
| Formal verification | Translate a business rule into a state invariant. Distinguish a safety violation from a liveness failure and state any fairness or termination assumptions. |
| Algorithms | Trace a breadth-first search by hand. Explain why first discovery gives a shortest path for unit-cost edges and how visited states and parent links affect memory. |
| Concurrency | Identify stale reads, name the instant an atomic claim takes effect and construct a schedule that breaks the split policy. |
| Testing and performance | Compare generated schedules with exhaustive search. Measure how actor count changes reachable states, time and peak memory. Explain when a search budget prevents a proof. |
| Distributed systems | Model a retry after a lost response. Explain which guarantee depends on the external provider remembering a request key. |

After the first release, compare a small history against a sequential specification to study linearizability. Explore temporal logic and fairness with a model that permits indefinite retries. Browser-side WebAssembly search is an optional experiment after profiling the native engine.

## Entries

| Entry | Evidence |
| --- | --- |
| [001 · Can two successful scans grant entry twice?](001-two-gates.md) | Separate Blood prototype, rerun with version 0.0.22 |

## Keeping the journal

Follow the [implementation plan](../../PLAN.md) in order. Copy the [entry template](TEMPLATE.md) to the next numbered Markdown file and add a row above. Keep each note focused on one question. Link the code revision and any raw measurements when available. Record surprising results and failed attempts, including what remains unresolved.
