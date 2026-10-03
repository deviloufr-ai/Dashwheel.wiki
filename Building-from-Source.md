# Building from source

## Toolchain

| Tool | Version |
|---|---|
| Android Gradle Plugin | 8.13.2 |
| Gradle | 8.13 |
| Kotlin | 2.1.0 (+ Compose compiler plugin) |
| compileSdk / targetSdk / minSdk | 35 / 34 / 29 |
| **JDK for Gradle** | **17–21** (not 25) |

If Android Studio says *Java 25 is not supported*: Settings → Build Tools → Gradle → **Gradle JDK** → download 21, re-sync.

## Modules

| Module | |
|---|---|
| `app/` | The launcher |
| `companion/` | The phone app |
| `link/` | Shared protocol: messages, pairing, encrypted channel, car-photo engine (plain Kotlin, unit-tested) |
| `display/` | The Raspberry Pi second-screen service (plain JVM) |
| `tools/` | Pi installer, translation check, marketing screenshots, car-pack baker |

## Build

```sh
gradle wrapper --gradle-version 8.13   # once: the wrapper jar isn't committed
./gradlew assembleDebug                # launcher + companion
./gradlew test                         # unit tests
./gradlew :display:installDist         # the Pi service
```

## CI and releases

- `.github/workflows/build.yml` builds the release APKs on every push to `main` and publishes a GitHub Release `v1.0.<run number>`; the commit messages become the release notes.
- `.github/workflows/lint.yml` runs Android Lint and the unit tests.

## Release signing (needed for updates)

An update installs only over an APK signed with the same key. Add these repository secrets so CI signs with a stable key:

```sh
keytool -genkeypair -v -keystore release.keystore -alias openauto -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 release.keystore > release.keystore.b64
```

`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`openauto`), `KEY_PASSWORD`. Without them CI falls back to a debug key.
