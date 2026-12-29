---
name: eval-driven-evolution
description: Use evaluations to improve software and the development process itself. Use this skill to turn feedback, failures, traces, or benchmarks into testable hypotheses, design acceptance criteria, compare versions, and decide which changes to keep. Suitable for services, SDKs, algorithms, user interfaces, and AI applications. Skip the full workflow for a one-off edit with a known fix.
---

# Eval-Driven Evolution

Focus each iteration on an outcome users care about. Decide what evidence would change your recommendation before investing in implementation. Preserve working behavior, lessons from failures, and ways to make the next decision faster.

## Identify the decision

- Start where the user needs help. Diagnose a failure, propose options, implement a chosen approach, evaluate an existing change, or review the development process. Reuse prior decisions and approvals. For analysis-only requests, stop after reporting evidence, conclusions, and recommendations.
- Read the project's guidance, tests, version history, and relevant past failures. Keep project-specific commands, components, data splits, risk limits, and approval rules in the project. Use existing tools and records where possible.
- For a new problem, identify the affected users, their task, what can change, what must keep working, and the available time and resources. Ask only for missing information that would affect the decision.
- If nothing runs yet, use representative tasks and counterexamples to define initial acceptance criteria. The first measurement establishes the baseline. For a concept, deliver a testable plan and label its predictions as unverified.

## Define what would count as an improvement

1. Choose a primary outcome that reflects the user's goal. Specify the unit, direction, denominator, treatment of failures, and smallest gain worth adopting. For qualitative outcomes, define observable behavior, representative examples, a common review rubric, and a way to resolve disagreements.
2. Identify capabilities to protect. Include typical successes, edge cases, and past regressions. Separate hard constraints from costs the user is willing to trade off. Ask, "How could users be worse off even if the score improved?" Turn the answer into an acceptance check.
3. Record the baseline version, inputs, data distribution, configuration, dependencies, environment, and sources of evidence. Distinguish diagnostic examples, regression cases, and independent acceptance data. Disclose when repeated tuning has compromised the independence of an evaluation.
4. When evidence is scarce, start with the least costly observation or reproduction that could resolve the question. If the baseline is missing, measurement changed, samples are sparse, or key conditions are unknown, state which comparisons remain useful and which causal claims the evidence cannot support.

For worked examples or a short reporting format, see [Examples and decision record](references/examples.md).

## Distinguish competing explanations

- Trace a concrete failure back to the earliest observable difference. Separate observations from hypotheses. Consider the implementation, dependencies, inputs, environment, and evaluation itself. Identify evidence that could disprove each plausible explanation. Prefer a small test that can distinguish them.
- When the user wants a choice and the direction is open, offer three feasible approaches based on different mechanisms by default. Compare the affected components, expected benefits, costs, risks, potential regressions, and smallest useful test for each. Recommend one and say what would change your choice. If fewer approaches are credible, explain the gap.
- Follow the user's decision process. Proceed within scope when the user has chosen an approach or delegated iteration. Pause at any decision reserved for the user. Check authorization before production changes, external data transfers, paid experiments, or releases.

## Implement and evaluate

- Keep changes small and reversible. Preserve the baseline and a way to reproduce it. Reuse stable interfaces, builds, and tests. For SDKs, record the implementation, package version, dependencies, and actual runtime configuration separately. Check existing callers.
- Test the local effect predicted by the hypothesis, then the complete user task and protected cases. Vary one factor at a time where practical. If several factors must change together, attribute results to the combination. If evaluation rules change, document the change separately and remeasure both versions under the new rules.
- Pair runs on the same inputs when possible. Where external services, randomness, caches, or order matter, repeat trials, interleave versions, or report groups separately. If a different action changes later inputs, replay can locate the first divergence. Obtain fresh observations to judge what happens next.
- Report improvements, regressions, ties, and incomplete cases. Include key examples, denominators, variability, and cost. Distinguish infrastructure failures, actual task failures, and untested cases. Keep local findings separate from end-to-end results. Label estimates, simulations, and live measurements clearly.

## Decide what to keep

Apply the agreed criteria. Recommend adoption, further testing, or rejection, or explain why the evidence is insufficient. Give the decisive reason. Treat passing evaluation, changing defaults, and releasing as separate decisions. Respect deployment permissions and preserve other people's changes.

Stop when the goal is met, a budget or constraint is reached, a human decision is due, or repetition would add no evidence. Identify the best-supported version and remaining risks. Tie any proposed next step to a specific uncertainty.

## Improve the evaluation process

Record a reproducible conclusion in the project's existing records. For read-only work, include it in the response. Before reusing a finding, check whether its assumptions still hold.

Apply recursive self-improvement (RSI) to the development process. When an iteration exposes repeated failures, incorrect attribution, or expensive tests that yield little evidence, propose one change to the workflow. For example, turn a counterexample into a fast regression check.

Test that change on later, independent cases. Compare time to detect regressions, missed failures, false alarms, or evaluation cost. Specify when to retire the new rule. Preserve independent acceptance criteria and product requirements. Follow the existing approval process before modifying shared rules or this skill.
