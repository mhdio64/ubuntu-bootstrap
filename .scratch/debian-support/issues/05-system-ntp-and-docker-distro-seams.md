# 05: System NTP Fallback & Docker Distro Seams

**What to build:** In `roles/system/defaults/main.yml`, set the default timesyncd NTP fallback servers based on `ansible_distribution` (`debian.pool.ntp.org` vs `ubuntu.pool.ntp.org`). In `roles/docker/defaults/main.yml`, dynamically construct upstream Docker repository paths (`linux/debian` vs `linux/ubuntu`).

**Blocked by:** 02

**Status:** resolved

- [x] `roles/system/defaults/main.yml` dynamically provides distro-specific NTP pools.
- [x] `roles/docker/defaults/main.yml` dynamically sets Docker repository URL and GPG key path based on distribution.
