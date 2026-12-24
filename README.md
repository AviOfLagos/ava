# Ava

**One command that runs a software project.**

Ava sizes up a repo — issues, PRs, CI, branch divergence, deploy state, chat —
decides what actually needs doing, and dispatches sub-agents to do it. You type
`/ava` and plain English. There are no flags to memorise.

```
/ava                                  assess, then decide
/ava check messages and fix issues    two queues, in parallel
/ava can we ship to prod              the gated release check
/ava update queues                    teach Ava a new recurring job
/ava upgrade                          Ava improves its own agents and queues
```

Project-agnostic. Every project-specific fact — branch names, channels,
approvers, deploy targets — lives in `.claude/ava.config.json`, written for you
by onboarding. Your integration branch can be `qa`, `develop`, `staging` or
anything else.

## Install

```
/plugin marketplace add AviOfLagos/ava
/plugin install ava@ava
```

Restart the session, then run `/ava install` once per project. Ava is installed
on your machine and onboarded per repo: onboarding writes
`.claude/ava.config.json`, and committing that file is what makes a teammate's
Ava agree with yours.

Then, any time you want to know whether this machine is actually configured or
just running on defaults:

```
/ava:setup
```

It sweeps project config, token/cost rules, commit identity, memory and CI
monitoring; fixes the gaps that only add things; and hands back the ones that
need you. Safe to run whenever — setup rot is silent, so the sweep is the only
thing that catches it.

Want Ava's version pinned inside a single repo, or using an agent other than
Claude Code? There is a vendored install too. Both are in
[INSTALL.md](INSTALL.md).

## What it does

**Twelve queues** — named playbooks Ava dispatches:

| Queue | Does |
| ----- | ---- |
| `onboard` | Maps the project, wires integrations, writes config |
| `setup` | Sweeps what is configured; fixes the additive gaps |
| `triage-issues` | Ranks open issues by real user impact; fixes scoped ones |
| `review-prs` | Reviews diffs, diagnoses stalls, replies to threads |
| `ci-recovery` | Tells a real failure from an infrastructure outage, then fixes |
| `watch-slack` | Incremental chat sweep; silent when nothing is new |
| `inbound-comms` | Customer email → issue + drafted reply |
| `feature-legal` | Does the feature work, and is it disclosed |
| `cluster-and-dispatch` | Clusters the whole backlog, then one specialist agent per cluster in its own worktree |
| `setup-ci-monitoring` | Installs CI + notification workflows |
| `setup-memory` | Wires persistent memory across sessions |
| `setup-token-discipline` | Measures what burns your usage limit, then trims it |
| `setup-toolchain` | Scans the repo, then proposes and installs the skills it needs, **gated** on one confirmation |
| `promote-to-production` | Release, **gated** on a named approver's confirmation |

**Seven sub-agents** run the work concurrently in the background, so you can walk
away and read one consolidated report later.

Add your own queue with `/ava update queues` — it becomes a file, committed, so
your teammates and their agents get it too.

**One more skill, standalone.** `/agent-channel` sets up and runs a coordination
channel between AI sessions working on one project from **different machines** —
two laptops, a laptop and a server, you and a teammate. Neither session can see
the other, so they pass typed messages through a shared append-only log (a
GitHub issue, or a committed file) under reply caps and stop rules that keep two
agents from acknowledging each other forever. It needs no watch or notification
feature, so it works in harnesses that have none, and the protocol can be pasted
into the channel itself for a session that is not running Ava at all.

`bin/agent-channel` is the portable half — POSIX sh, no jq or node, `gh` needed
only for the issue transport. It carries a ladder of wake-up mechanisms because
most coding agents are turn-based and cannot poll on a schedule: a git hook that
tells the *human* on every pull, a blocking `wait` that any agent able to run a
shell command can call, a background watcher, and webhook push. Run
`agent-channel probe` and it reports which rungs the machine has.

## The ideas that make it useful

Most of this tool is not automation. It is judgement encoded from failures that
actually happened on real projects.

**One issue, exactly one owner.** A flat backlog cannot be parallelised safely:
point several agents at one undifferentiated list and two of them pick the same
issue and edit the same files. `cluster-and-dispatch` gives every open issue
exactly one cluster label, hands each cluster to one agent in its own git
worktree, and reviews before merge.

**Rank by blast radius, not by label.** A label is a claim. Silent data loss
beats a loud cosmetic bug.

**Absence of a check is not a pass.** When CI is down, "no failing checks" means
unverified. Reading it as green is how broken code ships.

**`git log` never proves deployment.** Code being in a branch and code being
live are different facts. A health endpoint returning 200 proves the app
responds, not which commit it serves. One team believed security fixes were live
for a week on exactly this mistake.

**Separate "this PR has a problem" from "the infrastructure has a problem."**
They look identical in a checks list. Only one is worth debugging.

**Gates are checkable facts, never judgement calls.** The release gate requires a
quotable approval from a specific person, recent, about the current tree, not
retracted. No quote, no gate.

**Stop conditions matter as much as steps.** A queue that only knows how to push
forward is how an agent does damage confidently.

**Never bake transient state into instructions.** "CI is currently down" goes
stale and then actively misleads. Write the recognisable signature of a
condition and check it at runtime.

## Safety

Three autonomy tiers. **auto** is read-only. **act** may create branches, PRs,
issues and comments. **gated** requires explicit conditions to pass.

Bound into every agent, regardless of tier:

- Never push directly to a protected branch
- Never mutate the production schema
- Never change production credentials unprompted
- Never add a sub-hourly CI cron (per-run billing has taken out entire pipelines,
  including backups, with no warning)
- Never invent policy in a customer reply
- Report skipped as skipped, and a hypothesis as a hypothesis

Production promotion defaults to reporting GO/NO-GO for a human to execute.
Autonomous merge exists behind a config flag, off by default.

## Requirements

`git`, `gh` authenticated, a repo with a remote. Slack, a deploy CLI, and a
memory provider are optional and degrade gracefully.

## License

MIT
