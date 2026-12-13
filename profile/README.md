# Using the coding agents

Two ways to hand work to the agents: **bug fixes** and **features**. Works in The-Well, cliffchat, ANDi, well-reports and textit-mcp. Runs start only when the maintainer assigns an issue to the agent account (`AGENT_FIX_ASSIGNEE`). Full rules: [AGENTIC_CODING_SPEC.md](AGENTIC_CODING_SPEC.md).

## Bug fix (or a small change in one repository)

1. Open an issue: what is wrong, and how to tell it is fixed.
2. Add the label `bug` (`feature` for small new behaviour).
3. Assign it to the agent account.
4. Review and merge the PR (see below).

Limits: 45 minutes and 3 review rounds for `bug`; 90 minutes and 4 rounds for `feature`.

## Feature (bigger work, planned first)

1. **Parent issue** in the repository that holds the code: outcome, acceptance criteria, constraints. The agent only sees that repository.
2. **Plan:** add the label `plan` and assign it. The agent posts an [OpenSpec](https://openspec.dev/) plan as a comment (proposal, scenarios, design, sub-issues, risks, open questions). It writes no code.
3. **Review the plan.** Read the scenarios: they define "done". Answer the open questions. Edit or reject as needed.
4. **Create the sub-issues** (needs `npm install -g @fission-ai/openspec`):
   ```
   python3 scripts/agent_subissues.py create 33 --repo The-Well-Mindfullness/cliffchat          # dry run, validates the spec
   python3 scripts/agent_subissues.py create 33 --repo The-Well-Mindfullness/cliffchat --yes    # creates them
   ```
   Use `--plan file.md` to use an edited plan instead of the comment.
5. **Build one at a time.** `python3 scripts/agent_subissues.py next 33 --repo ...` shows what is ready. Assign it, review, merge, repeat.
6. **Accept:** check the parent's acceptance criteria and close it.

## Reviewing a PR

1. The PR comes from `agent-fix/issue-<number>`, with Claude's review as comments.
2. Read the diff, then click **Approve workflows to run** (some checks receive secrets).
3. When checks pass, **Approve** the PR. A new push makes the approval stale.
4. If the agent changed an existing test, test setting, baseline or threshold, write `override: tests` on its own line in the approval.
5. Merge. Merging deploys where the repository deploys from `main`.

The agent cannot run tests. If the repository has no test check, run the tests on the branch yourself.

## When a run fails

| Symptom | What to do |
|---|---|
| Cancelled after 90 minutes with no output | The model hung. Unassign and assign again; if it repeats, do it by hand |
| "OpenCode produced no changes" | Sharpen the objective or criteria, assign again |
| Usage limit | Assign again later |
| Branch already exists | Continue that PR by hand, or delete the branch |

## Never give the agents

Workflows, `CODEOWNERS`, security policy and scanner baselines, real participant data, live changes in TextIt, Make or Railway, production schema changes, or anything you cannot write a pass-or-fail check for.
