## VM requirements

First, we need to decide on how many VMs we need. Below are some choices.

### Minimum setup

- 1 VM for everything.
  * At least 8 GB of RAM is recommended.

### OK setup

- 1 VM for Jophiel, Raphael, Sealtiel, RabbitMQ, Uriel.
- 1 VM for database, Sandalphon, Gabriel.
  * Gabriel can directly access test case files as it lives in the same machine as Sandalphon.

### Best setup

- 1 VM for Jophiel, Raphael, Sealtiel, RabbitMQ.
- 1 VM for database, Sandalphon.
- One or more VMs for Gabriels.
  * Need to rsync test cases to all Gabriel VMs.

In this doc, it is assumed that we use [DigitalOcean droplets](https://www.digitalocean.com/products/droplets/) for hosting Judgels.

## Deployment

The recommended installation of Judgels is using Docker images, deployed via [Ansible](https://www.ansible.com/).

The steps below explain how to deploy Judgels with basic configurations, with primary use case of conducting a contest.

### A. Creating deployment directory

1. Clone this repository (https://github.com/ia-toki/judgels).
1. Go to `deployment/ansible`.
1. Copy the directory `dist-example` somewhere else and rename. Let's say we copy it and rename as `~/judgels-deployment`.
1. Create a symbolic link:

        ln -s ~/judgels-deployment dist

This directory consists of two files: `hosts` and `env.yml`. They describe the parameters of a Judgels deployment.
- `hosts` is an [Ansible repository](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html) describing the VMs to which Judgels is to be deployed.
- `env.yml` is a file containing environment variables, which will be used in for Ansible playbook [roles](https://github.com/ia-toki/judgels/tree/master/deployment/ansible/roles) during deployment.

It is recommended to track this deployment directory in a version control as the source of truth of our Judgels deployment.

We will complete the values in both files in the next steps.

### B. Setting up NGINX and subdomains

[WIP]

### C. Provisioning droplets

1. Put the IP address of the all participating droplets, one in a line, in the `[judgels]` group in `hosts`.
1. In `deployment/ansible`, Run
   
        ansible-playbook -e @dist/env.yml playbooks/provision-droplet.yml

### D. Deploying database (MySQL + phpMyAdmin)

1. Put the IP address of the droplet hosting database, in the `[database]` group in `hosts`.
1. In `env.yml`, modify the following config:
   - `db_root_password`
   - `db_username`
   - `db_password`
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/deploy-database.yml
1. phpMyAdmin can be accessed at port `:8080`.

### E. Deploying Jophiel

1. Put the IP address of the droplet hosting Jophiel, in the `[jophiel]` group in `hosts`.
1. In `env.yml`, modify the following config:
   - `jophiel_superadminCreator_initialPassword`
1. Run
   
        ansible-playbook -e @dist/env.yml playbooks/migrate-jophiel.yml
        ansible-playbook -e @dist/env.yml playbooks/deploy-jophiel.yml
1. Verify by hitting:

        http://<host>:9001/api/v2/ping

