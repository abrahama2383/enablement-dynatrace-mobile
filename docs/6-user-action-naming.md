The plugin names an automatic user action `Touch on <something>`. The *something* comes from the tapped control: first its content description, then its text, and the class name last. That makes names readable, but it also means **text from the screen** (a customer name on a button, an account number in a list row) can end up in Dynatrace. In this section you switch that off and then give one action a proper business name.

### 1. Hide on-screen text with `namePrivacy`

Add a `userActions` block to the `sampleConfig` in the top-level `build.gradle`:

```groovy title="build.gradle (project)" hl_lines="11-13"
dynatrace {
    configurations {
        sampleConfig {
            autoStart { /* … */ }
            userOptIn true
            agentBehavior.startupLoadBalancing true
            agentBehavior.startupWithGrailEnabled true
            sessionReplay.enabled true
            debug.agentLogging true

            userActions {
                namePrivacy true
            }
        }
    }
}
```

With `namePrivacy true` the agent uses only the **class name** of the tapped control.

| Control | Without `namePrivacy` | With `namePrivacy true` |
|---|---|---|
| Toolbar *Share* item | `Touch on Share` | `Touch on ActionMenuItemView` |
| Add-to-garden button | `Touch on FloatingActionButton` | `Touch on FloatingActionButton` |
| Plant card | `Touch on MaskedCardView` | `Touch on MaskedCardView` |

That is safe, but `ActionMenuItemView` means nothing to a product owner. So give the important actions a name yourself.

### 2. Rename one action with `modifyUserAction`

`Dynatrace.modifyUserAction` changes the action **the agent is building right now**, which is the touch that triggered your listener. In `PlantDetailFragment.kt`, rename the share tap:

```kotlin title="app/src/main/java/.../PlantDetailFragment.kt" hl_lines="1 7-9"
import com.dynatrace.android.agent.Dynatrace
// …
            toolbar.setOnMenuItemClickListener { item ->
                when (item.itemId) {
                    R.id.action_share -> {
                        createShareIntent()
                        Dynatrace.modifyUserAction { userAction ->
                            userAction.actionName = "Click on Share plant"
                        }
                        true
                    }
                    else -> false
                }
            }
```

Build, run and repeat the journey from section 5. Logcat shows the rename:

```text
D dtxDTXAutoAction: changing the action name from 'Touch on ActionMenuItemView' to 'Click on Share plant'
```

### 3. Result

In the session's **Events and actions** list the share tap is now **Click on Share plant**, and every other touch shows only a class name:

![Renamed action](img/6-naming/01-actions.jpg)

!!! tip "Name rules without code"
    For many actions at once, use **Application settings › Naming rules** in Dynatrace. It renames actions on the server with no new app release. Use `modifyUserAction` when the name depends on what's happening in the app.

<div class="grid cards" markdown>
- [Custom actions, values and user tags :octicons-arrow-right-24:](7-custom-actions.md)
</div>
