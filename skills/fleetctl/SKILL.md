---
name: fleetctl
description: Drive your own machines and Slurm clusters through fleetctl - run a command on a named host, copy files or checkpoints between machines, stage and submit batch jobs, check, follow or cancel Slurm jobs, lint #SBATCH scripts before submitting, and keep the fleet inventory (targets, roles, protocols, pools, project bindings). Use whenever the user wants to run, sync or submit something on a remote machine or cluster that is, or should be, in their fleetctl inventory; asks which partition, GPU type, account or QOS to use; or wants to add a host to the fleet. Load it before any ssh, scp, rsync, sbatch, squeue, sacct or scancel aimed at those machines.
---

# fleetctl: transport and admission policy

`fleetctl` runs commands, moves files and submits batch jobs on the machines in
a private TOML inventory, and decides what each machine may be asked to do from
its `role`. It works on its own. It needs nothing but its inventory under
`~/.config/fleet/`, `ssh`, `scp` and `rsync`. `fleetctl help <topic>` is the
manual and is authoritative (overview, verbs, roles, reach, capabilities,
config, secrets, jobs, examples). This page is the working summary.

## Install

The tool ships with this skill as `scripts/fleetctl`: one Python file using
only the standard library (Python 3.11 or newer), driving the system's `ssh`,
`scp` and `rsync`. Put it on PATH once:

```bash
install -m 0755 <this-skill-dir>/scripts/fleetctl ~/.local/bin/fleetctl
fleetctl help                    # the manual; `fleetctl help config` for the inventory
```

An empty inventory is a valid start. Add machines from existing SSH aliases,
naming each one's role, then check what fleetctl made of them:

```bash
fleetctl import-ssh <alias> --role workstation   # or bridge, login, compute, storage
fleetctl list
fleetctl doctor
```

A Slurm site also needs a protocol file in `~/.config/fleet/protocols.d/`
declaring its queues, before `fleetctl preflight` can check scripts against
them. Ask the user for the site's partitions, accounts and QOS; never invent
them.

## First checks

Run these before changing anything substantial:

```bash
fleetctl doctor
fleetctl list
fleetctl project show
fleetctl explain <target-or-pool>
```

If the current project is not bound, inspect the available targets or pools and
either use an explicit target or bind the project. Run `fleetctl doctor --probe`
when the live fleet itself is in question. Read the manual topic instead of
guessing.

A machine named by IP, by "the one ending in 66", or loosely: run
`fleetctl list`, then `fleetctl show <target>`. Never guess a target.

When a target may be scheduler-backed or otherwise policy-constrained, inspect:

```bash
fleetctl protocol show <target-or-pool>
fleetctl queue list <target-or-pool>
```

## Running work

1. Resolve context with `fleetctl project show`, `fleetctl resolve`, or
   `fleetctl show`.
2. Use `fleetctl explain <target>` for the admission answer, and
   `fleetctl protocol show` to decide whether the target is direct or
   scheduler-backed and whether `native_batch_required` forces site-native
   batch scripts. Use `fleetctl queue list` when queue choice matters.
3. Run `fleetctl smoke <target-or-pool>` unless the user explicitly wants a
   direct attempt first.
4. Sync code when needed with `fleetctl sync push ...`.
5. On a scheduler-backed target, run `fleetctl preflight <script> --target
   <target>` first. `submit` runs it anyway, but running it first separates a
   script problem from a transport or policy one.
6. Run the work through the narrowest interface that fits:
   - `fleetctl exec <target> -- ...` for direct-host argv execution
   - `fleetctl exec --admin <target> -- ...` for control-plane commands such
     as `squeue` or `sinfo` on a login surface, never for compute
   - `fleetctl script <local-script> --target <target> -- ...` for staged
     scripts on direct hosts
   - `fleetctl submit <local-script> --target <target>` for compute jobs,
     especially when the resolved protocol is scheduler-backed
   - `fleetctl submit --native-batch <local-script> --target <target>` when a
     site expects a fully native scheduler script and `fleetctl` should not wrap
     the payload
7. Follow jobs with `fleetctl jobs`, `fleetctl job status`, `fleetctl job
   logs`, and `fleetctl job cancel`, within the polling limits below.

Copy files between two machines with `fleetctl sync transfer
<src>:<path> <dst>:<path>` (add `--admin` when an end is a bridge), never `scp`
or `rsync` over raw ssh.

