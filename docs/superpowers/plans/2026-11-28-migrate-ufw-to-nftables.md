# Migrate UFW to Native nftables Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Completely replace UFW with a high-performance, native `nftables` architecture and `Fail2ban` integration (`nftables-multiport`) across the Unified Perimeter Defense module, preserving full backward compatibility, anti-lockout safety, and container perimeter isolation.

**Architecture:** A deep module implementation within `roles/firewall` that manages a single declarative `/etc/nftables.conf` template using the unified `inet filter` table, integrates directly with `nftables.service`, seamlessly connects Fail2ban via kernel dynamic sets, encapsulates Docker forwarding isolation, and cleanses legacy UFW traces without modifying callers' `perimeter_ingress_rules` interface.

**Tech Stack:** Ansible (core modules), Linux `nftables` (nf_tables kernel subsystem, `/usr/sbin/nft`), `fail2ban` (`nftables-multiport` action), systemd (`nftables.service`).

**Spec:** [docs/adr/0011-native-nftables-and-fail2ban-perimeter-defense.md](file:///mnt/ssd-sda/Projects/ubuntu-bootstrap/docs/adr/0011-native-nftables-and-fail2ban-perimeter-defense.md) and [GLOSSARY.md](file:///mnt/ssd-sda/Projects/ubuntu-bootstrap/GLOSSARY.md).

## Global Constraints

- Never break active administrative SSH connectivity (Anti-Lockout invariant).
- Keep `perimeter_ingress_rules` inventory interface 100% backward-compatible.
- Ensure idempotent execution (`changed=0` on repeated runs when in target state).
- Validate nftables ruleset syntax before activating via `validate: "/usr/sbin/nft -c -f %s"`.
- Prevent Docker container ports from being publicly exposed to the internet by default.

## Review Focus

1. **Syntax error in nftables template**: invalid template syntax could break network filtering — pinned by pre-deployment `validate: "/usr/sbin/nft -c -f %s"`.
2. **SSH port omission in ingress rules**: missing port 22 in `perimeter_ingress_rules` causes lockout — pinned by pre-flight assert task.
3. **Ghost UFW / iptables rules**: lingering UFW rules interfering with nftables — pinned by explicit `ufw disable` and service masking before nftables startup.
4. **Docker forward chain blockage**: dropping container egress traffic breaks internet access inside containers — pinned by explicit `iifname "docker*"` / `iifname "br-*"` accept rules in forward chain.
5. **Fail2ban table synchronization**: restarting or reloading nftables could flush Fail2ban dynamic sets — pinned by handler coordination restarting Fail2ban upon nftables updates.

---

### Task 1: Refactor Firewall Defaults and Handlers for nftables

**Files:**
- Modify: `roles/firewall/defaults/main.yml`
- Modify: `roles/firewall/handlers/main.yml`

**Interfaces:**
- Consumes: `perimeter_ingress_rules`, `perimeter_ban_policy`
- Produces: `perimeter_default_input_policy: drop`, `perimeter_default_output_policy: accept`, `perimeter_default_forward_policy: drop`, `perimeter_state: started`, `perimeter_enabled: true`, `Reload nftables` handler, `Restart fail2ban` handler

- [ ] **Step 1: Update `roles/firewall/defaults/main.yml`**
  Update default variables to declare nftables policies (`drop` for input and forward, `accept` for output) and set service states while keeping `perimeter_ingress_rules` and `perimeter_ban_policy` intact.

- [ ] **Step 2: Update `roles/firewall/handlers/main.yml`**
  Replace `Reload ufw` with `Reload nftables` (`ansible.builtin.service: name: nftables state: reloaded`) and retain `Restart fail2ban`.

- [ ] **Step 3: Verify syntax**
  Run: `ansible-playbook -i inventories/test/hosts.ini site.yml --syntax-check`
  Expected: PASS

- [ ] **Step 4: Commit**
  ```bash
  git add roles/firewall/defaults/main.yml roles/firewall/handlers/main.yml
  git commit -m "refactor(firewall): update defaults and handlers for native nftables"
  ```

---

### Task 2: Create Declarative `nftables.conf.j2` Template

**Files:**
- Create: `roles/firewall/templates/nftables.conf.j2`

**Interfaces:**
- Consumes: `perimeter_ingress_rules`, `perimeter_default_input_policy`, `perimeter_default_output_policy`, `perimeter_default_forward_policy`, `perimeter_docker_isolation`
- Produces: Standard `/etc/nftables.conf` file with `inet filter` table containing `input`, `forward`, and `output` chains

- [ ] **Step 1: Write `roles/firewall/templates/nftables.conf.j2`**
  Implement the template with:
  - `flush ruleset`
  - `table inet filter`
  - `chain input`: policy drop, loopback accept, established/related accept, invalid drop, ICMP rate limit (5/second), dynamic loop over `perimeter_ingress_rules` allowing defined ports and protocols with comments.
  - `chain forward`: policy drop, established/related accept, invalid drop, container egress (`iifname "docker*" accept`, `iifname "br-*" accept`), inter-container traffic accept.
  - `chain output`: policy accept.

- [ ] **Step 2: Validate template syntax structure**
  Check Jinja2 syntax and ensure all loops and conditionals close properly.

- [ ] **Step 3: Commit**
  ```bash
  git add roles/firewall/templates/nftables.conf.j2
  git commit -m "feat(firewall): add declarative nftables.conf.j2 template with container isolation"
  ```

---

### Task 3: Refactor Fail2ban Configuration Template for `nftables-multiport`

**Files:**
- Modify: `roles/firewall/templates/fail2ban_jail.local.j2`

**Interfaces:**
- Consumes: `perimeter_ban_policy`, `perimeter_ingress_rules`, `ssh_port`
- Produces: `/etc/fail2ban/jail.d/00-hardened.local` with `banaction = nftables-multiport`

- [ ] **Step 1: Update `roles/firewall/templates/fail2ban_jail.local.j2`**
  Change `banaction = ufw` and `banaction_allports = ufw` to:
  `banaction = nftables-multiport`
  `banaction_allports = nftables-multiport`

- [ ] **Step 2: Commit**
  ```bash
  git add roles/firewall/templates/fail2ban_jail.local.j2
  git commit -m "refactor(firewall): configure fail2ban to use nftables-multiport banaction"
  ```

---

### Task 4: Refactor Firewall Tasks for Teardown of UFW and Deployment of nftables

**Files:**
- Modify: `roles/firewall/tasks/main.yml`

**Interfaces:**
- Consumes: `roles/firewall/templates/nftables.conf.j2`, `roles/firewall/templates/fail2ban_jail.local.j2`, `perimeter_ingress_rules`, `ssh_port`
- Produces: Complete teardown of UFW, installation of `nftables`, atomic deployment of `/etc/nftables.conf` with pre-validation, systemd service management, Fail2ban configuration, and anti-lockout verification

- [ ] **Step 1: Implement UFW teardown tasks**
  - Check if UFW is installed (`ansible.builtin.command: which ufw`).
  - If installed: disable UFW (`ansible.builtin.command: ufw --force disable`), stop and mask `ufw.service`.
  - Ensure `ufw` package is removed (`state: absent`).

- [ ] **Step 2: Implement nftables and Fail2ban installation and configuration**
  - Install `nftables` and `fail2ban` packages via `ansible.builtin.apt`.
  - Execute Anti-Lockout Pre-flight assertion: verify `ssh_port` is in `perimeter_ingress_rules`.
  - Deploy `/etc/nftables.conf` via `ansible.builtin.template` with `validate: "/usr/sbin/nft -c -f %s"`, notifying `Reload nftables` and `Restart fail2ban`.
  - Ensure `nftables` service is started and enabled.
  - Deploy Fail2ban template to `/etc/fail2ban/jail.d/00-hardened.local`, notifying `Restart fail2ban`.
  - Ensure `fail2ban` service is started and enabled.
  - Execute Anti-Lockout Post-flight verification using `wait_for` on the SSH port.

- [ ] **Step 3: Syntax check**
  Run: `ansible-playbook -i inventories/test/hosts.ini site.yml --syntax-check`
  Expected: PASS

- [ ] **Step 4: Commit**
  ```bash
  git add roles/firewall/tasks/main.yml
  git commit -m "feat(firewall): replace UFW tasks with atomic nftables deployment and anti-lockout"
  ```

---

### Task 5: Update Security Audit Verification Playbook (`verify.yml`)

**Files:**
- Modify: `verify.yml`

**Interfaces:**
- Consumes: Host runtime state
- Produces: 19 audit checks including validation of `nftables` service status, loaded ruleset, drop policy, container isolation forward rules, and active Fail2ban jail

- [ ] **Step 1: Replace UFW audit tasks in `verify.yml`**
  - Replace `ufw status verbose` with `systemctl is-active nftables` (asserting `active`).
  - Add task checking `nft list ruleset` (asserting `table inet filter` and `hook input priority filter; policy drop`).
  - Replace UFW after.rules docker check with `nft list chain inet filter forward` (asserting `iifname "docker*"`).
  - Confirm Fail2ban sshd jail audit remains active.

- [ ] **Step 2: Syntax check `verify.yml`**
  Run: `ansible-playbook -i inventories/test/hosts.ini verify.yml --syntax-check`
  Expected: PASS

- [ ] **Step 3: Commit**
  ```bash
  git add verify.yml
  git commit -m "test(verify): update audit invariants to validate nftables and container isolation"
  ```

---

### Task 6: Update Inventories and Documentation

**Files:**
- Modify: `inventories/test/group_vars/all.yml`
- Modify: `inventories/production/group_vars/all.yml`
- Modify: `README.md`

**Interfaces:**
- Consumes: Completed implementation details
- Produces: Clear, accurate Persian documentation and inventory variable headers referencing nftables

- [ ] **Step 1: Update comments in `inventories/*/group_vars/all.yml`**
  Change `# Unified Perimeter Defense (UFW & Fail2ban)` to `# Unified Perimeter Defense (nftables & Fail2ban)`.

- [ ] **Step 2: Update `README.md`**
  - Update summary, lifecycle diagrams, and feature descriptions to reflect native `nftables` instead of UFW.
  - Explain the benefits of kernel dynamic sets in Fail2ban and container isolation in the `forward` chain.
  - Reference `ADR-0011`.

- [ ] **Step 3: Commit**
  ```bash
  git add inventories/ README.md
  git commit -m "docs: update guide and inventory comments to document native nftables migration"
  ```

---

### Task 7: Full Repository Verification and Linting

**Files:**
- Repository-wide

**Interfaces:**
- Consumes: All playbooks, roles, and inventories

- [ ] **Step 1: Execute syntax check on all playbooks**
  Run:
  ```bash
  ansible-playbook -i inventories/test/hosts.ini bootstrap.yml --syntax-check && \
  ansible-playbook -i inventories/test/hosts.ini site.yml --syntax-check && \
  ansible-playbook -i inventories/test/hosts.ini verify.yml --syntax-check
  ```
  Expected: All exit with code 0.

- [ ] **Step 2: Verify git status is clean**
  Run: `git status`
  Expected: clean working tree.
