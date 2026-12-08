---
layout: default
title: Privacy Policy — FlyBy
---

# FlyBy Privacy Policy

**Effective date: December 8, 2026** · [한국어](../privacy)

This policy explains what information FlyBy (the "app") uses and why.

**The app does not collect or store personal information.** It has no accounts, no advertising, and no analytics, and the developer does not operate a server.

This policy describes version 1.1. Version 1.0 gets aircraft data from The OpenSky Network; the differences are noted in each section.

---

## 1. Information the app handles

The app does not ask for your name, email address, phone number, or any other identifying information. It handles only the following, to provide its features.

### (1) Location (optional)
- **What**: your device's current location (latitude and longitude)
- **Why**: to move the map to your area and to show where you are on the map
- **When it is requested**: the first time you tap the location button on the map
- **How it is handled**: it is used only on your device and is not stored. Your location itself is not sent anywhere. However, once the map has moved to your area, the map coordinates included in the requests described in section 3 are near your location.
- **Declining**: everything except the location button works without this permission.

### (2) App settings
- **What**: auto refresh interval, units, and whether aircraft on the ground are shown
- **Where**: on your device only. They are not sent anywhere.

### (3) Information stored by the previous version (1.0)
- **What**: the OpenSky API client (Client ID and Client Secret) you entered in Settings in version 1.0, and a temporary copy of route information you looked up
- **Where**: on your device only (the Client Secret in the iOS keychain). The developer cannot receive or see these values.
- **Version 1.1**: does not use this information and deletes it from the device the first time it runs after the update.

---

## 2. Retention and deletion

The app does not store your information on a server. Only the app settings are kept on your device, and they are removed when you delete the app.

If you entered an OpenSky API client in version 1.0, update to 1.1 and open it once, or tap "Remove Credentials" in the 1.0 settings, before deleting the app. Values stored in the iOS keychain can remain on the device after the app is deleted.

---

## 3. Information sent to other services

The app does not share or sell your information. To show information on screen, it sends requests to the services below. These requests do not include your name, contact details, or device identifiers. As with any internet connection, each service can see the IP address a request comes from.

### (1) adsb.lol (aircraft positions and tracks)
- **What is sent**: the coordinates of the map center and a search radius, and the identifier of the aircraft you select. No account or credentials are sent.
- **When**: when the app opens, when you refresh, when you move the map, when you select an aircraft, and at each interval if auto refresh is on
- **Service**: [adsb.lol](https://adsb.lol)
- **Version 1.0**: instead of adsb.lol, sends the coordinate range of the visible map area and the aircraft identifier to The OpenSky Network (with your API client credentials, if you entered one). [OpenSky Network Privacy Policy](https://opensky-network.org/about/privacy-policy)

### (2) adsbdb (route information)
- **What is sent**: the callsign of the aircraft you select
- **When**: when you select an aircraft
- **Service**: [adsbdb.com](https://www.adsbdb.com)

### (3) Apple Weather (weather)
- **Provider**: Apple Inc.
- **What is sent**: the coordinates of the map center and of the aircraft you select
- **When**: when you move the map and when you select an aircraft
- **Policy**: [Apple Privacy Policy](https://www.apple.com/legal/privacy/)

---

## 4. Your choices

- **Change or withdraw location permission**: iOS Settings → Privacy & Security → Location Services → FlyBy
- **Delete all data**: delete the app (if you entered an OpenSky API client in version 1.0, see section 2)

Because the app has no user database, there is nothing for the developer to look up, correct, or delete on your behalf. The steps above take effect immediately.

---

## 5. Children

The app does not collect personal information from anyone, including children.

---

## 6. Security

- All network communication uses HTTPS (TLS).
- The app has no server of its own, so there is no server-side data to be leaked.

---

## 7. Changes to this policy

If this policy changes, the new version will be posted on this page with a new effective date. Significant changes, such as collecting more information, will be announced on this page at least 7 days before they take effect.

---

## 8. Contact

Questions or complaints about privacy:

- **Developer**: Younjin
- **Email**: younjin@me.com

---

[← Home](./) · [Support](./support)