Never build a job queue out of `fleetctl exec`: a `worker.sh` per GPU launched
with `setsid nohup` is tracked by nothing, retried by nothing, and cannot be
cancelled as a job. Use `fleetctl submit` on a scheduler-backed target, or the
fleet's own job queue where one exists.

## Polling, budgets and results

Poll at the site's approved cadence and within the configured control budget.
Never loop `squeue`, `sacct` or `fleetctl job status` to chase a faster
response. Each call is an SSH session on a machine other people share, and
admins can see it.

- On a site with a `[control_budget]`, every control call asks the protocol's
  `authority_url` for a permit. fleetctl keeps no per-machine budget of its
  own, so a site without that table is not rate-limited by fleetctl at all;
  the cadence is then yours to keep. Exit 75 means a permit was denied (or the
  authority was unreachable): wait the `retry_after` it reports, when it gives
  one (under `--json`, in `details.retry_after`); never retry in a loop.
- Say what a read-only scheduler query is with
  `fleetctl exec --admin --op-class monitor <target> -- squeue ...`. To learn
  a cluster's queue or availability, run `fleetctl queue list <target>`, then
  ask the scheduler **once** per question that way, and report what it said
  with the time you asked.
- `--json` on `exec`, `script`, `sync`, `submit` and `job status|cancel` prints
  one `fleetctl.result/v1` document. Branch on `outcome` and
  `may_have_executed`, not on exit codes. When a `submit` says
  `may_have_executed: true`, preserve the request and reconcile the exact
  receipt, scheduler identity and site evidence within budget. A job name is
  only a lookup label; never infer that an empty name search proves nonexecution
  or submit the same attempt again.
- `--timeout <seconds>` bounds the whole command, staging included; it exits
  124. A timeout after the command was sent is `may_have_executed: true`.

## Scheduler-backed targets

Before submitting to any Slurm-backed target, check the script:
`fleetctl preflight <script> --target <target> [--live] [--strict] [--json]`.
`fleetctl submit` runs the same preflight automatically and refuses to
submit on ERROR. Treat that refusal as the answer, not an obstacle to
route around.

- Without `--live` it is entirely offline, which is why the account and QOS
  matrix has to be declared on the queue for it to be checked at all. That
  declaration is not redundant with asking the cluster: `--live` runs
  `sbatch --test-only`, which validates syntax and allocation shape only. It
  does **not** enforce account, partition, or QOS policy. A job can pass the
  dry run cleanly and then pend forever once the scheduler applies its
  association matrix (verified on a real site, 2026-09-14). A green preflight,
  `--live` or not, is necessary and never sufficient.
- `--live` reaches the host, so it is admitted as `submit` is: where
  submitting is refused, asking whether a submission would be accepted is
  refused too. It stages a copy, dry-runs it, removes the copy, and submits
  nothing. It is skipped when the offline checks already failed.
- After any newly granted account/partition/QOS combination, validate it
  with a real 5-minute smoke job before relying on it for real work.
  `--test-only` and preflight cannot substitute for a run that actually
  queues.
- Never invent a partition, GPU GRES type, account, QOS, module version,
  memory limit, or node mapping. Discover it from `fleetctl queue list` or
  `fleetctl protocol show`, or refuse.
- Memory units are K/M/G/T: write `--mem=16G`, never `--mem=16GB`.
- All `#SBATCH` directives must precede the first executable line in the
  script; sbatch silently ignores anything that comes after.
- Cancel with `scancel <jobid>` (or `fleetctl job cancel`), never
  `kill <jobid>`. `kill` signals a Unix process, not a Slurm job.
- Filesystem findings from a linter are host-relative: a path error found
  while checking off-cluster may only mean the script belongs on the login
  node, not that the path is wrong. Re-check there before treating it as a
  script bug.
- Starting points for native Slurm batch scripts live under
  [references/templates/](references/templates/). Fill their placeholders from
  `fleetctl queue list`; never copy the example values blind.
- For Slurm syntax, prefer the SchedMD pages in
  [references/slurm-sources.md](references/slurm-sources.md) over general tutorials.

## Configuration tasks

When the user wants to bring hosts into the fleet:

- Import an existing SSH alias with `fleetctl import-ssh <alias> --role
  <bridge|login|compute|workstation|storage>`. The role is the whole point
  of the import; guessing it wrong is how a login node gets used as a
  workstation.
