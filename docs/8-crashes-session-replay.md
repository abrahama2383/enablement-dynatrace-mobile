The plugin installs a crash handler. When the app dies, the agent saves the stack trace and sends it **the next time the app starts**. With Session Replay on, you can then watch what the user did in the seconds before the crash.

### 1. Plant a crash

In `PlantListFragment.kt`, make the *filter* menu item throw:

```kotlin title="app/src/main/java/.../PlantListFragment.kt" hl_lines="3-4"
        return when (item.itemId) {
            R.id.filter_zone -> {
                // Lab only: force a crash to see crash reporting + Session Replay on crashes
                throw RuntimeException("Sunflower lab crash: filter zone tapped")
            }
            else -> super.onOptionsItemSelected(item)
        }
```

### 2. Crash the app, then start it again

Open **Plant list** and tap the **filter** icon in the toolbar. The app closes:

```text
E AndroidRuntime: FATAL EXCEPTION: main
E AndroidRuntime: java.lang.RuntimeException: Sunflower lab crash: filter zone tapped
E AndroidRuntime:   at com.google.samples.apps.sunflower.PlantListFragment.onOptionsItemSelected(PlantListFragment.kt:62)
```

**Start the app again** and then press **Home**. The crash report goes out on this second start.

### 3. Find the crash

The crash appears in the session's action list as a red **Crash** row, and every row has a **Replay** button:

![Crash in the session](img/8-crash-replay/01-crash-row.jpg)

Click **Open crash details** for the device data and the full stack trace, which points to `PlantListFragment.kt:62`:

![Crash details](img/8-crash-replay/02-crash-details.jpg)

!!! tip "Release builds need a mapping file"
    In a minified (R8/ProGuard) release build the stack trace is obfuscated. Upload `mapping.txt` under **Application settings › Symbol files**, or let your CI upload it. The page shows *No mapping file available* until you do.

### 4. Replay the session

Switch the session's **Analysis** panel to **Session Replay** and press play. The player jumps between the actions on the timeline, and the red marker at the end is the crash.

![Session Replay with default masking](img/8-crash-replay/03-replay-safest.jpg)

All text and images are blocks. That is the **Safest** masking level, the default: Dynatrace never receives what was on the screen.

### 5. Choose a masking level

Session Replay has three masking levels:

| Level | Masks | Use when |
|---|---|---|
| `Safest` (default) | All text, images, web views and input fields | You haven't reviewed the app's screens yet |
| `Safe` | Input fields (what the user types) and images. Plain text is shown | Screen text holds no personal data |
| `Custom` | What you list, by view ID or view class | You need to mask specific views (`addMaskedIds`, `addMaskedView`) or unmask some (`addNonMaskedIds`) |

Sunflower shows only plant data, so the lab uses `Safe`. Set it in `MainApplication.onCreate()` **before** the privacy options:

```kotlin title="app/src/main/java/.../MainApplication.kt" hl_lines="1-3 7-11"
import com.dynatrace.android.api.Configuration as ReplayConfiguration
import com.dynatrace.android.api.DynatraceSessionReplay
import com.dynatrace.android.api.privacy.MaskingConfiguration

    override fun onCreate() {
        super.onCreate()
        DynatraceSessionReplay.setConfiguration(
            ReplayConfiguration.Builder()
                .withMaskingConfiguration(MaskingConfiguration.Safe())
                .build()
        )
        Dynatrace.applyUserPrivacyOptions( /* … as before … */ )
    }
```

!!! note "Alias the import"
    `com.dynatrace.android.api.Configuration` clashes with `androidx.work.Configuration` that `MainApplication` already uses, so import it with an alias.

Run the journey again, press **Home**, and open the new session's replay. The plant name and description are now readable, while the photo area stays masked:

![Session Replay with Safe masking](img/8-crash-replay/04-replay-safe.jpg)

!!! danger "Before production"
    Remove the forced crash and `debug.agentLogging true`. Replace the hard-coded consent with your real privacy screen. Agree on the masking level with your data protection officer.

<div class="grid cards" markdown>
- [Query mobile data in Grail :octicons-arrow-right-24:](9-grail-dql.md)
</div>
