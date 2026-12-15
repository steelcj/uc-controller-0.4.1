---
title: "Kickoff: Onboard Admitted Nodes"
description: A make-it-work kickoff for Claude Code CLI that lets 10_onboard.yml onboard nodes admitted by 05_admit.yml, tested on dev.vishpala.com, a Linux Mint 22.3 laptop on the ssh platform.
version: 0.1.0
status: provisional
date: 2026-11-30
language: en-CA
---

# Kickoff: Onboard Admitted Nodes

A kickoff prompt for Claude Code CLI, run from the root of the uc-controller repository on the workstation `flow`. Paste everything under Prompt into a new session. It replaces the onboard contract nodes kickoff of 2026-11-18, which was never run, and whose design of node passwords in an Ansible Vault ID was set aside on 2026-11-30.

## Prompt

This is a make-it-work pass. The goal is one thing: `10_onboard.yml` onboards a node that `05_admit.yml` admitted, so that it reaches the onboard inventory and `20_normalize.yml` can take it from there. Do the smallest change that achieves it, and leave everything else as it is.

### Context

- `10_onboard.yml` targets `raw:!admitted`, and prints that admitted nodes are left for a later kickoff. Its plays assume a root connection, over Incus or SSH as root: they bootstrap Python, converge the onboard baseline, switch to SSH as `initial`, confirm login and sudo, then write the node into the onboard inventory.
- An admitted node is reached over SSH as `initial`, with `onboard_ssh_private_key_file` and strict host key checking against the client inventory's `ssh/known_hosts`, under `HostKeyAlias=<inventory_hostname>`. Its become password is the batch password, from `uc_secret`. All of this is in `inventory-defaults/raw/group_vars/admitted.yml`.
- The test node is `dev.vishpala.com`, a Linux Mint 22.3 laptop at 192.168.1.109, built by uc-node 0.3.0 on the ssh platform and admitted tonight with batch `raw-2026-11-30-02`. Its client inventory is `~/.private/uc/vishpala-com/uc-inventory`, onboard environment `onboard/dev`. It is a real machine, with no snapshots.
- The ROADMAP item "Onboard admitted nodes" describes the same work.

### Decisions already taken

- **Rerun the onboarding roles as they are.** They are idempotent. On an admitted node, creating `initial`, hardening SSH and installing Python find their work done, and that is fine. Do not add paths that skip them.
- **Connect as admission did.** For admitted nodes: SSH as `initial`, become with the batch password, the strict host key settings kept through promotion and the switch to SSH. The root-connection sources stay as they are.
- **`initial` keeps the batch password.** Onboarding does not give it a password unique to the node: normalize removes `initial` later. OE-ACC-03 is to be retired.
- **The `NOPASSWD: ALL` that onboarding gives `initial` stays for now.** It is settled at normalize, when `initial` is removed.
- **Never retry a failed SSH login in a loop** against an admitted node. OpenSSH 10's PerSourcePenalties blocks the controller's address. The connection was already confirmed at admission, so one try is enough.

### Ground rules

- Work in a git worktree beside the repository, on a branch `feat/onboard-admitted-nodes` from `main`. Small commits. Never push, merge or rebase.
- Do not edit installed roles.
- Never print or commit a password, hash or key. Tasks that handle one use `no_log`.
- `python3 tests/run_tests.py` and `python3 scripts/check_converge_boundary.py` pass, and every playbook passes `--syntax-check`, before you report.
- Ask before every run that connects to `dev.vishpala.com`, and stop and report after each one.
- If something in the repository contradicts this prompt, the repository is the truth: tell me, and ask.

### Out of scope

The make-it-right items in the ROADMAPs: the automation and administrator users, removing `initial`, `NOPASSWD` hardening, per-node passwords, retiring OE-ACC-03 in uc-contracts, and the root-connection sources' future.

### Steps

1. Change `10_onboard.yml` so admitted nodes are onboarded, as decided above, with tests in the style of `tests/test_admit_playbook.py` for what can be tested offline. Commit, report the change, and stop.
2. With my go-ahead, run onboarding on `dev.vishpala.com` with `--check --diff` if the roles allow it, and report what would change. Stop.
3. With my go-ahead, onboard it. Report the result, and that `onboard/dev` now holds it with its connection settings. Stop.
4. With my go-ahead, run onboarding again and show that nothing changes.
5. Write a short session report in `en/docs/sessions/`, named as the sessions README says: what changed, what the runs showed, and what is left for normalize.
