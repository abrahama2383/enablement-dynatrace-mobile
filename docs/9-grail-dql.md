You switched on the **New RUM Experience** in section 3 and set `startupWithGrailEnabled true` in section 4. Because of that, every event the agent sends also goes to **Grail**, into the `user.events` table. You can query it with DQL in a **Notebook**, a **Dashboard** or the **Experience Vitals** app. This feature didn't exist in the 2022 recording.

Open **Notebooks**, create a notebook for yourself, add a **DQL** section and run the queries below. Replace `sunflower-views` if you gave your app a different name in section 3.

### 1. What does the agent send?

```sql
fetch user.events, from: now()-1h
| filter frontend.name == "sunflower-views"
| summarize events = count(), by:{characteristics.classifier}
| sort events desc
```

Result after the journeys from sections 5–8:

| characteristics.classifier | events |
|---|---|
| `error` | 39 |
| `navigation` | 5 |
| `view_summary` | 5 |
| `app_start` | 4 |
| `request` | 4 |
| `user_action` | 3 |
| `other` | 1 |

`characteristics.classifier` gives the type of each event. Most of the `error` events are the failed photo downloads from section 5. The two crashes are in there as well.

!!! info "Field names differ from the classic UI"
    Grail uses the semantic dictionary: `frontend.name`, `dt.rum.session.id`, `device.model.identifier`, `os.version`. Use `start_time` as the event time. In `user.events` the `timestamp` field can be empty.

### 2. Find the crashes

```sql
fetch user.events, from: now()-2h
| filter frontend.name == "sunflower-views" and error.type == "crash"
| fields start_time, exception.type, exception.message,
         device.model.identifier, os.version, dt.rum.session.id
| sort start_time desc
```

| start_time | exception.type | exception.message | device.model.identifier | os.version | dt.rum.session.id |
|---|---|---|---|---|---|
| 07:06:19 | `java.lang.RuntimeException` | Sunflower lab crash: filter zone tapped | `sdk_gphone64_arm64` | 17 | `2310994464_4-0` |
| 07:01:38 | `java.lang.RuntimeException` | Sunflower lab crash: filter zone tapped | `sdk_gphone64_arm64` | 17 | `2310994464_2-0` |

These are the crashes from section 8. `dt.rum.session.id` links each crash to its session, so you can filter all other events of the same session on it.

### 3. Which web requests fail?

```sql
fetch user.events, from: now()-1h
| filter frontend.name == "sunflower-views" and characteristics.has_request == true
| summarize requests = count(),
            failed = countIf(characteristics.has_failed_request == true),
            by:{url.domain, http.response.status_code}
| sort requests desc
```

| url.domain | http.response.status_code | requests | failed |
|---|---|---|---|
| `upload.wikimedia.org` | 429 | 37 | 37 |
| `upload.wikimedia.org` | 200 | 4 | 0 |

This shows the HTTP 429 problem from section 5 as a number: Wikimedia throttles 9 out of 10 photo downloads. With this query in a dashboard tile, the team can watch the problem before and after a fix, for example a cache or a different image host.

### 4. Find a user's sessions

Support gets a call from a customer. Which sessions did that customer have? Search on the user tag from section 7, which is in the `user.identifier` field:

```sql
fetch user.events, from: now()-2h
| filter frontend.name == "sunflower-views" and user.identifier == "sunflower-lab-user-01"
| summarize first_seen = min(start_time), by:{user.identifier, dt.rum.session.id}
```

![user.identifier visible](img/9-grail/02-user-identifier-visible.jpg)

Each `dt.rum.session.id` leads to all events of that session, as in query 2.

!!! warning "Empty result? `user.identifier` is a sensitive field"
    The semantic dictionary tags `user.identifier` as *sensitive-user-events*. Grail puts it in the fieldset `builtin-sensitive-user-events-and-sessions` and hides it from everyone without permission for that fieldset. The default policies don't include it. Without the permission, the event is still found by `characteristics.has_user_identifier == true`, but `user.identifier` is `null`, and the query above returns nothing:

    ![user.identifier hidden](img/9-grail/01-user-identifier-hidden.jpg)

    To fix it, an account admin does this in **Account Management** (myaccount.dynatrace.com):

    1. **Identity & access management › Policy management › Create policy**, with this statement:
        ```text
        ALLOW storage:fieldsets:read WHERE storage:fieldset-name = "builtin-sensitive-user-events-and-sessions";
        ```
    2. **Group management** › your group › **Permissions › Add permission**: choose the policy, scoped to your environment.
    3. Sign out of the environment and sign in again. The running session keeps its old permissions.

    Grant it only to people who need to look up a specific customer. The classic session list shows the user tag without it.

!!! question "Try it"
    - Change query 3 to show the count per `device.model.identifier`. Do all devices see the 429s?
    - Filter on `characteristics.classifier == "user_action"`. Which names do you get, and how do they compare with the action names in the classic session view from section 6?

### 5. Pin it

Click **Pin to dashboard** on the result of query 3 to start a small mobile health dashboard. Add query 2 as a table to see the latest crashes.

<div class="grid cards" markdown>
- [Resources :octicons-arrow-right-24:](resources.md)
</div>
