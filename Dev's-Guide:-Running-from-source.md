This section explains how to run the Judgels platform locally from source, with default configuration. This is a good starting point for new developers to ensure that they can run Judgels on their machine.

- [Prerequisites](#prerequisites)
- [Setting up backend project](#setting-up-backend-project)
- [Setting up frontend project](#setting-up-frontend-project)
- [Setting up Jophiel](#setting-up-jophiel)
- [Setting up Uriel](#setting-up-uriel)
- [Setting up Jerahmeel](#setting-up-jerahmeel)
- [Running the microservices](#running-the-microservices)
- [Optional: setting up Sandalphon (staging)](#optional-setting-up-sandalphon-staging)
- [Optional: setting up Sandalphon (locally)](#optional-setting-up-sandalphon-locally)
- [Optional: setting up Sealtiel](#optional-setting-up-sealtiel)
- [Miscellaneous](#miscellaneous)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- [Java 8 JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
  - Earlier or later versions of Java might not work.
- [MySQL 5.7](https://dev.mysql.com/downloads/installer/)
  - Earlier or later versions of MySQL might not work.
- [Yarn 1.3+](https://yarnpkg.com/lang/en/docs/install)
- [Docker](https://www.docker.com/products/docker-desktop)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download)
  - Community Edition is sufficient.
## Setting up backend project

1. Go to the backend directory (`judgels-backends`).
1. Run: `./gradlew check`

   This will download all required JAR dependencies, and run all unit and integration tests. Note that it may take quite a while for the first time.

1. Make sure the tests pass before moving on to the next sections (except for Docker errors, see the [Troubleshooting](#troubleshooting) section below). 

## Setting up frontend project

1. Go to Raphael directory (`judgels-frontends/raphael`).
1. Copy the example config:

       cp public/var/conf/raphael.js.example public/var/conf/raphael.js

1. Run: `yarn && yarn test`

   This will download all required NPM dependencies and run the tests. Note that it may take quite a while for the first time.

1. Make sure the tests pass before moving on to the next sections.

## Setting up Jophiel

1. Create a new local database called `judgels_jophiel`.
1. Go to Jophiel directory (`judgels-backends/jophiel`).
1. Copy the example config:

       cp jophiel-dist/var/conf/jophiel.yml.example jophiel-dist/var/conf/jophiel.yml

1. Open the config file `jophiel-dist/var/conf/jophiel.yml`.
1. Under `database:`, modify `url`, `user`, and `password` as necessary.
1. Run database migration: `../gradlew dbMigrate`.
1. Verify that there are tables generated in the database.
1. Go to Judgels repository root.
1. Import the seed data (`seeds/judgels_jophiel.sql`) to the database.
1. Verify that there data generated in the database.

## Setting up Uriel

The steps are similar to Jophiel's above. Just replace all occurrences of `jophiel` to `uriel`.

## Setting up Jerahmeel

The steps are similar to Jophiel's above. Just replace all occurrences of `jophiel` to `jerahmeel`.

Additionally, untar the tar.gz files from `seeds/jerahmeel/var/data/*` to `jerahmeel-dist/var/data/`, to be able to see submission files.

## Running the microservices

1. Run Jophiel server:

   - Go to `judgels-backends/jophiel`.
   - Run: `../gradlew run`.
   - By default, it will listen to port 9001.
   - To make sure that it is running correctly, hit the version endpoint: `http://localhost:9001/api/v2/version`. It should return the current version string.

1. Similary, run Uriel server. By default, it will listen to port 9004.
1. Similary, run Jerahmeel server. By default, it will listen to port 9005.
1. Run Raphael server:

   - Go to `judgels-frontends/raphael`.
   - Run: `yarn start`.
   - By default, it will open your default web browser and navigate to `http://localhost:3000`.

1. Make sure that you can see the Judgels homepage with no errors.
1. Log in to Judgels using superadmin account (username: `superadmin`, password: `superadmin`).
1. Make sure that you can log in successfully.

Congratulations, you have successfully run Judgels from source!

## Optional: setting up Sandalphon (staging)

To be able to view problems, you can connect your Uriel and Jerahmeel to TOKI's staging Sandalphon as follows:

1. Go to Uriel directory (`judgels-backends/uriel`).
1. Open the config file `uriel-dist/var/conf/uriel.yml`.
1. Under `uriel:`, set the `sandalphon:` keys as follows:

       sandalphon:
         baseUrl: https://sandalphon.tlx-staging.toki.id
         clientJid: JIDSACL-uriel
         clientSecret: sandalphon-staging

1. Verify that you can view the problems in the contests.
1. Do the similar steps for Jerahmeel.

## Optional: setting up Sandalphon (locally)

You can also run Sandalphon from source locally.

1. Create a new local database called `judgels_sandalphon`.
1. Go to Sandalphon directory (`judgels-backends/sandalphon`).
1. Copy the example config:

       cp sandalphon-app/conf/application_default.conf sandalphon-app/conf/application.conf

1. Open the config file `application.conf`.
1. Under `db.default`, modify `url`, `username`, and `password` as necessary.
1. Run Sandalphon locally, run `../gradlew runPlay`.
1. To connect Uriel and Sandalphon, edit the config file `judgels-backends/uriel/uriel-dist/var/conf/uriel.yml`. Under `uriel:`, set the `sandalphon:` keys as follows:

       sandalphon:
         baseUrl: https://localhost:9002
         clientJid: JIDSACL-uriel-local
         clientSecret: sandalphon-local

1. Now, you can access Sandalphon at `localhost:9002` to add problem and insert into contest.
1. Do similar steps for Jerahmeel.

## Optional: setting up Sealtiel

To be able to submit solutions, you can connect your Uriel to TOKI's staging Sealtiel as follows:

**NOTE: Sealtiel in staging might be down from time to time for resource saving. These steps MIGHT FAIL.**

1. Go to Uriel directory (`judgels-backends/uriel`).
1. Open the config file `uriel-dist/var/conf/uriel.yml`.
1. Under `uriel:`, set the `sealtiel:` keys as follows:

       sealtiel:
         baseUrl: https://sealtiel.tlx-staging.toki.id
         clientJid: JIDSECL-uriel
         clientSecret: sealtiel-staging

1. Verify that you can submit solutions in the contests.
1. Do similar steps for Jerahmeel.

## Miscellaneous

- The seed data contains a `superadmin` and 6 users with the following usernames: `andi`, `budi`, `caca`, `dudi`, `emir`, `fuad`. Passwords are equal to the usernames.

## Troubleshooting

 * `Error: EMFILE: too many open files, watch` on macOS when running `yarn test`
   - To fix this, run:

         brew install watchman

     See https://github.com/facebook/create-react-app/issues/4540 for more details.

 * `java.lang.IllegalStateException: Could not find a valid Docker environment.` when running `./gradlew check`
   - This is due to the Docker not set up yet. Docker is required for running Sealtiel integration tests. This is not blocking if you don't want to install Docker.

 * `java.sql.SQLException: Unable to load authentication plugin 'caching_sha2_password'.` when running `../gradlew dbMigrate`
   - Please make sure that you are using MySQL 5.7 (and not later versions)
   - Or, follow this guide: https://stackoverflow.com/a/50433762

 * `error: method transform in class Lists cannot be applied to given types` when running `./gradlew check`
   - This is compilation error when using Java version `1.8.0_25`, not sure which exact minimum version that compiles successfully but Java version `1.8.0_201` works.