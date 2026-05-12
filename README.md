# Multi-Tenant Nextcloud Infrastructure

Automated multi-tenant Nextcloud hosting using Docker and Ansible.

## Stack
- Nginx reverse proxy
- Nextcloud 27 (one container per customer)
- MariaDB 10.11 (single container, multiple databases)
- Scality S3 (one bucket per customer)
- Let's Encrypt SSL (auto-renewing)

## Usage

### Deploy full stack
```bash
ansible-playbook -i inventory/hosts.ini site.yml --ask-vault-pass
```

### Add a new customer
Edit `group_vars/all.yml` (decrypt first with `ansible-vault edit group_vars/all.yml`),
add a new block under `customers:`, then run the playbook.

## Note
`group_vars/all.yml` is encrypted with Ansible Vault.
Never commit unencrypted credentials.
