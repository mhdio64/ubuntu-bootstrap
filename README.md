<p align="center">
  <b>English</b> • <a href="README.fa.md">فارسی</a>
</p>

# Debian & Ubuntu Server Bootstrap & Hardening with Ansible
## Production-Ready Baseline for Debian (11 / 12) & Ubuntu LTS (22.04 / 24.04)

An automated, idempotent, and security-focused Ansible framework designed to transform freshly provisioned **Debian (11 Bullseye / 12 Bookworm)** and **Ubuntu LTS (22.04 / 24.04)** servers into standardized, hardened production environments.

The project achieves a Lynis security **Hardening Index >= 80** (87+ verified on Debian 12 and Ubuntu) and incorporates an automated **Anti-Lockout Mechanism** with rollback validation to ensure administrative access is never severed during hardening.

---

## 🎯 Lifecycle Overview

Server management is structured into **three distinct, sequential phases**:

```text
[Fresh / Unconfigured Server]
         │
         ▼
[Phase 1: bootstrap.yml] ──► Root/non-root access ──► Zero-dependency preflight + User + SSH key + Sudo + Access Handshake
         │
         ▼
[Phase 2: site.yml]      ──► SSH key-only access  ──► Dual-Port Ingress, SSH hardening, Fail2ban, kernel sysctl & auto-updates
         │
         ▼
[Phase 3: verify.yml]    ──► Domain Audit Adapters ──► Granular subsystem verification + Lynis compliance audit (score >= 80)
```

---

## 🛠️ Prerequisites (Control Node)

Run these commands on your management workstation (Linux, macOS, or Windows WSL):

1. **Clone the repository and install Ansible tooling:**
   ```bash
   git clone https://github.com/mhdio64/ubuntu-debian-bootstrap.git
   cd ubuntu-debian-bootstrap

   sudo apt update
   sudo apt install -y python3 python3-pip python3-passlib ansible sshpass
   ```
   *(Note: The `sshpass` package is required only for initial password-based authentication during Phase 1. `python3-passlib` is used by Ansible to securely hash passwords for emergency console access).*

2. **Configure SSH Key Strategy (Choose one of two methods):**
   * **Method 1 (Dedicated Project Key):** Generate a distinct keypair inside `files/ssh_keys/`:
     ```bash
     mkdir -p files/ssh_keys
     ssh-keygen -t ed25519 -f files/ssh_keys/ansible_admin -C "ansible-admin@bootstrap" -N ""
     chmod 600 files/ssh_keys/ansible_admin
     ```
     *(The public key `files/ssh_keys/ansible_admin.pub` is deployed to managed targets, while the private key remains secure on your control node).*
   * **Method 2 (Use Your Existing System Key - Simpler & Recommended for Individual Use):** If you prefer connecting with your existing local SSH key (`~/.ssh/id_ed25519`):
     - In `inventories/production/group_vars/all/all.yml`, point the automation public key to your personal key:
       ```yaml
       automation_user_ssh_public_key_file: ~/.ssh/id_ed25519.pub
       ```
     - In `ansible.cfg`, specify your private key:
       ```ini
       private_key_file = ~/.ssh/id_ed25519
       ```

---

## 🚀 Quick Start Guide (3 Steps)

### Step 0: Configure Target Host Inventory

Edit the production inventory file (`inventories/production/hosts.ini`) with your server IP address:

```ini
[all]
prod-node-01 ansible_host=203.0.113.10 ansible_port=22
deb-node-01  ansible_host=203.0.113.11 ansible_port=22

[debian_family_servers:children]
ubuntu_servers
debian_servers

[ubuntu_servers]
prod-node-01

[debian_servers]
deb-node-01
```

---

### Step 1: Initial Server Bootstrapping (`bootstrap.yml`)

Execute this playbook **only once** for each new server. This step provisions the dedicated `ansible-admin` automation user and deploys your administrative SSH key. Select the command that matches your server's initial provisioning state:

#### Scenario 1: Initial Access with `root` User and Password
If your hosting provider delivered the server with a root password:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u root -k
```
- `-k`: Prompts for the root user's SSH password.

#### Scenario 2: Initial Access with Non-Root User (e.g. `ubuntu`, `debian`, or `dev`) and Sudo Password
If your hosting provider provisioned a non-root user that escalates via `sudo`:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u debian -k -K
```
- `-k`: Prompts for the SSH password of the user.
- `-K`: Prompts for the `sudo` password to allow privilege escalation during user provisioning.

