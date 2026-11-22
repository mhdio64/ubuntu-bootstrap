# 07: Automated Maintenance: Unattended Security Upgrades & Reboot Controls

**What to build:** Configure automated security patching for system packages with safeguards against uncoordinated production reboots, providing an optional maintenance window definition when automated reboots are explicitly enabled.

**Blocked by:** 03: Base System Hygiene, UTC Clock Sync & Core Utilities

**Status:** resolved

- [x] Unattended security upgrades are configured to automatically download, install, and clean security-related package updates.
- [x] Automatic reboots following updates default to disabled to protect production application availability.
- [x] When automatic reboot is explicitly enabled via variables, reboots are constrained to a configurable maintenance window.
- [x] Obsolete dependencies and unused kernel packages are removed automatically to conserve disk capacity.
