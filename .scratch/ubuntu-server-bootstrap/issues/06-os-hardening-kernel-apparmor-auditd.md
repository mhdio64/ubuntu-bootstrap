# 06: OS Hardening: Kernel Sysctl, Module Blacklisting, AppArmor & Auditd

**What to build:** Implement a defense-in-depth operating system baseline by tuning kernel network/memory parameters, blocking vulnerable filesystem modules from loading, enforcing AppArmor profiles, and monitoring sensitive system paths and binaries via auditd.

**Blocked by:** 02: Bootstrap Phase & Automation User Provisioning

**Status:** resolved

- [x] Kernel sysctl parameters are hardened against SYN floods, IP spoofing, packet redirects, and unprivileged memory inspection.
- [x] Obsolete and vulnerable storage filesystem kernel modules are blacklisted from mounting or loading.
- [x] AppArmor service is enabled, active, and enforcing confinement policies across loaded profiles.
- [x] Audit daemon is configured with rules monitoring critical authentication files, sudoers configurations, and privilege escalation binaries.
