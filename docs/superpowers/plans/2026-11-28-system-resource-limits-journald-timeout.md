# System Resource Limits, Journald Retention, and Session Timeout Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enhance the baseline `roles/system` module with PAM resource limits (`limits.d`), journald disk retention policy (`journald.conf.d`), and an automatic shell idle timeout (`TMOUT`), validated via `verify.yml`.

**Architecture:** Modular drop-in configurations placed in system drop-in directories (`/etc/security/limits.d/`, `/etc/systemd/journald.conf.d/`, and `/etc/profile.d/`), preserving system distribution package files, exposing configurable defaults in `roles/system/defaults/main.yml`, and tying into systemd service handlers.

**Tech Stack:** Ansible (core modules), Linux PAM (`pam_limits.so`), `systemd-journald`, POSIX shell.

**Spec:** System role enhancement approved in conversation (dated 2026-11-28).

## Global Constraints

- Do not overwrite distribution monolithic config files directly; use `.d` drop-in directories.
- Keep execution idempotent (`changed=0` on repeated runs).
- Do not break active automation sessions or require reboots.
- Provide safe production-grade limit defaults (`nofile: 65535`, `nproc: 32768`).

## Review Focus

1. **Jail/service restart safety**: restarting `systemd-journald` must not drop logs or fail if directory is missing — directory creation step is required.
2. **PAM limits format**: invalid syntax in `limits.d` can break user logins — template must be verified with exact PAM limits format.
3. **Session timeout scope**: `TMOUT` in `/etc/profile.d/timeout.sh` must be marked `readonly` and `export` to prevent subshell bypassing.
4. **Idempotent handlers**: handler execution order and triggers must be deterministic.
5. **Non-mutating audit in `verify.yml`**: audit assertions must strictly read files/settings without altering state.

---

### Task 1: Update System Role Defaults and Handlers

**Files:**
- Modify: `roles/system/defaults/main.yml`
- Modify: `roles/system/handlers/main.yml`

**Interfaces:**
- Produces: Default variables (`system_limit_nofile_soft`, `system_limit_nofile_hard`, `system_limit_nproc_soft`, `system_limit_nproc_hard`, `system_journald_max_use`, `system_journald_max_file_size`, `system_journald_max_retention`, `system_session_timeout`) and `Restart systemd-journald` handler.

- [ ] **Step 1: Update `roles/system/defaults/main.yml`**
  Add limits, journald, and timeout variables.

- [ ] **Step 2: Update `roles/system/handlers/main.yml`**
  Add handler:
  ```yaml
  - name: Restart systemd-journald
    ansible.builtin.systemd:
      name: systemd-journald
      state: restarted
  ```

- [ ] **Step 3: Syntax check**
  Run: `ansible-playbook -i inventories/test/hosts.ini site.yml --syntax-check`
  Expected: PASS

- [ ] **Step 4: Commit**
  ```bash
  git add roles/system/defaults/main.yml roles/system/handlers/main.yml
  git commit -m "feat(system): add default variables and handler for limits, journald, and timeout"
  ```

---

### Task 2: Create Drop-in Templates in `roles/system/templates/`

**Files:**
- Create: `roles/system/templates/99-resource-limits.conf.j2`
- Create: `roles/system/templates/00-journal-size.conf.j2`
- Create: `roles/system/templates/timeout.sh.j2`

**Interfaces:**
- Consumes: `roles/system/defaults/main.yml` variables
- Produces: Jinja2 templates for PAM limits, systemd journald configuration, and profile timeout script

- [ ] **Step 1: Create `roles/system/templates/99-resource-limits.conf.j2`**
  Define soft and hard `nofile` and `nproc` limits.

- [ ] **Step 2: Create `roles/system/templates/00-journal-size.conf.j2`**
  Define `[Journal]` section with `SystemMaxUse`, `SystemMaxFileSize`, and `MaxRetentionSec`.

- [ ] **Step 3: Create `roles/system/templates/timeout.sh.j2`**
  Define `TMOUT` variable, `readonly TMOUT`, and `export TMOUT`.

- [ ] **Step 4: Commit**
  ```bash
  git add roles/system/templates/
  git commit -m "feat(system): add templates for limits, journald retention, and shell timeout"
  ```

---

### Task 3: Implement Tasks in `roles/system/tasks/main.yml`

**Files:**
- Modify: `roles/system/tasks/main.yml`

**Interfaces:**
- Consumes: Templates from Task 2, handlers from Task 1
- Produces: Deployed drop-ins `/etc/security/limits.d/99-resource-limits.conf`, `/etc/systemd/journald.conf.d/00-journal-size.conf`, and `/etc/profile.d/timeout.sh`.

- [ ] **Step 1: Add task to deploy PAM resource limits drop-in**
  Ensure `/etc/security/limits.d` directory exists and deploy template with mode `0644`.

- [ ] **Step 2: Add task to deploy journald retention drop-in**
  Ensure `/etc/systemd/journald.conf.d` directory exists, deploy template with mode `0644`, notifying `Restart systemd-journald`.

- [ ] **Step 3: Add task to deploy shell idle timeout script**
  Deploy `/etc/profile.d/timeout.sh` with mode `0644`.

- [ ] **Step 4: Syntax check**
  Run: `ansible-playbook -i inventories/test/hosts.ini site.yml --syntax-check`
  Expected: PASS

- [ ] **Step 5: Commit**
  ```bash
  git add roles/system/tasks/main.yml
  git commit -m "feat(system): implement tasks for limits, journald size, and session timeout"
  ```

---

### Task 4: Add Audit Assertions to `verify.yml`

**Files:**
- Modify: `verify.yml`

**Interfaces:**
- Consumes: Target system state
- Produces: Audit checks verifying the presence and content of limits drop-in, journald retention drop-in, and timeout script.

- [ ] **Step 1: Add audit tasks in `verify.yml`**
  - Verify `/etc/security/limits.d/99-resource-limits.conf` exists and contains `nofile`.
  - Verify `/etc/systemd/journald.conf.d/00-journal-size.conf` exists and contains `SystemMaxUse`.
  - Verify `/etc/profile.d/timeout.sh` exists and contains `TMOUT`.

- [ ] **Step 2: Syntax check `verify.yml`**
  Run: `ansible-playbook -i inventories/test/hosts.ini verify.yml --syntax-check`
  Expected: PASS

- [ ] **Step 3: Commit**
  ```bash
  git add verify.yml
  git commit -m "test(verify): add audit assertions for limits, journald, and timeout"
  ```

---

### Task 5: Update Documentation in `README.md`

**Files:**
- Modify: `README.md`

**Interfaces:**
- Produces: Updated Persian guide explaining the resource limits, journald disk retention policy, and shell idle timeout.

- [ ] **Step 1: Update `roles/system` summary and audit check list in `README.md`**

- [ ] **Step 2: Commit**
  ```bash
  git add README.md
  git commit -m "docs: document system resource limits, journald retention, and session timeout"
  ```

---

### Task 6: Repository Verification and Linting

**Files:**
- Repository-wide

- [ ] **Step 1: Syntax check all playbooks**
  Run syntax check across `test` and `production` inventories.

- [ ] **Step 2: Confirm clean git status**
