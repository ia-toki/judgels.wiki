This sections explains how to set up IDE for local backend development.

- [Prerequisites](#prerequisites)
- [Setting up IDEA project](#setting-up-idea-project)
- [Running server from IDEA](#running-server-from-idea)
- [Miscellaneous](#miscellaneous)

## Prerequisites

We highly recommend using IntelliJ IDEA. This section will only cover setup on IDEA.

The following steps were tested on IntelliJ IDEA 2023.1.2 Community Edition.

## Setting up IDEA project

1. Inside the backends directory (`judgels-backends`), generate a new IDEA project:
   ```
   ./gradlew idea
   ```
1. Open IDEA, then open the generated project file `judgels-backends/judgels-backends.ipr`.
1. When this Gradle popup appears, click the "Load Gradle Project" button.

   ![](images/link-gradle.png)
1. Some of our libraries (Immutables, Dagger 2, Hibernate Static Metamodel) will generate classes during compilation (e.g. `judgels.jophiel.api.user.ImmutableUser`). This needs to be also enabled in IDEA. Open **Preferences**, go to **Build, Execution, Deployment** -> **Compiler** -> **Annotation Processors**, then set the following options:

   ![](images/annotation-preprocessors.png)
1. Try building the project by clicking **Build** -> **Rebuild Project**. If the build succeeded, you're all set!

## Running server from IDEA

You can run or debug the server directly from IDEA, by clicking e.g. **Run** -> **Run...** -> **jophiel-dist-run**. It is usually faster than running from terminal.

## Miscellaneous

1. If you add a new dependency (in one of the `build.gradle`s), run `./gradlew idea` again to download the JARs and to tell IDEA to pick up the new dependency.
1. If you write a new class with Immutables/Dagger/Hibernate annotations, hit **Build** -> **Rebuild Project** again to generate the corresponding classes.
1. **IMPORTANT**: If you have compilation errors, the annotation preprocessing won't be run, so you may get too many compilation errors related to generated classes being not found. There is no workaround yet.
