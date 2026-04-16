# Final_Exam_Fetalino — Ansible Infrastructure Automation

Ansible playbook suite that installs and configures an enterprise web server (NGINX) and a full monitoring stack (Prometheus + Grafana + Node Exporter) on both Ubuntu and CentOS hosts, with Docker containerization for extra credit.

---

## Repository Structure

```
Final_Exam_Fetalino/
├── ansible.cfg                   # Ansible configuration
├── config.yaml                   # All tunable variables (edit this first)
├── requirements.yaml             # Ansible Galaxy dependencies
├── site.yaml                     # Main playbook entry point
│
├── inventory/
│   └── hosts.yaml                # VM hosts and connection details
│
└── roles/
    ├── motd/                     # Sets MOTD on every host
    ├── nginx/                    # NGINX web server (Ubuntu + CentOS)
    ├── prometheus/               # Prometheus + Node Exporter monitoring
    └── grafana/                  # Grafana dashboard
```

---

## VM Inventory

| Host | IP | OS | Role |
|---|---|---|---|
| ubuntu-web | 192.168.56.101 | Ubuntu | NGINX webserver |
| ubuntu2 | 192.168.56.102 | Ubuntu | Prometheus + Grafana |
| centos-web | 192.168.56.105 | CentOS | NGINX webserver |

SSH User: `zerojay`
SSH Key: `/home/zerojay/.ssh/id_ed25519`

---

## Prerequisites

- Ansible 2.14 or higher
- Python 3.9 or higher
- SSH key already copied to all VMs via `ssh-copy-id`

---

## Quick Start

### 1. Install Ansible Galaxy dependencies
```bash
ansible-galaxy collection install -r requirements.yaml
```

### 2. Run the full playbook
```bash
ansible-playbook -i inventory/hosts.yaml site.yaml
```

### 3. Run specific parts only
```bash
# MOTD only
ansible-playbook -i inventory/hosts.yaml site.yaml --tags motd

# NGINX only
ansible-playbook -i inventory/hosts.yaml site.yaml --tags nginx

# Full monitoring stack
ansible-playbook -i inventory/hosts.yaml site.yaml --tags monitoring

# Prometheus only
ansible-playbook -i inventory/hosts.yaml site.yaml --tags prometheus

# Grafana only
ansible-playbook -i inventory/hosts.yaml site.yaml --tags grafana
```

### 4. Dry run without making changes
```bash
ansible-playbook -i inventory/hosts.yaml site.yaml --check --diff
```

---

## Services Deployed

### NGINX
- Installed via apt (Ubuntu) or yum (CentOS)
- Custom virtual host with security headers and gzip
- Static site deployed to verify operation
- Firewall rules opened automatically

### Prometheus + Node Exporter
- Prometheus scrapes all managed hosts via Node Exporter
- Node Exporter installed on every host for system metrics
- Retention set to 15 days

### Grafana
- Auto-provisions Prometheus as a datasource
- Default login: admin / SecurePass123!

### MOTD
- Applied to all managed hosts
- Shows hostname, OS, kernel, IP, and timestamp

---

## Service URLs After Deployment

| Service | URL |
|---|---|
| NGINX (Ubuntu) | http://192.168.56.101:80 |
| NGINX (CentOS) | http://192.168.56.105:80 |
| Prometheus | http://192.168.56.102:9090 |
| Grafana | http://192.168.56.102:3000 |
| Node Exporter | http://192.168.56.101:9100/metrics |

---

## Extra Credit — Docker Containerization

`containerization.enabled` is set to `true` in `config.yaml` by default.

The playbook will install Docker and deploy Prometheus, Grafana, and Node Exporter as containers wired together on a private Docker network called `monitoring_net`.

To verify containers are running on the monitoring host:
```bash
docker-compose -f /opt/monitoring/docker-compose.yml ps
```

---

## Author

Jayvee Fetalino — Final Examination
Course: CPE212 Automating Server Management
