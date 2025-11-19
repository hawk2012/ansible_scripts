# Ansible Scripts for Administrators and DevOps

This repository contains useful Ansible playbooks for system administration and DevOps tasks.

## Available Playbooks

### 1. create_user.yml
Creates a user with a random password and adds them to specified groups.

**Usage:**
```bash
# Set environment variable for username
export ANSIBLE_USERNAME=johndoe
ansible-playbook create_user.yml

# Or specify variables directly
ansible-playbook create_user.yml -e "username=johndoe user_groups=wheel,developers user_shell=/bin/zsh"
```

**Variables:**
- `username`: Username to create (required)
- `user_groups`: Groups to add user to (default: wheel)
- `user_shell`: Shell for the user (default: /bin/bash)
- `create_home`: Whether to create home directory (default: true)

### 2. net_analyze.yml
Analyzes network connections and displays connection statistics.

**Usage:**
```bash
ansible-playbook net_analyze.yml
```

### 3. system_update.yml
Updates system packages and performs maintenance tasks.

**Usage:**
```bash
ansible-playbook system_update.yml

# Security updates only
ansible-playbook system_update.yml -e "security_only=true"

# Update and reboot if needed
ansible-playbook system_update.yml -e "reboot_required=true"
```

**Variables:**
- `update_packages`: Whether to update packages (default: true)
- `clean_packages`: Whether to clean package cache (default: false)
- `reboot_required`: Whether to reboot if needed (default: false)
- `security_only`: Security updates only (default: false)

### 4. disk_monitor.yml
Monitors disk usage and performs cleanup tasks.

**Usage:**
```bash
ansible-playbook disk_monitor.yml

# With custom thresholds
ansible-playbook disk_monitor.yml -e "warning_threshold=75 critical_threshold=85 cleanup_enabled=true"
```

**Variables:**
- `warning_threshold`: Warning threshold percentage (default: 80)
- `critical_threshold`: Critical threshold percentage (default: 90)
- `cleanup_enabled`: Enable cleanup tasks (default: false)

### 5. service_manager.yml
Manages and monitors system services.

**Usage:**
```bash
# Check status of common services
ansible-playbook service_manager.yml

# Manage a specific service
ansible-playbook service_manager.yml -e "service_name=nginx service_state=started"
```

**Variables:**
- `service_name`: Specific service to manage (optional)
- `service_state`: Desired service state (default: started)
- `monitor_services`: List of services to monitor (default: common services)

### 6. security_audit.yml
Performs security audit of the system.

**Usage:**
```bash
ansible-playbook security_audit.yml

# Run specific checks only
ansible-playbook security_audit.yml -e "check_ssh_config=true check_users=false"
```

**Variables:**
- `check_ssh_config`: Check SSH configuration (default: true)
- `check_users`: Check system users (default: true)
- `check_sudoers`: Check sudoers configuration (default: true)
- `check_firewall`: Check firewall status (default: true)
- `check_cron`: Check cron jobs (default: true)

## Prerequisites

- Ansible installed on the control node
- SSH access to target hosts
- Sudo access on target hosts (for privileged operations)

## Target Hosts

All playbooks target 'all' hosts by default. You can specify a different target using the `-i` flag or modify the playbooks as needed.