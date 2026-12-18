# ItemsAdder source build

This repository assembles the source archive from the two binary parts and builds it with GitHub Actions.

## Build

Every push to `main` that changes either source part or the workflow triggers a build. A manual run can also be started from **Actions → Build ItemsAdder → Run workflow**.

The workflow:

1. Joins `itemsadder-source-part-1.bin` and `itemsadder-source-part-2.bin` into `ItemsAdderSRC.zip`.
2. Validates and extracts the ZIP archive.
3. Sets up Java 21 and Gradle.
4. Runs `./gradlew clean build --no-daemon`.
5. Uploads JAR files from `build/libs/` as a workflow artifact.

## Download the JAR

Open the repository's **Actions** tab, select the latest successful **Build ItemsAdder** run, then download the `ItemsAdder-JAR-...` artifact.

Build outputs and the reconstructed ZIP are generated in the runner and are not committed to the repository.

## Source and licensing

Source files are retained as provided. Check the upstream project's license and distribution terms before redistributing source or built binaries.
