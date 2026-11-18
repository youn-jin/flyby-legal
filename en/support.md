---
layout: default
title: Support — FlyBy
---

# FlyBy Support

Thank you for using FlyBy. Here are answers to common questions. · [한국어](../support)

---

## Aircraft on the map

### Q. I don't see any aircraft on the map.
Please check the following.

- Tap the refresh button at the bottom right of the map. Auto Refresh is set to "Manual" by default, so the app fetches new data only when it opens and when you move the map.
- If the map is zoomed in very far, there may be no aircraft in view. Zoom out a little.
- Aircraft positions come from signals collected by ground receivers. Aircraft over the ocean or in areas without receivers do not appear.
- If you see "The OpenSky daily request limit has been reached", see "Request limit" below.

### Q. An aircraft's position is slightly off.
Position data arrives several seconds to ten or more seconds late, and the screen does not change until the next refresh. A fast aircraft travels several kilometers in that time. "Last Contact" in the details shows how old the data is.

### Q. I want to hide aircraft parked at airports.
Turn off Settings → Display → "Show Aircraft on Ground".

### Q. I can't zoom out any further.
The larger the area, the more of the request limit each fetch uses, so the map only zooms out to a certain point. To see another region, move the map. You can view anywhere in the world.

### Q. I want the map to refresh automatically.
In Settings → "Auto Refresh", choose 10 seconds, 15 seconds, 30 seconds, or 1 minute. Shorter intervals use up the request limit faster.

---

## Request limit

### Q. I see "The OpenSky daily request limit has been reached".
The OpenSky Network, which provides the aircraft data, limits how much can be requested per day. Without an API client, the limit is counted per internet connection (IP address), so it includes requests made by other people on the same network. The limit resets daily. The message shows how long until the app tries again, and the app stops fetching until then.

### Q. Can I raise the limit?
Yes, if you have an OpenSky Network account. Create an API client on your account page at [opensky-network.org](https://opensky-network.org), enter its Client ID and Client Secret in FlyBy under Settings → "OpenSky API Client (Optional)", and tap "Save and Apply". The daily limit goes from 400 to 4,000 credits. "Credits Left Today" in Settings shows how much is left.

This is optional and is not an account for FlyBy. The values you enter are stored only on your device.

### Q. I tapped "Save and Apply" and it says authentication failed.
Check that the Client ID and Client Secret are entered exactly, with no spaces before or after. They must be the values of an **API client** created on your account page, not your OpenSky username and password.

---

## Routes and times

### Q. The origin and destination are missing.
Routes are looked up by callsign in a scheduled-route table. Flights that are not in the table, such as cargo, charter, and private flights, show "No route information".

### Q. The route shown is wrong.
The table lists the scheduled route for each callsign, so temporary changes and other legs flown under the same callsign may not be reflected. Please treat it as a reference only.

### Q. Are the departure and arrival times accurate?
They are **estimates**, not airline schedules. The departure time is when the track begins, and the estimated arrival time is the remaining distance to the destination airport divided by the current speed. The actual arrival time can differ.

---

## Weather and units

### Q. Is the weather in the details the weather at the aircraft's altitude?
No. It is the weather on the **ground** directly below the aircraft. The weather shown on the map screen is the surface weather at the center of the map. Weather data is provided by Apple Weather.

### Q. Altitude and speed are shown in two units.
The app shows aviation units (ft, kt) and metric units (m, km/h) together. Choose which comes first in Settings → Display → "Units".

---

## Location permission

### Q. The map doesn't move when I tap the location button.
Location permission may be off. Go to iOS Settings → Privacy & Security → Location Services → FlyBy and choose "While Using the App".

### Q. Can I use the app without allowing location?
Yes. Everything except the location button works.

### Q. Where is my location sent?
Your location itself is not sent off your device. However, when you move the map to your area, the coordinates of that map area are used to fetch aircraft and weather. See the [Privacy Policy](./privacy) for details.

---

## Devices and languages

### Q. Which devices are supported?
iPhone and iPad with iOS 18 or later. The layout adapts to the screen size.

### Q. Which languages are supported?
English and Korean. The app is shown in English unless the device language is Korean.

### Q. Are there paid features or ads?
No. FlyBy is free, with no ads and no in-app purchases.

### Q. Can I use it for navigation or flight operations?
No. FlyBy is an informational app for hobby and reference use. Do not use the positions, altitudes, speeds, or weather it shows for navigation, flight operations, or any safety-related decision.

---

## Data sources

- Aircraft positions and tracks: [The OpenSky Network](https://opensky-network.org)
- Routes: [adsbdb](https://www.adsbdb.com)
- Weather: Apple Weather ([data sources](https://weatherkit.apple.com/legal-attribution.html))

---

## Contact and feedback

Feedback, bug reports, and feature suggestions are welcome.

📧 **younjin@me.com**

I will reply as soon as I can.

---

[← Home](./) · [Privacy Policy](./privacy)
