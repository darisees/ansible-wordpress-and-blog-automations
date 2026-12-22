# Job Sheet: Deploying the Blog with Ansible

By the end of this guide, one Ubuntu server runs the PHP blog on Apache with a local MariaDB database, with the SQL injection in its admin login fixed. The complete playbook is [`playbooks/blog.yml`](../playbooks/blog.yml).

> The blog is a deliberately vulnerable practice application. Use it only in a lab environment.

## Step 1: Prepare the inventory and password

Add the server to the `[blog]` group in `inventory.ini`:

```ini
[blog]
<TargetBlog-private-ip>
```

Create `playbooks/group_vars/blog/vault.yml` from its example file, set a password, and encrypt the file:

```bash
ansible-vault encrypt playbooks/group_vars/blog/vault.yml
```

Check that Ansible can reach the server:

```bash
ansible -i inventory.ini blog -m ping
```

A working connection returns `pong`.

## Step 2: Understand the playbook

### Packages and database

The playbook installs Apache, MariaDB, PHP, and Git. It removes anonymous MariaDB users and the test database, then creates a database and a user for the blog.

Ansible connects to MariaDB through its local socket as the system root user, so no database root password is needed.

### Application

```yaml
- name: Clone blog application
  ansible.builtin.git:
    repo: "{{ blog_repo }}"
    dest: "{{ web_root }}"
    version: "{{ blog_version }}"
    update: false
```

- `version` pins the exact commit that the security patch was written for.
- `update: false` leaves an existing copy alone, so a second run does not undo the patch.
- The database connection file, `koneksi.php`, is created from a template that uses the password from the vault.

### SQL injection patch

The original login puts user input directly into the query:

```php
$login = mysqli_query($conn, "SELECT * FROM user WHERE password = '$password' AND username = '$username' ");
```

Entering `' OR 1=1 -- -` as the password makes the condition always true, which bypasses the login. The playbook replaces this code with a prepared statement:

```php
$stmt = $conn->prepare("SELECT * FROM user WHERE password = ? AND username = ?");
$stmt->bind_param("ss", $_POST['password'], $_POST['username']);
```

The database now treats the input as data, never as part of the query. The next tasks read the file again and stop the deployment if the patch is missing.

### Initial data

The playbook counts the tables in the database and imports `db.sql` only when there are none. Running it again does not reset existing posts.

### Apache

The virtual host points to the blog directory and blocks access to `.git` folders and `.sql` files, because both are part of the cloned repository.

## Step 3: Run it

```bash
ansible-playbook -i inventory.ini playbooks/blog.yml --ask-vault-pass
```

The last tasks check that the site responds and that `.git` is not public.
