# 07: Live Debian 12 Host Validation & Documentation

**What to build:** Execute end-to-end bootstrap, hardening (`site.yml`), and verification (`verify.yml`) against the live Debian 12 target (`37.32.27.120`). Update `README.md` and `README.fa.md` with Debian usage, inventory setup, and examples.

**Blocked by:** 06

**Status:** resolved

- [x] `ansible-playbook -i inventories/test/hosts.ini bootstrap.yml -u root` succeeds.
- [x] `ansible-playbook -i inventories/test/hosts.ini site.yml` runs cleanly and idempotently with `ansible-admin`.
- [x] `ansible-playbook -i inventories/test/hosts.ini verify.yml` passes all baseline security audits.
- [x] `README.md` and `README.fa.md` reflect Debian-Family support.
