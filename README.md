# Pharen SDK for Android (public beta)

The Pharen SDK is an Android library for app telemetry, crash reporting, and customer feedback. It supports Android 6.0 (API 23) and later. The Gradle examples below use Kotlin DSL.

**This is a beta.** A beta version can change in any release, and it is outside the [SDK support](https://www.pharen.ai/docs/sdk-support) window. This repository is removed after the first stable release, and a build still on a beta stops resolving once its Gradle cache clears. When the stable release is published, move to it.

Read the [Pharen SDK License](LICENSE.md) and the [legal text supplied with this release](LEGAL-TERMS.txt) before using the SDK. Both files are also in the Maven ZIP attached to each release.

## Compared with the iOS SDK

Version 0.7.0-beta.1 is closest to version 2.4 of the [Pharen SDK for iOS](https://github.com/pharen-ai/pharen-sdk-swift).

**In both:**
- Consent purposes, sessions, analytics and performance events.
- Crash reports and handled errors, with breadcrumbs for handled errors and uncaught exceptions.
- The feedback forms, NPS and CSAT surveys, rating prompts and app notices.
- Reports that can carry screenshots, recordings, device details, your app's log and the steps the person took.
- Remote configuration, deep links, push registration and storage reporting.

**Also here, from iOS 2.5:** Take photo on the report form, and a test crash in the developer panel.

**Different on Android:**
- Your app's recent network requests join a report through the OkHttp companion, or through your own call for another HTTP client.
- Jetpack Compose support is a companion of its own.
- Crashes in native code are reported with their frames on Android 12 and later, and a hang that ends the app on Android 11 and later.

**The main parts of the iOS SDK (2.5) that this version does not have:**
- Request headers and bodies in a report, and recording requests without adding a listener to your client.
- Names for the controls a person taps, where they are drawn with Compose.
- Cropping a picture before sending it, or editing one with buttons instead of dragging.
- A subcategory on a report your app opens.

## Set up with the command-line tool

The [Pharen command-line tool](https://www.pharen.ai/docs/cli), version 0.8.0 or later, sets up an Android project in one command. Install it, then run setup from the project's root directory:

```sh
npm install -g @pharen-ai/cli
pharen setup android
```

Setup reads the project through its Gradle wrapper, signs you in at a terminal if you are not signed in, and finds your app by its application ID (`--create-app` registers it). It shows every change before making it and asks once. It then:
- adds the beta's Maven repository and the Pharen Gradle plugin, as below, or prints the lines to add where a build file is not in its usual form;
- mints a test ingest key and writes it into `pharen.properties`;
- adds `pharen.local.properties` to `.gitignore` if it is not there.

If your Pharen organization has not been approved yet, run `pharen setup android --evaluation` instead. You confirm it in your browser, the key goes only into `pharen.local.properties` for debug builds, and release builds run with Pharen off.

Then [start the SDK](#start-the-sdk), run a debug build, and check that its first event arrives:

```sh
pharen verify --wait
```

Setup's key is a test key: its data goes to a test environment. Release builds send to your live environment with a live key. `pharen apps go-live show` lists what the app needs before it can have one, such as a paid plan. When it is ready, run `pharen ingest-keys create --environment live` in the app's directory. It writes the live key into `pharen.properties` for your release builds, or tells you which entries to add if writing it would change another build.

## Set up by hand

Add the beta's Maven repository to `settings.gradle.kts`, twice: once for the plugin and once for the SDK. Keep any repositories your project already uses.

```kotlin
pluginManagement {
    repositories {
        maven {
            url = uri("https://pharen-ai.github.io/pharen-sdk-android-beta/maven")
            content { includeGroupAndSubgroups("ai.pharen") }
        }
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositories {
        maven {
            url = uri("https://pharen-ai.github.io/pharen-sdk-android-beta/maven")
            content { includeGroupAndSubgroups("ai.pharen") }
        }
        google()
        mavenCentral()
    }
}
```

The repository needs no account or token. Use `includeGroupAndSubgroups` (Gradle 8.1 or later) rather than `includeGroup`, so the filter also matches the plugin's own Gradle id. The plugin needs Android Gradle Plugin 8.5 or later, and fails the build with an older one.

Apply the plugin in the app module's `build.gradle.kts`.

```kotlin
plugins {
    id("com.android.application")
    id("ai.pharen.gradle") version "0.7.0-beta.1"
}
```

The plugin adds the SDK at its own version. Declare a companion without a version and it takes the same one; a version you write that is higher than the plugin's fails the build and names both, and a lower one is raised to the plugin's.

```kotlin
dependencies {
    // Play In-App Review. Brings in the core SDK and exposes PharenPlayRatingPrompter.
    implementation("ai.pharen:sdk-android-play")
    // DNS and TLS timing on the SDK's requests, with your own OkHttp runtime.
    implementation("ai.pharen:sdk-android-okhttp")
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    // Modifier.pharenPrivacyMask() and screen names for Jetpack Compose. Needs Compose UI 1.6.8 or later.
    implementation("ai.pharen:sdk-android-compose")
}
```

### Ingest keys

Add a `pharen.properties` file beside `settings.gradle.kts` and commit it: an ingest key is a client key, safe to ship in the app. Mint each key with the command-line tool, signed in with `pharen auth login`: `pharen ingest-keys create --environment <name> --platform android --identifier <application ID>` names the app by the application ID its project carries, registering it if it is new, and shows the key once. The console lists the keys you have.

```properties
# For every variant:
ingestKey=<your test key>
# A variant, product flavor or build type name overrides it:
ingestKey.release=<your live key>
appEnvironment.debug=staging
```

A comment takes its own line: in a properties file, a `#` after a value is part of the value. An entry named for a variant (`ingestKey.freeRelease`) wins over every other; otherwise exactly one entry named for a flavor or build type wins, and two matching entries fail the build and name both; otherwise the bare entry applies. Put values that must stay on your machine in `pharen.local.properties`, which you keep out of version control: an entry of the same name there wins.

Once a `pharen.properties` is committed, a release build with no key fails with the entry to add, because the SDK would start switched off in production. To build a variant with Pharen off on purpose, give it an empty entry:

```properties
ingestKey.release=
```

#### Several application modules

When your build has more than one application module, give each its own `pharen.properties` (and `pharen.local.properties`) in that module's directory, such as `wear/pharen.properties`. A module's variants read its own files first, with the same rules as above. An ingest key belongs to one app, so a module with a key file of its own does not take an `ingestKey` from the root: a release variant of that module with no key fails and names the module's `pharen.properties` as the file to add the entry to, instead of shipping another app's key. A module with no key file reads the root's, and `appEnvironment` and `ingestBaseUrl` fall back to the root's files wherever the module's files do not set them (an empty entry counts as set). A project with one application module keeps one `pharen.properties` beside `settings.gradle.kts`.

Keep every `pharen.local.properties` out of version control, at any depth, with this line in your `.gitignore`:

```gitignore
**/pharen.local.properties
```

## Start the SDK

Declare `android.permission.INTERNET` in your app manifest. In your `Application.onCreate()`, start the SDK with the consent purposes your app collects. The key comes from the build and the consent decision stays in code you review.

```kotlin
import ai.pharen.sdk.Pharen
import ai.pharen.sdk.contracts.PharenConsentPurpose

Pharen.start(this, granting = setOf(PharenConsentPurpose.TELEMETRY, PharenConsentPurpose.BEHAVIORAL))
```

With the OkHttp companion, import `ai.pharen.sdk.okhttp.PharenOkHttp` and call `PharenOkHttp.start(this, granting = setOf(...))` in place of `Pharen.start`.

## Crash symbols

For a build that minifies code, the plugin names the build's R8 mapping so a crash can find it. `pharenUploadSymbols<Variant>` (for example `pharenUploadSymbolsRelease`) uploads the mapping and the native symbols with the [Pharen command-line tool](https://www.pharen.ai/docs/cli), version 0.8.0 or later, which must be installed and signed in (`pharen auth login`, or `PHAREN_AUTH_TOKEN` in CI). To upload on every assemble of a minified variant instead:

```kotlin
pharen {
    uploadSymbolsOnAssemble = true
}
```

## Offline builds

Each release also carries the Maven ZIP and its SHA-256 checksum, for builds that cannot reach the repository. Verify the ZIP, unzip it, and use its `maven-repository` directory in both repository blocks above in place of the URL, keeping the same `includeGroupAndSubgroups("ai.pharen")` filter. The ZIP holds the plugin as well as the SDK.

```sh
shasum -a 256 -c pharen-sdk-android-0.7.0-beta.1-maven.zip.sha256 &&
  unzip pharen-sdk-android-0.7.0-beta.1-maven.zip -d pharen-android
```

For version support, see [SDK support](https://www.pharen.ai/docs/sdk-support).
