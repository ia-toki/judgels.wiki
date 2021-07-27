This section explains how to run the Judgels platform locally from source, with default configuration. This is a good starting point for new developers to ensure that they can run Judgels on their machine.

- [Prerequisites](#prerequisites)
- [Setting up backend project](#setting-up-backend-project)
- [Setting up Jophiel](#setting-up-jophiel)
- [Setting up Uriel](#setting-up-uriel)
- [Setting up Jerahmeel](#setting-up-jerahmeel)
- [Setting up Sandalphon](#setting-up-sandalphon)
- [Importing seed data](#importing-seed-data)
- [Setting up frontend project](#setting-up-frontend-project)
- [Running the microservices](#running-the-microservices)
- [Miscellaneous](#miscellaneous)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- [Java 8/11 JDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [MySQL 8](https://dev.mysql.com/downloads/installer/)
- [Yarn 1.3+](https://yarnpkg.com/lang/en/docs/install)
- [Docker](https://www.docker.com/products/docker-desktop)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download)
  - Community Edition is sufficient.

## Setting up backend project

1. Go to the backend directory (`judgels-backends`).
1. Run: `./gradlew check`

   This will download all required JAR dependencies, and run all unit and integration tests. Note that it may take quite a while for the first time.

1. Make sure the tests pass before moving on to the next sections.
1. Create a new local database called `judgels`.

## Setting up Jophiel

1. Go to Jophiel directory (`judgels-backends/jophiel`).
1. Copy the example config:

       cp jophiel-dist/var/conf/jophiel.yml.example jophiel-dist/var/conf/jophiel.yml

1. Open the config file `jophiel-dist/var/conf/jophiel.yml`.
1. Under `database:`, modify `url`, `user`, and `password` as necessary.
1. Run database migration: `../gradlew dbMigrate`.
1. Verify that there are tables generated in the database.

## Setting up Uriel

The steps are similar to Jophiel's above. Just replace all occurrences of `jophiel` to `uriel`.

## Setting up Jerahmeel

The steps are similar to Jophiel's above. Just replace all occurrences of `jophiel` to `jerahmeel`.

## Setting up Sandalphon

1. Go to Sandalphon directory (`judgels-backends/sandalphon`).
1. Copy the example config:

       cp sandalphon-app/conf/application_default.conf sandalphon-app/conf/application.conf

1. Open the config file `application.conf`.
1. Under `db.default`, modify `url`, `username`, and `password` as necessary.
1. Run Sandalphon server:

   - Go to `judgels-backends/sandalphon`.
   - Run: `../gradlew runPlay`.
   - By default, it will listen to port 9002.
   - Open http://localhost:9002
1. Sandalphon will run the database migration automatically.
1. Verify that there are tables generated in the database.

## Importing seed data

1. Import the seed data (`seeds/judgels.sql`) to the database.
1. Untar the tar.gz files from `seeds/jerahmeel/var/data/*` to `jerahmeel-dist/var/data/`, to be able to see submission files.
1. Untar the tar.gz files from `seeds/sandalphon/var/data/*` to `sandalphon-app/var/data/`, to be able to see problems / lessons.
1. Verify that there data generated in the database.

## Setting up frontend project

1. Go to Raphael directory (`judgels-frontends/raphael`).
1. Copy the example config:

       cp public/var/conf/raphael.js.example public/var/conf/raphael-v4.js

1. Run: `yarn && yarn test`

   This will download all required NPM dependencies and run the tests. Note that it may take quite a while for the first time.

1. Make sure the tests pass before moving on to the next sections.

## Running the microservices

1. Run Jophiel server:

   - Go to `judgels-backends/jophiel`.
   - Run: `../gradlew run`.
   - By default, it will listen to port 9001.
   - To make sure that it is running correctly, hit the version endpoint: `http://localhost:9001/api/v2/version`. It should return the current version string.

1. Similary, run Uriel server. By default, it will listen to port 9004.
1. Similary, run Jerahmeel server. By default, it will listen to port 9005.
1. Run Sandalphon server:

   - Go to `judgels-backends/sandalphon`.
   - Run: `../gradlew runPlay`.
   - By default, it will listen to port 9002.
1. Run Raphael server:

   - Go to `judgels-frontends/raphael`.
   - Run: `yarn start`.
   - By default, it will open your default web browser and navigate to `http://localhost:3000`.

1. Make sure that you can see the Judgels homepage with no errors.
1. Log in to Judgels using superadmin account (username: `superadmin`, password: `superadmin`).
1. Make sure that you can log in successfully.

Congratulations, you have successfully run Judgels from source!

## Miscellaneous

- The seed data contains a `superadmin` and 6 users with the following usernames: `andi`, `budi`, `caca`, `dudi`, `emir`, `fuad`. Passwords are equal to the usernames.

## Troubleshooting

 * `Error: EMFILE: too many open files, watch` on macOS when running `yarn test`
   - To fix this, run:

         brew install watchman

     See https://github.com/facebook/create-react-app/issues/4540 for more details.

 * `error: method transform in class Lists cannot be applied to given types` when running `./gradlew check`
   - This is compilation error when using Java version `1.8.0_25`, not sure which exact minimum version that compiles successfully but Java version `1.8.0_201` works.