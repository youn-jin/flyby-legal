---
layout: default
title: Privacy Policy — FlyBy
---

# FlyBy Privacy Policy

**Effective date: November 18, 2026** · [한국어](../privacy)

This policy explains what information FlyBy (the "app") uses and why.

**The app does not collect or store personal information.** It has no accounts, no advertising, and no analytics, and the developer does not operate a server.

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

### (3) OpenSky API client (optional)
- **What**: the Client ID and Client Secret of an API client that you created yourself at the OpenSky Network and entered in Settings
- **Why**: to authenticate with OpenSky so that its request limit is applied to your own account
- **Where**: on your device only (the Client Secret in the iOS keychain). These values are sent only to OpenSky's authentication server. The developer cannot receive or see them.
- **Optional**: if you leave this empty, requests are anonymous.

### (4) Temporary copy of route information
- **What**: part of the origin and destination airport information for flights you looked up
- **Why**: to avoid repeating the same lookup
- **Where**: on your device only. It contains nothing that identifies you.

---

## 2. Retention and deletion

The app does not store your information on a server. Items (2) to (4) above are kept only on your device, and you can delete them as follows.

- **OpenSky API client**: tap "Remove Credentials" in Settings. It is deleted immediately.
- **Everything else**: it is removed when you delete the app.

Values stored in the iOS keychain can remain on the device after the app is deleted. If you entered an OpenSky API client, tap "Remove Credentials" before deleting the app.

---

## 3. Information sent to other services

The app does not share or sell your information. To show information on screen, it sends requests to the services below. These requests do not include your name, contact details, or device identifiers. As with any internet connection, each service can see the IP address a request comes from.

### (1) The OpenSky Network (aircraft positions and tracks)
- **What is sent**: the coordinate range of the visible map area and the identifier of the aircraft you select. If you entered an OpenSky API client, its credentials.
- **When**: when the app opens, when you refresh, when you move the map, when you select an aircraft, and at each interval if auto refresh is on
- **Policy**: [OpenSky Network Privacy Policy](https://opensky-network.org/about/privacy-policy)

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
- **Delete your OpenSky API client**: Settings in the app → "Remove Credentials"
- **Delete all data**: do the above, then delete the app

Because the app has no user database, there is nothing for the developer to look up, correct, or delete on your behalf. The steps above take effect immediately.

---

## 5. Children

The app does not collect personal information from anyone, including children.

---

## 6. Security

- All network communication uses HTTPS (TLS).
- The Client Secret is stored in the iOS keychain.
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
