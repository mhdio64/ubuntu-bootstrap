---
status: accepted
---
# Debian-Family Support and Distro Seams

Extends ADR-0001, ADR-0004, ADR-0005, and ADR-0008.

Production environments frequently operate Debian stable (Debian 11 Bullseye / Debian 12 Bookworm) alongside Ubuntu LTS (22.04 / 24.04). Rather than maintaining parallel repositories or forking playbooks, we decided to generalize the framework to support the broader Debian family (`ansible_os_family == 'Debian'`).

The implementation enforces:
1. **Hierarchical Inventory Architecture**: Introduction of `[debian_family_servers:children]` as the parent operational group containing `[ubuntu_servers]` and `[debian_servers]` child groups. This provides unified execution targets while preserving backward compatibility for existing inventories.
2. **Encapsulated Distro Seams**: Distribution divergences (Docker repository paths `linux/debian` vs `linux/ubuntu`, NTP pools `debian.pool.ntp.org` vs `ubuntu.pool.ntp.org`) are encapsulated within each role's `defaults/main.yml` using conditional Jinja expressions, preserving composable, self-contained roles without adding multi-file `vars/` loading overhead.
3. **Zero-Dependency Minimal Debian Bootstrap**: Vanilla Debian cloud and bare-metal installations frequently omit `sudo` and Python 3. The bootstrap phase employs pre-flight `raw` commands to ensure `python3` and `sudo` exist before invoking standard Ansible modules with `become`.
4. **Autonomous Maintenance Adaptation**: The unattended-upgrades template in `roles/updates` dynamically branches on `ansible_distribution`, configuring `Debian-Security` origins for Debian while preserving ESM origins for Ubuntu.
5. **Fail2ban Systemd Journal Integration**: Explicit inclusion of `python3-systemd` in `roles/firewall` dependencies, ensuring Fail2ban operates seamlessly with `backend = systemd` on minimal Debian systems.
6. **Pre-flight Invariant Assertions**: Playbook execution in `site.yml` and `verify.yml` strictly asserts that the target OS is either Ubuntu (22.04 / 24.04) or Debian (11 / 12), failing fast on unsupported environments.
