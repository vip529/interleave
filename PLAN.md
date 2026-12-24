# Interleave implementation plan

## Release goal

A developer can open a scenario, reproduce a race, explain which earlier observation became stale, and check a proposed fix without writing model-checking code. The first screen opens on the two-gate example with a single **Find failure** action.

## First model

One unused ticket, one shared store, two actors, one attempt each. Both actors start idle. At each step choose one active actor.

| Actor state | Action | Result |
| --- | --- | --- |
| Idle | Scan | Denied if the ticket is taken, otherwise ready |
| Ready | Claim using previous scan | Granted unconditionally |
| Ready | Claim atomically | Test availability and grant in one transition, otherwise deny |
| Granted or denied | None | Terminal |

Use only one claim policy per search. Derive ticket availability from whether either actor has been granted entry. Reject two grants at any point and reject zero grants when both actors finish. Each action advances an actor, so a run takes at most four actions. Exclude crashes, retries, replication lag and external gate hardware.

A separate Blood 0.0.22 prototype found a four-action witness and explored 10 states and 12 transitions for the atomic policy. Reproduce these as regression fixtures before building the viewer. Counts apply to this encoding only.

## Implementation sequence

Pair each stage with the [learning goals and journal](docs/learning/README.md). Before implementing a change, predict its behavior. At the end of the stage, record the smallest reproducible example, compare the outcome with the prediction and explain one design decision it informed.

### Learning checkpoints

| Stage | Evidence to add to the journal |
| --- | --- |
| 1 · Race | Reproduce [the two-gate trace](docs/learning/001-two-gates.md). Draw the state graph and show how a deny-all mutation exposes an incomplete specification. |
| 2 · Viewer | Trace ownership from the Blood model to exported snapshots. Demonstrate that stepping backward and forward preserves the same state. |
| 3 · Comparison | Contrast a successful replay, a budget-limited search and a complete search on the same policy. Explain the strongest claim permitted by each. |
| 4 · Scenarios | Document a retry or lease failure and its external assumptions. Plot search cost by actor count and explain the first practical limit. |

### Delivery milestones

1. **Reproduce the race in Blood.** Pin the tested compiler and first-party verify dependency. Implement initial states, enabled actions, transitions and invariants once. Use the same transitions for replay and exploration. Run the checker headlessly and export a versioned JSON report. Exit when the broken policy fails for the expected reason, the atomic policy is proved, and a deny-all mutation also fails.
2. **Build the replay viewer.** Start with a static local browser viewer that imports a report using a file picker. Ship a bundled example. Draw one lane per actor and a shared-store lane. Include step, back, reset, keyboard navigation and a text table. Selecting a write highlights the read it relied on. Exit when every displayed snapshot agrees with the engine and backtracking to step zero restores the initial state.
3. **Compare policies.** Replay the witness against both policies and highlight the first differing outcome. If a previously valid action becomes disabled, stop that replay and explain why. Run an independent search for each policy. Show the assumptions, explored counts, limits and verdict alongside the timeline. Exit when a truncated search cannot display a proof badge.
4. **Release the scenario pack.** Add the cases below one at a time. Each requires an expected violation, a corrected model, a replay fixture and an explicit boundary on what the model covers. Publish the CLI, viewer, sample reports, supported versions and a short walkthrough with reproducible commands.

## Scenarios after the ticket

| Case | Failure to expose | Candidate correction |
| --- | --- | --- |
| Inventory | Two orders consume the last unit | Conditional decrement |
| Payment retry | Lost response leads to two charges | Provider deduplicates a stable request key |
| Seat booking | Expired holder confirms after reassignment | Check the current hold generation on commit |
| Background job | Old worker completes after lease transfer | Sink rejects stale fencing tokens |

Model charges and other external effects explicitly. A local flag alone cannot establish what happened at a remote service.

## Report contract and checks

- Store schema version, scenario and model revision, policy, parameters, initial state, invariant IDs, search limits and verdict. Record counts only when the engine returns them.
- Include the ordered actor/action IDs, before and after states, and violated rule for a failure. Keep stable IDs separate from UI labels. Accept any shortest witness when actor order is symmetric.
- Distinguish violated, proved for this model, and incomplete. Map bounded, sampled, unknown or interrupted runs into incomplete with a reason. Never infer a proof from a successful replay.
- Test malformed reports, unknown schema versions, disabled actions, a deliberately tiny state budget and a model that can deadlock. Render imported labels as text and reject oversized inputs.
- Benchmark increasing actor counts. Record wall time, peak memory, states and edges with compiler version and hardware. Set explicit search budgets before enabling larger inputs.

## Scope decisions

Keep search in Blood and rendering separate. Static reports avoid a server and make bug reports portable. Evaluate browser-side search only after measuring WebAssembly compatibility and cost. Defer arbitrary code execution, source-to-model inference, custom scenario editors, integrations and hosted sharing. Choose a license before distributing implementation code.