#### Scenario 3: Cloud VPS with `root` User and System SSH Key (No Password)
If you provisioned a cloud VPS (e.g. Hetzner, DigitalOcean, ArvanCloud, etc.) with your personal SSH public key injected into the root account:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u root --private-key ~/.ssh/id_ed25519
```

#### Scenario 4: Cloud VPS with Non-Root User (e.g. `ubuntu` or `debian`) and System SSH Key (No Password)
If your cloud VPS defaults to a non-root user (e.g. `ubuntu` or `debian` on AWS/DigitalOcean/GCP) with key-based authentication:
```bash
ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u debian --private-key ~/.ssh/id_ed25519
```

*(In key-based scenarios, Ansible logs in using your personal key, provisions `ansible-admin`, and installs the configured automation public key into `~/.ssh/authorized_keys`).*

**What this step configures:**
- **Zero-Dependency Minimal OS Pre-flight:** Installs `python3`, `python3-apt`, and `sudo` on vanilla bare-metal or cloud instances (Debian/Ubuntu) using raw commands with `become: false`.
- **User Provisioning:** Provisions the dedicated, non-root `ansible-admin` user and installs the controller public key into `~/.ssh/authorized_keys`.
- **Privilege Hardening:** Configures passwordless `sudo` privileges (`NOPASSWD:ALL`) validated with visudo.
- **Access Handshake Probe ([ADR-0013](docs/adr/0013-deep-bootstrap-handshake-and-dual-port-ingress.md)):** Immediately tests SSH key authentication and passwordless sudo escalation (`sudo -n whoami == root`) from localhost before completing, guaranteeing host readiness.

---

### Step 2: Full System Hardening (`site.yml`)

From this point forward, **no passwords are used**. Ansible connects directly using the `ansible-admin` SSH key:

```bash
ansible-playbook -i inventories/production/hosts.ini site.yml
```

**What this step configures:**
- **System Hygiene & Host Environment (`roles/system`):** Configures UTC timezone, time synchronization via `systemd-timesyncd` (using dynamic distro-specific NTP pools: `debian.pool.ntp.org` vs `ubuntu.pool.ntp.org`), essential diagnostic tools, and log retention enforcement in `journald.conf.d`.
- **Unified Perimeter Defense (`roles/firewall` - [ADR-0011](docs/adr/0011-native-nftables-and-fail2ban-perimeter-defense.md) & [ADR-0013](docs/adr/0013-deep-bootstrap-handshake-and-dual-port-ingress.md)):**
  - Native `nftables` packet filtering with a `Default Deny` inbound policy.
  - **Dual-Port Migration Ingress:** Dynamically detects active SSH connection sockets and permits both active and candidate ports in nftables and Fail2ban during port migrations, eliminating lockouts.
  - Container perimeter isolation within the forward chain to prevent Docker bypasses of host firewall policies.
  - Fail2ban intrusion defense integrated with `systemd-journald` using fast in-kernel `nftables-multiport` sets and automatic controller IP whitelisting.
- **Transactional Access Hardening (`roles/ssh` - [ADR-0006](docs/adr/0006-transactional-ssh-access-hardening.md)):**
  - High-level declarative intent (`ssh_access_policy`) abstracting over 25+ raw OpenSSH parameters.
  - Encapsulated modern cryptographic baseline (Ed25519, ChaCha20-Poly1305, AES-GCM, and post-quantum key exchange sntrup761).
  - Explicitly disables root login and password-based authentication.
  - Deploys legal advisory warning banner in `/etc/issue.net`.
  - **Anti-Lockout & Rollback:** Actively tests key-based connectivity before finalizing service reloads; rolls back atomically upon failure.
- **System Integrity Policy & Exploit Defense (`roles/security` - [ADR-0010](docs/adr/0010-system-integrity-and-exploit-defense-module.md) & [ADR-0013](docs/adr/0013-deep-bootstrap-handshake-and-dual-port-ingress.md)):**
  - Kernel sysctl hardening against buffer overflows, ASLR compromises, ptrace misuse, BPF JIT attacks, and SYN floods.
  - Dynamic container forwarding seam resolution: enables packet forwarding conditionally when Docker is active while enforcing drop policies by default.
  - Automated blacklisting of legacy and high-risk storage/bus drivers (`usb-storage`, `firewire`, `cramfs`, etc.).
  - Centralized PAM resource limits (`limits.d/99-resource-limits.conf`) and system-wide core dump disabling.
  - Filesystem integrity tooling (`debsums`, `apt-show-versions`) and PAM filesystem isolation (`libpam-tmpdir`).
  - Password hashing hygiene and `UMASK 027` enforcement in `/etc/login.defs`.
  - Inactive shell session termination via centralized `TMOUT` in `/etc/profile.d/timeout.sh`.
  - Restricts GRUB configuration permissions to `0600`.
  - Mandatory Access Control enforcement with AppArmor and security auditing with Auditd baseline rules, verified with post-flight assertions.
- **Autonomous Maintenance & Package Upgrades (`roles/updates` - [ADR-0008](docs/adr/0008-autonomous-maintenance-policy-module.md) & [ADR-0013](docs/adr/0013-deep-bootstrap-handshake-and-dual-port-ingress.md)):**
  - Unified declarative `maintenance_policy` governing baseline package upgrades (`apt dist-upgrade`), controlled reboots, and automated unattended security updates (`unattended-upgrades`).
  - Distro-aware security origins (`Debian-Security` for Debian 11/12 and ESM/security suites for Ubuntu).
  - Restricts automatic reboots outside operational hours and validates package database integrity with dry-run simulations.
- **Optional Container Runtime (`roles/docker` - when enabled via `docker_enabled: true`):**
  - Deploys Docker CE, containerd, and Compose plugin from official upstream repositories (dynamically resolving `linux/debian` vs `linux/ubuntu`).
  - Grants non-root execution permissions to the automation user.
  - Manages container routing parameters (`net.ipv4.ip_forward = 1`) in a high-priority file (`/etc/sysctl.d/999-docker-routing.conf`), ensuring self-contained tag execution (`--tags docker` or `--tags docker,firewall`).

> 💡 **Idempotency Guarantee:** You can run this command repeatedly; Ansible will finish with `changed=0` on an already-converged server.

---

### Step 3: Security Verification & Audit (`verify.yml`)

To verify that all security baselines and firewall configurations are active without modifying any system state, execute the non-mutating audit playbook:

```bash
ansible-playbook -i inventories/production/hosts.ini verify.yml
```

#### Granular Subsystem Auditing (Tags)
`verify.yml` is structured into **Domain Verification Adapters** ([ADR-0013](docs/adr/0013-deep-bootstrap-handshake-and-dual-port-ingress.md)) located in `tasks/audit/`, allowing targeted verification of individual subsystems matching `site.yml` tags:

```bash
# Verify only perimeter defense (nftables & Fail2ban):
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags firewall

