---
icon: sliders
---

# Preferences

The Preferences tab holds your own settings. They apply to your account only.

## Notifications

Notifications arrive on your phone through the Home Assistant app. See [Phone notifications](../mobile-app/phone-notifications.md) for what you need first.

| Setting | What it does |
|---|---|
| Notify on GO / NO-GO | Send a notification when the [verdict](go-wait-no-go.md) changes to GO or NO-GO |
| GO only (skip NO-GO) | Notify for GO and stay quiet for NO-GO |
| GO / NO-GO at night only | Do not notify during the day |
| Min. night quality (GO) | Notify GO only if the night quality is at least this percentage |
| Remind: window starts | A reminder 30 minutes before the imaging window starts |
| Remind: window ends | A reminder 30 minutes before the imaging window ends |
| Mute tonight | Silence your notifications for tonight |
| Quiet hours, from and until (UTC) | A daily period without notifications |
| Extra battery alert | A notification about the extra battery |
| Send test notification | Sends a test message to your phone, so you know it works |

Quiet hours use **UTC**, like everything else on the dashboard.

{% hint style="warning" %}
Safety alerts, such as the alarm and low battery, cannot be switched off. They are always on.
{% endhint %}

## Overview and My Telescope

Show or hide sections you do or do not need: Astro Weather, EcoFlow, Smart plugs, Administrator's comments and Site power.

{% hint style="info" %}
A setting that does not seem to work right away usually needs the page to be refreshed. See [Refreshing page](../../troubleshooting/refreshing-page.md).
{% endhint %}
