This section explains on how to decide on how many (virtual) machines we need. Below are some choices.

## Minimum setup

- 1 VM for everything.
  * At least 16 GB of RAM is recommended.
  * Gabriel can directly access test case files as it lives in the same machine as Sandalphon.
  * Cannot scale Gabriel.

## OK setup

- 1 VM for database, Raphael, Jophiel, Sandalphon, Sealtiel, Uriel, RabbitMQ.
- One or more VMs for Gabriels.
  * Need to rsync test cases to all Gabriel VMs.

## Best setup

- 1 VM for Raphael, Jophiel, Sealtiel, Uriel, RabbitMQ.
- 1 VM for database, Sandalphon.
- One or more VMs for Gabriels.
  * Need to rsync test cases to all Gabriel VMs.
