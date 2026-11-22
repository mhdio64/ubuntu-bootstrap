# Ubuntu Server Bootstrap & Hardening

An idempotent, production-grade Ansible automation repository to bootstrap, harden, and maintain raw **Ubuntu LTS (22.04 Jammy & 24.04 Noble)** servers from a clean baseline.

---

## Architecture Overview

This project separates machine management into two distinct lifecycle phases backed by architectural decision records in [`docs/adr/`](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/):

```
                        +----------------------------------+
                        | Raw / Greenfield Server          |
                        | (Root or Initial Provider User)  |
                        +-----------------+----------------+
                                          |
                                          | Phase 1: bootstrap.yml
                                          v
                        +----------------------------------+
                        | Dedicated Automation User        |
                        | - User: ansible-admin            |
                        | - Key: Ed25519 authentication    |
                        | - Sudo: Passwordless drop-in     |
                        +-----------------+----------------+
                                          |
                                          | Phase 2: site.yml
                                          v
  +---------------------------------------------------------------------------------+
  | Hardened Production Host                                                        |
  | ├── System: UTC Timezone, systemd-timesyncd, baseline diagnostics               |
  | ├── SSH: Modern cryptographic baseline, root & password authentication disabled|
  | ├── Firewall: UFW default-deny ingress, parameterized ports                     |
  | ├── Intrusion Defense: Fail2ban with systemd-journald backend & progressive ban |
  | ├── Kernel: sysctl network/memory hardening, blacklisted legacy filesystems      |
  | ├── Mandatory Access Control: AppArmor active and enforced                      |
  | ├── System Auditing: Auditd file modification and privilege escalation rules    |
  | └── Updates: Automated security patching with zero uncontrolled reboots         |
  +---------------------------------------------------------------------------------+
                                          |
                                          | Phase 3: verify.yml
                                          v
                        +----------------------------------+
                        | Automated Security Audit (13/13) |
                        | External Network & Policy Checks |
                        +----------------------------------+
```

---

## Directory Structure

```
.
├── ansible.cfg                          # Optimized Ansible configuration (ControlMaster, sudo)
├── bootstrap.yml                        # Phase 1: Initial user bootstrap & key injection
├── site.yml                             # Phase 2: Ongoing operational hardening & maintenance
├── verify.yml                           # Audit: Non-mutating automated verification playbook
├── inventories/
│   ├── test/
│   │   ├── hosts.ini                    # Test environment inventory
│   │   └── group_vars/all.yml           # Test environment variable declarations
│   └── production/
│       ├── hosts.ini                    # Production environment inventory
│       └── group_vars/all.yml           # Production environment variable declarations
├── files/
│   └── ssh_keys/
│       ├── ansible_admin                # (Ignored in git) Ed25519 private key
│       └── ansible_admin.pub            # Ed25519 public key deployed to automation user
├── docs/
│   ├── adr/                             # Architectural Decision Records (ADRs 0001-0005)
│   └── agents/                          # Project issue-tracker and domain doc definitions
├── GLOSSARY.md                          # Domain model terminology and naming conventions
└── roles/
    ├── bootstrap/                       # User creation, sudoers drop-in, authorized_keys
    ├── system/                          # UTC timezone, systemd-timesyncd, diagnostic packages
    ├── ssh/                             # Modern cryptographic baseline, Anti-Lockout safety
    ├── firewall/                        # UFW default-deny, Fail2ban journald protection
    ├── security/                        # Sysctl network tuning, filesystem blacklists, AppArmor, auditd
    └── updates/                         # Unattended-upgrades with disabled automatic reboots
```

---

## Quick Start Guide

### 1. Requirements on Control Node
- Python 3.10+
- Ansible Core 2.16+
- `sshpass` (only required for initial bootstrap when connecting with password)

### 2. Configure Inventory
Update `inventories/test/hosts.ini` (or `inventories/production/hosts.ini`) with your target host IP:
```ini
[all]
my-node-01 ansible_host=203.0.113.10 ansible_port=22
```

### 3. Step 1: Run Bootstrap Phase (One-Time Execution)
Execute `bootstrap.yml` with the server's initial root or provider credentials:
```bash
ansible-playbook bootstrap.yml -u <initial_user> -k -K
```
*Creates the `ansible-admin` user, injects the Ed25519 public key, and configures passwordless sudo.*

### 4. Step 2: Run Operations Phase (Idempotent Hardening)
Execute `site.yml` to apply the complete security baseline. No password prompts required:
```bash
ansible-playbook site.yml
```
*Applies system configuration, SSH hardening with Anti-Lockout verification, UFW packet filtering, Fail2ban, sysctl parameters, AppArmor, auditd, and unattended updates.*

### 5. Step 3: Run Security Verification Audit
Run the automated non-mutating audit playbook:
```bash
ansible-playbook verify.yml
```
*Validates that password login is rejected, root login is rejected, UFW is active and denying inbound traffic, Fail2ban is active, AppArmor is running, auditd is loaded, and timezone is UTC.*

---

## Core Security Features

| Component | Policy / Configuration | Benefit |
| :--- | :--- | :--- |
| **Authentication** | Ed25519 Key-only authentication | Eliminates credential stuffing & brute force |
| **Root Access** | `PermitRootLogin no` | Enforces auditable non-root administrative access |
| **SSH Cryptography** | `chacha20-poly1305`, `curve25519`, `aes256-gcm` | Disables legacy/deprecated ciphers and MACs |
| **Anti-Lockout** | Active session verification before reloading sshd | Prevents accidental operator lockout |
| **Firewall** | UFW default-deny ingress, explicit port allow-list | Minimizes attack surface |
| **Intrusion Defense**| Fail2ban monitoring systemd-journald with incremental ban | Dynamically bans brute-force attackers |
| **Kernel Hardening** | `sysctl` SYN cookies, rp_filter, dmesg restriction | Protects against network spoofing and memory leaks |
| **Filesystem Safety**| Blacklisted legacy modules (`cramfs`, `jffs2`, `hfs+`) | Blocks mounting of deprecated storage drivers |
| **Mandatory Access** | AppArmor enforced on all active profiles | Limits process blast radius during exploitation |
| **Auditing** | Auditd monitoring `/etc/passwd`, `/etc/sudoers`, `/etc/ssh` | Tracks sensitive configuration and privilege events |
| **Patching** | Unattended-upgrades enabled, automatic reboots disabled | Automatically patches CVEs without unexpected downtime |

---

## Architectural Decisions

See [`docs/adr/`](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/) for context:
- [ADR-0001: Two-Phase Bootstrap and Operations Lifecycle Separation](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/0001-two-phase-bootstrap-and-operations-separation.md)
- [ADR-0002: UFW and Fail2ban for Network Perimeter Security](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/0002-ufw-and-fail2ban-for-network-perimeter-security.md)
- [ADR-0003: Pragmatic Production Hardening Over Strict CIS Benchmarks](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/0003-pragmatic-hardening-over-strict-cis.md)
- [ADR-0004: Modular Six-Role Repository Architecture](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/0004-modular-role-architecture.md)
- [ADR-0005: OS-Level Baseline Scope Boundary](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/0005-os-baseline-scope-boundary.md)
- [ADR-0006: Transactional SSH Access Hardening with Automated Rollback](file:///c:/Users/main/Documents/Projects/ubuntu-bootstrap/docs/adr/0006-transactional-ssh-access-hardening.md)
