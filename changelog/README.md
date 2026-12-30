---
description: New updates and improvements
icon: clock-rotate-left
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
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

# Changelog



<details>

<summary>Older updates of the Changelog itself</summary>

{% hint style="info" %}
Update (April 28, 2026):

We’ve upgraded our changelog! From now on, you’ll find Status Tags (like `Giga Release` ) and texts what the release was about on most of our releases.... Our goal is to make every update easy to understand, even if you aren't a developer. Also, we fixed some grammar errors....
{% endhint %}

{% hint style="info" %}
Update (Jul 09, 2026):

We’ve again upgraded our changelog! On some changelog items written from now on, you’ll find annotations that include approximate information about what that changelog item was about.... Our goal is to make every update easy to understand, even if you aren't a developer.
{% endhint %}

{% hint style="info" %}
Update (Jul 10, 2026):

We’ve again upgraded our changelog! Changelog items are now in an "Expandable" block... Our goal is to make every update easy to understand, even if you aren't a developer. Also, we moved older updates of the changelog itself to an "Expandable" block...
{% endhint %}



</details>

{% hint style="info" %}
Update (November 3, 2026):

We’ve upgraded our changelog again! From now on, we will just write an understandable text every time something interesting happens. And it will be versioned by codenames, not strange numbers. This will mean understandable, uncluttered, useful changelog entries. Our goal is to make every update easy to understand, even if you aren't a developer.
{% endhint %}

{% updates format="full" %}
{% update date="2026-12-30" tags="new-things,improvements,fixes" %}
## December 30, 2026

**Vega** Overview got a new **AstroWeather sidebar** on the right. It shows the current conditions, the forecast, and a graph of tonight at a glance. It appears on windows at least 1280 px wide; on narrower screens, the same information stays in the **Astro Weather** section.

The **Sun** cards used to show civil twilight. They now show the real **sunset** and **sunrise**.

All times now use the **24-hour** format with the time zone. The Sun and Moon cards show **local time** and **UTC** together, also in **My Telescope**.
{% endupdate %}

{% update date="2026-12-26" tags="new-things,feature-rollout,improvements,big-release,fixes" %}
## December 26, 2026

This is **part 2** of the SantaScope update!

**Vega**

The **GO / WAIT / NO-GO** card now has a **DAY** state. While the Sun is up, it shows the outlook for tonight instead of a verdict that doesn't apply yet.

The **My Telescope** tab got a new visual card for your own telescope, with your plug, its power use, tonight's verdict, and the imaging window in one place.

The smart plugs on the Overview tab now ask for **confirmation** too, so you don't switch something off by accident.

We also **fixed** the verdict becoming unavailable when a power station briefly lost its connection. If no power data arrives for 15 minutes, the verdict switches to **WAIT**, so you never plan your night on old data.

**Nova**

Meet **Nova**, our new experimental dashboard! It tells you in one sentence if tonight is worth it, and lets you control your own smart plug.

**Sky** shows tonight's conditions in plain words, **Power** shows where the energy is flowing, and **Eyes** has all the cameras in one place. Tap a number to see its details and history. In **Preferences**, you can change the colours, text size, units, and much more.

Nova is an **experiment**, so things may change or break. Vega stays our beta dashboard, and we are happy for any feedback on both!
{% endupdate %}

{% update date="2026-12-25" tags="new-things,feature-rollout,improvements,month-release,big-release" %}
## December 25, 2026 SantaScope

**Vega** Dashboard just got a big update! This is part 1, and we plan to continue with **part 2** tomorrow

A new **GO / WAIT / NO-GO** card at the top of Vega tells you if it is worth observing tonight, and why. It also shows a countdown to the imaging window, the night quality, and how long the verdict has been valid. You can expand it to see **Sky conditions** and **What to shoot tonight**.

We added a new **My Telescope** tab with tonight's conditions, site power, and your own smart plug, including its consumption and a 12-hour power graph. The plug now asks for confirmation before it switches, so you don't end your session by accident.

There is also a new **Preferences** tab. You can choose which notifications you get, set **quiet hours**, mute tonight, get a reminder 30 minutes before the imaging window starts or ends, and hide the sections you don't need. Safety alerts, such as the alarm and low battery, always stay on.

You can now get a **notification** when the verdict changes to GO or NO-GO. It is turned on by default, and you can turn it off in Preferences.

All times should be in **UTC**.

Vega is our **beta** dashboard. We have now given AI access to help make it better, and we are happy for any feedback!
{% endupdate %}

{% update date="2026-11-13" tags="new-things,improvements,breaking,fixes" %}
## November 13, 2026

We **removed** AI summary!

And also, the **motion** alert card on CtrlPanel does no longer show when alarm is off.

The **Admin** panel got a phone-only sections.

The CtrlPanel now has sun and moon **settings and risings**.
{% endupdate %}

{% update date="2026-11-12" tags="new-things,improvements,fixes" %}
## November 12, 2026

