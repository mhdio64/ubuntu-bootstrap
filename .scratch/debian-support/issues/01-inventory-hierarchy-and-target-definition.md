# 01: Hierarchical Inventory Architecture & Target Definition

**What to build:** Refactor `inventories/production/hosts.ini` and `inventories/test/hosts.ini` to introduce the parent group `[debian_family_servers:children]` containing child groups `[ubuntu_servers]` and `[debian_servers]`. Register the live test server (`37.32.27.120`) under `[debian_servers]` in `inventories/test/hosts.ini`.

**Blocked by:** None

**Status:** resolved

- [x] `inventories/test/hosts.ini` defines `[debian_family_servers:children]` with `debian_servers` and `ubuntu_servers`.
- [x] `inventories/production/hosts.ini` defines matching parent/child hierarchy.
- [x] Test target `deb-test-01 ansible_host=37.32.27.120` configured under `[debian_servers]`.