# Verify only access control & SSH daemon hardening:
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags ssh

# Verify only kernel exploit mitigations, PAM limits & AppArmor/Auditd:
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags security

# Verify only host baseline (timezone, NTP & journald):
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags system

# Verify only autonomous maintenance (unattended-upgrades):
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags updates

# Run standalone Lynis security audit:
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags lynis
```

**Verification assertions:**
1. System timezone is set to UTC and `systemd-timesyncd` is active.
2. System logging service `systemd-journald` is running with active storage limits.
3. Process limits and open file descriptors are enforced in `limits.d`.
4. Shell session inactivity timeout (`TMOUT`) is present in profile scripts.
5. AppArmor mandatory access control is loaded and enforcing.
6. Auditd service is running with hardening rules loaded into the kernel.
7. `nftables` firewall is active with a default `drop` policy on incoming traffic.
8. Legacy UFW firewall is disabled, masked, and purged.
9. Fail2ban protection is active on the SSH service jail.
10. Automatic security update services are enabled.
11. Kernel SYN-flood protection is enabled in sysctl.
12. Kernel dmesg restriction is enabled.
13. Passwordless sudo operation is functional for `ansible-admin`.
14. SSH daemon enforces password authentication disabled (`sshd -T`).
15. SSH daemon enforces direct root login disabled (`sshd -T`).
16. **Lynis audit:** System hardening compliance meets the threshold **Hardening Index >= 80** (87+ verified).

---

### 🔑 Manual SSH Access After Hardening

Following `site.yml` execution, password authentication and direct root login are completely disabled. To connect directly via SSH:

* **If using the repository key:**
  ```bash
  ssh -i files/ssh_keys/ansible_admin ansible-admin@<SERVER_IP>
  ```
* **If using your local system key:**
  ```bash
  ssh -i ~/.ssh/id_ed25519 ansible-admin@<SERVER_IP>
  ```
*(Once connected, execute `sudo -i` without a password to escalate to root).*

---

## 🛡️ Standalone Lynis Compliance Audit

The Lynis audit tool is integrated as a **Compliance Audit Adapter** within `verify.yml`, keeping operational roles in `roles/` strictly focused on state convergence. To run a dedicated deep security scan with Lynis:

```bash
ansible-playbook -i inventories/production/hosts.ini verify.yml --tags lynis
```

Terminal output displays the audit score and compliance status:
```text
==========================================================
LYNIS SECURITY AUDIT REPORT SUMMARY
==========================================================
Hardening Index: 80 (Required Target: >= 80)
Total Warnings Count: 0
Total Suggestions Count: 0
Report File: /var/log/lynis-report.dat
Log File: /var/log/lynis.log
==========================================================
PASSED: Lynis Hardening Index 80 meets or exceeds the baseline threshold of 80.
```

---

## ⚙️ Configuration & Customization

Environment-specific configurations are declared in `inventories/<env>/group_vars/all/all.yml`:

### 1. Ingress Firewall Ports:
To open additional ports (e.g. HTTP/HTTPS), extend the `perimeter_ingress_rules` list:

```yaml
perimeter_ingress_rules:
  - port: 22
    proto: tcp
    comment: "SSH daemon"
    protect: brute_force

  - port: 80
    proto: tcp
    comment: "Web Server HTTP"

  - port: 443
    proto: tcp
    comment: "Web Server HTTPS"
