---
icon: console
---

# CtrlPanel

CtrlPanel is the main DevControl2 dashboard. It has three tabs for everyone: **Overview**, **Security** and **Info**. A fourth tab, **Testing (Alpha)**, is for administrators only.

## Overview

The Overview tab is one page. From top to bottom:

**Welcome text.** It shows the alarm state, the current observing conditions in percent, the length and the start and end of tonight's astronomical night, the Moon phase and altitude, and the indoor temperature measured at the facility. The indoor temperature is measured inside the control room. It does not describe the weather outside.

**Notifications.** Cards that appear only when something happened recently, for example an alert, a door opened or low EcoFlow battery. See [In-dashboard notifications](in-dashboard-notifications/).

**Administrator's comments.** A short yellow note from the administrator, when there is one. See [Administrator's comments](administrators-comments.md).

**EcoFlow.** Input power, output power and battery level of the two power stations, River and Delta. Tap a card for its details and history.

**Smart plugs.** The switch for your own smart plug, its current consumption and today's consumption. You see only your own plug, and you switch it with the toggle on its card.

**Risings and settings (UTC).** Next sunset, sunrise, moonrise and moonset.

**Roof requests.** Buttons to request the roof of the Visual pavilion to open or close. This is a demo feature. Requests are not carried out by real hardware yet.

**Graphs.** Below the roof buttons you can scroll to a date picker, the AstroWeather forecast card (clouds, seeing, transparency, wind, precipitation, fog), and the energy graphs: what used the battery and how much the solar panels produced.

{% hint style="info" %}
Cards that show nothing are normal. Alerts and notifications are only shown when there is something to report.
{% endhint %}

## Security

The Security tab has the camera views of the Visual pavilion (the Annke camera and the Tapo camera), the controls for the cameras and a link to the public [Allsky camera page](https://bombol.space/allsky-piconcillo/).

The alarm panel and the camera controls (pan and tilt, infrared lamp, siren) are available to administrators only. Everyone else sees the camera pictures.

The Annke view is a picture that refreshes every two seconds, not a continuous video stream. Use the snapshot button on a camera card to save the current picture.

## Info

The Info tab shows the release name, a link to this documentation and a link to the news in the Google chat group. If your account has subscription details, they are shown here too.

## Testing (Alpha)

Administrators only. It holds the controls and simulators used to test new features, so it is not documented here.
