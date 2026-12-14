# Using the coding agents

Two ways to hand work to the agents: **bug fixes** and **features**. Works in The-Well, cliffchat, ANDi, well-reports and textit-mcp. Full rules (members only): [AGENTIC_CODING_SPEC.md](https://github.com/The-Well-Mindfullness/The-Well/blob/main/docs/AGENTIC_CODING_SPEC.md).

A run starts when the maintainer assigns an issue to themselves. For an approved plan, the sub-issues then run by themselves.

| You want | You do | The agents do |
|---|---|---|
| A bug fixed | Label `bug`, assign, review and merge the PR | Fix, open the PR, review it |
| A feature | Label `plan`, assign, answer the questions, label `approved`, then review and merge each PR | Plan, create the sub-issues, build them one after another, check the result |

## Bug fix (or a small change in one repository)

1. Open an issue: what is wrong, and how to tell it is fixed.
2. Add the label `bug` (`feature` for small new behaviour).
3. Assign it to yourself.
4. Review and merge the PR (see below).

Limits: 45 minutes and 3 review rounds for `bug`; 90 minutes and 4 rounds for `feature`.

## Feature (bigger work, planned first)

1. **Write the parent issue** in the repository that holds the code: outcome, acceptance criteria, constraints. The agent sees only that repository and the text of the issue it is working on, so copy in anything it needs from elsewhere.
2. **Plan:** add the label `plan` and assign it. The agent posts an [OpenSpec](https://openspec.dev/) plan as a comment (proposal, scenarios, design, sub-issues, risks, open questions). It writes no code.
3. **Review the plan.** The scenarios define "done". Answer the open questions in a comment, or edit the plan comment.
4. **Approve:** add the label `approved`. The sub-issues are created and linked, with your answers copied into each, and the first one starts. If the plan is invalid, a comment says why and the label is removed.
5. **Review and merge each PR.** Merging closes its sub-issue and starts the next one. One runs at a time.
6. **Done:** after the last merge, an agent reads the code against your acceptance criteria. If it finds them all, it closes the parent. If not, it says what is missing and leaves it open. It does not run the code.

To stop a chain, remove the `approved` label from the parent.

If a plan spans several repositories, create its sub-issues from your own machine with `scripts/agent_subissues.py` in The-Well, and start each one by assigning it.

## Reviewing a PR

The PR is named after its issue, closes it on merge, and describes the change. Claude's review is in the comments.

1. Read the diff, then click **Approve workflows to run** (some checks receive secrets).
2. When checks pass, **Approve** the PR. A new push makes the approval stale.
3. If the agent changed an existing test, test setting, baseline or threshold, write `override: tests` on its own line in the approval.
4. Merge. Merging deploys where the repository deploys from `main`.

The agent cannot run code or tests. If the repository has no test check, run the tests on the branch yourself.

## When a run fails

| Symptom | What to do |
|---|---|
| Comment saying an automatic run failed | Fix the cause, then unassign and assign that issue. The chain carries on when its PR merges |
| "OpenCode failed or ran past ..." | Usually the model provider's usage limit. Assign again later |
| "OpenCode produced no changes" | Sharpen the objective or criteria, assign again |
| Branch already exists | Continue that PR by hand, or delete the branch |
| The next sub-issue did not start | Check that the last one was closed by its merged PR, then assign the next yourself |

## Never give the agents

Workflows, `CODEOWNERS`, security policy and scanner baselines, real participant data, live changes in TextIt, Make or Railway, production schema changes, work that means running a one-off script, or anything you cannot write a pass-or-fail check for.