```

### 2. Maintenance Policy:
```yaml
maintenance_policy:
  mode: security_only       # Options: security_only | all_updates | disabled
  reboot_enabled: false     # Allow automatic reboots if required by kernel updates
  reboot_time: "03:30"      # Scheduled reboot time when enabled
```

### 3. Optional Docker & Docker Compose Runtime:
By default, Docker is disabled (`docker_enabled: false`) to preserve OS baseline independence ([ADR-0005](docs/adr/0005-os-baseline-scope-boundary.md)).
To install Docker CE and tooling:

**Command-line override:**
```bash
ansible-playbook -i inventories/production/hosts.ini site.yml -e docker_enabled=true
```

**Persistent configuration (in `inventories/<env>/group_vars/all/all.yml`):**
```yaml
# Enable optional Docker module (ADR-0009)
docker_enabled: true

# Users added to the docker system group:
docker_users:
  - ansible-admin

# Daemon logging and service stability policies:
docker_log_max_size: "50m"
docker_log_max_file: "3"
docker_live_restore: true
```

### 4. Fail2ban IP Whitelisting (Anti-Lockout Protection):
The framework automatically detects and whitelists the connecting Ansible control node IP in Fail2ban (`ignoreip`) so that automated verification audits and transient connection tests never result in a management lockout. You can also declare additional static trusted IPs or CIDR subnets:

```yaml
# Trusted IPs/subnets that Fail2ban will never ban:
perimeter_ignore_ips:
  - "198.51.100.25"
  - "10.8.0.0/24"
```

### 5. System Integrity Policy:
System defenses are configured through a declarative contract:
```yaml
system_integrity_policy:
  profile: hardened           # Options: hardened | strict_cloud | minimal
  exploit_mitigations: true   # Core dump blocking, dmesg restriction, ASLR, ptrace, and BPF
  filesystem_protection: true # System mount protections and unsafe protocol driver blacklisting
  mandatory_access_control: apparmor # AppArmor enforcement
  audit_compliance: baseline  # Auditd baseline rule enforcement
```

#### 🔒 Container Perimeter Isolation:
By default, Docker routes exposed container ports (e.g. `-p 8080:80`) into the `FORWARD` chain, bypassing standard host firewall rules. This project resolves that issue natively by configuring the **`forward`** chain in `/etc/nftables.conf` ([ADR-0009](docs/adr/0009-optional-docker-runtime-and-ufw-isolation.md) & [ADR-0011](docs/adr/0011-native-nftables-and-fail2ban-perimeter-defense.md)):
- Container ports are shielded from unsolicited external internet ingress.
- Containers retain outbound internet access and internal inter-container communication.
- Local host processes (such as a host-level Nginx reverse proxy) can communicate with container ports directly.

### 6. Emergency Out-of-Band Cloud Console Access (Ansible Vault):
After system hardening, remote SSH password authentication is disabled. However, if network access is lost, cloud providers (e.g., ArvanCloud, Hetzner, DigitalOcean) provide an Out-of-Band Web VNC or Serial Console. Because web consoles cannot use SSH keys, logging in requires account credentials.

You can securely define emergency passwords for `root` and `ansible-admin` using **Ansible Vault**. Ansible automatically generates cryptographically salted SHA-512 hashes at deploy time, and tasks run with `no_log: true` so passwords never appear in logs or git history.

#### Setting Up Vault Passwords:
1. Create an encrypted vault file in the inventory group variables:
   ```bash
   ansible-vault create inventories/production/group_vars/all/vault.yml
   ```
2. Enter a master vault password, then define your desired emergency passwords:
   ```yaml
   emergency_root_password: "SuperSecretRootPassword123!"
   emergency_admin_password: "SuperSecretAdminPassword123!"
   ```
3. To view or modify the vault later:
   ```bash
   ansible-vault edit inventories/production/group_vars/all/vault.yml
   ```
4. Run any playbook passing `--ask-vault-pass`:
   ```bash
   ansible-playbook -i inventories/production/hosts.ini site.yml --ask-vault-pass
   ```
   *(Or for initial bootstrapping: `ansible-playbook -i inventories/production/hosts.ini bootstrap.yml -u root -k --ask-vault-pass`)*

> 💡 **Tip:** To avoid typing the vault password on every execution, save it to `~/.ansible_vault_pass` (`chmod 600 ~/.ansible_vault_pass`) and uncomment `# vault_password_file = ~/.ansible_vault_pass` in `ansible.cfg`.
> If no `vault.yml` is created, emergency passwords default to empty strings and are safely skipped.

