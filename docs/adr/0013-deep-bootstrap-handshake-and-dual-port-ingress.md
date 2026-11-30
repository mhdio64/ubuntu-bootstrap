# 0013. Deep Architecture Harmonization: Dual-Port Ingress, Access Handshake & Domain Verification Adapters

Date: 2026-11-30

## Status

Accepted

## Context

Following the multi-platform expansion to support Debian 11/12 alongside Ubuntu 22.04/24.04 (ADR-0012), an architecture review surfaced four key areas of friction:

1. **Temporal Coupling & Port Migration Deadlock**: `roles/firewall` executed prior to `roles/ssh`. If an operator migrated the SSH port (e.g. from 22 to 2222), firewall activation dropped port 22 immediately, causing post-flight responsiveness checks to timeout because the SSH daemon had not yet migrated to port 2222.
2. **Shallow Bootstrap Lifecyle**: `bootstrap.yml` contained raw shell scripts in the top-level playbook for installing `python3` and `sudo`, while `roles/bootstrap` completed blindly without verifying that the deployed automation user could authenticate via SSH and execute passwordless sudo commands.
3. **Monolithic Verification Script**: `verify.yml` was a flat, 342-line script containing 27 untaggable checks, preventing operators from verifying specific subsystems (e.g., `--tags firewall` or `--tags ssh`) and falling back to raw file greps.
4. **Split Maintenance & Lifecycle Semantics**: Immediate synchronous package upgrades and automated reboots lived in `roles/system`, conflicting with the scheduling contracts in `roles/updates` (`maintenance_policy`). Furthermore, PAM and package integrity tools (`libpam-tmpdir`, `debsums`) were scattered across `roles/system` instead of `roles/security`.

## Decision

We have deepened the architecture across four seams:

1. **Dual-Port Migration Ingress (`roles/firewall` ↔ `roles/ssh`)**:
   - `roles/firewall` dynamically discovers the active transport port (`_firewall_active_ssh_port`) via live `SSH_CONNECTION` facts and resolves `_firewall_target_ssh_port`.
   - When `active_port != target_port`, `roles/firewall` permits both ports in `/etc/nftables.conf` and monitors both in Fail2ban.
   - Post-flight in `roles/firewall` tests responsiveness on `_firewall_active_ssh_port`, eliminating the migration deadlock.
   - `roles/ssh` continues to migrate and validate the candidate target port via transactional key probes.

2. **Transactional Bootstrap Engine (`roles/bootstrap` & `bootstrap.yml`)**:
   - `bootstrap.yml` is reduced to a declarative 5-line playbook.
   - `roles/bootstrap` encapsulates raw pre-flight OS/Python/sudo provisioning with `become: false` for zero-dependency Debian/Ubuntu targets.
   - An **Access Handshake Probe** delegates to localhost, asserting that `ansible-admin` can immediately authenticate via SSH key and execute `sudo -n whoami == 'root'`.

3. **Domain Verification Adapters (`verify.yml` & `tasks/audit/`)**:
   - Decomposed `verify.yml` into cohesive domain task adapters:
     - `tasks/audit/audit_system.yml` (`tags: system`)
     - `tasks/audit/audit_integrity.yml` (`tags: security, integrity`)
     - `tasks/audit/audit_perimeter.yml` (`tags: firewall, perimeter`)
     - `tasks/audit/audit_access.yml` (`tags: ssh, access`)
     - `tasks/audit/audit_updates.yml` (`tags: updates, maintenance`)
     - `tasks/audit/audit_docker.yml` (`tags: docker, runtime`)
     - `tasks/audit/audit_lynis.yml` (`tags: lynis, compliance, audit`)
   - Tags now strictly align between `site.yml` and `verify.yml`, enabling selective subsystem verification.

4. **Consolidated Maintenance Policy & Security Baseline (`roles/updates` & `roles/security`)**:
   - Relocated synchronous package upgrades and reboot coordination into `roles/updates` under the unified `maintenance_policy` contract (`maintenance_policy.baseline_upgrade`, `auto_reboot`).
   - `roles/system` is now a pure, predictable host environment baseline (timezone, timesyncd, journald).
   - Moved security tools (`libpam-tmpdir`, `debsums`, `apt-show-versions`) from `roles/system` into `roles/security`.

## Consequences

- **Positive**: Zero risk of SSH lockout during port migration; immediate verification of bootstrap access before running operations; modular, fast, taggable auditing; single pane of glass for all package upgrade and reboot behaviors.
- **Negative**: Adds modular files in `tasks/audit/` that must be maintained in sync with security baseline assertions.
