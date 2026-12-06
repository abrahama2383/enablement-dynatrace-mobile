### 1. Run the app

From Android Studio, pick your emulator and click **Run 'app'**. You can also run it from a terminal:

```bash
./gradlew :app:installDebug
adb shell am start -n com.google.samples.apps.sunflower/.GardenActivity
```

Android Studio syncs the project on JDK 17 (thanks to `gradle-daemon-jvm.properties`) and installs the instrumented build:

![Android Studio run](img/5-first-session/00-studio-run.jpg)

### 2. Check the agent in Logcat

With `debug.agentLogging true` every agent line has a `dtx` tag. In Android Studio's **Logcat**, filter on `tag:dtx`. From a terminal:

```bash
adb logcat | grep -E "dtxCore|dtxCommHandler|dtxSessionReplay"
```

Look for these lines, in this order:

```text
I dtxCore : Dynatrace OneAgent (Android) 8.351.1.1031 Target API 34 Android API 37
D dtxCore : startup configuration: Configuration{applicationId='1a76bc35-…', beaconUrl='https://bf…bf.dynatrace.com/mbeacon', mode=SAAS, … userOptIn=true, startupWithGrailEnabled=true …}
I dtxSessionReplay: Info -> Session replay agent started.
D dtxStartStop: initialize OneAgent, serverConfiguration: ServerConfiguration{… trafficControlPercentage=100, gen3Enabled=true, replayConfiguration=ReplayConfiguration{capture=true, … crashesEnabled=true, trafficControlPercentage=100 …}}
D dtxCore : Handle event name=Loading Sunflower type=1
D dtxCommHandler: Response code: 200, msg: OK, body: {"dynamicConfig": {"serverId":1, "switchServer":false, "status":"OK"}}
```

| Line | It proves |
|---|---|
| `Dynatrace OneAgent (Android) 8.351…` | The plugin instrumented the build and the agent started |
| `mode=SAAS`, your `applicationId` | The agent uses the wizard's configuration |
| `gen3Enabled=true` | The tenant accepts Grail (New RUM Experience) events for this app |
| `replayConfiguration{capture=true …}` | Your Session Replay settings reached the device |
| `Response code: 200` | A beacon reached your tenant |

!!! warning "When the beacon doesn't go out"
    The agent sends data every **120 seconds** or when the app goes to the **background**. Press the Home button (`adb shell input keyevent 3`) to flush the data right away. Don't uninstall or reinstall the app before it has flushed, because that deletes the unsent sessions and replay recordings.

### 3. Use the app like a real user

Do this short journey. The same journey comes back in every remaining section:

1. Tap **Plant list**
2. Open a plant (for example *Avocado*)
3. Tap the **+** button to add it to your garden
4. Tap **Share** in the toolbar, then press back to close the share sheet
5. Tap the **back arrow** in the toolbar
6. Press **Home** to send the data

Logcat shows each automatically captured user action:

```text
D dtxCore : Handle event name=Loading Sunflower type=1
D dtxCore : Handle event name=Touch on MaskedCardView type=1
D dtxCore : Handle event name=Touch on FloatingActionButton type=1
D dtxCore : Handle event name=Touch on Share type=1
D dtxCore : Handle event name=Loading GardenActivity type=1
```

### 4. Find the session in Dynatrace

After one or two minutes, open **Mobile › sunflower-views**. The overview fills up with users, Apdex, user actions, web requests and crashes.

![Application overview](img/5-first-session/01-app-overview.jpg)

!!! example "Free web request monitoring"
    No code was written for web requests, but the overview already shows **17 web requests with a 76.5 % error rate**. Glide fetches the plant photos from `upload.wikimedia.org` with `HttpURLConnection`, the plugin instrumented it, and Wikimedia answered many of them with **HTTP 429 Too Many Requests**. That is a real frontend problem the developers didn't know about.

Click **Analyze user sessions**. Sessions still in progress carry a **LIVE** badge, and the **Replay** column shows a play button when a recording exists.

![Session list](img/5-first-session/02-session-list.jpg)

Open a session to see device, OS, app version, location, ISP and a timeline of every action:

![Session details](img/5-first-session/03-session-details.jpg)

!!! question "Check yourself"
    - Which actions in the timeline came from the plugin, and which from your code? (So far: all of them came from the plugin.)
    - Why does the user show as *Anonymous (2310994464)*? (Nobody called `Dynatrace.identifyUser()`, so the agent uses its random visitor ID. You add a user tag in section 7.)

<div class="grid cards" markdown>
- [User action naming and privacy :octicons-arrow-right-24:](6-user-action-naming.md)
</div>
