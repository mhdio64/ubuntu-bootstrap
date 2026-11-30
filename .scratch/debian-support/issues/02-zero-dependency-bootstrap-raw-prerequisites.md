# 02: Zero-Dependency Bootstrap & Raw Prerequisites

**What to build:** Update `bootstrap.yml` and `roles/bootstrap` to ensure that fresh Debian hosts (which often lack `python3` and `sudo`) can be bootstrapped without failure using pre-flight `raw` commands.

**Blocked by:** 01

**Status:** resolved

- [x] `bootstrap.yml` runs a preliminary raw task to install `python3` and `sudo` if missing on Debian/Ubuntu hosts before invoking standard modules.
- [x] `roles/bootstrap` creates `ansible-admin` and sets up passwordless sudo with visudo validation.
