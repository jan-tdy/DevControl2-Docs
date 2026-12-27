---
icon: traffic-light
---

# GO / WAIT / NO-GO

The card at the top of the Vega Overview tab answers one question: is it worth observing tonight?

## What the card shows

**The verdict and the reason.** One of:

* **GO**: conditions look good. The card says "all clear".
* **WAIT**: not yet, or not sure. The reason says why, for example the imaging window has not started, or the data is too old.
* **NO-GO**: do not plan a session. The reason says why.
* **DAY**: the Sun is above the horizon. The card shows the outlook for tonight instead, because a verdict for right now does not apply.
* **Unknown**: the verdict is not available.

**A countdown.** Time until the imaging window starts, or time left in it, or that the window is over.

**Night quality in percent.** The AstroWeather quality of the imaging window. It is for information and does not change the verdict.

**The Visual pavilion roof.** Open or closed, from the roof sensor.

**How long the verdict has been valid.** For example "since 17:05 UTC (42 min)". After a restart of the system the card says the verdict has been unchanged since the restart, because the real age is not known.

## What the verdict is based on

The verdict looks at the forecast and at the power stations:

| Input | NO-GO |
|---|---|
| Cloud cover | above 50 % |
| Rain | any precipitation |
| Lowest EcoFlow battery (River or Delta) | below 30 % |

**WAIT** means conditions are borderline (moderate cloud cover, a battery that is getting lower) or the imaging window is not open. The **Debug** section of the card lists the exact values it uses right now.

If no data arrives from the EcoFlow power stations for 15 minutes, the verdict switches to **WAIT** with the reason "data outdated", so you never plan a night on old numbers.

{% hint style="warning" %}
GO is not a guarantee. It is a quick summary of a forecast, a battery level and a time window. It does not look at the roof, the equipment or the sky above you. Check the cameras and the real conditions before you start.
{% endhint %}

## Expandable sections

Tap a heading on the card to expand it.

**Sky conditions.** Moon illumination with the next moonrise and moonset, seeing, transparency, cloud cover, wind, outdoor temperature, outdoor humidity, dew point and dew risk, the indoor temperature and humidity, and the deep-sky forecast for today and tomorrow. Outdoor values are forecasts from AstroWeather. Indoor values are measured inside the control room and are not used for the dew risk.

**What to shoot tonight.** Up to six bright deep-sky objects that are higher than 30° above the horizon in the middle of the imaging window, sorted by altitude, with their distance from the Moon. A warning sign marks an object closer than 30° to the Moon. The list is a fixed set of ten well-known objects. It is a suggestion, not a forecast of conditions.

**Debug.** The raw values and thresholds the card uses. Useful when you want to see why the verdict is what it is.

## Get notified

You can receive a phone notification when the verdict changes to GO or NO-GO. See [Preferences](preferences.md) and [Phone notifications](../mobile-app/phone-notifications.md).
