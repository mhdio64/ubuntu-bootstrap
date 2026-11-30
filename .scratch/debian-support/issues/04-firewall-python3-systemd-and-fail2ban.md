# 04: Unified Perimeter Defense Fail2ban Journal Binding

**What to build:** Add `python3-systemd` to `roles/firewall/tasks/main.yml` package installation list to guarantee Fail2ban's `backend = systemd` operates without missing Python bindings on Debian minimal installations.

**Blocked by:** 02

**Status:** resolved

- [x] `roles/firewall/tasks/main.yml` installs `python3-systemd` alongside `nftables` and `fail2ban`.
- [x] Fail2ban starts and successfully monitors the `sshd` jail reading from journald.
