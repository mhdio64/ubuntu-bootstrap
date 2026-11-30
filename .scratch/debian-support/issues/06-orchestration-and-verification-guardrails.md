# 06: Orchestration Pre-flight Guardrails & Verification Assertions

**What to build:** Add pre-flight assertions in `site.yml` and `verify.yml` to assert supported operating systems: `ansible_os_family == 'Debian'` and distribution/version in `Ubuntu (22.04, 24.04)` or `Debian (11, 12)`.

**Blocked by:** 03, 04, 05

**Status:** resolved

- [x] `site.yml` validates OS family and supported distribution versions before executing roles.
- [x] `verify.yml` asserts OS compliance and verifies security invariants across Debian targets.