- Define reusable protocols in `~/.config/fleet/protocols.d/*.toml` and point
  targets at them with `protocol = "name"`.
- Declare how a host is reached on the target itself, direct first:
  `reach = ["direct", "via:<bridge>"]`. Never hide a hop in a secret or in
  `~/.ssh/config`.
- Seed the current live fleet into pass with `fleetctl seed-pass`, then rebuild
  the generated tree with `fleetctl deploy-config`.
- Bind a project with `fleetctl project bind <path> --target <name>` or
  `--pool <name>`.
- When one project needs an absolute path that does not follow
  `workdir/<project-name>` on some hosts, use repeated
  `--target-root target=/remote/path` entries on the project binding.
- Keep secrets under `~/.config/fleet/secrets/` or the configured secret
  backend, never in repo files.

## Transport rules

- Prefer `fleetctl` over raw `ssh` for any host that belongs in the managed
  fleet.
- Prefer `fleetctl exec` over `ssh <host> 'bash -lc ...'` when the user payload
  is naturally an argv vector on direct hosts.
- On a `login` role, treat `fleetctl exec --admin` as control-plane access
  only. Use `fleetctl submit` for compute.
- A refusal is the answer, not an obstacle. When `fleetctl` exits 2 it names the
  alternative; take that path, or ask. Do not reach for raw `ssh` to do the
  thing that was just refused, and do not add `--admin` to make a refusal go
  away. It only lifts the cells the role marks as needing acknowledgement.
- Container invocation for submitted work belongs in a profile's `interpreter`.
  A Slurm profile's `submit_command` must call `sbatch` directly and pass
  `{script}` exactly once as its final argument; a wrapper could run work on the
  login node before Slurm receives it. There is no second runtime dimension: a
  protocol's `job_runtime` no longer exists, and a config still carrying it
  fails to load as an unknown key.
- Ask the whole fleet a read-only question with `--all` or `--tag <tag>`, and
  `--jobs <n>` to overlap them: `fleetctl smoke --all --jobs 4`. Only `smoke`,
  `exec` and `job status` fan out; `sync`, `submit`, `script` and `job
  logs|cancel` refuse and say why. Never loop a refused verb over `fleetctl
  list` to fake it. That is the partial-failure state the refusal exists to
  prevent, and for `submit` it is a double submission.
- Never sweep `fleetctl exec <host> -- nvidia-smi` across hosts to find a free
  GPU. Use the fleet's GPU telemetry where it exists; otherwise ask one host
  per question.
- Read the `note:` lines a fan-out prints. They name what the run did not cover,
  and a fan-out that covered eight of ten hosts otherwise reads as ten.
- `fleetctl probe <target>` measures a host and caches the facts for `doctor` to
  compare against the declaration. It is advisory by construction: a probed fact
  never selects a target or admits a verb. Fix drift by correcting the
  inventory, not by expecting the measurement to win.
- When a protocol reports `native_batch_required = true`, use
  `fleetctl submit --native-batch` so the scheduler sees the site-native script
  unchanged. That path submits the script exactly as written, so the preflight
  is the only thing between a bad directive and the queue.
- `--no-preflight` is an acknowledgement, not a convenience, and it has the
  same shape as `--admin`: it silences a check, it does not make the scheduler
  more permissive. Fix what the diagnostic names, or ask. A rule ID
  (`SLURM020`, or a site's own prefix) is stable enough to argue with
  specifically.
- Prefer `fleetctl script` or `fleetctl submit` when the command is large enough
  that quoting would become fragile.
- Routing is declared, not guessed: `reach` tries direct first and falls back to
  a `via:` bridge once per control socket. `--route` pins a declared route and
  `--no-fallback` refuses to degrade. A failing command is never re-routed, so
  never wrap `exec` or `submit` in a retry loop; `sbatch` would run twice.
- Select on declared capabilities rather than probing: `--require 'vram_gb>=24'`
  refuses a named target that does not match, and `--fit` picks the smallest
  sufficient candidate instead. Neither moves work to a host you did not name.
- Use `--dry-run` before a first-time submit and before any `sync --delete`. It
  resolves the plan locally and claims nothing about remote state. For
  `submit` it prints the rendered batch script, and for `sync` it is a real
  `rsync --dry-run`.
- Use raw `ssh` only for transport debugging or when `fleetctl` genuinely lacks
  the needed primitive.
- When reporting fleet state back to the user, avoid echoing sensitive host
  details unless they explicitly asked for them.
