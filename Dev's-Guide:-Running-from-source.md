This page explains how to run Judgels locally from source.

- [Prerequisites](#prerequisites)
- [Running the server app](#running-the-server-app)
- [Importing sample data](#importing-sample-data)
- [Running the client app](#running-the-client-app)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- [Java 8/11 JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [MySQL 8](https://dev.mysql.com/downloads/installer/)
- [Yarn 1.3+](https://yarnpkg.com/lang/en/docs/install)

## Running the server app

1. Go to `judgels-backends/judgels-server-app`.
1. Copy the example config file:
   ```
   cp var/conf/judgels-server.yml.example var/conf/judgels-server.yml
   ```
1. Create a new local MySQL database called `judgels`.
1. Open the config file `var/conf/judgels-server.yml`.
1. Under `database:`, modify `user` and `password` as necessary so that we can connect to the `judgels` database.
1. Run database migration:
   ```
   ../gradlew dbMigrate
   ```
1. Verify that there are new tables generated in the database.
1. Finally, run the server app:
   ```
   ../gradlew run
   ```
1. Verify that we can open the server admin app at `http://localhost:9101`.
1. Verify that we can log in as the default superadmin user (username: `superadmin`, password: `superadmin`).

## Importing sample data

1. Import the sample SQL data from `seeds/judgels.sql` to the `judgels` database.
1. Still in `judgels-backends/judgels-server-app`, untar the `*.tar.gz` files from `seeds/` to `var/data`:
   ```
   tar -xf ../../seeds/problems.tar.gz -C var/data/
   tar -xf ../../seeds/lessons.tar.gz -C var/data/
   tar -xf ../../seeds/submissions.tar.gz -C var/data/
   ```

The seed data contains:

- 6 users with the following usernames: `andi`, `budi`, `caca`, `dudi`, `emir`, `fuad`. Passwords are equal to the usernames.
- Sample problems, lessons, and submissions data.

## Running the client app

1. Go to `judgels-client`.
1. Copy the example config:
   ```
   cp public/var/conf/judgels-client.js.example public/var/conf/judgels-client.js
   ```
1. (Optional) If you are developing for TLX, open the config file (`public/var/conf/judgels-client.js`) and change `window.conf.mode` to `TLX`.
1. Install client app dependencies:
   ```
   yarn install
   ```
1. Finally, run the client app:
   ```
   yarn start
   ```
1. Verify that we can open the client app at `http://localhost:3000`.

Congratulations, you have successfully run Judgels from source!

## Troubleshooting

 * `Error: EMFILE: too many open files, watch` on macOS when running `yarn test`
   - To fix this, run:
     ```
     brew install watchman
     ```
     See https://github.com/facebook/create-react-app/issues/4540 for more details.

 * `error: method transform in class Lists cannot be applied to given types` when running `./gradlew check`
   - This is compilation error when using Java version `1.8.0_25`, not sure which exact minimum version that compiles successfully but Java version `1.8.0_201` works.