In this hands-on lab you take a real Android app, Google's **Sunflower** gardening sample, and instrument it with the **Dynatrace OneAgent for Android**. You send its data to a **Dynatrace SaaS** tenant and follow one user from the first tap to a crash, and then watch that crash again in **Session Replay**.

The lab is an updated version of a 2022 internal enablement session, which sent data to a Dynatrace Managed sprint environment. Everything here was rebuilt and re-validated in December 2026 against Dynatrace SaaS, Android Studio 2026.2 and OneAgent for Android 8.351. The sections called **What changed since 2022** point out where today's steps differ from the recording.

By the end of the lab, you'll know how to:

- Create a mobile app in Dynatrace and switch on RUM, the New RUM Experience (Grail) and Session Replay
- Add the Dynatrace Android Gradle plugin to an existing app with the instrumentation wizard
- Bring an older Android project up to the toolchain the current plugin needs
- Apply the user privacy opt-in that the agent waits for before it sends data
- Read the agent's own debug log in Logcat to confirm that beacons reach Dynatrace
- Find sessions, user actions, web requests and crashes in the Dynatrace UI
- Control user action names with `namePrivacy` and `Dynatrace.modifyUserAction`
- Time a business step with a custom action and attach a value to it
- Tag sessions with a user ID with `Dynatrace.identifyUser`
- Capture a crash, read its stack trace and replay the seconds before it
- Choose a Session Replay masking level
- Query the same mobile data in Grail with DQL

## Prerequisites

- A Dynatrace SaaS tenant where you can create a mobile application
- A Mac, Windows or Linux machine with:
    - Android Studio (validated with 2026.2.2 "Rabbit 2")
    - An Android emulator (validated with a Pixel-style AVD on API 37) or a real device with USB debugging
    - JDK 17 (Android Studio can download it for you, see the next section)
    - Git
- Internet access from the emulator to your tenant's beacon endpoint (`*.bf.dynatrace.com`)

!!! info "Time needed"
    About 60 to 90 minutes. Most of that is the first Gradle build and waiting for data to appear in Dynatrace.

## What changed since 2022

| Area | 2022 recording (Managed) | This lab (SaaS, Dec 2026) |
|---|---|---|
| Where data goes | Managed sprint cluster | SaaS tenant, beacon on `*.bf.dynatrace.com` |
| Enablement settings | RUM + Session Replay on crashes | RUM Classic **and** New RUM Experience (Grail), Session Replay Classic and New Session Replay |
| Gradle plugin | `8.+` on Gradle 7.4 / AGP 7.2 | `8.+` resolves to **8.351.1.1031**, which needs **Gradle 8+**. The app needs a toolchain upgrade first |
| Wizard config | `autoStart`, `userOptIn`, `sessionReplay.enabled` | Also `agentBehavior.startupWithGrailEnabled true` |
| Opt-in API | `withCrashReplayOptedIn(true)` | `withScreenRecordOptedIn(true)` |
| Session Replay minimum | Android 5 (API 21) | Android 6 (API 23) |
| Default auto action name for a toolbar menu item | `Touch on ActionMenuItemView` | `Touch on Share` (the content description). `namePrivacy` brings back the class name |
| Analysis | Classic session views only | Classic views **plus** DQL on `user.events` in Grail |

<div class="grid cards" markdown>
- [Yes! Let's begin :octicons-arrow-right-24:](2-getting-started.md)
</div>
