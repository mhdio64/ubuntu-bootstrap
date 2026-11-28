# Modular Role Repository Architecture & State Enforcer Discipline

Monolithic playbooks or overly granular micro-tasks reduce maintainability, obscure dependency flow, and make isolated testing difficult. Furthermore, introducing non-state-enforcing auditing tools as pseudo-roles (such as a wrapper role around Lynis) violates the deletion test: deleting the role leaves zero unmanaged host state while introducing unnecessary abstraction layers and code duplication.

We decided to strictly discipline the repository architecture:
1. State-Enforcing Composable Roles: The `roles/` directory contains strictly idempotent, state-enforcing modules (`bootstrap`, `system`, `firewall`, `ssh`, `security`, `updates`, and optional `docker`), each encapsulating its own variables, tasks, and handlers with explicit defaults in `defaults/main.yml`.
2. Separation of Verification & Compliance: Security auditing and compliance scanning tools that do not enforce persistent system state (such as Lynis) are decommissioned from `roles/` and positioned as external compliance audit adapters directly within the Verification Playbook (`verify.yml --tags lynis`).
3. Clean Idempotency: Running `site.yml` performs pure state reconciliation without executing ad-hoc external auditing commands, preserving predictable runtimes and clean logging.
