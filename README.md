# Ansible Nginx Role – Linux User & Group Management

## Project Overview

This project demonstrates the use of Ansible Roles to automate Nginx installation, website deployment, and Linux user and group management across multiple remote Ubuntu servers.

The automation is performed using an Ansible control node to manage ServerA and ServerB.

## Technologies Used

- Ansible
- Linux (Ubuntu)
- YAML
- Nginx
- Git & GitHub
- AWS EC2

## Project Architecture

```text
              Ansible Control Node
                       |
                 Ansible Role
                       |
             ---------------------
             |                   |
          ServerA              ServerB
             |                   |
       Nginx Installed     Nginx Installed
       Website Deployed    Website Deployed
       Users Created       Users Created
       Groups Created      Groups Created
```

## Role Directory Structure

```text
nginx/
├── defaults/
│   └── main.yml
├── files/
│   └── index.html
├── handlers/
│   └── main.yml
├── meta/
│   └── main.yml
├── tasks/
│   └── main.yml
├── templates/
├── vars/
└── README.md
```

## Project Tasks

### 1. Nginx Installation
- Install Nginx on remote Ubuntu servers.
- Ensure Nginx is running.
- Enable Nginx to start automatically during system boot.

### 2. Website Deployment
- Copy a custom `index.html` file to remote servers.
- Set file ownership and permissions.
- Use Ansible handlers to restart Nginx when the website file changes.

### 3. Linux Group Management
Create a Linux group:

```yaml
- name: Ensure group "devops" exists
  group:
    name: devops
    state: present
```

### 4. Linux User Management
Create multiple Linux users and add them to the `devops` group.

```yaml
- name: Add Linux users
  user:
    name: "{{ item }}"
    create_home: yes
    shell: /bin/bash
    groups: devops
    append: yes
    state: present
  loop:
    - fabis
    - yadav
    - sahal
```

## Main Playbook

```yaml
---
- name: Nginx Play
  hosts: all
  become: true

  roles:
    - nginx
```

## Execution Steps

### Step 1: Check Ansible connectivity

```bash
ansible all -i inventory.ini -m ping
```

### Step 2: Execute the playbook

```bash
ansible-playbook playbooknew.yml
```

### Step 3: Verify Nginx installation

```bash
ansible all -i inventory.ini -m command -a "systemctl status nginx"
```

### Step 4: Verify Linux users

```bash
ansible all -i inventory.ini -m command -a "getent passwd fabis yadav sahal"
```

### Step 5: Verify Linux group

```bash
ansible all -i inventory.ini -m command -a "getent group devops"
```

### Step 6: Verify user group membership

```bash
ansible all -i inventory.ini -m command -a "id fabis"
```

## Key Ansible Concepts Learned

- Ansible Roles and directory structure
- YAML syntax and indentation
- Package management using the `apt` module
- Service management using the `service` module
- File deployment using the `copy` module
- Linux user management using the `user` module
- Linux group management using the `group` module
- Loops using `loop` and `item`
- Handlers and task notifications
- Remote server automation using Ansible

## Learning Outcome

Successfully automated Nginx installation, website deployment, and Linux user and group creation across multiple Ubuntu servers using Ansible Roles.

This project provides practical experience in Linux administration, configuration management, and infrastructure automation.


GitHub: https://github.com/fabismohammed
