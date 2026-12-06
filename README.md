# Android Mobile Monitoring with Dynatrace

A hands-on lab: instrument Google's Sunflower Android sample with the Dynatrace Android Gradle plugin, send the data to a Dynatrace SaaS tenant, and follow one user from the first tap to a crash and its Session Replay. The last section queries the same data in Grail with DQL.

Validated in December 2026 with Dynatrace SaaS, OneAgent for Android 8.351.1.1031 and Android Studio 2026.2.2.

## Read the lab

Published at https://abrahama2383.github.io/enablement-dynatrace-mobile/

To preview it locally:

```bash
python3 -m venv .venv
.venv/bin/pip install -r docs/requirements/requirements-mkdocs.txt
.venv/bin/mkdocs serve
```

## Contents

| Path | What |
|---|---|
| `docs/` | Lab pages and screenshots |
| `solution/` | One Git patch per lab step, to apply on the Sunflower `views` branch |
| `mkdocs-base.yaml` | Shared theme settings from the Dynatrace enablement framework |
