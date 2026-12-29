# Eval-Driven Evolution

An agent skill for testing whether a software change actually helps users.

Start with a failure, a user complaint, or an idea for a new feature. Define what success looks like, compare alternatives, and decide which change to keep. Use what you learn to catch the next regression sooner.

[Skill instructions](skills/eval-driven-evolution/SKILL.md) | [Examples](skills/eval-driven-evolution/references/examples.md) | [Decision record](skills/eval-driven-evolution/references/examples.md#decision-record)

## Would you ship this change?

> Our automated reconciliation error rate fell by 60%. Should we roll out the new version to everyone?

Suppose each version processes 10,000 orders.

| Measure | Baseline | Candidate |
| --- | ---: | ---: |
| Orders reconciled automatically | 9,800 | 8,000 |
| Errors among automatically reconciled orders | 49 | 16 |
| Error rate on those orders | 0.50% | 0.20% |
| Orders sent for manual review | 200 | 2,000 |

The reported 60% drop is accurate. The manual review queue also grew tenfold. If the candidate changed both the matching rules and the threshold for manual review, these figures alone cannot tell us which change helped.

**Hold the rollout.** Test all four combinations of old and new rules and thresholds on the same verified orders. Compare matching accuracy at equal automation rates. Then measure final errors, cost, and wait time across all orders, including those reviewed by hand.

For future evaluations, report the automation rate alongside the error rate. That small change makes the trade-off visible at a glance.

## Install

Use the [Skills CLI](https://github.com/vercel-labs/skills) with a development tool that supports Agent Skills.

```sh
npx skills add coolbeevip/eval-driven-evolution --skill eval-driven-evolution
```

You can also ask Codex to install the skill directly.

```text
$skill-installer Install the skill from https://github.com/coolbeevip/eval-driven-evolution/tree/main/skills/eval-driven-evolution
```

## Try it in Codex

### Define acceptance criteria before you have data

```text
$eval-driven-evolution I'm designing an export feature and have no usage
data yet. Define acceptance criteria around realistic user tasks and
identify failures that would be easy to overlook.
```

### Investigate a regression before choosing a fix

```text
$eval-driven-evolution Find the earliest observable difference in this
regression. Give me three distinct approaches, their costs and risks,
and a test for each. Wait for my choice before editing code.
```

### Implement a chosen change and verify it

```text
$eval-driven-evolution Apply the agreed change to reduce SDK memory use.
Preserve the public API and existing behavior. Compare memory use and
compatibility before and after the change. Do not publish a release.
```

## What each iteration leaves behind

- **A product decision.** Record which user tasks improved, which regressed, and where evidence is still missing. Include enough detail to reproduce the result and roll back the change.
- **A better way to evaluate the next change.** Turn a newly discovered failure into a candidate regression check. Test it on independent cases and track detection time, false alarms, missed failures, and added cost.

The skill works with your project's existing tools and conventions. You choose the goals, trade-offs, and scope of work. Passing an evaluation, changing a default, and publishing a release are separate decisions.

## Contributing

The core workflow lives in [SKILL.md](skills/eval-driven-evolution/SKILL.md). When proposing a change, include a sanitized or fictional task that shows where the existing guidance led to a poor decision. Explain how to test the proposed rule in another setting. Keep product-specific metrics, paths, and approval requirements in the projects that use the skill.
