# Status: ready-for-agent

## Problem Statement

When provisioning greenfield Ubuntu servers for production environments, initial hosts arrive in varied, unstandardized states (e.g. root credentials, inconsistent cloud-init configurations, open ports, missing firewall rules, and unhardened kernel defaults). Configuring these machines manually or via fragmented scripts is error-prone, violates security compliance standards, risks operational lockouts, and produces configuration drift that impairs reliability. Systems engineers require an automated, repeatable, and idempotent solution to elevate a raw Ubuntu LTS instance into a hardened, production-ready node without coupling application-level runtimes into the baseline operating system.

## Solution

A modular Ansible automation repository structured around a two-phase lifecycle:
1. An initial **Bootstrap Phase** that connects using raw or initial provider credentials, provisions an unprivileged **Automation User** (`ansible-admin`), deploys dedicated SSH public keys, grants passwordless sudo access, and prepares the host for configuration management.
2. An ongoing **Operations Phase** that runs exclusively as the automation user to enforce **Pragmatic Hardening**: restricting the **Cryptographic Baseline** in SSH, disabling password and root authentication behind an **Anti-Lockout Mechanism**, establishing a default-deny **UFW** perimeter with **Fail2ban** intrusion mitigation, tuning kernel parameters via sysctl, blacklisting vulnerable filesystem modules, enforcing **AppArmor**, configuring **auditd** logging, synchronizing system clocks to UTC via **systemd-timesyncd**, and managing unattended security updates.
3. An automated, non-mutating **Verification Playbook** (`verify.yml`) that audits all security policies and service states externally without altering configuration.

## User Stories

1. As an infrastructure engineer, I want to execute a dedicated bootstrap phase using initial server credentials, so that an unprivileged automation user is safely created without polluting the ongoing operational workflow.
2. As an infrastructure engineer, I want an SSH public key deployed automatically to the automation user, so that key-based authentication is established immediately upon initial provisioning.
3. As a systems administrator, I want the automation user to have passwordless sudo privileges, so that subsequent automated playbooks can execute administrative tasks non-interactively.
4. As a security engineer, I want all subsequent operational tasks to execute exclusively through the automation user, so that direct root access is eliminated from daily operations.
5. As a security engineer, I want password-based authentication over SSH to be completely disabled, so that brute-force credential stuffing attacks against system accounts are rendered ineffective.
6. As a security engineer, I want direct root SSH login to be disabled, so that privileged access requires an authenticated, auditable non-root account.
7. As a security auditor, I want SSH key exchange algorithms, ciphers, and MACs constrained to a strict modern cryptographic baseline, so that legacy and cryptographically compromised primitives are rejected.
8. As a systems operator, I want an automated anti-lockout verification to test active SSH connectivity before disabling fallback authentication methods, so that misconfiguration cannot permanently disconnect administrative access.
9. As a security engineer, I want the system firewall to enforce a default-deny ingress policy, so that unauthorized network services are unreachable by default.
10. As a network administrator, I want to configure permitted incoming firewall ports through a centralized variable list, so that service ports can be declared without modifying underlying firewall role tasks.
11. As a security engineer, I want an automated intrusion prevention service monitoring authentication failures via systemd journal logs, so that malicious IP addresses attempting brute-force attacks are banned dynamically.
12. As a systems operator, I want intrusion ban times to progressively increment for repeat offenders, so that persistent attackers face exponentially longer lockouts.
13. As a systems engineer, I want kernel network parameters tuned via sysctl to resist SYN flood attacks, IP spoofing, and packet redirect poisoning, so that the host network stack is resilient against common network-level exploits.
14. As a security engineer, I want obsolete and vulnerable filesystem kernel modules blacklisted, so that unprivileged users or malicious processes cannot mount untrusted or deprecated storage formats.
15. As a security compliance officer, I want AppArmor enabled and enforced across all active system profiles, so that process confinement limits blast radius during potential security breaches.
16. As a security auditor, I want critical system files and privilege escalation binaries monitored by an audit logging service, so that unauthorized modifications and sensitive events are recorded.
17. As an infrastructure operator, I want automated security updates applied systematically without requiring human intervention, so that operating system vulnerabilities are patched promptly.
18. As a site reliability engineer, I want automatic system reboots following security updates disabled by default, so that production services are never interrupted unexpectedly.
19. As a site reliability engineer, I want an optional scheduled maintenance window for security reboots, so that reboot policies can be enabled safely during designated low-traffic hours when desired.
20. As a DevOps engineer, I want all servers synchronized to UTC timezone, so that distributed logs and telemetry correlate seamlessly across environments.
21. As a systems administrator, I want accurate time synchronization maintained via a native, lightweight background service, so that timestamp accuracy is preserved with minimal resource footprint.
22. As an infrastructure engineer, I want common diagnostic utilities installed by default, so that troubleshooting network, storage, and process performance on managed servers is immediately supported.
23. As a test engineer, I want an automated verification playbook to audit all security policies and service states without modifying the target, so that compliance can be verified objectively and repeatedly.
24. As an automation engineer, I want the operational playbook to be strictly idempotent, so that running the configuration repeatedly produces zero changes when the system is in compliance.
25. As an infrastructure architect, I want application runtimes and container workloads kept outside the boundary of this baseline, so that the operating system bootstrap remains lightweight and universally reusable across diverse infrastructure roles.

