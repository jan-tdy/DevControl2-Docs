---
description: Understand notifications shown in the DevControl2 dashboard.
icon: bell
---

# In-dashboard notifications

In-dashboard notifications are cards at the top of the **Overview** tab of [CtrlPanel](../ctrlpanel.md) and [Vega](../vega/). They appear only when something happened, so an empty top of the page means there is nothing to report.

## Red notifications

Something needs a look:

* **Alert (warning)**, **Alert (park)** or **Alert (alarm-state)** was triggered recently
* motion was detected in the control room
* the control room door was opened recently
* a camera detected an event recently

## Yellow notifications

Something to be aware of:

* the EcoFlow battery is running low
* a roof request failed. Check the park and rain status
* [maintenance mode](maintenance-mode.md) is on

Each card shows how long ago the event happened. Most event notifications disappear automatically 20 minutes after the event, and a new event creates a new notification. Status notifications such as maintenance mode stay until the condition clears.

You cannot dismiss notifications from the dashboard.

## Phone notifications

The cards only show what is on the dashboard. To get a message on your phone, see [Phone notifications](../mobile-app/phone-notifications.md).

{% hint style="info" %}
For equipment-safety alerts, see [Understand alerts](../understand-alerts.md).
{% endhint %}
