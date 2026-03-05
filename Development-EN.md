## Build & Development

This page explains how to build AuthWithQq from source and outlines the basics of extending it.

---

## 1. Project Structure & Build Tooling

- Build tool: **Gradle**
- Key files:
  - `build.gradle`
  - `gradlew` / `gradlew.bat` (Gradle Wrapper)

From `build.gradle` you can see:

- The project targets **Java 21**;
- It depends on Paper API (e.g. `io.papermc.paper:paper-api:1.21.1-R0.1-SNAPSHOT`);
- It uses the Shadow plugin (`shadowJar`) to build the final plugin JAR and disables the default `jar` task.

---

## 2. Setting Up a Development Environment

1. **Install JDK**
   - Install **JDK 21 or newer**;
   - Set `JAVA_HOME` and ensure your `PATH` points to the correct Java version.

2. **Get the Source Code**
   - Clone the repository:
     - `git clone <repo-url>`
   - Or download a ZIP from GitHub and extract it.

3. **Import into an IDE**
   - Recommended IDEs:
     - IntelliJ IDEA (highly recommended);
     - Eclipse / VS Code with Gradle support.
   - Import the project as a Gradle project and wait for dependencies to resolve.

---

## 3. Building with Gradle

From the project root, run:

```bash
./gradlew build
```

On Windows you can also use:

```bash
gradlew.bat build
```

After a successful build:

- The plugin JAR will be located in:
  - `build/libs/`
- Typical filename:
  - `AuthWithQq-1.11-SNAPSHOT.jar` (depends on the `version` in `build.gradle`).

Copy this JAR into your Minecraft server’s `plugins` directory to deploy.

---

## 4. Shadow JAR & Release

`build.gradle` configures the Shadow plugin roughly like this:

- `shadowJar`:
  - sets an empty classifier (so it becomes the main JAR);
  - relocates certain dependencies (e.g. `io.papermc.lib` → `shadow.io.papermc.paperlib`).
- The default `jar` task is disabled and `assemble` depends on `shadowJar`.

Effectively:

- Running `build` produces a ready‑to‑deploy plugin JAR with shaded dependencies.

There is also a `release` task which can rename the final JAR when the version is not a `-SNAPSHOT`, which you may use according to your own release flow.

---

## 5. Targeting Older Server Versions

If you want to run AuthWithQq on older Minecraft versions (e.g. 1.16.5, 1.12.2), you will typically need to:

1. Adjust the Paper API dependency in `build.gradle`:
   - Replace `1.21.1-R0.1-SNAPSHOT` with a version matching your target server.
2. Fix compilation errors caused by API differences:
   - Some newer APIs may not exist on older versions;
   - You may need conditional code or alternative APIs.
3. Rebuild the plugin and test it thoroughly on a dedicated test server.

> Warning: do not deploy untested down‑version builds directly to production servers.

---

## 6. Code Quality & Static Analysis

The project uses:

- **Checkstyle** for style checks;
- **SpotBugs** (+ **FindSecBugs**) for static analysis and security checks.

Some tasks may be temporarily disabled (e.g. `spotbugsMain.enabled = false`), but you can re‑enable them if desired.

Before submitting changes, it’s a good practice to:

- Ensure the project compiles successfully;
- Run unit tests (if present);
- Fix or at least review severe Checkstyle/SpotBugs findings.

---

## 7. Contributing

If you want to contribute new features or improvements, a typical workflow is:

1. Fork the repository on GitHub;
2. Create a feature branch locally;
3. Implement your changes;
4. Run `./gradlew build` to ensure everything compiles;
5. Manually test core features related to your changes;
6. Open a Pull Request (PR) with:
   - a clear description of what you changed;
   - mentions of which modules/features are affected.

Also follow any existing project guidelines:

- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`

to keep collaboration smooth and friendly.

