---
status: superseded by ADR-0011
---
# UFW and Fail2ban for Network Perimeter Security

Production nodes require host-level packet filtering and intrusion prevention without introducing fragile external dependencies or complex rule compilers. We decided to use Ubuntu's native UFW with a default-deny ingress policy and Fail2ban integrated with systemd-journald for automated SSH brute-force mitigation, rejecting direct nftables scripts and CrowdSec. This maximizes portability across standard Ubuntu LTS releases, leverages first-class Ansible modules, and avoids reliance on external cloud coordination services.
