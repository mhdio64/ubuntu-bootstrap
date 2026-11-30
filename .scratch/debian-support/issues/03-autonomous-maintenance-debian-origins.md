# 03: Autonomous Maintenance Debian Security Origins

**What to build:** Update `roles/updates/templates/50unattended-upgrades.j2` to conditionally branch origins based on `ansible_distribution`, allowing proper unattended security upgrades on Debian 11/12 without Ubuntu ESM references.

**Blocked by:** 02

**Status:** resolved

- [x] `roles/updates/templates/50unattended-upgrades.j2` includes official Debian security origin rules when `ansible_distribution == 'Debian'`.
- [x] Retains Ubuntu and ESM origin definitions when `ansible_distribution == 'Ubuntu'`.
- [x] Dry-run simulation `unattended-upgrade --dry-run` succeeds.
