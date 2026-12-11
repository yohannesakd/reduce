# Report

Combine the check outputs into one review for the person who decides what to change.

Write the report in `review.md`, below the driver's tables. This step's record holds only the status of each item below, `## Whole-target findings`, `## Leads`, and, for the plan playbook, `## Dispositions`.

The driver writes two tables in `review.md`: one row for each feature and check, with its findings or `none`, and one row for each finding of the design and check steps. It writes them again when you submit, so do not edit them or copy their rows.

1. **5.1** Below the table, write the verdict: complete, partial, or blocked. Name the material coverage gaps near the verdict.
2. **5.2** Link the design document, `design.md`, near the verdict. Compare each design finding with the check results. Record where the checks confirm, change, or contradict it. Then apply [the ladder](../guides/fixed-behavior.md#the-ladder) to the whole target for what only the check results show: a shared owner, producer, schema, configuration, or duplicated concept whose change removes the need for parts or findings in several features. Record each such finding in `## Whole-target findings` in the record, numbered from W1, with entry IDs written as `F<n>:<entry ID>` or as the IDs of the findings that it replaces. Otherwise, write `- none | <reason>`.
3. **5.3** Read the `## Leads` rows of the design and check records. Give each lead one row with its ID in `## Leads`. Use a finding ID for a lead that a current reduction resolves. Use `follow-up` for worthwhile work that can wait, including work inside the target. Keep its location, benefit, and revisit condition in the reason. Stop tracing once you can hand it off. For delivery gaps, suspected defects and rule leads, use `reported` with the heading from 5.7. Use `rejected` with a reason when the evidence rules out the lead.
4. **5.4** Merge findings that name the same place or the same cause. Merge the findings of one language rule across features into one finding with every location. Record the merged IDs. When a change to a shared owner affects another feature, recheck that feature's findings and record the result.
5. **5.5** Apply [decide a candidate](../guides/fixed-behavior.md#decide-a-candidate) to design, check, and whole-target findings before recommending them. List supported parity findings by structural benefit, confidence, risk, and dependencies. Give each finding's location, cause, change, benefit, preserved entries, deciding evidence, and tradeoffs.
6. **5.6** List the intent findings separately, ordered by benefit and risk. For each: the entry IDs that it removes or changes, the capabilities of `design.md` that they serve, the searches that support it, and what fails if the judgment is wrong.
7. **5.7** When present, list delivery gaps with their source and affected path. Put later work under `## Follow-up` in `review.md`. Use `- <finding or lead ID> | <location> | <benefit> | <revisit condition>`. Include deferred findings even when they came from inside the target or have a `user` decision. The driver excludes these IDs from close. Leave them out of the current recommendations and decisions. List rule leads by rule ID and location, contingent or unresolved findings with their deciding evidence, and suspected defects with their baseline attribution.
8. **5.8** Record the coverage: unmapped files, uninspected areas, the checks that ran, their results, and the claims that only source supports.
9. **5.9** End with `## Decisions for you` when an open question needs the owner's judgment. Review `user` findings and unanswered design and map questions. Cite any accepted source that settles a question. Give each remaining question its ID, options, effects, recommendation, and deciding check.

Name each whole-target finding. Refer to other findings by their IDs, and link detailed records instead of repeating them.
Create a plan only when requested or required. For code-change phases, read [code phases](../guides/code-phases.md). For existing plans, use [plan review](../guides/workflow.md#plan-review).

For the plan playbook, also write the reduced plan copies that [plan rules](../guides/plan-rules.md#reduced-plan) describe, and give each finding its row in `## Dispositions`.
