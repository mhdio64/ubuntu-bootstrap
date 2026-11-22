# 02: Bootstrap Phase & Automation User Provisioning

**What to build:** An initial one-time bootstrap workflow executed with raw or existing host credentials to provision the dedicated unprivileged automation user, deploy an authorized ed25519 SSH public key, grant passwordless sudo permissions, and verify that the automation user can immediately authenticate and run privileged tasks.

**Blocked by:** 01: Control-Node Scaffolding, Configuration & Target Connectivity

**Status:** resolved

- [x] A dedicated automation user is created with a non-colliding username, home directory, and standard administrative group membership.
- [x] An ed25519 SSH keypair is generated and the public key is deployed to the automation user's authorized_keys with strict file permissions.
- [x] A drop-in sudoers policy grants the automation user passwordless sudo access without requiring password prompts.
- [x] Direct key-based SSH authentication and privileged execution succeed when logging in as the newly provisioned automation user.
