# 09: Lynis Automated Security Audit & Hardening Index Optimization

**What to build:** Integrate Lynis security auditing into the Ansible repository under dedicated `never, audit` tags and within `verify.yml`, deploy a documented custom profile `/etc/lynis/custom.prf` for cloud/VPS environments, extract the baseline hardening index along with warnings and suggestions, and present safe hardening candidates to achieve a score of >= 80.

**Blocked by:** 08: End-to-End Orchestration, Verification Playbook & Idempotency Audit

**Status:** resolved

- [x] Create dedicated `roles/lynis` with `tags: [never, audit]` and cloud profile `/etc/lynis/custom.prf`.
- [x] Add Lynis execution and threshold assertion (`hardening_index >= 80`) to `verify.yml` with toggle variable.
- [x] Execute initial Lynis audit on test VPS and extract baseline score, warnings, and suggestions.
- [x] Present curated low-risk improvement recommendations with risk ratings to user for explicit approval.
- [x] Apply approved improvements across relevant roles, test idempotency, and verify Lynis score >= 80.
