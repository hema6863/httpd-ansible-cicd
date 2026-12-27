# HTTPD Ansible CI/CD Project

## Project Overview

This project automates Apache HTTPD installation and configuration using Ansible, GitHub Actions and AWX.

## Architecture

Developer → GitHub → GitHub Actions → CI Validation → AWX REST API → Ansible Deployment → Target Linux Server

## Technologies Used

- Linux
- Ansible
- Apache HTTPD
- Git and GitHub
- GitHub Actions
- AWX
- YAML

## Repository Structure

```text
httpd-ansible-cicd/
├── playbooks/
│   └── install_httpd.yml
├── inventory/
│   └── hosts
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── ansible.cfg
├── .yamllint
├── .ansible-lint
└── README.md
```

## CI/CD Pipeline

1. Developer pushes code to the main branch.
2. GitHub Actions starts automatically.
3. YAML lint validates YAML files.
4. Ansible syntax check validates the playbook.
5. Ansible Lint checks best practices.
6. After successful validation, GitHub Actions calls the AWX REST API.
7. AWX launches the deployment Job Template.
8. Ansible installs and configures Apache HTTPD.

## Target Server

- Hostname: nandakishore
- IP Address: 192.168.1.41
- SSH User: ansible

## Deployment Verification

```bash
sudo systemctl status httpd
curl http://localhost
```
