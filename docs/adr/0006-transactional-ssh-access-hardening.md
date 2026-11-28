# Transactional SSH Access Hardening with Automated Rollback

Hardening remote SSH configurations carries catastrophic failure severity: an erroneous cipher, port mismatch, or syntax mistake causes irrecoverable administrative lockout. Furthermore, exposing over 25 raw OpenSSH parameters (cipher lists, KEX algorithms, MACs, keepalive intervals, and string-boolean flags) across inventory variables created a shallow configuration surface that burdened operators with low-level OpenSSH syntax details.

We decided to structure the SSH access module as a deep module featuring a self-healing atomic transaction and a unified declarative contract:
1. Declarative Posture Interface: Callers declare intent through a compact `ssh_access_policy` contract (`port`, `profile: hardened`, `permit_root_login`, `password_authentication`, `banner`), dramatically reducing cognitive load and inventory boilerplate.
2. Encapsulated Cryptographic Baseline: Modern ciphers (Ed25519, ChaCha20-Poly1305, AES-GCM), key exchanges (Curve25519, Post-Quantum sntrup761), and MAC suites are encapsulated internally behind the seam, ensuring cryptographic updates happen in one place (locality) without inventory modifications.
3. Transactional Execution Engine: Native Ansible `block/rescue` patterns backup current working configurations, deploy candidate files, run syntax validation (`sshd -t`), verify socket responsiveness and authentication probes against the live socket, and automatically revert to the backup configuration on probe failure.
4. Backward Compatibility: Fully supports legacy overrides (`ssh_port`, `ssh_permit_root_login`, `ssh_password_authentication`) and provides an extensible `custom_directives` escape hatch for exceptional configurations.
