The Dynatrace Android Gradle plugin instruments your app at **build time**. It rewrites the compiled bytecode to add listeners for taps, activity lifecycle, web requests and crashes, and it adds the OneAgent library. You don't write any monitoring code for the basics.

### 1. Open the instrumentation wizard

In your new application, open **Application settings › Instrumentation wizard** and pick **Android**, then **Groovy (build.gradle)** (Sunflower uses Groovy build files).

![Wizard: choose Android](img/4-instrument/01-wizard-android.jpg)

The wizard has five steps. Step 3 contains *your* `applicationId` and `beaconUrl`, so copy it from your tenant and not from this page.

![Wizard: plugin configuration](img/4-instrument/02-wizard-config.jpg)

![Wizard: user opt-in](img/4-instrument/03-wizard-optin.jpg)

### 2. Add the plugin to the top-level `build.gradle`

Wizard step 2: add the classpath inside `buildscript { dependencies { … } }`:

```groovy title="build.gradle (project)" hl_lines="6"
    dependencies {
        classpath "com.android.tools.build:gradle:$gradleVersion"
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlinVersion"
        classpath "androidx.navigation:navigation-safe-args-gradle-plugin:$navigationVersion"
        classpath "com.google.dagger:hilt-android-gradle-plugin:$hiltVersion"
        classpath 'com.dynatrace.tools.android:gradle-plugin:8.+'
    }
```

Wizard step 3: paste the configuration at the **end** of the same top-level file. The plugin must be applied in the top-level file, not in `app/build.gradle`.

```groovy title="build.gradle (project)"
apply plugin: 'com.dynatrace.instrumentation'
dynatrace {
    configurations {
        sampleConfig {
            autoStart {
                applicationId '<YOUR_APPLICATION_ID>'
                beaconUrl '<YOUR_BEACON_URL>'      // e.g. https://bf12345abc.bf.dynatrace.com/mbeacon
            }
            userOptIn true
            agentBehavior.startupLoadBalancing true
            agentBehavior.startupWithGrailEnabled true
            sessionReplay.enabled true
            debug.agentLogging true                // lab only: verbose agent log in Logcat
        }
    }
}
```

| Property | What it does |
|---|---|
| `autoStart` | The agent starts by itself when the app starts, with this app ID and endpoint |
| `userOptIn true` | The agent waits for your privacy call (next step) before it captures user data. Session Replay requires it |
| `startupLoadBalancing` | Spreads the first beacon over the tenant's ActiveGates/clusters |
| `startupWithGrailEnabled` | Sends events to Grail for the New RUM Experience (new since 2022) |
| `sessionReplay.enabled` | Adds the Session Replay agent |
| `debug.agentLogging` | Writes `dtx*` debug lines to Logcat. **Remove it before you ship** |

Now try a build:

```bash
./gradlew :app:assembleDebug
```

It fails, and that's expected:

```text
> Failed to apply plugin 'com.dynatrace.instrumentation'.
   > Unsupported Gradle version 7.4.2 used
```

### 3. Bring the toolchain up to date

`8.+` resolves to the newest 8.x plugin, **8.351.1.1031** at the time of writing. That version needs a newer toolchain than Sunflower's 2022 setup. Each row below is an error you hit if you skip that change:

| Change | Error without it |
|---|---|
| Gradle 7.4.2 → **8.11.1** | `Unsupported Gradle version 7.4.2 used` (the plugin needs Gradle 8.0 or later) |
| AGP 7.2 → **8.7.3**, plus `namespace`, `buildConfig true`, Java 17 target | AGP 7 doesn't run on Gradle 8.11 |
| `minSdkVersion` 21 → **23** | `uses-sdk:minSdkVersion 21 cannot be smaller than version 23 declared in library [com.dynatrace.agent:android-replay-agent:8.351.1.1031]` |
| Kotlin 1.6 → **2.2.10**, Hilt → 2.57.1, Room → 2.8.4 | `Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 2.2.0, expected version is 1.9.0.` The agent libraries are built with Kotlin 2.2 |
| `gradle/gradle-daemon-jvm.properties` | Android Studio 2026.2 runs Gradle on Java 25, and Gradle 8.11 can't. This file makes Gradle start its daemon on a JDK 17 |

