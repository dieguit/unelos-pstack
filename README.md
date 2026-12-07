# unelos-pstack

A set of Unelos workflows based on [Pstack](https://github.com/cursor/plugins/tree/main/pstack), the Cursor plugin by Lauren Tan (poteto). Pstack is MIT licensed; see [NOTICE.md](NOTICE.md).

- [Why](#why)
- [What's inside](#whats-inside)
- [Getting started](#getting-started)
- [Running the workflows](#running-the-workflows)
- [The workflows](#the-workflows)
- [Adapting it to your project](#adapting-it-to-your-project)
- [Limits](#limits)
- [What's missing](#whats-missing)

## Why

I liked Pstack's approach a lot: write less code, prove what you ship, have someone who didn't write the change check it, and give every loop a clear exit. The problem is that all of that lives in markdown playbooks, and the agent has to remember to follow them. In long sessions it doesn't always do it.

Pstack's playbooks are already workflows, they're just written as prose. So I ported them to Unelos: each playbook is a workflow, the parts that repeat across playbooks are sub-workflows or shared tasks, and the skills and principles are attached to the agents and tasks that use them. Unelos follows the routes, so the agent doesn't have to remember what comes next.

This is not a 1:1 port. Some playbooks need things Unelos doesn't have yet (schedulers, triggers), and some I adapted to how Unelos works. See [What's missing](#whats-missing).

## What's inside

- **20 workflows.** 18 you start directly and 2 sub-workflows that others call.
- **46 tasks.** Small steps reused across workflows: reproduce, diagnose, implement, run checks, verify, summarize, etc.
- **11 agents.** A lead (that's your main session), architect, builder, investigator, verifier, three panelists, a judge, a comment reviewer and a writer.
- **43 skills.** Pstack's 24 principles (`ps-principle-*`) as separate skills, plus the method skills like `ps-interrogate`, `ps-arena` or `ps-tdd`. Each agent and task only gets the ones it needs.

Everything is prefixed with `ps-` so it doesn't collide with your own definitions.

A few rules from Pstack that are baked into the workflows:

- The agent that verifies a change is never the one that wrote it. The verifier reruns the evidence instead of trusting a report.
- "Inconclusive" is not a pass. If the verifier can't prove something works, the workflow stops and asks you.
- Every step writes its proof to a file under `.unelos/runs/<run>/`, so you can read it later and the next step can use it.
- Nothing is committed, pushed or merged without you approving it. Only `ps-ship-pr` pushes, and it never merges.

## Getting started

This pack is project-scoped, you copy it into each project where you want to use it.

1. Set up the model aliases. In the Unelos app, add these aliases and map them for each harness you use:

   - `ps-smart`: architect, builder, investigator and judge. Your best coding model.
   - `ps-fast`: verifier, comment reviewer and writer. Something cheaper and fast.
   - `ps-panel-a`, `ps-panel-b`, `ps-panel-c`: the three reviewers in `ps-review` and the candidates in `ps-bake-off` and `ps-eval`. Ideally three different model families, that's the whole point of having a panel.

   If you can, map `ps-smart` to a different family than the panels, so the judge doesn't grade its own model's work. If an alias is missing, the harness build for the project fails, so do this first.

1. Copy the folders into your project's `.unelos/`:

   ```sh
   cp -R unelos-pstack/{agents,tasks,skills,workflows} /path/to/project/.unelos/
   ```

1. Open the project in Unelos and run **Project settings → Build now**.

1. Optionally, [adapt it to your project](#adapting-it-to-your-project). You don't have to: almost every workflow starts with an `orient` step that reads your `AGENTS.md`/`CLAUDE.md`, README, manifests and CI config to find out how to build, test and run the project. Adapting it just saves that guesswork and lets you add MCPs or rules.

To update, copy the folders again. That overwrites any edits you made to `ps-*` files, so commit `.unelos/` first and re-apply your changes from the diff.

## Running the workflows

Start a session in your harness and tell Unelos what you need:

```
/unelos the export button drops the last row when the table is filtered, fix it
/unelos how does session resume work, and why does it store the run id twice?
/unelos review my branch against main
/unelos compare three ways to cache the model list, I'll pick one
/unelos the dashboard takes 4s to load, get it under 1s
```

The coordinator picks the workflow that matches (that's what Pstack's `poteto-mode` did). If you ask for more than one thing, like "fix the export bug and open a PR", it suggests a chain, `ps-bug-fix → gate → ps-ship-pr`, and asks before starting.

Gates are where you come in: approving a design, a plan, which comments to remove, or whether to keep a refactor. If you reject, the reason goes back to the step as feedback.

## The workflows

These only need a shell, git and your project's own checks:

| Workflow | When to use it | What it does |
|---|---|---|
| `ps-investigate` | You want to understand some code: how it works, why it's like that, or which option to pick. | Traces the code and its history in parallel, then writes an answer with references. Doesn't change anything. |
| `ps-bug-fix` | Something is broken. | Reproduces it, finds the root cause, then runs `ps-build-and-prove` with the same repro as the proof. |
| `ps-feature` | You want new behavior. | Designs the change, waits for your approval, then runs `ps-build-and-prove`. |
| `ps-refactor` | You want to change structure without changing behavior. | Pins the current behavior with a test first, designs the target, runs `ps-build-and-prove`, then asks you if the result is actually easier to read. If not, it rolls back. |
| `ps-review` | You want a change reviewed. | Maps the risky areas, three reviewers on different models look at it, then the verifier reruns every finding and drops the ones it can't reproduce. Report only, no fixes. |
| `ps-bake-off` | You're not sure which approach to take. | Three throwaway prototypes built from the same blinded brief, judged against a rubric. You pick. Nothing in your project changes. |
| `ps-plan` | The work is big enough for several PRs. | Writes a plan with ordered units and how to prove each one, and stops for your approval. Doesn't build anything. |
| `ps-clean-comments` | There are too many useless comments. | Lists the comments to remove, you approve, it removes them and runs the checks. |
| `ps-encode-lesson` | Agents keep making the same mistake in this repo. | Finds mistakes that happened at least twice and plans how to make each impossible: architecture first, then types or a lint, then a test, docs last. You approve, then it runs `ps-build-and-prove`, where each new check has to fail on a real past mistake. Covers Pstack's `correct`. |
| `ps-triage-report` | You have an issue report to sort out. | Paste the report. It classifies it, traces the likely cause and looks for duplicates (with `gh`, if installed). If it's a bug or a perf problem and you approve, it continues with `ps-bug-fix` or `ps-perf-fix`. Pstack's Benny without Slack. Needs a Unelos build with `context` on workflow calls. |
| `ps-factory` | You have any request (task, bug, feature, epic, a link, or the chat so far) and don't know which workflow fits. | Triages it into a short report, plans which existing workflows to run (first slice only for epics), and waits for your approval. On approval it writes a `handoff.yaml` and Unelos starts that plan as the next run. Needs a Unelos build with run handoffs (`handoff.yaml`, `from`/`context` on start, `on` for inline steps). |
| `ps-worktree-cleanup` | Worktrees are piling up. | Lists every worktree with size, merge state and uncommitted work. You approve which go, telling it which ones are still in use, then it prunes them. Never deletes uncommitted work you didn't name. |

These need extra tools:

| Workflow | When to use it | What it does | Needs |
|---|---|---|---|
| `ps-ship-pr` | Your work is ready for a PR. | Writes the PR, you approve, then commits, pushes, opens it and waits for CI, fixing failures. Triages review comments and drafts replies, but doesn't post them. | `gh`, logged in |
| `ps-perf-fix` | Something is measurably slow. | Measures a baseline, finds the cause, then runs `ps-measure-loop`. | A way to measure: a benchmark, a profiler or a timing script |
| `ps-hillclimb` | You want to push a metric toward a target over many tries. | Builds a measurement harness and freezes it, then runs `ps-measure-loop` with every attempt logged in `decision.tsv`. | A workload that shows the problem |
| `ps-forensics` | You have a profile, trace or heap snapshot, or a live leak. | Loads or captures it, narrows it down to the source line. Diagnosis only, no fix. | The artifact, or a tool to capture one |
| `ps-eval` | You want to test a skill, prompt or agent instruction. | Runs the same blinded request on three models in separate sandboxes, a judge scores them, and the lead reads everything before recommending. | Panel aliases on different models |
| `ps-visual-parity` | A UI has to look exactly the same after a migration. | Freezes screenshots, migrates one component at a time, and any pixel difference is a failure. | A screenshot diff tool. For web, `@playwright/test` with `toHaveScreenshot()` |
| `ps-verification-skill` | You want a scripted way to verify the app. | Maps the user journeys, writes a skill for them, runs it exactly as written and asks you to approve it. | A way to drive the app. For web, a browser MCP |

### How the pieces are reused

Two workflows exist only to be called by others:

- `ps-build-and-prove`: implement, run checks, verify on the real app. Failed checks or verification go back to implement. Used by bug fix, feature, refactor and encode lesson.
- `ps-measure-loop`: one attempt, checks, measure, keep it or revert it, repeat. Stops at the target or at the attempt limit, and asks you whether to keep the changes or roll back. Used by perf fix and hillclimb.

Any workflow can also be called as a whole: `ps-triage-report` runs `ps-bug-fix` or `ps-perf-fix` inside itself, and passes them its `triage.md`.

`ps-bug-fix` and `ps-feature` end at `blocked` when the build can't be proven, so callers and inline chains can stop instead of continuing.

When the shared part is a single step, it's a task instead of a sub-workflow. `ps-orient` and `ps-summarize` are in almost every workflow, `ps-run-checks` in four (including both sub-workflows), and `ps-diagnose`, `ps-rollback` and `ps-judge-candidates` are shared too. Change one of those and every workflow that uses it picks it up.

About the loops: after five failed rounds the builder stops and asks you instead of trying forever. Measured loops stop after 7 attempts for perf fixes and 10 for hillclimb. These limits are mine, Pstack only says to stop when you hit a dead end.

## Adapting it to your project

You can give this section to an agent: "adapt unelos-pstack to this project following its README".

Edit the files in your project's `.unelos/`. Add instructions, skills or MCPs, but don't rename IDs, remove outcomes or change workflow routes, other steps depend on them.

Where to change what:

- **Checks:** `tasks/ps-run-checks/task.yaml`. Which commands must pass and in what order, e.g. `pnpm lint`, `pnpm typecheck`, `pnpm test --filter <pkg>`.
- **How to run and check the app:** `tasks/ps-verify-surface`, `tasks/ps-reproduce` and `tasks/ps-map-journeys`, e.g. "start it with `pnpm dev` and use the Playwright MCP on http://localhost:5173".
- **Project rules:** `skills/ps-worker/SKILL.md`. Every agent has this skill, so it's the place for things like "follow `docs/architecture.md`" or "never edit files in `src/gen/`".
- **MCPs:** add the MCP to `.unelos/mcps/`, then add it to `mcps:` in the agents that need it. For web apps, a browser MCP on `ps-verifier` and `ps-investigator` covers reproduction and verification.
- **Your own skills:** add them to `skills:` in an agent. For TypeScript projects, attach the included `ps-typescript-best-practices` to `ps-builder` and `ps-architect`.
- **Measuring:** `tasks/ps-measure-baseline` and `tasks/ps-build-harness`, e.g. "benchmark with `cargo bench -p core`".
- **Screenshots:** `tasks/ps-visual-baseline`, e.g. "use `pnpm test:visual` (Playwright `toHaveScreenshot` with `maxDiffPixels: 0`)".
- **PRs:** `tasks/ps-write-pr` and `tasks/ps-open-pr`, e.g. target branch or labels.
- **Models:** `model:` in an agent, if one role needs a stronger or cheaper model.

When you're done, run `unelos inspect <workflow>` for each `ps-*` workflow to check nothing broke, then **Build now**.

## Limits

- The loop limits, read-only roles and "never merge" are instructions to the agents. Unelos doesn't enforce them yet.
- Parallel workers share your checkout. Reviewers and candidates are told to write only to their own report folders, but nothing stops them.
- Nothing runs on a schedule or on its own. A run only moves while a session drives it.

## What's missing

- `autonomous-run`, `autopilot-full`, `autopilot-stack`: they depend on scheduled wake-ups, and Unelos has no scheduler or triggers.
- `shipping` (merging a stack of PRs): I prefer to keep merges manual.
- `session-pickup`, `pause-safely`: `/unelos resume` already covers this.
- `ketchup-video`, `make-bot-ui`: very specific to poteto's setup.
- `statechart` and the formal verification skills: they need Java and TLC.
- `reflect`, `authoring-a-skill`, `automate-me`: reflect needs the chat transcript, which workflow steps can't read. For writing skills and workflows, use Unelos's built-in `global/workflow-design`.
- `ps-worktree-cleanup` skips Pstack's simulator and cache cleanup, which is macOS and Cursor specific.
- `poteto-help`, `bro`, `setup-pstack`: the `/unelos` menu and the model aliases cover them.
