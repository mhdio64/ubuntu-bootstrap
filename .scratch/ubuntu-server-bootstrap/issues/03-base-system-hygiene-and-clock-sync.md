# 03: Base System Hygiene, UTC Clock Sync & Core Utilities

**What to build:** An operational role executed as the automation user that locks the target host's timezone to UTC, ensures continuous sub-second time synchronization via systemd-timesyncd, and provisions essential system diagnostic and troubleshooting utilities.

**Blocked by:** 02: Bootstrap Phase & Automation User Provisioning

**Status:** resolved

- [x] System timezone is explicitly configured to UTC across system clocks and environment profiles.
- [x] Native systemd-timesyncd service is active, enabled, and synchronizing with reliable upstream NTP pools.
- [x] Essential administrative diagnostic utilities (process inspection, networking, JSON parsing, disk and IO analysis) are installed.
- [x] Tasks execute idempotently with zero changes reported on subsequent runs.
