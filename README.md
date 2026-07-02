# Ansible VPS Hardening & Docker Provisioning

Production-grade Ansible automation that takes a fresh **Ubuntu 22.04 LTS** VPS from zero to a hardened, Docker-ready server in a single command. No application code — this project only prepares the host for deployment.

```bash
ansible-playbook site.yml -i inventory/hosts.yml
```

## Before & After

| Area | Before (fresh VPS) | After (this playbook) |
|------|-------------------|----------------------|
| SSH access | Root login enabled, password auth allowed | Key-only auth on custom port, root login disabled |
| Users | Root only | Non-root sudo user with your SSH key |
| Firewall | None | UFW enabled — deny incoming, allow SSH/HTTP/HTTPS |
| Brute-force protection | None | Fail2ban watching SSH on custom port |
| Updates | Manual | Automatic security patches, reboot at 3 AM if needed |
| Containers | Not installed | Docker Engine + Compose v2, non-root user in `docker` group |

## Project Structure

```
ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.yml              # Target server IPs/hostnames
├── group_vars/
│   ├── all.yml                # Shared variables
│   └── vault.yml.example      # Example encrypted secrets file
├── roles/
│   ├── common/                # Base packages, timezone, hostname
│   ├── users/                 # Non-root sudo user + SSH key
│   ├── ssh_hardening/         # SSH lockdown
│   ├── firewall/              # UFW rules
│   ├── fail2ban/              # Brute-force protection
│   ├── docker/                # Docker + Compose v2
│   └── unattended_upgrades/   # Automatic security patches
├── site.yml                   # Master playbook
├── verify.yml                 # Post-setup verification
└── README.md
```

## Prerequisites

**Local machine (control node):**

- Ansible **>= 2.12** (`pip install ansible` or your OS package manager)
- Python 3
- SSH key pair (`ssh-keygen -t ed25519` recommended)
- Network access to the target VPS on port 22 (first run only)

**Target server:**

- Fresh **Ubuntu 22.04 LTS** image (Oracle Cloud, Hetzner, DigitalOcean, etc.)
- Root SSH access with your public key already installed (standard for most VPS providers)

## Configuration

### 1. Inventory

Edit `inventory/hosts.yml` and replace `YOUR_SERVER_IP`:

```yaml
server1:
  ansible_host: 203.0.113.10
```

On a fresh VPS, `ansible_user: root` is correct. After the first successful run, update inventory for future runs:

```yaml
all:
  vars:
    ansible_user: deployer
    ansible_port: 2222
```

### 2. Variables

Review `group_vars/all.yml`:

| Variable | Default | Description |
|----------|---------|-------------|
| `new_username` | `deployer` | Non-root sudo user to create |
| `custom_ssh_port` | `2222` | Hardened SSH port |
| `ssh_public_key` | `~/.ssh/id_rsa.pub` | Public key deployed to new user |
| `timezone` | `UTC` | System timezone |
| `common_packages` | curl, git, vim, … | Base packages to install |

Paste a key directly instead of using a file path:

```yaml
ssh_public_key_content: "ssh-ed25519 AAAA... you@host"
```

## First Run Walkthrough

1. **Clone the repository** and `cd` into the `ansible/` directory.

2. **Configure inventory** — set your server IP in `inventory/hosts.yml`.

3. **Confirm SSH access** as root:
   ```bash
   ssh root@YOUR_SERVER_IP
   ```

4. **Run the playbook:**
   ```bash
   ansible-playbook site.yml
   ```
   `ansible.cfg` already points to `inventory/hosts.yml`, so `-i` is optional.

5. **What happens (in order):**
   - Pre-flight checks (Ansible version, Ubuntu 22.04, SSH connectivity)
   - `common` — timezone, hostname, apt upgrade, base packages
   - `users` — creates sudo user, deploys SSH key, locks root password
   - `ssh_hardening` — writes SSH config (restart deferred until firewall is ready)
   - `firewall` — enables UFW with SSH/HTTP/HTTPS rules
   - `fail2ban` — brute-force protection on custom SSH port
   - `docker` — official Docker repo, Compose v2, hello-world smoke test
   - `unattended_upgrades` — security-only auto updates, local mail reports
   - Post-tasks — restarts SSH on the new port, waits for it to come up

