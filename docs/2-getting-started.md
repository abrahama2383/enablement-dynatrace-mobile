In this section you get the Sunflower app and run it once without Dynatrace, so you know what "normal" looks like before you change anything.

### 1. Clone the Sunflower views branch

Sunflower is an official Android sample from Google. Its `main` branch moved to Jetpack Compose, but the lab uses the classic **views** version from the recording. Google archived the repository, so this branch won't move under you.

```bash
git clone -b views https://github.com/android/sunflower.git sunflower-views
cd sunflower-views
```

### 2. Point Gradle at your Android SDK

Android Studio writes this file for you when you open the project. If you build from a terminal first, create it yourself:

```bash
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties   # macOS default path
```

### 3. Build the baseline app

The 2022 code still builds as it is with Gradle 7.4.2 when Gradle runs on **JDK 17**:

```bash
export JAVA_HOME=/path/to/jdk-17
./gradlew :app:assembleDebug
```

The first build downloads Gradle, Android SDK Platform 31 and Build-Tools 30.0.3, so expect a few minutes.

!!! warning "Opening the project in Android Studio right now"
    Android Studio 2026.2 runs Gradle on its bundled JetBrains Runtime 25, and the old Gradle 7.4.2 can't run on Java 25. If you want to open the baseline in the IDE, set **Settings › Build, Execution, Deployment › Build Tools › Gradle › Gradle JDK** to a JDK 17. In section 4 you add a one-line file that makes this automatic.

### 4. Start an emulator and run the app

Start any emulator from **Device Manager** (or `emulator -avd <name>`), then install and launch:

```bash
./gradlew :app:installDebug
adb shell am start -n com.google.samples.apps.sunflower/.GardenActivity
```

You should see an empty garden. Tap **Plant list** to browse the plants and open one to see its detail page.

<div class="grid" markdown>
![My garden](img/2-getting-started/01-garden.jpg){ width="240" }
![Plant list](img/2-getting-started/02-plant-list.jpg){ width="240" }
![Plant detail](img/2-getting-started/03-plant-detail.jpg){ width="240" }
</div>

!!! tip "The gallery needs an Unsplash key"
    The *Gallery* screen calls the Unsplash API and stays empty without `unsplash_access_key` in `gradle.properties`. You don't need it for this lab. The plant photos come from Wikimedia, and those requests are enough to show web request monitoring.

<div class="grid cards" markdown>
- [Create the mobile app in Dynatrace :octicons-arrow-right-24:](3-create-mobile-app.md)
</div>
