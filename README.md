# Two-Tier Architecture Deployment Using Ansible

## Overview

This project demonstrates the deployment of a **Two-Tier Architecture** using **Ansible**. The architecture consists of:

* **Application Server (Tier 1)** – Hosts the web application using Nginx and PHP.
* **Database Server (Tier 2)** – Hosts the MariaDB database.

Ansible automates the installation, configuration, and management of both servers using a single playbook.

---

## Prerequisites

* AWS Account
* Ansible Control Node
* Two Amazon EC2 Instances

  * App Server
  * DB Server
* SSH Key Pair (.pem)
* Security Groups configured:

  * Port 22 (SSH)
  * Port 80 (HTTP)

---

## Implementation Steps

### Step 1: Launch EC2 Instances

#### 1. Launch a instance (ansible) and Install Ansible
* Launch instance
![Inventory File](pictures/5.png)
* Install Ansible 
![Inventory File](pictures/6.png)
* Copy the Key in the instance
![Inventory File](pictures/6.1.png)

#### 2. Create two EC2 instances in AWS.
![Inventory File](pictures/1.png)
* Name one instance as **App Server** and the other as **DB Server**.
![Inventory File](pictures/2.png)
* Ensure both instances are in the same VPC.
* Attach the required Security Groups.
* Allow SSH (22) and HTTP (80) access.

### Step 2: Create the Inventory File

Create a file named `inventory`.
![Inventory File](pictures/8.png)

```ini
[appserver]
172.31.30.175 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/demo.pem

[dbserver]
172.31.31.206 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/demo.pem
```
![](pictures/9.png)


### Step 3: Create the Playbook
Create a file named `2-tier.yml`.
![Inventory File](pictures/10.png)

![Inventory File](pictures/11.png)
#### Application Server Configuration

```yaml
---
- name: Installation of appserver
  hosts: appserver
  become: yes

  vars:
    packages:
      - nginx
      - php
      - php-fpm

    services:
      - nginx
      - php-fpm

    web_file_path: /usr/share/nginx/html/index.php

  tasks:
    - name: Install Nginx, PHP and PHP-FPM
      ansible.builtin.dnf:
        name: "{{ packages }}"
        state: present

    - name: Start and enable nginx, php-fpm
      ansible.builtin.systemd_service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop: "{{ services }}"

    - name: Deploy PHP page
      ansible.builtin.copy:
        dest: "{{ web_file_path }}"
        content: |
          <?php
          phpinfo();
          ?>
```

#### Database Server Configuration

```yaml
---
- name: Installation of DB Server
  hosts: dbserver
  become: yes

  vars:
    db_pkg: mariadb105-server
    db_service: mariadb
    db_name: FCT

  tasks:
    - name: Install MariaDB Server
      ansible.builtin.dnf:
        name: "{{ db_pkg }}"
        state: present

    - name: Start and enable MariaDB
      ansible.builtin.systemd_service:
        name: "{{ db_service }}"
        state: started
        enabled: true

    - name: Create SQL database
      ansible.builtin.shell: |
        mysql -u root -e "CREATE DATABASE IF NOT EXISTS {{ db_name }};"
```

### Step 6: Validate the Playbook Syntax
```bash
ansible-playbook 2-tier.yml --syntax-check
```
![Inventory File](pictures/12.png)



### Step 7: Execute the Playbook

```bash
ansible-playbook -i inventory 2-tier.yml
```
![Inventory File](pictures/13.png)

### Step 8: Verify the Application Server

![Inventory File](pictures/14.png)

### Step 9: Verify the Database Server
Connect to MariaDB:

```bash
sudo mysql
```

Verify the database:

```sql
SHOW DATABASES;
```

![Inventory File](pictures/19.png)

### Step 9: Confirm Successful Deployment

* Nginx service is running.
* PHP-FPM service is running.
* MariaDB service is running.
* The application page is accessible through the browser.
* The database is successfully created on the DB server.

---

## Conclusion

This project demonstrates the deployment of a Two-Tier Architecture using Ansible. By automating the installation and configuration of both application and database servers, Ansible simplifies infrastructure management and ensures consistency across environments. This approach reduces manual intervention, improves reliability, and enables scalable deployments.
