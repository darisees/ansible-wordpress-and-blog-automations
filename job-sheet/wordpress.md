# Job Sheet: Deploying WordPress with Ansible

By the end of this guide, one Ubuntu server runs WordPress on Apache with a local MySQL database. The complete playbook is [`playbooks/wordpress.yml`](../playbooks/wordpress.yml).

## Step 1: Prepare the inventory and password

Add the server to the `[wordpress]` group in `inventory.ini`:

```ini
[wordpress]
<TargetCMS-private-ip>
```

Create `playbooks/group_vars/wordpress/vault.yml` from its example file, set a password, and encrypt the file:

```bash
ansible-vault encrypt playbooks/group_vars/wordpress/vault.yml
```

Check that Ansible can reach the server:

```bash
ansible -i inventory.ini wordpress -m ping
```

A working connection returns `pong`.

## Step 2: Understand the playbook

### Packages and services

The playbook refreshes the package list, then installs Apache, MySQL, PHP, and `python3-pymysql`, which Ansible needs to manage MySQL. Both services are started and enabled at boot.

### Database

```yaml
- name: Create WordPress database user
  ansible.mysql.mysql_user:
    name: "{{ wp_db_user }}"
    password: "{{ wp_db_password }}"
    priv: "{{ wp_db_name }}.*:ALL"
    host: localhost
    state: present
  no_log: true
```

- The user can access only the WordPress database, and only from the server itself.
- `no_log` keeps the password out of the Ansible output.

### WordPress files

```yaml
- name: Extract WordPress
  ansible.builtin.unarchive:
    src: /tmp/wordpress.tar.gz
    dest: "{{ web_root | dirname }}"
    remote_src: true
    owner: www-data
    group: www-data
    creates: "{{ web_root }}/wp-includes/version.php"
```

- `owner` and `group` apply to every extracted file, so WordPress can install plugins and save uploads.
- `creates` skips this task when WordPress is already installed, so a second run does not overwrite the site.

### Configuration

- `wp-config.php` is created from a template that contains the database settings.
- The secret keys and salts come from the official WordPress generator. They are created once per server and stored in `wp-salts.php`.

### Apache

- The virtual host points to the WordPress directory and blocks access to `.git` folders and `.sql` files.
- `mod_rewrite` is enabled for readable URLs.
- A handler restarts Apache only when its configuration has changed.

## Step 3: Run it

```bash
ansible-playbook -i inventory.ini playbooks/wordpress.yml --ask-vault-pass
```

The last task requests the site and fails if it does not respond. When the playbook finishes, open the server or load balancer address in a browser to complete the WordPress installation.
