---
status: superseded by ADR-0011
---
# Unified Perimeter Defense Module Architecture

Exposing separate low-level configuration variables for UFW and Fail2ban forced callers to coordinate two distinct daemons, synchronize port lists, and manage internal coupling like banaction bindings across the interface seam, introducing lockout risks and configuration drift. We decided to deepen the network perimeter module into a Unified Perimeter Defense module. Callers express high-level ingress requirements and deterrence intent via a concise `perimeter_ingress_rules` contract. The module implementation absorbs UFW rule compilation, dynamic Fail2ban jail orchestration, banaction binding, and pre/post-reload anti-lockout verification. This eliminates cross-seam leakage, hides mechanical daemon interactions, and ensures callers cannot accidentally lock themselves out of the host when modifying network filtering rules.
