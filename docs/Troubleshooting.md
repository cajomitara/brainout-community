## Run configurations not available

1. Close project
2. Delete `.idea`
3. Run `./gradlew idea` in root folder
4. Open project using `brainout.ipr` file

## Class not found in module

![](ModuleError.png)

1. Set `brainout.[modulename]` to `brainout.[modulename].main`
2. Repeat with each run configuration.
3. Click `Apply`

## "…dxRuntimeException: Error reading file: mainmenu…"
Make sure you have run the create data script successfully.
Check if all dependencies are installed correctly.

Run `./gradlew make_data` on Linux or macOS, or `.\gradlew.bat make_data` on Windows.
The root Gradle script bootstraps Python 3.10 and the project-specific hjson fork.
If setup fails, inspect the first failing task with `--info --stacktrace` and
check access to the configured Python archive and Git repositories.
