# Debian-Family Server Baseline & Hardening

This context defines the foundational bootstrapping, security hardening, access management, and maintenance automation for production Debian-family servers (Debian 11/12 and Ubuntu LTS 22.04/24.04) using Ansible.

## Language

**Bootstrap Phase**:
The initial, one-time playbook (`bootstrap.yml`) executed with raw or root credentials to provision the dedicated automation user, deploy SSH public keys, configure sudo privileges, and prepare the host for management.
_Avoid_: Provisioning, initial setup, raw configuration

**Operations Phase**:
The ongoing, idempotent configuration playbook (`site.yml`) executed strictly via the automation user to enforce security policies, firewall rules, kernel parameters, and system maintenance.
_Avoid_: Deploy, runtime, daily run

**Automation User**:
A dedicated, non-root system user (`ansible-admin`) created exclusively for automated configuration management with SSH key authentication and passwordless sudo access.
_Avoid_: Root user, deployer, admin account

**Pragmatic Hardening**:
A balanced, production-ready security baseline combining kernel sysctl tuning, AppArmor enforcement, audit logging, and service minimization without the operational fragility of dogmatic compliance benchmarks.
_Avoid_: Strict CIS Level 2, lockdown, security overkill

**Anti-Lockout Mechanism**:
A validation sequence and verification check executed before severing legacy access (such as root login or password authentication) or reloading firewall rules to guarantee SSH connectivity remains unbroken.
_Avoid_: Fallback script, failsafe bypass

**Composable Role**:
A self-contained, single-responsibility, idempotent state-enforcing Ansible role within `roles/` providing explicit `defaults/main.yml`, isolated tasks, and dedicated handlers that can be tested independently. Non-state-enforcing scanning tools are decoupled into audit adapters.
_Avoid_: Sub-playbook, task list, monolithic role

**Cryptographic Baseline**:
The enforced configuration of modern, cryptographically robust SSH key exchanges, ciphers, and MAC algorithms (such as ed25519, chacha20-poly1305, curve25519-sha256) that explicitly deprecates weak or legacy algorithms.
_Avoid_: Cipher tweak, SSH settings

**Transactional Access Hardening**:
A deep module architecture combining declarative intent (`ssh_access_policy`), an encapsulated modern cryptographic baseline, multi-vector live authentication probes, and atomic configuration rollback into a single failure-isolated transaction to eliminate administrative lockout risks.
_Avoid_: Safe reload, rollback script, manual recovery, raw sshd settings

**Verification Playbook**:
A non-mutating audit playbook (`verify.yml`) that validates compliance with the security baseline (e.g. testing rejected password login, active firewall, running auditd, UTC clock sync) and encapsulates external compliance audit adapters (such as Lynis via `--tags lynis`) without polluting operational roles.
_Avoid_: Healthcheck script, smoke test

**Scope Boundary**:
The explicit architectural restriction confining this repository strictly to OS-level configuration, security hardening, and baseline maintenance, leaving application runtimes and container orchestrators to downstream automation.
_Avoid_: Project scope, boundary cut

**Unified Perimeter Defense**:
A deep module architecture combining host-level packet filtering (nftables) and dynamic intrusion deterrence (Fail2ban) behind a single intent-driven ingress interface, with internal daemon coupling encapsulation and built-in anti-lockout validation.
_Avoid_: Dual firewall setup, nftables and Fail2ban role, port opener, UFW

**Autonomous Maintenance Policy**:
A deep module architecture combining unattended security patch deployment, multi-interval APT periodic scheduling, obsolete kernel package pruning, and automated dry-run package engine validation behind a single declarative maintenance contract.
_Avoid_: Auto update script, apt cron, unattended wrapper

**Optional Container Runtime**:
An opt-in infrastructure extension module (`roles/docker`) that provisions the official upstream container engine (Docker CE, containerd, Docker Compose plugin), configures production daemon policies (log rotation, live restore), and grants non-root execution permissions without violating the uncompromised OS baseline by remaining dormant by default (`docker_enabled: false`).
_Avoid_: Docker installer, container setup, default docker

**Container Perimeter Isolation**:
A firewall interception mechanism defined within the native packet filtering ruleset (`/etc/nftables.conf`) that regulates container packet forwarding, preventing container port publications (`-p / --publish`) from bypassing host ingress policies and enforcing unified boundary protection.
_Avoid_: Docker firewall fix, iptables script, docker bypass patch, ufw after.rules hack

**System Integrity Policy**:
A deep module architecture combining kernel memory exploit mitigations, filesystem/network protocol driver blacklisting, Mandatory Access Control (AppArmor), audit logging (Auditd), PAM resource limits, login password hygiene, and shell session timeout enforcement behind a single intent-driven integrity contract, with dynamic seam resolution for container packet forwarding and post-deployment anti-regressive assertions.
_Avoid_: Sysctl tweaks, security role, kernel settings

**Debian-Family Baseline**:
The unified operational and security standard spanning Debian 11 (Bullseye), Debian 12 (Bookworm), Ubuntu 22.04 LTS (Jammy), and Ubuntu 24.04 LTS (Noble) without maintaining separate platform playbooks.
_Avoid_: Linux baseline, Debian distro fork, multi-OS script

**Distro Seam**:
The encapsulated, role-internal parameter resolution mechanism using conditional Jinja expressions within `defaults/main.yml` to adapt package repositories, service names, and unattended update origins to the active distribution without leaking OS branches into task workflows.
_Avoid_: OS hack, if-else tasks, distro include file

**Access Handshake Probe**:
The immediate localhost authentication and privilege escalation assertion executed by `roles/bootstrap` to verify SSH key authorization and passwordless sudo capabilities before declaring bootstrap complete.
_Avoid_: Blind bootstrap, manual ssh test, ping test

**Dual-Port Migration Ingress**:
The dynamic perimeter transition mechanism in `roles/firewall` that keeps both the active transport port and candidate service port permitted during live SSH port migration until transactional verification confirms the switch, eliminating administrative lockout deadlocks.
_Avoid_: Manual port opening, firewall pre-open hack

**Domain Verification Adapter**:
Modular, subsystem-scoped verification task files (`tasks/audit/audit_*.yml`) providing behavioral compliance testing aligned directly with operational role tags.
_Avoid_: Monolithic audit script, healthcheck script

