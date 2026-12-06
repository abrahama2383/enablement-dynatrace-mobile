## Dynatrace documentation

- [Instrument Android apps with the Dynatrace Android Gradle plugin](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-android-app/instrumentation-via-plugin)
- [Configure the Android Gradle plugin](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-android-app/instrumentation-via-plugin/configure-plugin-for-instrumentation)
- [OneAgent SDK for Android: custom actions, values, user tagging](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-android-app/instrumentation-via-oneagent-sdk/oneagent-sdk-for-android)
- [Data privacy and user opt-in for mobile apps](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/additional-configuration/configure-rum-privacy-mobile)
- [Session Replay for Android](https://docs.dynatrace.com/docs/observe/digital-experience-classic/session-replay-classic/session-replay-android)
- [New RUM Experience (Grail)](https://docs.dynatrace.com/docs/observe/digital-experience/rum)

## Lab material

- [Sunflower sample app, `views` branch](https://github.com/android/sunflower/tree/views) (archived by Google, still builds)
- [`solution/` patches](https://github.com/abrahama2383/enablement-dynatrace-mobile/tree/main/solution): one Git patch per lab step

| Patch | Section |
|---|---|
| `0001-Modernize-toolchain-Dynatrace-instrumentation-wizard.patch` | 4 |
| `0002-Step-6-namePrivacy-modifyUserAction.patch` | 6 |
| `0003-Step-7-custom-action-on-toolbar-back.patch` | 7 |
| `0004-Step-8-forced-crash-on-filter-zone.patch` | 8 |
| `0005-Step-9-Session-Replay-masking-level-Safe.patch` | 8 |
| `0006-Pin-Gradle-daemon-JVM-to-17-Android-Studio-JBR-25-co.patch` | 4, 5 |
| `0007-Step-7b-tag-the-user-with-identifyUser.patch` | 7 |

## Versions used to validate the lab (December 2026)

| Component | Version |
|---|---|
| Dynatrace | SaaS, New RUM Experience on |
| Dynatrace Android Gradle plugin / OneAgent | 8.351.1.1031 |
| Android Studio | 2026.2.2 |
| Gradle / Android Gradle Plugin | 8.11.1 / 8.7.3 |
| Kotlin / Hilt / Room | 2.2.10 / 2.57.1 / 2.8.4 |
| JDK for Gradle | 17 |
| Emulator | `sdk_gphone64_arm64`, Android API 37 |

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Unsupported Gradle version 7.x used` | Upgrade the Gradle wrapper to 8.x (section 4) |
| `minSdkVersion 21 cannot be smaller than version 23` | Set `minSdkVersion = 23`; the Session Replay agent needs it |
| `binary version of its metadata is 2.2.0, expected version is 1.9.0` | Upgrade Kotlin to 2.2.x |
| Android Studio sync fails with a Java 25 error | Add `gradle/gradle-daemon-jvm.properties` with `toolchainVersion=17` |
| No `Response code: 200` in Logcat | Check that the emulator reaches `*.bf.dynatrace.com`, then press Home to flush |
| Session shows no replay | Check that Session Replay traffic is 100 % in the app settings and wait a few minutes for the setting to reach the device. Don't reinstall the app before the data is flushed |
| Crash not visible | Start the app again after the crash. The report is sent on the next start |
