Every monitored app has an **application ID** in Dynatrace. The agent puts it on every beacon so that Dynatrace knows which app the data belongs to. In this section you create that application and decide what it is allowed to capture.

### 1. Open the Mobile app

In your tenant, open **Mobile** from the app launcher (search for "Mobile"). You'll see the list of mobile applications that already exist. Click **Create mobile app**.

![Mobile applications](img/3-create-app/01-mobile-apps.jpg)

### 2. Name the application

Type `sunflower-views` and click **Create mobile app**.

![Name the app](img/3-create-app/02-name.jpg)

Dynatrace creates the application and takes you straight to **Application settings › Enablement and cost control**.

### 3. Turn on what you want to capture

Switch on the following and click **Save changes**:

| Setting | Value | Why |
|---|---|---|
| Enable Real User Monitoring Classic | on | Classic sessions, user actions and crash views |
| Enable New Real User Monitoring Experience | on | Sends events to Grail (`user.events`), needs agent 8.309 or later |
| Cost and traffic control (RUM) | 100 % | Capture every session in the lab |
| Enable Session Replay Classic | on | Screen recording for the classic player |
| Enable New Session Replay Experience | on | Recording for the new Users & Sessions experience |
| Cost and traffic control (Session Replay) | **100 %** | Leave this empty and the agent receives `trafficControlPercentage=0`, so nothing gets recorded |
| Enable Session Replay Classic on crashes | on | Keeps the recording of crashed sessions |
| Enable New Session Replay on Crashes Experience | on | Same for the new experience |

![Enablement and cost control](img/3-create-app/03-enablement.jpg)

![Session Replay settings](img/3-create-app/04-replay.jpg)

!!! note "Settings reach the agent with a delay"
    The agent downloads its server configuration when it starts and then every few minutes. On the first run after saving, Logcat may still show `replayConfiguration=ReplayConfiguration{capture=false, ... trafficControlPercentage=0}`. Restart the app a few minutes later and it changes to `capture=true, ... crashesEnabled=true, trafficControlPercentage=100`.

!!! abstract "What changed since 2022"
    The recording had a single **Session Replay on crashes** toggle. Today the page splits Classic from the New RUM / Session Replay Experience, and Session Replay has its own traffic percentage.

<div class="grid cards" markdown>
- [Instrument the app :octicons-arrow-right-24:](4-instrument.md)
</div>
