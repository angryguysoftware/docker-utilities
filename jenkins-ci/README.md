# jenkins-ci

Jenkins CI server for building, testing, and packaging the SportsMatching Android app.

## Stack

| Component | Version |
|---|---|
| Jenkins | LTS (JDK 21) |
| Android SDK | platform-34, build-tools 34.0.0 |
| Java | 21 |

## Architecture

```mermaid
graph LR
    subgraph Host
        DC[docker compose]
        VOL[(jenkins_home\nvolume)]
    end

    subgraph Jenkins Container
        JK[Jenkins :8080]
        SDK[Android SDK\n/opt/android-sdk]
        GRADLE[Gradle cache\n~/.gradle]
    end

    subgraph Source Repos
        SMA[SportsMatching-Android]
        MOD[SMAndroidModules]
    end

    DC --> JK
    JK <--> VOL
    JK -->|checkout| SMA
    JK -->|checkout| MOD
    JK -->|build| SDK
    JK -->|cache| GRADLE
```

## Prerequisites

- Docker and Docker Compose installed
- Access to both `SportsMatching-Android` and `SMAndroidModules` repositories
- The following secrets available to add as Jenkins credentials (see [Credentials Setup](#credentials-setup))

## Getting Started

**1. Build and start Jenkins:**

```bash
cd jenkins-ci
docker compose up -d
```

First run downloads the Android SDK and installs plugins — this takes several minutes.

**2. Open Jenkins:** http://localhost:8080

**3. Set the modules repo URL** (Manage Jenkins → System → Global properties → Environment variables):

| Name | Value |
|---|---|
| `SM_ANDROID_MODULES_REPO_URL` | `https://github.com/YOUR_ORG/SMAndroidModules.git` |

**4. Add credentials** — see [Credentials Setup](#credentials-setup) below.

**5. Create a Pipeline job** pointing to this `Jenkinsfile`.

## Pipeline

```mermaid
flowchart TD
    A([Start]) --> B[Checkout]
    B --> C[Setup\nlocal.properties +\ngoogle-services.json]
    C --> D{release build?}
    D -- yes --> E[Configure Signing\nkeystore injection]
    D -- no --> F
    E --> F[Unit Tests]
    F --> G[Lint]
    G --> H[Build APK]
    H --> I([Archive APK])

    F -->|always| JU[Publish JUnit results]
    G -->|always| LR[Publish Lint report]
    H -->|always| CW[Clean Workspace]
```

### Build Parameters

| Parameter | Options | Default |
|---|---|---|
| `FLAVOR` | `dev`, `prod` | `dev` |
| `BUILD_TYPE` | `debug`, `release` | `debug` |

These combine to produce a Gradle task, e.g. `FLAVOR=dev` + `BUILD_TYPE=debug` → `assembleDevDebug`.

### Workspace Layout

Both repos are checked out side-by-side so that `SportsMatching-Android/settings.gradle.kts`'s `includeBuild("../SMAndroidModules")` resolves correctly:

```
$WORKSPACE/
├── SportsMatching-Android/   ← main project (checkout scm)
└── SMAndroidModules/         ← composite build modules
```

## Credentials Setup

Add all credentials at **Manage Jenkins → Credentials → System → Global credentials**.

### Always Required

| Credential ID | Type | Description |
|---|---|---|
| `github-credentials` | Username & password (or SSH key) | Access to both repos |
| `MAPS_API_KEY` | Secret text | Google Maps API key |
| `GOOGLE_WEB_CLIENT_ID` | Secret text | Google Sign-In web client ID |
| `GOOGLE_SERVICES_JSON` | Secret file | Firebase `google-services.json` |

### Release Builds Only

| Credential ID | Type | Description |
|---|---|---|
| `ANDROID_KEYSTORE` | Secret file | Release keystore (`.jks` / `.keystore`) |
| `ANDROID_KEYSTORE_PASSWORD` | Secret text | Keystore password |
| `ANDROID_KEY_ALIAS` | Secret text | Key alias |
| `ANDROID_KEY_PASSWORD` | Secret text | Key password |

> **Note:** The `Configure Signing` stage writes keystore properties into `local.properties`. Your `app/build.gradle.kts` will need a `signingConfigs` block that reads `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD` from that file before release builds will sign correctly.

## Useful Commands

```bash
# Start
docker compose up -d

# Stop
docker compose down

# View logs
docker compose logs -f

# Rebuild image (after Dockerfile changes)
docker compose build --no-cache

# Open a shell in the container
docker exec -it jenkins-android-ci bash
```

## Troubleshooting

**Plugin install fails during image build**
The `jenkins-plugin-cli` requires network access. Run `docker compose build` with internet connectivity.

**`sdkmanager` not found**
The `PATH` in the container includes `/opt/android-sdk/cmdline-tools/latest/bin`. If a pipeline step can't find it, ensure the build agent is the same container (not a remote agent without the SDK).

**Composite build not resolving SMAndroidModules**
Confirm `SM_ANDROID_MODULES_REPO_URL` is set in Jenkins global env vars and the `github-credentials` credential has read access to that repo.

**Out of disk space**
Gradle caches accumulate inside the `jenkins_home` volume. Run `docker exec -it jenkins-android-ci ./gradlew --stop` then prune old cache directories under `/var/jenkins_home/.gradle/caches`.
