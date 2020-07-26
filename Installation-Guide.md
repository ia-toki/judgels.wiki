
This section explains how to deploy Judgels with minimal configuration:

- Use case: contest management.
- HTTPS + Let's Encrypt.
- Docker for services except MySQL database.
- Gabriel with [default image](https://github.com/ia-toki/tlx-gabriel).

Documentation for advanced configuration is WIP.

- [Requirements](https://github.com/ia-toki/judgels/wiki/Installation-Guide#requirements)
- [Machine setup](https://github.com/ia-toki/judgels/wiki/Installation-Guide#machine-setup)
- [Deployment](https://github.com/ia-toki/judgels/wiki/Installation-Guide#deployment)
  * [A. Creating deployment directory](https://github.com/ia-toki/judgels/wiki/Installation-Guide#a-creating-deployment-directory)
  * [B. Provisioning machines](https://github.com/ia-toki/judgels/wiki/Installation-Guide#b-provisioning-machines)
  * [C. Generating secrets](https://github.com/ia-toki/judgels/wiki/Installation-Guide#c-generating-secrets)
  * [D. Setting up NGINX + domains](https://github.com/ia-toki/judgels/wiki/Installation-Guide#d-setting-up-nginx--domains-if-necessary)
  * [E. Deploying database (MySQL + phpMyAdmin)](https://github.com/ia-toki/judgels/wiki/Installation-Guide#e-deploying-database-mysql--phpmyadmin)
  * [F. Deploying Jophiel](https://github.com/ia-toki/judgels/wiki/Installation-Guide#f-deploying-jophiel)
  * [G. Deploying Raphael](https://github.com/ia-toki/judgels/wiki/Installation-Guide#g-deploying-raphael)
  * [H. Deploying Sealtiel + RabbitMQ](https://github.com/ia-toki/judgels/wiki/Installation-Guide#h-deploying-sealtiel--rabbitmq)
  * [I. Deploying Sandalphon](https://github.com/ia-toki/judgels/wiki/Installation-Guide#i-deploying-sandalphon)
  * [J. Deploying Uriel](https://github.com/ia-toki/judgels/wiki/Installation-Guide#j-deploying-uriel)
  * [K. Deploying Gabriel](https://github.com/ia-toki/judgels/wiki/Installation-Guide#k-deploying-gabriel)

## Requirements

- Local workstation with [Ansible](https://www.ansible.com/)
- (Virtual) machines for hosting Judgels. For example, [DigitalOcean droplets](https://www.digitalocean.com/products/droplets/)

## Machine setup

Firstly, we need to decide on how many (virtual) machines we need. Below are some choices.

### Minimum setup

- 1 VM for everything.
  * At least 8 GB of RAM is recommended.

### OK setup

- 1 VM for Raphael, Jophiel, Sealtiel, Uriel, RabbitMQ.
- 1 VM for database, Sandalphon, Gabriel.
  * Gabriel can directly access test case files as it lives in the same machine as Sandalphon.

### Best setup

- 1 VM for Raphael, Jophiel, Sealtiel, Uriel, RabbitMQ.
- 1 VM for database, Sandalphon.
- One or more VMs for Gabriels.
  * Need to rsync test cases to all Gabriel VMs.

## Deployment

### A. Creating deployment directory

1. Clone this repository (https://github.com/ia-toki/judgels).
1. Go to `deployment/ansible`.
1. Copy the directory `dist-example` somewhere else and rename. Let's say we copy it and rename as `~/judgels-deployment`.
1. Inside `deployment/ansible`, create a symbolic link:

        ln -s ~/judgels-deployment dist

This directory consists of two files: `hosts` and `env.yml`. They describe the parameters of a Judgels deployment.
- `hosts` is an [Ansible inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html) describing the VMs to which Judgels is to be deployed.
- `env.yml` is a file containing environment variables, which will be used in for Ansible playbook [roles](https://github.com/ia-toki/judgels/tree/master/deployment/ansible/roles) during deployment.

It is recommended to track this deployment directory in a version control as the source of truth of our Judgels deployment.

We will complete the values in both files in the next steps.

### B. Provisioning machines

1. Put the IP address of the all participating machines, one in a line, in the `[judgels]` group in `hosts`.
1. In `deployment/ansible`, Run
   
        ansible-playbook -e @dist/env.yml playbooks/provision-machine.yml

### C. Generating secrets

In `env.yml`, generate different random strings for these values:
- `db_root_password`
- `jophiel_superadminCreator_initialPassword`
- `sandalphon_play_crypto_secret`
- `sandalphon_uriel_secret`
- `sandalphon_gabriel_secret`
- `sealtiel_sandalphon_secret`
- `sealtiel_uriel_secret`
- `sealtiel_gabriel_secret`

### D. Setting up NGINX + domains (if necessary)

Here are the networking requirement between services:

- Raphael, Jophiel, Sandalphon, and Uriel need to be accessible from contestant workstations.
- Sealtiel needs to be accessible from Gabriel machines.
- RabbitMQ management UI needs to be accessible from organizer workstations.

These are the default ports that they run at:

- `raphael`: `localhost:5000`
- `jophiel`: `localhost:9001`
- `sandalphon`: `localhost:9002`
- `sealtiel`: `localhost:9003`
- `uriel`: `localhost:9004`
- RabbitMQ management UI: `localhost:15672`

If we don't want to expose the ports, we can set up 4 domains and use NGINX to proxy them to the correct ports.

Open `env.yml`, and modify the following config:

- `raphael_url`: `localhost:5000 / example.com`
- `jophiel_url`: `localhost:9001 / jophiel.example.com`
- `sandalphon_url`: `localhost:9002 / sandalphon.example.com`
- `sealtiel_url`: `localhost:9003 / sealtiel.example.com`
- `uriel_url`: `localhost:9004 / uriel.example.com`
- `rabbitmq_mgmt_url`: `localhost:15672 / rabbitmq.example.com`

(Above domains are just examples.)

Then, for each participating machine, do the following steps:

1. Identify what services (except Gabriel) will be deployed to that machine.
   * For example, let's say it's Raphael, Jophiel, Sealtiel, Uriel, RabbitMQ.
1. In `env.yml`, modify the corresponding service's value of `nginx_xxx` to be equal to the above values, and temporarily delete the values not being deployed to the machine.
   * In this example, we need to have `nginx_raphael_url`, `nginx_jophiel_url`, `nginx_sealtiel_url`, `nginx_uriel_url`, and `nginx_rabbitmq_mgmt_url`, and **NOT** others.
1. In `hosts`, add **ONLY** the machine IP address to `[judgels]` group.
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/deploy-nginx-certbot.yml
1. This will also install Let's Encrypt cert for the domains.
1. Repeat these steps for remaining machines.

### E. Deploying database (MySQL + phpMyAdmin)

1. Put the IP address of the machine hosting database, in the `[database]` group in `hosts`.
1. In `env.yml`, modify the following config:
   - `db_username`
   - `db_password`
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/deploy-database.yml
1. phpMyAdmin can be accessed at port `:8080`.

### F. Deploying Jophiel

1. Put the IP address of the machine hosting Jophiel, in the `[jophiel]` group in `hosts`.
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/migrate-jophiel.yml
        ansible-playbook -e @dist/env.yml playbooks/deploy-jophiel.yml
1. Verify by hitting:

        http://<host>:9001/api/v2/ping

### G. Deploying Raphael

1. Put the IP address of the machine hosting Raphael, in the `[raphael]` group in `hosts`.
1. In `env.yml`, modify the following config:
   - `judgels_name`
   - `judgels_slogan`
   - `judgels_title`
   - `judgels_description`
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/deploy-raphael.yml
1. Verify by opening:

        http://<host>:5000 / domain for Raphael
1. Verify that we can log in using the following credentials:
   * username: `superadmin`
   * password: the one set in `jophiel_superadminCreator_initialPassword` above.
 
1. (It's OK to see some internal server errors at this point because deployment is not completed yet.)

### H. Deploying Sealtiel + RabbitMQ

1. Put the IP address of the machine hosting Sealtiel/RabbitMQ, in the `[sealtiel]` group in `hosts`.
1. In `env.yml`, modify the following config:
   - `rabbitmq_mgmt_username`
   - `rabbitmq_mgmt_password`
   - `sealtiel_url_internal`: if Gabriels are deployed in separate machines, this **MUST** be set equal to `sealtiel_url`.
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/deploy-rabbitmq.yml
        ansible-playbook -e @dist/env.yml playbooks/deploy-sealtiel.yml
1. Verify by hitting:

        http://<host>:9003/api/v2/ping
1. Verify that we can log in to RabbitMQ management UI using the above credentials.
 
        http://<host>:15672 / domain for RabbitMQ management UI

### I. Deploying Sandalphon

1. Put the IP address of the machine hosting Sandalphon, in the `[sandalphon]` group in `hosts`.
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/deploy-sandalphon.yml
1. Verify by opening:
        
        http://<host>:9002 / domain for Sandalphon
1. Verify that we can log in.

### J. Deploying Uriel

1. Put the IP address of the machine hosting Uriel, in the `[uriel]` group in `hosts`.
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/migrate-uriel.yml
        ansible-playbook -e @dist/env.yml playbooks/deploy-uriel.yml
1. Verify by hitting:

        http://<host>:9004/api/v2/ping

### K. Deploying Gabriel

1. Put the IP address(es) of the machine(s) hosting Gabriel, in the `[gabriel]` group in `hosts`.
1. In `env.yml`, modify the following config:
   - `gabriel_grading_numWorkerThreads`
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/provision-gabriel.yml
        ansible-playbook -e @dist/env.yml playbooks/deploy-gabriel.yml