=== "build.gradle (project)"

    ```groovy
    ext {
        compileSdkVersion = 35
        minSdkVersion = 23        // Session Replay needs API 23+
        targetSdkVersion = 34
        gradleVersion = '8.7.3'   // Android Gradle Plugin
        hiltVersion = '2.57.1'
        kotlinVersion = '2.2.10'
        navigationVersion = '2.7.7'
        roomVersion = '2.8.4'
        // … other versions unchanged
    }
    ```

=== "app/build.gradle"

    ```groovy
    android {
        namespace 'com.google.samples.apps.sunflower'
        buildFeatures {
            dataBinding true
            buildConfig true
        }
        compileOptions {
            sourceCompatibility JavaVersion.VERSION_17
            targetCompatibility JavaVersion.VERSION_17
        }
        kotlinOptions {
            jvmTarget = "17"
            freeCompilerArgs += "-opt-in=kotlinx.coroutines.ExperimentalCoroutinesApi"
            freeCompilerArgs += "-opt-in=kotlinx.coroutines.FlowPreview"
        }
    }
    ```

=== "AndroidManifest.xml"

    ```xml
    <!-- AGP 8 takes the package from `namespace`: remove the package attribute -->
    <manifest xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools">
    ```

=== "Gradle files"

    ```properties
    # gradle/wrapper/gradle-wrapper.properties
    distributionUrl=https\://services.gradle.org/distributions/gradle-8.11.1-bin.zip

    # gradle/gradle-daemon-jvm.properties (new file)
    toolchainVersion=17

    # gradle.properties: keep the AGP 7 resource behaviour the old code expects
    android.nonTransitiveRClass=false
    android.nonFinalResIds=false
    ```

=== "settings.gradle"

    ```groovy
    include ':app'
    // include ':macrobenchmark'  // not needed for the lab
    ```

!!! tip "Short on time?"
    The [`solution/`](https://github.com/abrahama2383/enablement-dynatrace-mobile/tree/main/solution) folder has every change of this lab as a Git patch. `git am ../solution/0001-*.patch` applies the toolchain upgrade and the instrumentation in one go. Then put your own `applicationId` and `beaconUrl` in place of the placeholders.

### 4. Give the agent the user's consent

With `userOptIn true` the agent captures nothing until the app tells it what the user agreed to. A real app shows a privacy screen and stores the user's choice. For the lab, apply full consent in `MainApplication.onCreate()` (wizard step 4):

```kotlin title="app/src/main/java/.../MainApplication.kt" hl_lines="3-5 10-19"
import android.app.Application
import androidx.work.Configuration
import com.dynatrace.android.agent.Dynatrace
import com.dynatrace.android.agent.conf.DataCollectionLevel
import com.dynatrace.android.agent.conf.UserPrivacyOptions
import dagger.hilt.android.HiltAndroidApp

@HiltAndroidApp
class MainApplication : Application(), Configuration.Provider {
    override fun onCreate() {
        super.onCreate()
        // Lab only: a real app asks the user first and applies their choice.
        Dynatrace.applyUserPrivacyOptions(
            UserPrivacyOptions.builder()
                .withDataCollectionLevel(DataCollectionLevel.USER_BEHAVIOR)
                .withCrashReportingOptedIn(true)
                .withScreenRecordOptedIn(true)     // was withCrashReplayOptedIn in 2022
                .build()
        )
    }
    // … getWorkManagerConfiguration unchanged
}
```

| Level | What is captured |
|---|---|
| `OFF` | Nothing that identifies a user. The agent still sends a minimal app-start event |
| `PERFORMANCE` | Performance data, anonymous |
| `USER_BEHAVIOR` | Performance data plus user actions, user tagging and a stable visitor ID |

### 5. Build again

```bash
./gradlew :app:assembleDebug
```

```text
> Task :app:instrumentDebugManifestWithDynatrace
…
BUILD SUCCESSFUL
```

The `…WithDynatrace` tasks show that the plugin instrumented the build.

<div class="grid cards" markdown>
- [Run it and see your first session :octicons-arrow-right-24:](5-first-session.md)
</div>
