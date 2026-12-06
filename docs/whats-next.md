You have instrumented an Android app, followed one user from the first tap to a crash, and found the same data in Grail. Here are some ideas for the next step.

### Make it production-ready

- Remove `debug.agentLogging true` and the forced crash
- Replace the hard-coded consent with a real privacy screen that calls `Dynatrace.applyUserPrivacyOptions()` with the user's choice
- Move `Dynatrace.identifyUser()` from app start to your login flow, and call `Dynatrace.endVisit()` on logout
- Upload the R8/ProGuard `mapping.txt` from your CI pipeline for every release build
- Agree on the Session Replay masking level with your data protection officer, and use `Custom` masking for screens with personal data

### Go further with mobile monitoring

- Use **Session and user action properties** to turn reported values into filters and charts
- Add **Naming rules** in the app settings to rename actions without a new release
- Link mobile requests to backend services: when the backend runs OneAgent, the web requests from the app show up as the first hop of a distributed trace
- Build a dashboard on the DQL queries from section 9 and add a Davis anomaly detector on the crash rate

### Other platforms

The same steps work for iOS, Flutter and React Native. Only the way you add the agent changes: Swift Package Manager or CocoaPods, or the Dynatrace Flutter and React Native plugins.

<div class="grid cards" markdown>
- [Back to the start :octicons-arrow-right-24:](index.md)
</div>
