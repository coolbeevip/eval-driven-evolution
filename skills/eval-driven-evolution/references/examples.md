# Examples and decision record

These examples are hypothetical. Choose evidence that fits the task. You can use your existing tools without combining every outcome into a single score.

## Service performance

An API endpoint now responds faster to requests that complete. Some slow requests also time out sooner.

Count every request sent. Check the share that completed correctly, how many timed out, and the cost of retries. Then compare tail latency under the same load. Report cold and warm cache results separately. If the original logs cover only successful requests, recover the total request count before judging the change.

## User experience

Users say, "Exporting is too much work." The product has no usage tracking yet.

Ask representative users to export data without hints. Watch whether they can find the export option, select the right data, locate the file, and verify its contents. Have reviewers use the same criteria to record whether each user succeeded on their own, needed help, or got the wrong result. Note exactly where users got stuck. Use click counts only to help locate those problems. A prototype review alone cannot establish how the change will perform after launch.

## Public SDK

An optimization reduces memory allocations. Callers may rely on the SDK returning an independent object on each call.

Choose one caller that modifies a returned object and another that reads results concurrently. Install each package version and run the same cases against both. Require that changes to one result leave every other result untouched. If the faster implementation breaks that guarantee, report it separately as a breaking change and rule it out as a drop-in optimization.

## Generative systems

Users report that summaries omit important constraints. Group anonymized examples by task type. For each example, specify in advance which facts the summary must preserve and how much the wording can vary.

Keep inputs and dependency versions fixed. Generate several summaries per input with each version, then interleave the outputs and hide the version labels from reviewers. Have reviewers check for both omissions and invented details. If the model and prompt template changed together, evaluate the combination first. Run additional comparisons before attributing the result to either change.

## Evaluating a change to the development process

A test once caught a compatibility bug. The team wants to move it ahead of an expensive integration suite.

Try the test on later changes that played no part in designing the rule. Record which changes it would block while continuing to run the usual acceptance checks. Compare the results to see which bugs the test caught earlier, which valid changes it would have blocked, which regressions it missed, and how much time it added. If the test only catches the original case, keep it as a regression test for that case alone.

## Decision record

| Item | Questions to answer |
| --- | --- |
| Goal and hard constraints | Who needs to do what? What would rule out the change? |
| Baseline and evidence | Which version, inputs, and conditions reproduce the baseline? Where is the raw evidence? |
| Hypothesis and choice | What changed? Why choose this approach? What result would disprove the hypothesis? |
| Comparison | Which cases improved, regressed, stayed the same, or went untested? How can someone repeat the comparison, and at what cost? |
| Decision and scope | What do you recommend? What has actually been adopted? Where does it apply? How can you roll it back? |
| Next iteration | Which counterexample should become a regression test? Which lesson still needs independent verification? |
