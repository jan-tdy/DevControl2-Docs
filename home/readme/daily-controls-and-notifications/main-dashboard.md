---
icon: house-blank
layout:
  width: default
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
  anchors:
    visible: true
---

# Dashboards

DevControl2 has three dashboards. They show the same facility, but they are at different stages.

| Dashboard | Status | Use it for |
|---|---|---|
| [CtrlPanel](ctrlpanel.md) | Main dashboard | Daily status: alarm, conditions, EcoFlow power, your smart plug, cameras |
| [Vega](vega/) | Beta | Everything in CtrlPanel, plus the GO / WAIT / NO-GO verdict for tonight, My Telescope and Preferences |
| [Nova](nova.md) | Experiment | A new design of the same data. It may change or break |

Open them from the sidebar. All three are tabs of the same system, so the alarm, the EcoFlow batteries and your smart plug are the same everywhere.

{% hint style="info" %}
All times on the dashboards are in **UTC**, unless a card says otherwise. Check your local offset before planning a night.
{% endhint %}

## Which one should I use?

Use **CtrlPanel** if you only want to check the facility and switch your plug.

Use **Vega** if you want to know whether tonight is worth observing, want notifications about it, or want a page for your own telescope.

Try **Nova** if you want to see where the project is going and give feedback. It is not meant to replace the other two yet.

## What you can see depends on your account

Clients see their own smart plug, the camera views and the shared status. Alarm and camera controls, the Testing tabs and the Admin dashboard are for administrators. See [User roles](../other-informations/user-roles.md).

## Feedback

Vega and Nova are still being built, and we want to hear what works and what does not. Write to [devcontrol2@bombol.space](mailto:devcontrol2@bombol.space) or use the Google chat group. See [Contact us](../other-informations/contact-us.md).
