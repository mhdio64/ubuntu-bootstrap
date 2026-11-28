---
status: accepted
---
# Native nftables and Fail2ban Perimeter Defense

Supersedes ADR-0002 and ADR-0007. Extends ADR-0009 and ADR-0010.

While ADR-0002 originally adopted UFW for initial simplicity, relying on UFW introduced wrapper overhead, required text-injection hacks into `/etc/ufw/after.rules` for Docker container isolation (ADR-0009), and diverged from modern Linux kernel packet filtering standards. Modern Ubuntu LTS releases (22.04 / 24.04) natively implement `nf_tables` as the core kernel subsystem.

We decided to completely remove UFW and transition the Unified Perimeter Defense module to native `nftables` combined with Fail2ban. The implementation enforces:
1. Native `nftables.service` managing a declarative, single-file `/etc/nftables.conf` template using the unified `inet` table for simultaneous IPv4 and IPv6 filtering without third-party persistence utilities.
2. Complete teardown, masking, and rule purging of legacy UFW instances to eliminate conflicting rulesets.
3. Fail2ban integration using high-performance kernel dynamic sets (`banaction = nftables-multiport`) and `systemd-journald`.
4. Native Container Perimeter Isolation directly within the nftables `forward` chain, allowing internal/egress container networking while protecting published container ports from unpermitted public ingress.
5. Strict backward compatibility for the declarative `perimeter_ingress_rules` interface and built-in anti-lockout pre-flight validation with syntax checking (`nft -c -f`) prior to atomic ruleset activation.
