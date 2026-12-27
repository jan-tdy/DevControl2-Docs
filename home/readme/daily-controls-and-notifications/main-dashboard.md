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
| [CtrlPanel](ctrlpanel.md) | Main dashboard | Daily status: alarm, conditions, EcoFlow power, your smart plug |
| [Vega](vega/) | Beta | Newer features that are still changing a lot. See the [Vega page](vega/) |
| [Nova](nova.md) | Experiment | A new design of the same data. It may change or break |

Open them from the sidebar. All three are tabs of the same system, so the alarm, the EcoFlow batteries and your smart plug are the same everywhere.

{% hint style="info" %}
All times on the dashboards are in **UTC**, unless a card says otherwise. Check your local offset before planning a night.
{% endhint %}

## Which one should I use?

Use **CtrlPanel** if you only want to check the facility and switch your plug.

Use **Vega** if you want to try the newer features, such as the GO / WAIT / NO-GO verdict and notifications.

**Nova** is just a different, experimental version of the dashboard. It does not replace the other two.

## What you can see depends on your account

Clients see their own smart plug and the shared status. The alarm and the administrator tools are for administrators. See [User roles](../other-informations/user-roles.md).

## Feedback

Vega and Nova are still being built, and we want to hear what works and what does not. Write to [devcontrol2@bombol.space](mailto:devcontrol2@bombol.space) or use the Google chat group. See [Contact us](../other-informations/contact-us.md).
