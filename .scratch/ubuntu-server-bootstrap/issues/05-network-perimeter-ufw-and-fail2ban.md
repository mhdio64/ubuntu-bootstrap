# 05: Network Perimeter Defense: UFW & Fail2ban Intrusion Prevention

**What to build:** Configure a resilient host-level packet filter with a default-deny ingress policy and an automated brute-force defense system that progressively bans malicious IP addresses attempting unauthorized SSH access.

**Blocked by:** 04: SSH Hardening & Anti-Lockout Safety Verification

**Status:** resolved

- [x] Host packet filter enforces a default-deny policy for incoming traffic and default-allow for outgoing traffic.
- [x] SSH service port is explicitly permitted in the firewall before the filter is activated to prevent disconnection.
- [x] Additional permitted ingress ports can be declared dynamically via centralized variables.
- [x] Intrusion prevention daemon is configured to inspect systemd journal authentication logs, monitor the SSH port, and apply progressive ban times for repeat offenders.
