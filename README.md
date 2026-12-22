# Ansible WordPress & Blog Automation on AWS

Two web applications deployed on AWS: the network, load balancers, and Auto Scaling were built in the AWS Console, and every server was configured with Ansible.

This was a group project for the vocational competency exam (*Uji Kompetensi Keahlian*, UKK) at SMK Telkom Malang, completed in May 2025 by a team of three using an AWS Academy Learner Lab account.

![WordPress and the blog application served through their load balancers](./docs/screenshots/deployed-sites.png)

## Architecture

![AWS deployment architecture](./docs/AWS-ansible-deployment-architecture.png)

One EC2 instance, `AnsibleNode`, acts as the control node. It connects over SSH to two target servers that have no public IP address, and visitors reach the applications only through an Application Load Balancer.

### Servers

All instances ran Ubuntu 24.04 LTS on `t2.micro` in `us-east-1`.

| Instance | Role | Subnet | Inbound ports |
| --- | --- | --- | --- |
| `AnsibleNode` | Ansible control node | Public, `us-east-1a` | 22 |
| `TargetCMS` | WordPress, Apache, MySQL | Private, `us-east-1a` | 22, 80 |
| `TargetBlog` | PHP blog, Apache, MariaDB | Private, `us-east-1a` | 22, 80 |

### Network

The VPC uses `192.168.1.0/24`, split across two Availability Zones.

| Subnet | CIDR | Availability Zone |
| --- | --- | --- |
| Public 1 | `192.168.1.0/28` | `us-east-1a` |
| Public 2 | `192.168.1.16/28` | `us-east-1b` |
| Private 1 | `192.168.1.128/28` | `us-east-1a` |
| Private 2 | `192.168.1.144/28` | `us-east-1b` |

A NAT gateway in the first public subnet gave the target servers outbound access for installing packages.

## What was built

### On AWS, through the Console

- **Network:** VPC, subnets, route tables, internet gateway, NAT gateway, and security groups
- **Compute:** three EC2 instances, plus an AMI and a launch template for each target server
- **Load balancing:** one internet-facing Application Load Balancer and target group per application
- **Auto Scaling:** a group for WordPress, attached to its load balancer, with a minimum of 1 and a maximum of 2 instances

![Both load balancers in the active state](./docs/screenshots/load-balancers.png)

To test the setup, the original target servers were stopped. The instances launched from the AMIs in `us-east-1b` kept both sites online.

![Replacement instances running while the original targets are stopped](./docs/screenshots/auto-scaling-instances.png)

### On the servers, with Ansible

| Playbook | What it does |
| --- | --- |
| [`wordpress.yml`](./playbooks/wordpress.yml) | Installs Apache, MySQL, and PHP, creates the database, then installs and configures WordPress |
| [`blog.yml`](./playbooks/blog.yml) | Installs Apache, MariaDB, and PHP, creates the database, deploys the blog, patches its login, and imports the initial data |

![Play recap of both playbooks finishing without failures](./docs/screenshots/ansible-play-recap.png)

## Security testing

The blog is a [deliberately vulnerable application](https://github.com/jonisetiyawan48/ukk_tkj_2) supplied for the exam. The task was to find and fix a weakness in it.

1. **Discovery:** a `dirb` scan of the site found `admin.php`, which leads to the admin login page.
2. **Exploit:** the login query was built directly from user input, so the payload `' OR 1=1 -- -` bypassed authentication.
3. **Fix:** the query was rewritten as a prepared statement.
4. **Retest:** the same payload no longer worked.

During the exam the fix was made by hand on the server. It is now a task in `blog.yml`, so every deployment gets it, and the playbook stops if the patch was not applied.

## Running the playbooks

You need a control node with Ansible (`ansible-core` 2.16 or newer) and SSH access to two Ubuntu 24.04 servers.

**1. Clone the repository and install the MySQL collection**

```bash
git clone https://github.com/darisees/ansible-wordpress-and-blog-automations.git
cd ansible-wordpress-and-blog-automations
ansible-galaxy collection install -r requirements.yml
```

**2. Create the inventory, then fill in your server addresses and key path**

```bash
cp inventory.example.ini inventory.ini
```

**3. Create the password files, set your own passwords, and encrypt them**

```bash
cp playbooks/group_vars/wordpress/vault.yml.example playbooks/group_vars/wordpress/vault.yml
cp playbooks/group_vars/blog/vault.yml.example playbooks/group_vars/blog/vault.yml
# Edit both files before encrypting them
ansible-vault encrypt playbooks/group_vars/*/vault.yml
```

**4. Test the connection and deploy**

```bash
ansible -i inventory.ini all -m ping
ansible-playbook -i inventory.ini playbooks/wordpress.yml --ask-vault-pass
ansible-playbook -i inventory.ini playbooks/blog.yml --ask-vault-pass
```

`inventory.ini`, `vault.yml`, and private keys are ignored by Git.

## Limitations

- The AWS resources were created by hand, so this repository does not contain infrastructure as code. The lab environment no longer exists.
- The Auto Scaling Group had no scaling policy. It could replace a failed instance, but it did not add instances when traffic increased.
- Each server ran its own database, so instances launched from an AMI did not share data. A shared database such as Amazon RDS would solve this.
- The load balancers were placed in the private subnets, which were then routed to the internet gateway. Placing them in the public subnets would keep the target subnets private.
- Only the admin login was patched. Other pages of the practice application still build queries from user input, so do not expose it to the internet.
- The playbooks were cleaned up after the exam. The screenshots show the original run. The current version was tested on a local Ubuntu 24.04 system, not on AWS.

## Repository structure

```text
.
├── .github/workflows/      # ansible-lint and syntax check
├── docs/                   # Architecture diagram, screenshots, exam slides
├── job-sheet/              # Step-by-step guides for each playbook
├── playbooks/
│   ├── group_vars/         # Variables and example password files
│   ├── templates/          # Apache, WordPress, and blog configuration
│   ├── blog.yml
│   └── wordpress.yml
├── inventory.example.ini
└── requirements.yml
```

The full exam documentation, with a screenshot of every step, is in the [project slides (PDF, Indonesian)](./docs/Automate-Web-Deployment-with-Ansible-on-AWS.pdf).

## License

[MIT](./LICENSE)