During the [maintenance](https://devc2-state.instatus.com/cmwdk4iog0id61mp6tz1u51ss) from 14:06 to 14:45 UTC+1, we **removed** the non-working, annoying "Ask" button from the corner of CtrlPanel and **migrated** some alert cards from Bubble card to Alert card.

We also added a "**Common** controls" block to CtrlPanel.

The overall **AI summary** on CtrlPanel is now in the markdown text summary.

We removed the **Beta** tab from CtrlPanel, and it is now in the new Admin dashboard (see below). The alpha tab is now a **subview** in CtrlPanel.

We added a new **Admin dashboard** (admin-only) that includes some advanced controls and overviews so admins don't need to go to settings every time.

Another improvement is that you see only the status and controls of your own **smart plug**, while the Admin sees a nice Markdown table overview.

And yes, the AI summary **prompt** got some improvements too.
{% endupdate %}

{% update date="2026-11-05" tags="improvements,fixes,updates,month-release,feature-rollout" %}
## November 5, 2026

During the [maintenance](https://devc2-state.instatus.com/cmw3iides0ey70wmisx6vredg) from 17:00 to 18:35 UTC+1, we removed unused integrations, updated the needed ones, freed up some storage, and did other **stability fixes**.&#x20;

We also **updated** H.A.[^1] Core, Supervisor, Frontend, and OS.

The text summary on CtrlPanel[^2] got some [bug fixes, typo fixes, and improvements](#user-content-fn-3)[^3] too, and the administrator's comments card is now **yellow**.

AI summary also got some improvements[^4].

The Testing tab was **divided** into Beta and Alpha; however, please note that Alpha is admin-only.

We also made other improvements, bug fixes, and stability fixes, including an **on-tab-action** route fix for the camera alert card on CtrlPanel[^2], and improved RBAC[^5] settings (updated as well).
{% endupdate %}

{% update date="2026-10-29" tags="updates" %}
## 2026.10\_1.6

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.11.0b0
* Upsated H.A. OS to version 18.4

</details>
{% endupdate %}

{% update date="2026-10-21" tags="updates" %}
## 2026.10\_1.5

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Access Control (RBAC) to v0.26.0
* Updated EcoFlow BLE to v1.3.0



</details>
{% endupdate %}

{% update date="2026-10-15" tags="updates" %}
## 2026.10\_1.4

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Indi Client to version v1.3.2
* Updated ha-indi-card to v1.4.1
* Updated Bubble Card to version v3.4.2
* Updated Frigate to 0.18.1

</details>
{% endupdate %}

{% update date="2026-10-11" tags="new-things" %}
## 2026.10\_1.3

**Now you can see EcoFlow's output on CtrlPanel!**

<details>

<summary>Changelog items</summary>

* [Changed something on the Overview tab](#user-content-fn-6)[^6]

</details>
{% endupdate %}

{% update date="2026-10-08" tags="improvements" %}
## 2026.10\_1.2

**The values on the text overview are now nicer.**

<details>

<summary>Changelog items</summary>

* Changed something on the Overview tab

</details>
{% endupdate %}

{% update date="2026-10-07" tags="updates" %}
## 2026.10\_1.1

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Zircon3D Proxy to version 3.0.0

</details>
{% endupdate %}

{% update date="2026-10-05" tags="new-things,month-release,updates" %}
## 2026.10\_1.0 FreezingCamera

**Now, info tab is in CtrlPanel too!**

<details>

<summary>Changelog items</summary>

* Updated Spook to v5.8.1
* Updated H.A. Core to version 2026.10.0b0
* Added info tab to the CtrlPanel dashboard

</details>
{% endupdate %}

{% update date="2026-09-28" tags="updates" %}
## 2026.09\_1.6

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Tapo: Cameras Control to 7.2.1

</details>
{% endupdate %}

{% update date="2026-09-20" tags="updates" %}
## 2026.09\_1.5

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Access Control (RBAC) to v0.25.0
* Updated Bubble Card to version v3.4.0
* Updated ha-indi-card to v1.1.0
* Updated Spook to v5.5.0



</details>
{% endupdate %}

{% update date="2026-09-12" tags="updates" %}
## 2026.09\_1.4

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Access Control (RBAC) to v0.24.0
* Updated Tailscale to 0.30.0

</details>
{% endupdate %}

{% update date="2026-09-09" tags="feature-rollout,updates" %}
## 2026.09\_1.3

**New dashboard!**

<details>

<summary>Changelog items</summary>

* CtrlPanel is now the default dashboard
* Updated Advanced Camera Card to v8.1.0
* Updated AstroWeather Card to version v0.80.1
* Updated Tapo: Cameras control to 7.1.27

</details>
{% endupdate %}

{% update date="2026-09-08" tags="updates" %}
## 2026.09\_1.2

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Access Control (RBAC) to 0.22.0

</details>
{% endupdate %}

{% update date="2026-09-05" tags="updates" %}
## 2026.09\_1.1

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated EcoFlow BLE to version v1.1.1
* Updated H.A. Core to version 2026.9.1

</details>
{% endupdate %}

{% update date="2026-09-03" tags="month-release,updates" %}
## 2026.09\_1.0 HotCat

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.9.0
* Updated Advanced Camera Card to v8.0.2
* Updated C.A.F.E. to v0.9.0
* Updated Spook to v5.4.0
* [Changed something on the info tab](#user-content-fn-7)[^7]

</details>
{% endupdate %}

{% update date="2026-08-30" tags="giga-release,updates" %}
## 2026.08\_2.0 WinterScope

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.9.0b3
* Updated Advanced Camera Card to v8.0.0
* Updated Bubble Card to version v3.3.0
* Updated Spook to v5.1.0
* Updated Frigate to v5.15.5
* Updated Advanced SSH & Web Terminal to 24.1.3
* Updated Spook to v5.2.0

</details>
{% endupdate %}

{% update date="2026-08-26" tags="new-things" %}
## 2026.08\_1.10

**Added new door sensor**

<details>

<summary>Changelog items</summary>

* [Changed something on the Conditions tab](#user-content-fn-8)[^8]

</details>
{% endupdate %}

{% update date="2026-08-24" tags="updates" %}
## 2026.08\_1.9

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.8.3
* Updated EcoFlow BLE to v1.1.0
* Updated Material You Theme to 5.0.15
* Updated Material You Utilities to 2.1.25
* Updated Advanced SSH & Web Terminal to 24.1.1
* Updated ESPHome Device Builder to 2026.8.1

</details>
{% endupdate %}

{% update date="2026-08-21" tags="updates" %}
## 2026.08\_1.8

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated ESPHome Device Builder to 2026.8.0

</details>
{% endupdate %}

{% update date="2026-08-16" tags="new-things" %}
## 2026.08\_1.7

**We added thermometer and visual pavillon controls**

<details>

<summary>Changelog items</summary>

* [Added some card to the Conditions tab](#user-content-fn-9)[^9]
* [Added some cards to the Conditions tab](#user-content-fn-10)[^10]
* [Added some card to the Controls tab](#user-content-fn-11)[^11]
* [Added some cards to the Controls tab](#user-content-fn-12)[^12]
* Changed something on the 2D View tab

</details>
{% endupdate %}

{% update date="2026-08-15" tags="updates" %}
## 2026.08\_1.6

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.8.2
* Updated EcoFlow BLE to version v1.0.4

</details>
{% endupdate %}

{% update date="2026-08-14" tags="new-things,improvements" %}
## 2026.08\_1.5

**The alarm system is now better!**

<details>

<summary>Changelog items</summary>

* Improved the Cameras AI summary
* [Removed some card from the Controls tab](#user-content-fn-13)[^13]
* [Added some card to the Controls tab](#user-content-fn-13)[^13]

</details>
{% endupdate %}

{% update date="2026-08-13" tags="new-things,improvements,updates" %}
## 2026.08\_1.4

**Now, DevC2 admin can dismiss alarms/alerts**

<details>

<summary>Changelog items</summary>

* Updated Material You Utilities to 2.1.24
* Changed something on the cameras tab
* [Improved the Cameras AI summary](#user-content-fn-14)[^14]

</details>
{% endupdate %}

{% update date="2026-08-12" tags="updates" %}
## 2026.08\_1.3

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Material You Utilities to 2.1.24

</details>
{% endupdate %}

{% update date="2026-08-08" tags="updates" %}
## 2026.08\_1.2

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.8.1

</details>
{% endupdate %}

{% update date="2026-08-07" tags="updates" %}
## 2026.08\_1.1

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.8.0
* Updated Bubble Card Tools to v1.1.1
* Updated Material You Utilities to 2.1.23

</details>
{% endupdate %}

{% update date="2026-08-04" tags="new-things,month-release,improvements,updates" %}
## 2026.08\_1.0 Vega

**Now you can control cameras from the cameras tab!**

<details>

<summary>Changelog items</summary>

* Updated Bubble Card Tools to v1.1.0
* Updated Material You Utilities to 2.1.22
* [Changed something on the Info tab](#user-content-fn-15)[^15]
* Improved the Cameras AI summary
* [Added some cards to the Cameras tab...](#user-content-fn-16)[^16]

</details>
{% endupdate %}

{% update date="2026-07-31" tags="improvements,updates" %}
## 2026.07\_2.1

**Regular updates**

<details>

<summary>Changelog items</summary>

* [Changed something on the Info page](#user-content-fn-17)[^17]
* Updated File editor to version 6.1.0
* Updated H.A. OS to version 18.2

</details>
{% endupdate %}

{% update date="2026-07-30" tags="giga-release,updates" %}
## 2026.07\_2.0 Mizar

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.8.0b1

</details>
{% endupdate %}

{% update date="2026-07-29" tags="updates" %}
## 2026.07\_1.16

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Material You Utilities to 2.1.21

</details>
{% endupdate %}

{% update date="2026-07-28" tags="new-things,improvements,big-release,updates,fixes" %}
## 2026.07\_1.15

**Getting ready for the Giga release!**

<details>

<summary>Changelog items</summary>

* Added a new tab called 2D View...
* Moved some cards from the Controls tab to the 2D View tab
* Layout changes on the Controls tab <img src=".gitbook/assets/image (2).png" alt="" data-size="original">
* Updated Material You Utilities to 2.1.21
* [Changed something on the Controls tab](#user-content-fn-18)[^18]
* [Changed something on the Conditions tab](#user-content-fn-19)[^19]
* [Changed something on the Conditions tab](#user-content-fn-20)[^20]
* [Added some card to the Controls tab](#user-content-fn-21)[^21]

</details>

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption><p>Screenshot of version 2026.07_1.15</p></figcaption></figure>
{% endupdate %}

{% update date="2026-07-27" tags="new-things" %}
## 2026.07\_1.14

**More EcoFlow entities on dashboard!**

<details>

<summary>Changelog items</summary>

* [Added some cards to the #river-2 popup](#user-content-fn-22)[^22]
* [Added some card to the #delta popup](#user-content-fn-23)[^23]

</details>
{% endupdate %}

{% update date="2026-07-26" tags="new-things,improvements,updates" %}
## 2026.07\_1.13

**More graphs!**

<details>

<summary>Changelog items</summary>

* Updated H.A. Supervisor to version 2026.7.4
* Layout changes on the Conditions tab...
* [Added some cards to the Conditions tab](#user-content-fn-24)[^24]
* [Improved the Overall AI summary](#user-content-fn-25)[^25]
* Updated Material You Utilities to 2.1.21
* Updated ESPHome Device Builder to 2026.7.2

</details>

<figure><img src=".gitbook/assets/2026-07-27-start.png" alt=""><figcaption><p>Screenshot of version 2026.07_1.13</p></figcaption></figure>
{% endupdate %}

{% update date="2026-07-25" tags="new-things,fixes" %}
## 2026.07\_1.12

**More advanced features and some fixes to get ready for production**

<details>

<summary>Changelog items</summary>

* [Changed something on the Cameras tab](#user-content-fn-26)[^26]
* [Added some cards to the Controls tab...](#user-content-fn-27)[^27]

</details>
{% endupdate %}

{% update date="2026-07-23" tags="updates" %}
## 2026.07\_1.11

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Material You Utilities to 2.1.20

</details>
{% endupdate %}

{% update date="2026-07-22" tags="new-things" %}
## 2026.07\_1.10

**Added sockets**

<details>

<summary>Changelog items</summary>

* [Added something to the Controls tab...](#user-content-fn-28)[^28]

</details>
{% endupdate %}

{% update date="2026-07-21" tags="new-things,improvements,fixes" %}
## 2026.07\_1.9

**New features like administrator's comments**

<details>

<summary>Changelog items</summary>

* [Changed something on the Controls tab...](#user-content-fn-29)[^29]
* [Changed something on the Conditions tab...](#user-content-fn-30)[^30]
* [Added some cards to the Conditions tab...](#user-content-fn-31)[^31]
* Layout changes on the Conditions tab
* [Added some card to the Conditions tab](#user-content-fn-32)[^32]

</details>
{% endupdate %}

{% update date="2026-07-20" tags="improvements" %}
## 2026.07\_1.8

**Added subscription details to the info page and maybe even more!**

<details>

<summary>Changelog items</summary>

* Changed something on the Info tab...
* [Layout changes on the Conditions tab](#user-content-fn-33)[^33]

</details>
{% endupdate %}

{% update date="2026-07-19" tags="improvements,fixes" %}
## 2026.07\_1.7

**This release mainly fixed some things!**

<details>

<summary>Changelog items</summary>

* Improved the Overall AI summary
* [Changed something on the Condition tab](#user-content-fn-34)[^34]
* [Added some cards to the Conditions tab...](#user-content-fn-35)[^35]

</details>
{% endupdate %}

{% update date="2026-07-15" tags="new-things,improvements,updates" %}
## 2026.07\_1.6

**Added the new Tapo C325WB camera and maybe even more!**

<details>

<summary>Changelog items</summary>

* Updated EcoFlow BLE to version v1.0.2
* [Improved Overall AI Summary](#user-content-fn-36)[^36]
* Changed something on the Cameras tab
* [Changed something on the Controls tab](#user-content-fn-37)[^37]
* [Removed some card from the Cameras tab..](#user-content-fn-38)[^38].
* [Added some cards to the Cameras tab...](#user-content-fn-39)[^39]
* Improved Overall AI Summary

</details>
{% endupdate %}

{% update date="2026-07-12" tags="improvements,fixes" %}
## 2026.07\_1.5

**Some user role fixes**

<details>

<summary>Changelog items</summary>

* [Changed something on the Conditions tab...](#user-content-fn-40)[^40]
* ​[Changed something on the Conditions tab...](#user-content-fn-41)[^41]
* Lights, security, and climate dashboard is now admin only

</details>
{% endupdate %}

{% update date="2026-07-11" tags="new-things,improvements,updates,fixes" %}
## 2026.07\_1.4

**Some fixes and improvements around overall AI summary and "in-dashboard notifications"**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.7.2
* Updated Bubble Card to version v3.2.5
* [Changed/added something on the Conditions tab...](#user-content-fn-42)[^42]
* [Changed something on the Conditions tab...](#user-content-fn-40)[^40]

</details>
{% endupdate %}

{% update date="2026-07-10" tags="new-things,improvements" %}
## 2026.07\_1.3

**Added more "in-dashboard notifications", improved overall AI summary, and maybe even more!**

<details>

<summary>Changelog items</summary>

* [Changed something on the Conditions tab](#user-content-fn-43)[^43]
* [Added some cards to the Conditions tab...](#user-content-fn-44)[^44]
* [Improved the overall AI summary...](#user-content-fn-45)[^45]

</details>

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption><p>Screenshot of version 2026.07_1.3</p></figcaption></figure>
{% endupdate %}

{% update date="2026-07-09" tags="new-things,improvements,big-release,fixes" %}
## 2026.07\_1.2

**Fixed some grammar errors, moved EcoFlow data to popups, added controls for new Delta 2 Max, removed controls AI summary, added "in-dashboard notifications", and maybe even more!**

<details>

<summary>Changelog items</summary>

* Maybe fixed something on some state card on the Conditions tab
* Added some card to the Conditions tab...
* Deleted some cards from the Conditions tab...
* Layout changes on the Conditions tab...
* Changed something on the Conditions tab
* Layout changes on the Conditions tab...
* Improved the overall AI summary...
* Layout changes on the Conditions tab...
* Added some cards to the Conditions tab...
* Layout changes on the Conditions tab...
* Added some card to the Conditions tab...
* Layout changes on the Conditions tab...
* Changed something on the Controls tab
* [Added some cards to the Controls tab](#user-content-fn-46)[^46]
* [Changed something on the Controls tab](#user-content-fn-47)[^47]
* Layout changes on the Controls tab...
* [Deleted some card from the Controls tab...](#user-content-fn-48)[^48]
* [Added some card to the Controls tab](#user-content-fn-49)[^49]
* [Added some cards to the Conditions tab](#user-content-fn-50)[^50]
* Added some alert automation (Alert alarm-state)
* [Added some cards to the Conditions tab](#user-content-fn-51)[^51]
* [Added some card to the Controls tab](#user-content-fn-52)[^52]

</details>

<figure><img src=".gitbook/assets/Screenshot from 2026-07-10 11-31-41.png" alt=""><figcaption><p>Screenshot of version 2026.07_1.2</p></figcaption></figure>
{% endupdate %}

{% update date="2026-07-08" tags="new-things,improvements,big-release,updates" %}
## 2026.07\_1.1

**Added EcoFlow Delta 2 Max, Maintenance mode, and maybe even more!**

<details>

<summary>Changelog items</summary>

* Changed something on the Conditions tab
* Layout changes on the Conditions tab...
* Updated Bubble Card to version v3.2.4
* Updated EcoFlow BLE to version v1.0.1
* Updated Material You Utilities to 2.1.19
* Updated H.A. Core to version 2026.7.1
* Added some state card to the Conditions tab
* Layout changes on the Conditions tab...
* Changed something on some state card on the Conditions tab...
* Added some state cards of new EcoFlow Delta 2 Max to the Conditions tab
* Updated Advanced SSH & Web Terminal to 24.0.1

</details>
{% endupdate %}

{% update date="2026-07-03" tags="month-release,updates" %}
## 2026.07\_1.0 Altair

**Regular updates**

<details>

<summary>Changelog items</summary>

* Changed something on the Info tab
* Updated H.A. Core to version 2026.7.0
* Updated H.A. OS to version 18.1

</details>
{% endupdate %}

{% update date="2026-06-30" tags="giga-release,updates" %}
## 2026.06\_2.0 Canopus

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.7.0b3
* Updated Frigate to 0.17.2
* Updated Material You Utilities to 2.1.16
* Updated Tailscale to 0.28.1
* Updated Frigate to v5.15.4

</details>
{% endupdate %}

{% update date="2026-06-19" tags="updates" %}
## 2026.06\_1.7

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Supervisor to version 2026.06.2
* Updated H.A. OS to version 18.0

</details>
{% endupdate %}

{% update date="2026-06-17" tags="updates" %}
## 2026.06\_1.6

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.6.3

</details>
{% endupdate %}

{% update date="2026-06-10" tags="updates" %}
## 2026.06\_1.5

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Bubble Card to version v3.2.3
* Updated H.A. Core to version 2026.6.2

</details>
{% endupdate %}

{% update date="2026-06-09" tags="updates" %}
## 2026.06\_1.4

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Bubble Card to version v3.2.3

</details>
{% endupdate %}

{% update date="2026-06-07" tags="updates" %}
## 2026.06\_1.3

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated EcoFlow BLE to version v0.9.3
* Updated H.A. Core to version 2026.6.1
* Updated Material You Theme to 5.0.14
* Updated Material You Utilities to 2.1.15

</details>
{% endupdate %}

{% update date="2026-06-06" tags="updates" %}
## 2026.06\_1.2

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Material You Theme to 5.0.14
* Updated Material You Utilities to 2.1.15

</details>
{% endupdate %}

{% update date="2026-06-05" tags="updates" %}
## 2026.06\_1.1

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Material You Utilites to 2.1.14

</details>
{% endupdate %}

{% update date="2026-06-04" tags="month-release,updates" %}
## 2026.06\_1.0 Arcturus

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.6.0
* Updated Material You Utilites to 2.1.13
* Updated Material You Theme to 5.0.13
* Updated EcoFlow BLE to version v0.9.2
* Changed something on the Info tab

</details>
{% endupdate %}

{% update date="2026-05-30" tags="new-things,improvements,giga-release,updates" %}
## 2026.05\_2.0 Mirach

**Overall AI summary now directly to your phone twice per day!**

<details>

<summary>Changelog items</summary>

* Updated EcoFlow BLE to version v0.9.1
* Updated AstroWeather to v0.80.0
* Updated AstroWeather Card to version v0.80.0
* Changed something on the Info tab
* Overall AI summary notification is now avaliable

</details>
{% endupdate %}

{% update date="2026-05-27" tags="new-things,improvements,big-release,updates" %}
## 2026.05\_1.9

**Getting ready for the Giga release**

<details>

<summary>Changelog items</summary>

* Updated Simple Plant to version v2.0.0
* Updated Simple Plant card to v1.3.0
* Updated Material You Utilities to 2.1.12
* Added sky state to the welcome message on conditions tap on main dashbaord....
* Impoved the AI summary....
* Added new controls AI summary to the controls tab
* Added something to the Info tab
* Updated H.A. Supervisor to version 2026.05.1

</details>
{% endupdate %}

{% update date="2026-05-26" tags="updates" %}
## 2026.05\_1.8

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Bubble Card to version v3.2.1

</details>
{% endupdate %}

{% update date="2026-05-24" tags="updates" %}
## 2026.05\_1.7

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.5.4

</details>
{% endupdate %}

{% update date="2026-05-22" tags="improvements,updates" %}
## 2026.05\_1.6

**Improved our AI-powered things....**

<details>

<summary>Changelog items</summary>

* Updated Bubble Card to version v3.2.1
* Improved the Cameras AI summary

</details>
{% endupdate %}

{% update date="2026-05-20" tags="new-things,improvements,updates" %}
## 2026.05\_1.5

**Improved our AI-powered things....**

<details>

<summary>Changelog items</summary>

* Improved Astronomical H.A. Assist
* Improved the AI summary (Now called Overall AI summary, we don't renamed all articles here currently, but we will rename them!)
* Astronomical H.A. Assist is now also available in a Slovak version
* Updated H.A. Core to version 2026.5.3
* Added new cameras AI summary to the cameras tab
* Some card on the cameras tab was deleted....

</details>
{% endupdate %}

{% update date="2026-05-18" tags="updates" %}
## 2026.05\_1.4

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Bubble Card to version v3.2.0
* Updated Mosquitto broker to version 7.1.0

</details>
{% endupdate %}

{% update date="2026-05-16" tags="updates" %}
## 2026.05\_1.3

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.5.2
* Updated EcoFlow BLE to version v0.9.0
* Updated Material You Theme to 5.0.12
* Updated Material You Utilities to 2.1.11
* Updated Zircon3D Proxy to version 2.2.1
* Updated H.A. OS to version 17.3

</details>
{% endupdate %}

{% update date="2026-05-14" tags="updates" %}
## 2026.05\_1.2

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated Material You Theme to 5.0.12
* Updated Material You Utilities to 2.1.10
* Updated EcoFlow BLE to version v0.8.7

</details>
{% endupdate %}

{% update date="2026-05-07" tags="improvements,updates" %}
## 2026.05\_1.1

**Regular updates**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to version 2026.5.0
* Updated Material you theme to 5.0.11
* Updated Material you utilities to 2.1.9
* Updated Frigate to v5.15.3
* Overview dashboard is now admin only

</details>
{% endupdate %}

{% update date="2026-05-02" tags="month-release,fixes" %}
## 2026.05\_1.0 Alcor

**Some fixes....**

<details>

<summary>Changelog items</summary>

* Fixed something on the Tapo H100 card on controls tab

</details>
{% endupdate %}

{% update date="2026-04-30" tags="giga-release,improvements,feature-rollout,updates" %}
## 2026.04\_2.0 Sirius

**Now the 2D-View floorplan view is available even in a limited version....**

<details>

<summary>Changelog items</summary>

* A limited 2D View "floorplan" card for normal users is now available on the controls tab!
* Improved the AI summary
* Updated EcoFlow BLE to version v0.8.5
* Updated H.A. Core to version 2026.4.4

</details>
{% endupdate %}

{% update date="2026-04-29" tags="new-things,improvements" %}
## 2026.04\_1.12

**Roof demo controls available!**

<details>

<summary>Changelog items</summary>

* Roof demo controls available (some of them even for just regular users)
* Improved the AI summary....
* Some layout changes on the controls tab....
* Added an automation called "roof open(big)"

</details>

<figure><img src=".gitbook/assets/Screenshot_20260430_210614.png" alt=""><figcaption><p>Screenshot of version 2026.04_1.11</p></figcaption></figure>
{% endupdate %}

{% update date="2026-04-28" tags="improvements,feature-rollout,fixes" %}
## 2026.04\_1.11

**We improved the welcome message so it will tell you if the alarm is turned on.**

<details>

<summary>Changelog items</summary>

* Improved the AI summary....
* Improved the welcome message....
* Testing tab is now visible even for the Bombol.Space administrator

</details>

<figure><img src=".gitbook/assets/Screenshot_20260429_094021.png" alt=""><figcaption><p>Screenshot of version 2026.04_1.11</p></figcaption></figure>
{% endupdate %}

{% update date="2026-04-27" tags="improvements,new-things" %}
## 2026.04\_1.10

**We are now even more ready for the upcoming hosting pavilions!**

<details>

<summary>Changelog items</summary>

* Add some alert automation (Alert warning)
* Add some alert automation (Alert battery)

</details>
{% endupdate %}

{% update date="2026-04-26" tags="fixes,improvements,new-things" %}
## 2026.04\_1.9

**We did some improvements of the controls tab and the astronomical h.a. assist.**

<details>

<summary>Changelog items</summary>

* Changed the action of the "light(batt)" button in the 2D View "floorplan" card of the control room.
* Improved some alarm automations
* Added a switch card with the alert buttons to the controls tab
* Exposed more entities to assist

</details>
{% endupdate %}

{% update date="2026-04-25" tags="improvements,new-things" %}
## 2026.04\_1.8

**We did some improvements of the 2D View floorplan card.**

<details>

<summary>Changelog items</summary>

* Added dark mode image to the 2D View "floorplan" card
* Improve some alarm automations

</details>
{% endupdate %}

{% update date="2026-04-23" tags="bigger-release,big-release,new-things,updates,improvements" %}
## 2026.04\_1.7

**We added new sensors and made some improvements of the controls tab.**

<details>

<summary>Changelog items</summary>

* Added some state cards of new Tapo sensors (H100, T100, T110, T110)
* Added some control cards of new Tapo sensors (H100, T100, T110, T110)
* Created some automations with the new Tapo sensors (H100, T100, T110, T110)
* Added some 2D View "floorplan" card to the controls tab (for now, only the control room....) Warning: This feature is still in Alpha testing (As of April 23, 2026)
* Updated H.A. Core to version 2026.4.3
* Updated EcoFlow BLE to version v0.8.4
* Adjusted and/or improved some of the automations
* Maybe some layout changes on the controls tab

</details>

<figure><img src=".gitbook/assets/Screenshot_20260424_114404.png" alt=""><figcaption><p>Screenshot of version 2026.04_1.7</p></figcaption></figure>
{% endupdate %}

{% update date="2026-04-21" tags="new-things,updates" %}
## 2026.04\_1.6

**We added a new testing tab along with some updates.**

<details>

<summary>Changelog items</summary>

* Updated Material You Utilities to 2.1.8
* Propably updated File editor("App") to 6.0.0
* Created a tab named "testing" on the main dashboard (Visible only for admin....) (We will probably not log these changes in the testing tab in this changelog)

</details>
{% endupdate %}

{% update date="2026-04-19" tags="new-things,improvements" %}
## 2026.04\_1.5

**Meet your new AI assistant for astronomical insights.**

<details>

<summary>Changelog items</summary>

* Astronomical H.A. Assist available!

</details>

<figure><img src=".gitbook/assets/Screenshot_20260419_142149.png" alt=""><figcaption><p>Screenshot of the assist window in version 2026.04_1.5</p></figcaption></figure>
{% endupdate %}

{% update date="2026-04-14" tags="improvements,updates" %}
## 2026.04\_1.4

**Now the AI summary is even better!**

<details>

<summary>Changelog items</summary>

* Improve the camera alerts
* Improve the ai summary
* Updated Material You Utilities to ????

</details>

<figure><img src=".gitbook/assets/Screenshot_20260415_144410.png" alt=""><figcaption><p>Screenshot of version 2026.04_1.4</p></figcaption></figure>
{% endupdate %}

{% update date="2026-04-13" tags="new-things,improvements,updates" %}
## 2026.04\_1.3

**Introducing an AI summary for a smarter overview.**

<details>

<summary>Changelog items</summary>

* Updated H.A. Core to 2026.4.2
* Layout changes on the cameras tab
* Add an AI summary

</details>

<figure><img src=".gitbook/assets/Screenshot_20260413_154611.png" alt=""><figcaption><p>Screenshot of version 2026.04_1.3</p></figcaption></figure>
{% endupdate %}

{% update date="2026-04-12" tags="new-things,improvements,fixes" %}
## 2026.04\_1.2

**DevControl2 in your pocket – smaller displays no longer mean bigger problems.**

<details>

<summary>Changelog items</summary>

* Add state cards with sun entities to the observing window "section"on the conditions tab
* Fix mobile responsivity
* Improve the camera stream
* Delete moon size and constellation cards
* Improve layout

</details>

<figure><img src=".gitbook/assets/Screenshot_20260412_230513_Chrome.jpg" alt="" width="375"><figcaption><p>Screenshot of version 2026.04_1.</p></figcaption></figure>
{% endupdate %}

{% update date="2026-04-11" tags="new-things" %}
## 2026.04\_1.1

**Solar forecasts are now part of the dashboard.**

<details>

<summary>Changelog items</summary>

* Added documentation.
* Added some solar forecasts to the dashboard.

</details>

<div align="left"><figure><img src=".gitbook/assets/Screenshot_20260411_192358.png" alt=""><figcaption><p>Screenshot of version 2026.04_1.1</p></figcaption></figure></div>
{% endupdate %}
{% endupdates %}

[^1]: Home Assistant

[^2]: The new dashboard, not to be confused with Vega or Dashbaord

[^3]: For example, we fixed some strange value (\~3000h long night), and marked important values by bold text.

[^4]: Mainly about maintenance mode. It also got some typo fixes in the prompt.

[^5]: Role Based Acess Control

[^6]: Layout changes, Added "River Output Power" card, Added "Delta Output Power" card

[^7]: Changed "Vega" to "HotCat"

[^8]: Layout changes, added some card for "T100(door) ardilla", and maybe more

[^9]: An separator that is named "Thermometers"

[^10]: Indoor temperature, Indoor humidity, Indoor absolute humidity, Indoor thermometer serial stream

[^11]: An separator that is named "Pavillon visual"

[^12]: Request an roof open pavillon visual, Request an roof close pavillon visual

[^13]: Alarm

[^14]: so it now knows about the new "input\_button.dismiss\_alarm\_alert" input button

[^15]: Replaced "Giga Release Mizar" with "Month Release Vega"

[^16]: Ovládanie Annke01, Ovládanie Tapo01, Ovládanie Allsky

[^17]: Changed "Month Release Altair" to "Giga Release Mizar"

[^18]: Renamed divider called "Others" to "Ports/Sockets"

[^19]: Renamed something from "Ecoflow Delta(Big)" to "EcoFlow Delta(Big)"

[^20]: Renamed divider called "Ecoflow" to "Batteries"

[^21]: Astros PC

[^22]: USB-A Out power, USB-C Out power

[^23]: DC out

[^24]: Device energy graph, Device energy detail graph

[^25]: So it now know we sometimes charge river from delta...

[^26]: Tap action on Cameras AI summary card is now nothing.

[^27]: KK30 consumption, KK30 today's consumption, Astros consumption, Astros today's consumption

[^28]: KK30 socket, Astros socket

[^29]: The camera lights card now works for tapo01 - there was some problem...

[^30]: The #delta popup now shows battery percentage of the new Delta 2 Max extra battery

[^31]: Adminstrator's comments

[^32]: Advanced options

[^33]: Solar forecast cards

[^34]: Added "RiverSmall" prefix to 4 cards

[^35]: DeltaBig Estimated solar production Today (Per panel), DeltaBig Estimated solar production Tomorrow (Per panel), DeltaBig Highest power peak - today (Per panel), DeltaBig Highest power peak - tomorrow (Per panel)

[^36]: So it knows about the new Tapo C325WB Camera

[^37]: "Annke light" card is now called "Camera lights" and has sub-buttons...

[^38]: Advanced camera card

[^39]: Bubble card with some module

[^40]: Clicking on Overall summary now opens the last used assist.

[^41]: Clicking on Tapo h100 now opens nothing.

[^42]: "in-dashboard notification" for recent camera event now open an new popup with latest person and cat detected images when it is tapped.

[^43]: Maintenance mode is on! System may reboot unexpectly! Color red -> orange. Maintenance mode is on! System may reboot unexpectly! Color red -> orange. Alert (alarm-state) trigerred recently, please check! Color orange -> red.

[^44]: Motion detected in the control room recently!, Control room door was opened recently!, Roof request failed — check park/rain status!, Camera detected an event recently!

[^45]: Now it knows about Delta 2 Max

[^46]: DeltaBig 12V ports, DeltaBig AC ports, DeltaBig USB ports

[^47]: Bubble card separator: Other -> Lights

[^48]: Controls AI summary was always "unknown", so we deleted it.

[^49]: Separator that is named "Others"

[^50]: Alert (warning) trigerred recently, please check!, Alert (park) trigerred recently, please check!

[^51]: Alert (alarm-state) trigerred recently, please check!

[^52]: Separator that is named "Notifications"
