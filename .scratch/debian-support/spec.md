# Debian-Family Server Baseline & Hardening Specification

## Overview & Goal
Extend the existing Ubuntu-focused Ansible bootstrap and hardening framework to natively support the broader Debian family (`ansible_os_family == 'Debian'`), explicitly targeting **Debian 12 (Bookworm)** as primary stable and **Debian 11 (Bullseye)** as oldstable, alongside **Ubuntu 22.04 LTS (Jammy)** and **Ubuntu 24.04 LTS (Noble)**.

The framework must maintain:
- 100% backward compatibility for existing inventories, playbooks, and variable contracts.
- Zero-dependency minimal bootstrapping on fresh bare-metal or cloud Debian instances (which lack `sudo` and Python 3 out of the box).
- Self-contained distro seam resolution within role defaults, eliminating multi-file `vars/` clutter.
- Idempotent execution and strict security compliance validated by `verify.yml` and Lynis.

## Architectural Changes & Seams

### 1. Hierarchical Inventory Architecture
In `inventories/*/hosts.ini`:
```ini
[debian_family_servers:children]
ubuntu_servers
debian_servers

[ubuntu_servers]
# ubuntu nodes

[debian_servers]
# debian nodes
```
All playbooks continue to target `all` or `debian_family_servers`, preserving `[ubuntu_servers]` for existing tooling.

### 2. Zero-Dependency Bootstrap Phase (`bootstrap.yml`)
- Executes initial `raw` checks and installations to ensure `python3` and `sudo` are present prior to invoking standard Ansible modules.
- Creates `ansible-admin` user, deploys SSH public key, and configures `/etc/sudoers.d/99-ansible-admin` with passwordless sudo.

### 3. Roles Adaptations (Distro Seams)
- **`roles/updates`**:
  - Dynamically branches `50unattended-upgrades.j2` based on `ansible_distribution`.
  - For Debian: configures official security suites (`origin=Debian,codename=${distro_codename}-security,label=Debian-Security` and `${distro_id}:${distro_codename}-security`).
  - For Ubuntu: maintains `${distro_id}:${distro_codename}-security` and ESM origin definitions.
- **`roles/firewall`**:
  - Adds `python3-systemd` to apt package installation, ensuring Fail2ban operates reliably with `backend = systemd` across Debian and Ubuntu.
- **`roles/system`**:
  - Dynamically resolves default fallback NTP pools (`debian.pool.ntp.org` for Debian, `ubuntu.pool.ntp.org` for Ubuntu).
- **`roles/docker`**:
  - Dynamically resolves Docker CE upstream apt repository URL (`linux/debian` for Debian, `linux/ubuntu` for Ubuntu).
- **`roles/ssh` & `roles/security`**:
  - Verified compatible with Debian 11/12 (OpenSSH drop-ins, AppArmor, Auditd, PAM resource limits, kernel sysctls).

### 4. Orchestration & Verification Invariants (`site.yml` & `verify.yml`)
- Pre-flight assert task validating that `ansible_os_family == 'Debian'` and distribution/version is within supported matrix:
  - Ubuntu 22.04 / 24.04
  - Debian 11 / 12
- Non-mutating verification in `verify.yml` passing all baseline checks on Debian 12.

## Success & Acceptance Criteria
- Live bootstrap against Debian 12 host (`deb-test-01` at `37.32.27.120`) completes successfully.
- Full `site.yml` run executes idempotently and applies all hardening modules.
- Verification playbook `verify.yml` passes 100% of security baseline assertions.
