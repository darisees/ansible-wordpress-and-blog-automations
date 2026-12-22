# Playbooks

| File | Target group | Purpose |
| --- | --- | --- |
| `wordpress.yml` | `[wordpress]` | WordPress on Apache and MySQL |
| `blog.yml` | `[blog]` | PHP blog on Apache and MariaDB, including the SQL injection patch |

- `group_vars/<group>/vars.yml` holds the regular settings.
- `group_vars/<group>/vault.yml` holds the passwords. Create it from `vault.yml.example` and encrypt it with `ansible-vault`.
- `templates/` holds the configuration files that Ansible fills in and copies to the servers.

Both playbooks can be run again on the same server without deleting its data. See the [main README](../README.md#running-the-playbooks) for the setup steps.
