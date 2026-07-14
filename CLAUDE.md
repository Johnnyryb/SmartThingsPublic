# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

SmartThingsPublic is the public collection of **SmartApps** and **Device Type Handlers (DTHs)** for the legacy SmartThings Groovy IDE platform. Every file is an independent Groovy script that either:

- controls one kind of physical device (a **DTH**, under `devicetypes/`), or
- implements an automation/integration (a **SmartApp**, under `smartapps/`).

There is no shared application runtime in this repo — the platform runtime, capability definitions, and Z-Wave/Zigbee libraries are private dependencies (`smartthings:appengine-*`) pulled from SmartThings' Artifactory. Each `.groovy` file is otherwise self-contained.

## Repository layout

```
devicetypes/<namespace>/<device-name>.src/<device-name>.groovy
smartapps/<namespace>/<app-name>.src/<app-name>.groovy
```

- `<namespace>` is an author/organization directory (e.g. `smartthings`, `fibargroup`, `qubino`, `curb`) and must match the `namespace:` value inside that file's `metadata`/`definition` block.
- `smartthings` is the official, SmartThings-authored namespace; every other namespace directory is a third-party/community contribution folder.
- Each device or app lives in its own `*.src/` directory containing a single `.groovy` file (occasionally with sibling child-device handlers, e.g. `child-switch.src`).
- `devicetypes/smartthings/testing/` contains "simulated-*" DTHs used for testing automations without real hardware.

When asked to add or modify a device/app, find or create the file under the correct namespace directory following this exact path convention — don't invent a different structure.

## Code conventions

- Every file starts with the Apache 2.0 license header comment.
- DTH files define a `metadata { definition(...) { capability ...; command ...; fingerprint ... } tiles(scale: 2) {...} }` block. Key lifecycle methods: `installed()`, `updated()`, `parse(String description)` (decodes raw Z-Wave/Zigbee messages), and per-command-class `zwaveEvent(cmd)` overloads dispatched by argument type. `ping()`/`healthPoll()` back the Device Health "check-in" feature.
- SmartApp files define `definition(name:, namespace:, author:, description:, category:, iconUrl:, iconX2Url:, ...)` plus a `preferences { page ... }` block with `installed()`/`updated()` and `subscribe(...)` event handlers.
- The `namespace:` and `name:` fields inside a file are what SmartThings uses to identify it — keep them consistent with the containing directory.
- Running `./gradlew configure` (see below) sets up a git filter that unexpands leading spaces to tabs on merge for `.groovy` files, so indentation in this codebase is tab-based.

## Build / verify commands

Build is Gradle 2.10 via the wrapper (`./gradlew`). `build.gradle` defines two Groovy source sets, `devicetypes` (`srcDirs = ['devicetypes']`) and `smartapps` (`srcDirs = ['smartapps']`), each compiled against private SmartThings/JFrog Artifactory dependencies.

**Gradle commands require Artifactory credentials** (they are not public), passed as project properties:

```
./gradlew check -PsmartThingsArtifactoryUserName=<user> -PsmartThingsArtifactoryPassword=<pass>
./gradlew compileSmartappsGroovy compileDevicetypesGroovy -PsmartThingsArtifactoryUserName=<user> -PsmartThingsArtifactoryPassword=<pass>
```

This is exactly what CircleCI (`.circleci/config.yml`, `build` job) runs — `check` first, then explicit compilation of both source sets. Without valid credentials these tasks will fail to resolve dependencies, so a plain `./gradlew build` will not work in an unconfigured/offline environment.

There is **no unit test suite** in this repo — "testing" here means successful Groovy compilation, not behavioral tests.

**Local pre-commit check (no credentials needed):** `.githooks/pre-commit` runs `groovyc` directly against every staged `.groovy` file to catch syntax errors before a commit is accepted. To check a single file the same way the hook does:

```
groovyc path/to/file.groovy
```

To install the hook and the tab/space merge filter, run:

```
./gradlew configure
```

(`./gradlew unconfigure` reverses it.) `core.hooksPath` is not set by default in a fresh clone.

Deploy tasks (`deployArchives`, `slackSendMessage`) only run in CI (`deploy-dev`/`deploy-stage`/`deploy-accept` jobs gated on the `master`/`staging`/`acceptance` branches) and are not relevant to local development.
