# Ansible VPS Hardening & Docker Provisioning

This project is a production-grade remote server setup automation tool using Ansible. It takes a fresh Ubuntu 22.04 LTS Virtual Private Server (VPS) from zero to a fully hardened, Docker-ready environment in a single command. 

## Before & After

**Before:**
* Root SSH login enabled.
* Password authentication allowed.
* No firewall or brute-force protection.
* Essential packages missing.

**After:**
* Root login and password authentication disabled (Key-based auth only).
* Non-root user with passwordless sudo created.
* SSH running on a custom port (`2222` by default).
* Uncomplicated Firewall (UFW) enabled, explicitly allowing SSH, HTTP, and HTTPS.
* Fail2ban installed and actively protecting against SSH brute-force attacks.
* Automatic security updates configured (Unattended Upgrades).
* Docker and Docker Compose v2 installed and configured for the non-root user.

## Prerequisites

1. **Local Machine:**
   * Ansible >= 2.12 installed.
   * Python 3 installed.
   * An SSH key pair generated (`~/.ssh/id_rsa.pub`).
2. **Target Server:**
   * A fresh Ubuntu 22.04 LTS VPS.
   * Root access via SSH for the initial bootstrap.

## Setup Instructions

### 1. Configuration

1. **Inventory:** Edit `inventory/hosts.yml` and replace `YOUR_SERVER_IP` with your actual VPS IP address.
2. **Variables:** Review and modify `group_vars/all.yml` to customize:
   * `custom_ssh_port`: The desired SSH port (default: `2222`).
   * `new_username`: The non-root user to create (default: `deployer`).
   * `ssh_public_key`: Path to your public key, or the string literal.
   * Other settings like timezone or installed packages.

### 2. Using Ansible Vault for Secrets

To manage sensitive data (e.g., database passwords, API keys):
1. Copy the example vault file: `cp group_vars/vault.yml.example group_vars/vault.yml`
2. Encrypt the file: `ansible-vault encrypt group_vars/vault.yml`
3. Add your secrets to `vault.yml`.
4. Run your playbooks with `--ask-vault-pass`.

### 3. First Run Walkthrough

Since a fresh VPS only has the `root` user, the initial run logs in as `root` to create the new user and apply hardening.

Run the playbook:
```bash
ansible-playbook site.yml -i inventory/hosts.yml
```
*(If you are using Ansible Vault, add `--ask-vault-pass`)*

**What happens?**
1. **Pre-flight Checks:** Verifies Ansible version, OS, and SSH connectivity.
2. **common:** Sets timezone, hostname, updates apt, and installs base packages.
3. **users:** Creates the non-root user, enables passwordless sudo, and copies your SSH key.
4. **ssh_hardening:** Changes the SSH port, disables root login/password auth, and restarts the SSH service.
5. **firewall:** Enables UFW with default deny, allowing the custom SSH port, 80, and 443.
6. **fail2ban:** Secures the new SSH port against brute-force attacks.
7. **docker:** Installs Docker from the official repo and adds your user to the `docker` group.
8. **unattended_upgrades:** Configures automatic security patches.

### 4. Post-Setup Verification

After the playbook finishes, verify the setup by running:
```bash
ansible-playbook verify.yml -i inventory/hosts.yml -u deployer --private-key ~/.ssh/id_rsa
```
*Note: Make sure to specify your new non-root user and custom SSH settings if they changed in `inventory/hosts.yml`.*

## Running Individual Roles

Every role has tags. To run a specific role, use the `--tags` parameter:

```bash
# Only run the firewall configuration
ansible-playbook site.yml -i inventory/hosts.yml --tags firewall

# Run user setup and ssh hardening
ansible-playbook site.yml -i inventory/hosts.yml --tags "users,ssh_hardening"
```

## How to Extend (Adding a new role)

1. Create a new directory in `roles/`: `mkdir -p roles/my_new_role/tasks`
2. Create `roles/my_new_role/tasks/main.yml` and define your tasks.
3. Add the role to `site.yml` under the `roles` section with an appropriate tag.
4. Define any default variables for your role in `group_vars/all.yml`.
