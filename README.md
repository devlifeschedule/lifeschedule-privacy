# Privacy Policy — LifeSchedule

**Last updated:** 19 May 2026

This Privacy Policy describes how LifeSchedule ("the app", "we", "us") handles
your information. LifeSchedule is developed and operated by Kristian Kirilov.
By using the app, you agree to the practices described below.

If you have questions, contact: **dev.lifeschedule@gmail.com**

---

## TL;DR

LifeSchedule is designed to keep your data on your device. We don't have user
accounts, we don't sell your data, and most of what you create in the app
(notes, tasks, photos, mood, habits) never leaves your iPhone.

A small number of features need to talk to third parties — weather lookup,
crash reporting, and advertising — and those are described in detail below.

---

## What information the app accesses

### 1. Health data (read-only)
With your permission, LifeSchedule reads two HealthKit data types:

- **Step count**
- **Sleep analysis**

The app uses these to show a daily summary in the Health tab. We **never
write** to HealthKit, never send your health data off the device, and never
share it with any third party. If you revoke HealthKit permission in iOS
Settings, the Health tab simply hides those values.

### 2. Camera and photo library
If you attach a photo to a note, LifeSchedule asks for permission to access
your photo library or camera. Photos you attach are stored **only on your
device**, inside the app's private `Documents/NotePhotos/` directory. They are
never uploaded, never shared, and are deleted when you delete the note or
uninstall the app.

### 3. Location (approximate, optional)
If you grant location permission, LifeSchedule sends your approximate location
(latitude/longitude) to two third-party APIs to display local weather:

- **Open-Meteo** — for the weather forecast itself
  ([privacy policy](https://open-meteo.com/en/terms))
- **Nominatim / OpenStreetMap** — to convert coordinates into a city name
  ([privacy policy](https://wiki.openstreetmap.org/wiki/Privacy_Policy))

No identifier is sent with your coordinates. We do not store your location.
If you deny location permission, the weather widget simply doesn't appear.

### 4. Crash reports and diagnostics (Sentry)
LifeSchedule uses **Sentry** to collect anonymous crash reports and error
logs so we can fix bugs. These reports include device model, iOS version,
app version, and the stack trace of the error — they do **not** include your
notes, tasks, name, photos, location, health data, or any other personal
content. Screenshots and session replay are disabled.

See Sentry's privacy policy: https://sentry.io/privacy/

### 5. Advertising (Google AdMob)
Free users see ads served by **Google AdMob**. Depending on your iOS
App Tracking Transparency choice:

- **If you allow tracking**, AdMob may use your device's advertising
  identifier (IDFA) to show more relevant ads.
- **If you ask the app not to track**, AdMob serves non-personalised ads
  only, with no advertising identifier.

We never share any other data with AdMob. See Google's privacy policy and
the AdMob data section: https://policies.google.com/privacy

### 6. Purchases (Apple)
In-app purchases (Lifetime Premium, coin packs) are processed entirely by
Apple. We do not see, receive, or store your payment information. Apple
sends us only an anonymous receipt confirming the purchase succeeded.

See Apple's privacy policy: https://www.apple.com/legal/privacy/

---

## What information we do NOT collect

- **No accounts or sign-ups.** The app has no login system.
- **No analytics SDKs** (other than the Sentry crash reporting described above).
- **No data sales.** We never sell, rent, or share your data with advertisers,
  data brokers, or any third party not listed in this policy.
- **No personal identifiers.** The "name" you enter in onboarding is stored
  locally on your device and never transmitted.

---

## How your data is stored

All notes, tasks, habits, mood entries, calendar events, shopping items,
photos, coins, streaks, achievements, and settings are stored **locally on
your device** in the app's sandboxed container.

A small subset of scalar values (coin balance, streak day count, achievement
unlocks) is synced across your own Apple devices via **iCloud Key-Value
Storage** if you are signed into iCloud. This sync is end-to-end managed by
Apple — we have no access to it. Notes, tasks, and photos do **not** sync
between devices.

---

## Your choices

- **Revoke HealthKit access:** iOS Settings → Privacy & Security → Health → LifeSchedule
- **Revoke Camera/Photos:** iOS Settings → Privacy & Security → Photos / Camera
- **Revoke Location:** iOS Settings → Privacy & Security → Location Services → LifeSchedule
- **Limit ad tracking:** iOS Settings → Privacy & Security → Tracking → LifeSchedule
- **Reset all in-app data:** Settings (in the app) → "Reset all data"
- **Export your data:** Settings → "Export backup" (creates a signed JSON file)
- **Delete everything:** Uninstall the app — iOS removes all locally stored data.

---

## Children

LifeSchedule is rated **4+** but is not specifically directed at children under
13. We do not knowingly collect any personal information from children. If you
believe a child has provided us with personal data, contact us and we will
remove it.

---

## Changes to this policy

If we materially change how the app handles data, we will update the "Last
updated" date at the top of this page and, where appropriate, notify you
inside the app.

---

## Contact

Questions, requests, or concerns:

**Kristian Kirilov**
Email: dev.lifeschedule@gmail.com
