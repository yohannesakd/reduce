# Close

Act on the report when implementation is requested, then clean up.

For a code or codebase run, submit the review before editing. Run `reduce-step begin-close --records "$records"` before applying findings. Pass `--target` if you will implement in another checkout of the reviewed snapshot. If the driver reports a changed target, start a review for that target state.

1. **6.1** When implementation is requested, read [implementation handoff](../guides/workflow.md#implementation-handoff). Apply the current `autonomous` recommendations. Apply current `user` recommendations only after the user decides. Leave `## Follow-up` for later work. Make each change of code in the order of the five steps of the [refactoring check](../checks/every-feature/refactoring.md): "1. Inline every function that is only used once and tighten former call sites. 2. Eliminate defensive checks. Replace complex error handling with plain asserts. 3. Reduce deeply nested code by merging and inverting conditionals. 4. Co-optimize multi-consumer functions with their callers. 5. Apply syntax and style guide as a final pass." Keep its objective: "Preserve existing determinism." Then apply the language checks that `## Rules for the code` lists. Then run the project's formatter. Otherwise, record that implementation was not requested.
2. **6.2** Remove resources created for the run and record what you removed. Keep the implementation checkout through submission. If the run created it and the work has been retained, remove it afterward.

For code changes, list each applied finding or lead by its accepted ID in `## Applied findings`. Cite the change, such as a commit or file and line. In `## Verification`, give one result with the check and its evidence. Give the reason if a check could not run. The driver records the accepted review and the implementation snapshots when you submit. For plan reductions, use the dispositions already recorded in the report.

Do not change `review.md` or a submitted record. Record a needed correction in this step's record instead.
In the final reply, summarize the verdict, the main findings, the decisions for the user, the material limits, and the path of `review.md`.
