---
dcterms:title: "Kickoff: The Family Layer on a Linux Mint Desktop"
dcterms:identifier: kickoff-family-layer-desktop
dcterms:version: "0.1.0"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Kickoff: The Family Layer on a Linux Mint Desktop

A Claude Code kickoff prompt for uc-controller. It adds the layer mechanism and the first family layer, then applies it to a physical Linux Mint 22.3 desktop that has already been onboarded and normalized.

## Before starting the session

Run these in your own checkout. They create a worktree and branch for the session without touching your files.

```bash
cd ~/areas/development/uc-controller
git status
git worktree add -b feat/family-layer ../uc-controller-family-layer main
cd ../uc-controller-family-layer
```

Then put the two design documents in the worktree's design folder (`en/docs/design/`, or `lang/en/docs/design/` if the repository has moved to `lang/`), activate the Ansible virtual environment, and start `claude`.

- `claude-interpretation-v0.1.2.md`
- `linuxmint-workstation-v0.1.3.md`

## Prompt

Copy everything below this line into the session.

> Work only in this worktree. Never run git switch or git checkout in ~/areas/development/uc-controller, and never write files there. If you need a different base branch, stop and ask me.

### Goal

Add the layer mechanism to uc-controller and use it to apply the first family layer to one physical Linux Mint 22.3 desktop. The node has already been onboarded and normalized. For this run, the desktop family layer is one role, `robertdebock.earlyoom`.

The design is in two documents in the design folder: `claude-interpretation-v0.1.2.md` (the layer mechanism) and `linuxmint-workstation-v0.1.3.md` (this workstation and this run's scope). Read both first. Where `main` differs from what they assume, `main` wins, and you tell me.

### Out of scope

Do not change any of these. If one blocks the work, stop and ask.

- `10_onboard.yml`, `20_normalize.yml` and their role lists
- `30_specialize.yml`, `specialize_role`, and the specialize import in `site.yml`
- The firewall: `uc_firewall_stages`, `uc_firewall_interim.yml`, `firewall_rules_*` variables and `steelcj.foomuuri`
- Servers, the server family and the protect layer
- The client inventory. Never write to it. When it needs a change, print the file path and the exact content for me to add.

### Step one: Confirm the starting point

Read only. Change nothing in this step.

1. Read `10_onboard.yml`, `20_normalize.yml`, `site.yml`, `scripts/check_inventory.py`, `scripts/inventory-args`, `inventory-template/`, `requirements.yml`, the test runner, `ROADMAP`, `CHANGELOG` and the newest uc-controller design document. The layered design was checked against uc-controller 0.1.5, so list what differs, especially the guard tasks the playbooks import and how inventories, the vault and become are passed.
2. Ask me for the client inventory path and the node's inventory name. Confirm the node is in the normalized inventory and in the `desktops` group.
3. Check time sync on the node with read-only ad hoc commands, using the same inventory, vault and become options as `20_normalize.yml`: `timedatectl`, and `systemctl is-active ntp ntpsec systemd-timesyncd`. If the clock is not synchronized, stop and tell me.
4. Report the differences, the node's groups and the time sync result. Stop and wait for my go-ahead before step two.

### Step two: The layer mechanism

1. Add `converge/tasks/apply_layer.yml` as in the layered design, without the firewall step. In its place, add a comment saying the firewall step returns with the first layer that opens a port, once it is confirmed which variable `steelcj.foomuuri` reads.
2. Add `converge/playbooks/30_family.yml`: `hosts: normalized`, `gather_facts: true`, `strategy: free`, `layer: family`, the same guard tasks as `20_normalize.yml`, then `import_tasks: ../tasks/apply_layer.yml`.
3. Add the map to `inventory-template/` at the normalized stage's `group_vars/all/layers.yml`, with one entry: `family: {desktops: [robertdebock.earlyoom]}`. Add a comment that the map's order is the apply order.
4. Pin `robertdebock.earlyoom` in `requirements.yml` at its latest tag. Check the tag in its repository; 2.2.0 was the latest on 2026-11-29.
5. In `scripts/check_inventory.py`, add a check that every top-level key in `layer_roles` is one of `family`, `platform`, `application` and `protect`. If the script already reads group names from the inventory, also check that every group in `layer_roles` exists. If it does not, add the group check to `ROADMAP` instead.
6. Add a test, run by the existing test runner, that uses stand-in hosts on the local connection and stand-in roles that only print their names. It must show that a node gets only the roles of its own groups, a node in two groups of one layer gets both lists in map order, and an unknown layer fails at the first task with the list of valid layers.
7. Do not change `site.yml` in this run. `30_family.yml` and `30_specialize.yml` both start with 30 until the server work retires specialize.

Check: the test runner passes, `ansible-lint` and `yamllint` pass if the repository uses them, and `30_family.yml` passes `--syntax-check`. Commit, then stop and tell me the map content for the client inventory.

### Step three: The family layer on the workstation

1. Wait until I confirm the map is in the client inventory and I have taken a Timeshift snapshot on the node.
2. Run `30_family.yml` against the node only, with `-l` and the same options as `20_normalize.yml`. Then run it again.
3. Check with read-only ad hoc commands that `earlyoom` is installed and active.

Check: the first run has `failed=0`, the second reports `changed=0`, and `earlyoom` is active. If the role fails on Mint, stop and tell me; any fix belongs in the role's own repository.

### Step four: Records

1. Add to `ROADMAP`: desktop settings in normalize (`hostname_reboot: false`), moving `auditd`, `rsyslog` and `sysctl` to the server family, the firewall step in `apply_layer.yml`, `robertdebock.firewall` with ufw as a desktop option, retiring `30_specialize.yml`, the remaining map checks, the protect layer, and time sync on desktops if step one found a problem.
2. Add this work to the `Unreleased` section of `CHANGELOG`.
3. Add a Layers section to the newest uc-controller design document, as its next version, describing the map, `apply_layer.yml` and `30_family.yml`.
4. Write a session record in the docs sessions folder, as earlier sessions did.

### Rules

- Commit at the end of each step, with a clear message. Do not merge or push.
- Write documents in the house style: commas rather than em dashes, no numbers in headings, no horizontal rules, no hard line wraps in prose.
- Keep client names, real addresses, real host names and secrets out of the repository. Use the safe substitute values the repository already uses.
- Never run anything on the node that changes it, except `30_family.yml` in step three.
- If anything surprises you, stop and ask rather than working around it.

### Done

- The layer mechanism is on the branch, tested and documented.
- The Mint desktop runs `earlyoom`, and a second run of `30_family.yml` changes nothing.
- `ROADMAP`, `CHANGELOG`, the design document and the session record are updated.
