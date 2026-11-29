# System Package Upgrade & Reboot Policy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Integrate automated APT cache update, distribution package upgrade, and conditional graceful reboot into the baseline system provisioning role.

**Architecture:** Add declarative upgrade and reboot variables to `roles/system/defaults/main.yml`, prepend an update/upgrade block with `/var/run/reboot-required` probe and `ansible.builtin.reboot` into `roles/system/tasks/main.yml`, and verify against the target node.

**Tech Stack:** Ansible 2.20+, Ubuntu 22.04/24.04/26.04, APT, systemd.

**Spec:** Baseline OS Scope & Maintenance (`docs/adr/0005-os-baseline-scope-boundary.md`, `docs/adr/0008-autonomous-maintenance-policy-module.md`).

## Global Constraints

- Must be completely idempotent and non-breaking on successive runs.
- Must honor `system_upgrade_packages` boolean (default: true).
- Must honor `system_auto_reboot` boolean (default: true) when `/var/run/reboot-required` is present.
- Must preserve existing anti-lockout guarantees.

## Review Focus

1. Reboot timeout handling: `ansible.builtin.reboot` timeout should default to at least 600 seconds to allow kernel boots.
2. Check mode: In `--check` mode, apt upgrade and reboot must simulate safely without errors.
3. Post-reboot SSH connectivity: Ensure connectivity seamlessly resumes as `ansible-admin`.

---

### Task 1: Declare Upgrade and Reboot Defaults
**Files:**
- Modify: `roles/system/defaults/main.yml`

- [ ] Add `system_upgrade_packages: true`
- [ ] Add `system_upgrade_type: "dist"`
- [ ] Add `system_auto_reboot: true`
- [ ] Add `system_reboot_timeout: 600`

### Task 2: Implement Upgrade and Conditional Reboot Tasks in `roles/system`
**Files:**
- Modify: `roles/system/tasks/main.yml`

- [ ] Prepend APT update and package upgrade task to `roles/system/tasks/main.yml`
- [ ] Add check for `/var/run/reboot-required`
- [ ] Add conditional `ansible.builtin.reboot` task with post-reboot delay and connectivity test

### Task 3: Execute Playbook and Verify on Target Node
**Files:**
- Test: Run `site.yml` and `verify.yml` with `run_lynis=true`

- [ ] Run `ansible-playbook site.yml`
- [ ] Confirm packages are upgraded and server reboots if needed
- [ ] Run `ansible-playbook verify.yml -e "run_lynis=true"`
- [ ] Assert that Lynis Hardening Index reaches >= 80