## Implementation Decisions

### Architectural Structure
- Two distinct playbooks govern the lifecycle: one for the initial bootstrap phase, and one for the recurring operations phase.
- Functionality is decoupled into six independent, composable roles:
  - User and identity bootstrapping (automation user, authorized keys, sudoers).
  - Base system configuration (UTC timezone, systemd-timesyncd, hostname, diagnostic packages).
  - SSH service hardening (cryptographic baseline, disabling root and password auth, anti-lockout validation).
  - Perimeter firewall (UFW state, default-deny ingress, parameter-driven ingress port list).
  - OS-level security hardening (sysctl kernel tuning, kernel filesystem module blacklists, AppArmor enforcement, Fail2ban with systemd-journald backend, auditd rules).
  - System updates (unattended-upgrades with disabled automatic reboot and configurable maintenance window).

### Interface & Variable Contracts
- All roles declare exhaustive, safe default variables in role-level defaults.
- The automation username defaults to `ansible-admin` and is overridable via inventory variables.
- Public key material is referenced via variable with a default repository file path.
- The SSH port is fully parameterized with a default value of 22.
- Firewall allowed ports and protocols are exposed as a declarative list of objects.
- Automatic reboot upon security patching defaults to disabled, with an optional time specification string.
- Control-node configuration defines default inventory locations, enables SSH pipelining, activates ControlMaster connection multiplexing, and standardizes privilege escalation to sudo.
- Multi-environment inventory separation isolates testing and production target definitions with environment-specific group variables.

## Testing Decisions

### Test Seam Definition
- **The Highest Seam: External Remote Host State & Network Contract Seam**. Tests evaluate the observable behavior of the target host from the outside over the network boundary rather than asserting on internal file paths or task implementation details.
- A good infrastructure test verifies external contracts:
  - Can an SSH connection using passwords be rejected?
  - Can root authenticate over SSH? (Must fail).
  - Can the automation user authenticate using its cryptographic key and execute administrative actions without a password prompt? (Must succeed).
  - Are unauthorized incoming network ports dropped by the packet filter?
  - Are expected security subsystems (AppArmor, UFW, Fail2ban, systemd-timesyncd, auditd) reported as active and operational by the init system?
  - Is the system clock strictly reporting UTC?

### Verification & Idempotency
- An automated verification playbook executes non-mutating assertions against the target host to validate all security invariants.
- Idempotency is verified by executing the complete operational playbook twice in succession against the target node and asserting that the second run yields zero changed tasks.
- Static analysis and syntax verification run on the local control node using standard linting and syntax checking tools prior to remote deployment.

## Out of Scope

- Application-layer runtimes (Docker, containerd, Podman, Kubernetes).
- Application and database servers (Nginx, Apache, PostgreSQL, Redis).
- Multi-user identity directories or LDAP/Active Directory integration.
- Public cloud provider IAM roles or instance metadata credential helpers.
- Centralized log forwarding agents (Elastic Agent, Fluentbit, Splunk).
- Desktop GUI environments or display managers.

## Further Notes

- Target operating systems are strictly Ubuntu 22.04 LTS (Jammy) and Ubuntu 24.04 LTS (Noble) on x86_64 architecture.
- All domain terminology conforms to `GLOSSARY.md`.
- Architectural choices are backed by ADRs 0001 through 0005 in `docs/adr/`.
