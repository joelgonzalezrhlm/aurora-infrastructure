# Apache Role

Ansible role for deploying and configuring Apache HTTP Server
on Red Hat Enterprise Linux systems.

## Features

- Apache installation and service management
- VirtualHost configuration
- Dynamic HTML generation with Jinja2
- SELinux context management
- Persistent firewalld configuration
- Apache configuration validation
- Automatic configuration reload
- HTTP health checks from the control node

## Requirements

- RHEL 10
- Ansible Core 2.16
- ansible.posix 2.0.0
- SELinux enforcing
- Active firewalld service
- Sudo privileges

## Role variables

| Variable | Default |
|----------|---------|
| apache_package | httpd |
| apache_service | httpd |
| apache_port | 80 |
| apache_server_name | www.aurora.test |
| apache_document_root | /var/www/aurora |
| apache_owner | root |
| apache_group | apache |
| apache_directory_mode | 0750 |
| apache_file_mode | 0640 |
| apache_firewall_zone | Required |

## Deployment

```bash
ansible-playbook playbooks/webservers.yml --limit web01
```

## Validation

```bash
curl -H "Host: www.aurora.test" http://192.168.213.31
```

## Idempotence

Run the playbook twice. The second execution should report
zero changes and zero failures.

## Limitations

This role currently supports standard HTTP on port 80
and document roots directly under /var/www.
