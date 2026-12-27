---
icon: user
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# User roles

Your account decides what you can see and do. There are two kinds of accounts.

## Client

A client account is for a telescope hosting customer. You can:

* open [CtrlPanel](../daily-controls-and-notifications/ctrlpanel.md), [Vega](../daily-controls-and-notifications/vega/) and [Nova](../daily-controls-and-notifications/nova.md)
* see the shared status: alarm state, conditions, the GO / WAIT / NO-GO verdict, EcoFlow power and the camera views
* see and switch **your own** smart plug, and see its consumption
* use your Vega [Preferences](../daily-controls-and-notifications/vega/preferences.md)

You cannot see the plugs of other clients.

You cannot use the alarm, the camera controls (pan, tilt, infrared lamp, siren), the Testing tabs or the Admin dashboard. They are not shown to you.

## Administrator

Administrators run the facility. DevControl2 has an administrator and Bombol.Space has an administrator, see [Contact us](contact-us.md). They can use everything a client can, plus:

* the alarm panel
* the camera controls
* the smart plugs of all clients
* the Testing tabs and the Admin dashboard
* the Home Assistant settings

{% hint style="warning" %}
Requesting a roof move is a demo feature. There is no real roof hardware controlled by DevControl2 yet.
{% endhint %}

## Need more access?

Write to [devcontrol2@bombol.space](mailto:devcontrol2@bombol.space) and tell us what you need and why.
