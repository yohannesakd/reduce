# Fixed behavior and the ladder

The steps, the packets, and the checks cite these rules: the class of each result, the decisions that the user owns, and the rungs.

## Fixed behavior

Preserve required and incidental results, structural goals, and representative resource use in parity reductions.
A result is `required` when a contract or a consumer outside the target needs it, or a `core` or `supporting` capability needs it. A consumer needs a result only when it uses it to show, send, store, or decide something.
A result is `incidental` when no consumer needs it, or it serves only a `questioned` capability, and authorized searches find no other need. Tests and documents that the target itself adds describe a result; alone, they do not make it `required`.
The map step records each result and its consumers, without a class. The design step lists the capabilities and their needs. The reviewer of a feature classes each result from these two records.
A result is `unknown` when its consumers cannot be established.
The design document decides a `questioned` capability: an answer to keep it makes it `supporting`. An answer to remove it, or a design finding with the decision `autonomous`, makes its results `incidental`, and their removal is decided.
Leave unknown consumers unresolved. Passing tests establish only covered behavior.
A replacement that runs in another place needs a run there when it reads the user, directory, variables, PATH, or permissions.
Intent reductions change behavior on purpose. Report them separately, with the behavior they change and the owner who decides.
A contingent reduction removes an `incidental` result, or depends on an owner's answer. It is an intent reduction.
Decide small parity wins yourself. Ask the design questions only in attended mode, in the design step. Escalate other intent reductions and critical areas to the user as questions at the end of the review; do not stop the run for them.
When implementation is requested, apply the current `autonomous` recommendations. Apply current `user` recommendations only after the user decides.

## Decide a candidate

Start with the expected result. Trace its source, affected callers and resources before choosing a rung.
Read through references that define the result. A ticket can require the behavior of a shared component or a linked design.
Read the applicable workspace rule before changing a layer, release step, configuration requirement, or acceptance check.

- If no path delivers an accepted result, report a delivery gap. Name the source, failing scenario, and owner that can close it.
- If an existing path already delivers the result, ask what the extra path adds. Check defaults, rollout and recovery before removing it.
- Before calling a part unused, [check its consumers](#check-for-consumers). Cite the evidence and name what can disappear.
- If a proposal would change a required result or settled decision, keep that result. Look for a smaller way to deliver it.
  Reopen a decision only when the owner asks or new evidence puts it in conflict with a requirement.
- If the deciding evidence is missing, record the candidate as `unresolved` and name the check. Carry required results into every sketch.
- Compare the smallest sufficient change with the broader proposal. Name what disappears, which callers or contracts change, and what the gain buys.
- Save a follow-up when the change has a concrete benefit but its cost exceeds what this run gains. This also applies inside the target.
  Name the location, benefit, and condition that would make it worth doing. For example, revisit a shared fetch when its callers need the same change.
  Use a lead when you find the opportunity. If it already has a finding ID, carry that ID into the report's follow-up list.

Before removing a test, name the regression the test catches and the check that still catches it.
Shared setup can be reduced while each distinct assertion and scenario remains.

## Check for consumers

Trace current consumers, including callers outside the feature. Check the relevant plan phases and accepted changes for consumers they add, remove, or retain.
Cite the source, plan phase, or accepted finding that decides the claim. For example, keep a prop that an accepted change uses for a compact view.
If the decision depends on a consumer you cannot trace, use `unresolved`. Name the missing path and the check that would settle it. Leave it out of the current changes.

## The ladder

Apply these rungs in order to parts, features, and the whole target. The [refactoring check](../checks/every-feature/refactoring.md) gives the order of the work inside the `remove` and `simplify` rungs, and the language checks give a rung to each rule:

| Rung | Decision |
|---|---|
| `remove` | No preserved result or demonstrated structural benefit needs it |
| `prevent` | A lower-level fix removes the need while preserving other users |
| `reuse` | Existing code, framework, or dependency owns the work |
| `simplify` | Restructure, with justified additions when useful |
| `keep` | Supported alternatives are worse |
| `unresolved` | Name the missing evidence and deciding check |
