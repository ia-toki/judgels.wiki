This section explains how to set up VS Code for local Judgels development.

## Setting up VS Code project

1. Open VS Code.
1. Open the `judgels` directory. The project should now be ready.
1. A pop-up will appear: "Do you want to install the recommended extensions from Prettier, Red Hat and others for this repository?".
   - Click Install.
   - This will install the recommended extensions from `.vsode/extensions.json`.

## Notes for Java projects

- Some of our backend libraries (Immutables, Dagger 2, Hibernate Static Metamodel) will generate classes during compilation (e.g. `judgels.jophiel.api.user.ImmutableUser`). Currently, VS Code won't do this automatically.
  - So, initially, you need to run this in the terminal:
      ```
      cd judgels-backends
      ./gradlew compileJava
      ```
  - If you modify the fields in such classes, you will also need to manually run the above from the terminal so that the classes are generated again.
- If you modify dependencies (in `.gradle` files), you might need to restart VS Code so that the Gradle extension fetches the new dependencies.