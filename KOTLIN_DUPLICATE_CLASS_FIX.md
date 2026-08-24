# Kotlin duplicate-class fix

The release build was failing because Kotlin stdlib 1.8.22 was being resolved together with legacy `kotlin-stdlib-jdk7` / `kotlin-stdlib-jdk8` 1.6.21 artifacts.

The app now excludes those legacy JDK-specific artifacts at the configuration level while retaining the Kotlin stdlib brought by AndroidX. The workflow also records the resolved `releaseRuntimeClasspath` dependency graph before assembling the release APK.

Build command:

```bash
gradle assembleRelease --no-daemon
```
