---
title: "Kickoff: Normalize Admitted Nodes"
description: A make-it-work kickoff for Claude Code CLI that runs 20_normalize.yml on a node that was admitted and then onboarded, the laptop from the onboard admitted nodes session.
version: 0.1.0
status: provisional
date: 2026-12-01
language: en-CA
---

# Kickoff: Normalize Admitted Nodes

A kickoff prompt for Claude Code CLI, run from the root of the uc-controller repository on the operator's workstation. Paste everything under Prompt into a new session. It follows the onboard admitted nodes session, `en/docs/sessions/2026-11-30--23-22-21-uc-controller-onboard-admitted-nodes-session.md`.

## Prompt

This is a make-it-work pass. The goal is one thing: `20_normalize.yml` normalizes a node that was admitted and then onboarded, so that it reaches the client inventory's `normalized/<env>` stage. Do the smallest change that achieves it, and leave everything else as it is.

### Context

- The test node is the laptop from the onboard admitted nodes session: a Linux Mint 22.3 machine, admitted and onboarded, now in its client inventory's `onboard/dev`. Its real name, address, client inventory and batch are in the private records of that session, `~/.private/uc-controller/2026-11-30-onboard-admitted-nodes/`. It is a real machine, with no snapshots. Keep real values out of everything you commit to this repository.
- `20_normalize.yml` has been run only on nodes that were reached as root and onboarded. It has never run on an admitted node.
- Onboarding needed one fix for admitted nodes that may apply here too: `uc_known_hosts_file` is built from `inventory_dir`, so when a host joins a stage group, the path can resolve outside the client inventory, and strict host key checking breaks. See how `10_onboard.yml` resolves the SSH arguments before promotion.
- On the laptop, normalize runs `robertdebock.auditd`, `sysctl`, `hostname` and `rsyslog`, and writes the Foomuuri fragment `20-normalize`.

### Decisions already taken

- **Keep the connection onboarding left.** SSH as `initial`, with strict host key checking against the client inventory's `ssh/known_hosts`. Become works through the `NOPASSWD: ALL` rule onboarding gave `initial`, which stays for now.
- **Rerun nothing extra, skip nothing.** The roles run as they are.
- **Never retry a failed SSH login in a loop.** OpenSSH 10's PerSourcePenalties blocks the controller's address.
- **A reboot is fine** if a role asks for one.

### Ground rules

- Work in a git worktree beside the repository, on a branch `feat/normalize-admitted-nodes` from `main`. Small commits. Never push, merge or rebase.
- Do not edit installed roles.
- Never print or commit a password, hash or key. Tasks that handle one use `no_log`.
- `python3 tests/run_tests.py` and `python3 scripts/check_converge_boundary.py` pass, and every playbook passes `--syntax-check`, before you report.
- Ask before every run that connects to the laptop, and stop and report after each one.
- If something in the repository contradicts this prompt, the repository is the truth: tell me, and ask.

### Out of scope

Creating the automation and administrator users and removing `initial`; `NOPASSWD` hardening; the desktop baseline questions (locale, ntpsec, umask, cron, automatic upgrades); and specialize.

### Steps

1. Read `20_normalize.yml` and the stage group variables, and say what has to change for an admitted node, if anything, starting with the host key path. Make the change, with tests in the style of `tests/test_onboard_playbook.py` for what can be tested offline. Commit, report, and stop.
2. With my go-ahead, run normalize on the laptop with `--check --diff`, limited to the laptop and localhost, and report what would change, above all from `sysctl` and `auditd`. Stop.
3. With my go-ahead, normalize it. Report the result, and that `normalized/dev` now holds it with its connection settings. Stop.
4. Write a short session report in `en/docs/sessions/`, named as the sessions README says, with example names only: what changed, what the runs showed, and what is left for specialize and for the users and `initial` work.
