# 04: SSH Hardening & Anti-Lockout Safety Verification

**What to build:** Enforce modern cryptographic baseline algorithms on the SSH daemon, disable password authentication and direct root login, and wrap all configuration changes in an automated anti-lockout verification handler to ensure connectivity remains unbroken before legacy access methods are removed.

**Blocked by:** 02: Bootstrap Phase & Automation User Provisioning

**Status:** resolved

- [x] SSH daemon configuration restricts key exchange, ciphers, and MACs strictly to modern secure algorithms while rejecting legacy or weak primitives.
- [x] Direct root login and password-based authentication are disabled.
- [x] An automated anti-lockout validation validates that the automation user can still establish a fresh SSH connection prior to terminating fallback credentials or reloading the service.
- [x] Active and subsequent SSH sessions as the automation user succeed without interruption.
