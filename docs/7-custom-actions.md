Automatic actions cover taps. A business step such as *checkout*, *top-up* or *login* often spans several taps or runs in the background, and you want it timed as **one** action with your own name. That's a **custom action**.

### 1. Wrap the toolbar back navigation in a custom action

In `PlantDetailFragment.kt`, replace the navigation listener:

```kotlin title="app/src/main/java/.../PlantDetailFragment.kt" hl_lines="2-3 5"
            toolbar.setNavigationOnClickListener { view ->
                val action = Dynatrace.enterAction("Touch on Button Back")
                action.reportValue("plant", plantDetailViewModel.plant.value?.name ?: "unknown")
                view.findNavController().navigateUp()
                action.leaveAction()
            }
```

| Call | What it does |
|---|---|
| `Dynatrace.enterAction(name)` | Starts a timer and opens an action. Web requests started while it's open are attached to it |
| `action.reportValue(key, value)` | Attaches a string, int or double to the action. Here: *which* plant the user left |
| `action.leaveAction()` | Closes the action and queues it for the next beacon |
| `action.cancel()` | Drops the action and everything reported on it (for example when the step failed and you don't want it counted) |

!!! warning "Always close what you open"
    An action that is never left is closed by the agent after a timeout and gets a misleading duration. Call `leaveAction()` or `cancel()` in `try`/`catch`/`finally` when the code in between can throw.

### 2. Run the journey

Open a plant and tap the **back arrow**. Logcat:

```text
D dtxDTXActionImpl: New action Touch on Button Back
D dtxDTXActionImpl: Action Touch on Button Back closing ... saving=true
```

### 3. Result

**Touch on Button Back** shows up in the session's action list. Expand it and click **Perform waterfall analysis**. The **Reported values** table shows `plant = Avocado`:

![Reported value](img/7-custom-actions/01-reported-value.jpg)

!!! question "Try it"
    Put a value that matters to the business on an action, such as a basket total with `reportValue("amount", 129.9)`. Then use **Session and user action properties** to turn it into a property you can filter and chart by.

### 4. Tag the user

Until now every session belonged to *Anonymous (2310994464)*, a random visitor ID. When support gets a call from a customer, they want to find **that customer's** sessions. `Dynatrace.identifyUser()` puts a user tag on the session.

A real app calls it right after a successful login. Sunflower has no login, so the lab tags a fixed lab user in `MainApplication.onCreate()`, after the privacy options:

```kotlin title="app/src/main/java/.../MainApplication.kt" hl_lines="6-8"
        Dynatrace.applyUserPrivacyOptions(
            UserPrivacyOptions.builder()
                /* … as before … */
                .build()
        )
        // Lab only: Sunflower has no login. A real app calls identifyUser() right after login,
        // with an internal ID instead of an e-mail address or name.
        Dynatrace.identifyUser("sunflower-lab-user-01")
```

| Rule | Why |
|---|---|
| Call it **after** `applyUserPrivacyOptions` | The tag is only kept with data collection level `USER_BEHAVIOR` |
| Call it again after every app start (or login) | Sessions split by idle or duration timeout keep the tag. After the app is closed or force-stopped, the new session starts without one |
| Use an internal customer ID or a hash | The tag is visible to everyone who can see sessions. Don't use an e-mail address, phone number or name |
| On logout, call `Dynatrace.endVisit()` | Ends the tagged session. The next session starts untagged |

Build, run the app and press **Home**. Logcat shows the tag:

```text
D dtxEventGeneration: reportUserTag, session: sunflower-lab-user-01
D dtxEventGeneration: identifyUser event was generated: {"user.identifier":"sunflower-lab-user-01", …}
```

In **Analyze user sessions** the new session now shows the tag in place of *Anonymous*. Filter on **User tag** to find every session of one customer:

![Tagged session](img/7-custom-actions/02-user-tag.jpg)

<div class="grid cards" markdown>
- [Crashes and Session Replay :octicons-arrow-right-24:](8-crashes-session-replay.md)
</div>