6. **Update inventory** with `ansible_user: deployer` and `ansible_port: 2222`.

7. **Verify:**
   ```bash
   ansible-playbook verify.yml
   ```

## Running Individual Roles

Every role is tagged. Run selectively with `--tags`:

```bash
# Firewall only
ansible-playbook site.yml --tags firewall

# User setup and SSH hardening
ansible-playbook site.yml --tags "users,ssh_hardening"

# Skip Docker
ansible-playbook site.yml --skip-tags docker
```

Available tags: `common`, `users`, `ssh_hardening`, `firewall`, `fail2ban`, `docker`, `unattended_upgrades`.

## Ansible Vault

Use Vault for secrets you add later (API tokens, database passwords, etc.):

```bash
cp group_vars/vault.yml.example group_vars/vault.yml
# Edit vault.yml with your secrets
ansible-vault encrypt group_vars/vault.yml
ansible-playbook site.yml --ask-vault-pass
```

`group_vars/vault.yml` is listed in `.gitignore` — never commit plain or encrypted secrets to a public repo unless intentional.

## Role Reference

### common

Sets the server timezone to UTC, configures the hostname from inventory, runs a full `apt upgrade` on first run, and installs essential CLI tools (curl, git, vim, htop, net-tools, unzip). Establishes a consistent baseline before any security changes.

### users

Creates a non-root user with passwordless sudo, deploys your SSH public key to `authorized_keys`, and verifies the key is present before proceeding. Locks the root account password (account remains but password login is impossible). This role must complete successfully before SSH hardening runs.

### ssh_hardening

Moves SSH to a custom port, disables root login and password authentication, sets `MaxAuthTries` to 3 and `LoginGraceTime` to 30 seconds, and restricts access to the new user via `AllowUsers`. The SSH service restart is deferred until after the firewall role opens the new port, preventing lockout.

### firewall

Installs and enables UFW with a default-deny incoming policy. Allows the custom SSH port, HTTP (80), and HTTPS (443), plus all outbound traffic. Enables UFW logging. Rules are added before UFW is enabled so the active Ansible session is not interrupted.

### fail2ban

Installs fail2ban and deploys `/etc/fail2ban/jail.local` (never edits the default `jail.conf`). The SSH jail watches the custom port with 3 retries, 10-minute find window, and 1-hour ban. Protects against brute-force attacks that reach the SSH daemon.

### docker

Installs Docker Engine from the official Docker apt repository (not snap or distro packages), adds the Compose v2 plugin, adds the non-root user to the `docker` group, and runs `docker run hello-world` as that user to confirm everything works without sudo.

### unattended_upgrades

Installs `unattended-upgrades` configured for **security updates only**, enables automatic reboot at 3 AM when a kernel update requires it, and configures local-only mail delivery (Postfix + mailutils) so update summaries go to the local root mailbox — no external SMTP needed.

## Extending the Project

To add a new role (e.g., `nginx`):

1. Create the role structure:
   ```bash
   mkdir -p roles/nginx/{tasks,handlers,templates,defaults}
   touch roles/nginx/tasks/main.yml
   ```

2. Define defaults in `roles/nginx/defaults/main.yml` and shared vars in `group_vars/all.yml`.

3. Add the role to `site.yml`:
   ```yaml
   - role: nginx
     tags: [nginx]
   ```

4. Run it independently:
   ```bash
   ansible-playbook site.yml --tags nginx
   ```

## Idempotency

Every task uses correct `state` parameters (`present`, `started`, `enabled`, etc.). Running `site.yml` a second time produces no failures and no unintended changes.

## Out of Scope

- Application deployment (prepare the server separately)
- SSL/TLS certificate setup (use a reverse-proxy role)
- Multi-server orchestration or load balancing

## License

MIT — use freely for personal and commercial projects.