---

## 📁 Repository Structure

```text
.
├── ansible.cfg                          # Optimized Ansible configuration (ControlMaster, timeouts)
├── bootstrap.yml                        # Phase 1: Automation user creation & SSH key injection
├── site.yml                             # Phase 2: Main hardening and operational configuration
├── verify.yml                           # Phase 3: Non-mutating security compliance audit playbook
├── tasks/audit/                         # Domain Verification Adapters (system, perimeter, access, integrity, etc.)
├── inventories/
│   ├── test/                            # Test environment inventory & group variables
│   └── production/                      # Production environment inventory & group variables
├── files/ssh_keys/                      # Dedicated administrative SSH key pairs
├── docs/adr/                            # Architecture Decision Records (ADR 0001 through 0013)
├── GLOSSARY.md                          # Domain terminology definitions
└── roles/
    ├── bootstrap/                       # Initial user creation, sudo setup, and access handshake
    ├── system/                          # Base hygiene, NTP time synchronization, essential diagnostic tools
    ├── ssh/                             # Transactional SSH hardening and legal warning banner
    ├── firewall/                        # Unified perimeter defense (nftables + Fail2ban + dual-port migration)
    ├── security/                        # System integrity & exploit defense (Sysctl + PAM + AppArmor + Auditd)
    ├── updates/                         # Autonomous maintenance & synchronous baseline upgrades
    └── docker/                          # Optional Docker CE & Compose plugin installation
```

---

## 📚 Architecture Decision Records (ADRs)

All architectural decisions in this repository are documented with their rationale and trade-offs:
- [ADR-0001: Separation of Bootstrap Phase from Operations Phase](docs/adr/0001-two-phase-bootstrap-and-operations-separation.md)
- [ADR-0002: UFW and Fail2ban for Perimeter Defense (Superseded by ADR-0011)](docs/adr/0002-ufw-and-fail2ban-for-network-perimeter-security.md)
- [ADR-0003: Pragmatic Hardening over Strict CIS Benchmarks](docs/adr/0003-pragmatic-hardening-over-strict-cis.md)
- [ADR-0004: Modular Ansible Role Architecture](docs/adr/0004-modular-role-architecture.md)
- [ADR-0005: OS Baseline Scope Boundary](docs/adr/0005-os-baseline-scope-boundary.md)
- [ADR-0006: Transactional SSH Access Hardening with Rollback](docs/adr/0006-transactional-ssh-access-hardening.md)
- [ADR-0007: Unified Perimeter Defense Architecture (Superseded by ADR-0011)](docs/adr/0007-unified-perimeter-defense-module.md)
- [ADR-0008: Autonomous Maintenance Policy Module](docs/adr/0008-autonomous-maintenance-policy-module.md)
- [ADR-0009: Optional Container Runtime and Perimeter Isolation](docs/adr/0009-optional-docker-runtime-and-ufw-isolation.md)
- [ADR-0010: System Integrity and Exploit Defense Architecture](docs/adr/0010-system-integrity-and-exploit-defense-module.md)
- [ADR-0011: Native nftables and Fail2ban Perimeter Defense](docs/adr/0011-native-nftables-and-fail2ban-perimeter-defense.md)
- [ADR-0012: Debian-Family Support and Distro Seams](docs/adr/0012-debian-family-support-and-distro-seams.md)
- [ADR-0013: Deep Architecture Harmonization: Dual-Port Ingress, Access Handshake & Domain Verification Adapters](docs/adr/0013-deep-bootstrap-handshake-and-dual-port-ingress.md)
