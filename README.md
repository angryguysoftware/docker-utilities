# docker-utilities

Docker-based infrastructure and CI/CD tooling for the SportsMatching platform.

## Repository Structure

```
docker-utilities/
└── jenkins-ci/          # Jenkins CI server for Android builds
    ├── Dockerfile
    ├── docker-compose.yml
    ├── Jenkinsfile
    ├── plugins.txt
    └── README.md
```

## Platform Overview

```mermaid
graph TD
    DU[docker-utilities]
    JCI[jenkins-ci]
    SMA[SportsMatching-Android]
    MOD[SMAndroidModules]
    APK[APK Artifacts]

    DU --> JCI
    JCI -->|builds| SMA
    JCI -->|checks out| MOD
    SMA -->|composite build| MOD
    JCI -->|archives| APK
```

## Utilities

| Directory | Purpose |
|---|---|
| [`jenkins-ci`](jenkins-ci/README.md) | Jenkins CI server with Android SDK for building and testing the Android app |

## Related Repositories

- **SportsMatching-Android** — main Android application (`com.hooligansoftware.sportmatching`)
- **SMAndroidModules** — shared Android library modules (`:auth`, `:network`), included as a composite build
