---
title: Planetenweg Privacy Policy
description: How Planetenweg uses location, camera access and journey records, and how to manage your data.
---

# Planetenweg Privacy Policy

**29 December 2026** · Applies to Planetenweg for Android 0.4.0 · `app.planetenweg`

Sergio Workshop develops Planetenweg and is responsible for how the app handles your information.

**Privacy contact** · [sergio.workshop.liable900@slmail.me](mailto:sergio.workshop.liable900@slmail.me)

Planetenweg lets you explore the Solar System without creating an account. You can use the atlas and simulate a journey without giving the app your location. Camera access is optional and is used for augmented reality (AR).

## Real journeys and location

Before your first real journey, Planetenweg explains how location is used. If you choose **Continue**, the app requests precise location access if needed. It uses the fused location provider in Google Play services to read coordinates, accuracy, time and speed. These readings let the app estimate distance, move your spacecraft and detect when you leave a stop. Approximate location may be too imprecise for the app to count your movement. The app does not read a step counter.

**Location checks can continue when the app is minimised, the screen is locked or you swipe the app away.** A foreground service runs during tracking. Android may show an ongoing notification depending on your settings.

**Pausing a journey stops distance counting.** If movement alerts or automatic resume are enabled, less frequent location checks continue during pauses. Turn both options off to stop location checks while paused. The journey service can remain available for manual resume.

Tracking stops when you end or cancel a journey, delete all walk data or reach the end of the route at Neptune. You can also revoke location access or force stop Planetenweg in Android settings.

Planetenweg uses location samples in memory. It does not save raw coordinates or a GPS route in your journey history or send a GPS track to Sergio Workshop. Depending on your device settings, [Google Location Accuracy](https://support.google.com/android/answer/15157297?hl=en) may separately send information about location, nearby networks and sensors to Google.

## Journey history and settings

Planetenweg stores records in private app storage on your device. These include session identifiers, virtual destinations, travel mode, journey scale, pace, distance, times, progress, discoveries and logbook entries. Your results may show average speed. This lets you resume a journey and review past walks, bicycle rides, vehicle journeys and simulations.

The app remembers your language, units, display and sound preferences, pause options and onboarding progress. Music and narration are included in the app. You can start narration in the atlas or on a guided journey. Playback can continue in the background or with the screen locked. Pause it in the player or from its notification. It does not record your microphone. Depending on your settings, journey and playback details may appear on the lock screen. Android diagnostic logs may contain technical errors and playback information.

## Camera and Google services

Before the first AR compatibility check, camera request or AR session, Planetenweg shows a notice. Choose **Not now** to skip AR and keep using the atlas and simulation. If you choose **Continue**, the compatibility check may contact Google before the camera permission prompt. With camera permission, the app uses the camera and device motion to place virtual objects in your surroundings. Planetenweg does not save photos or videos from the camera. It does not use ARCore Cloud Anchors or the Geospatial API. You can skip the AR view or revoke camera permission in Android settings.

Planetenweg uses [Google Play Services for AR](https://play.google.com/store/apps/details?id=com.google.ar.core) (ARCore), provided by Google under the [Google Privacy Policy](https://policies.google.com/privacy). [Google documents automatic collection by ARCore](https://developers.google.com/ar/develop/play-safety-label) of the following information.

- Google account identifiers when you are signed in, or device-specific identifiers when you are signed out.
- Information about which ARCore functions the app calls.
- Performance and diagnostic data about the app, ARCore and your device, such as loading times and frame rates.

Automatic ARCore collection cannot be turned off separately while using AR. In **Settings → About**, you can review the location and AR notices and reset the AR choice for your next visit. Planetenweg stores accepted notice versions locally. Resetting the choice does not revoke camera permission or delete data already collected.

Google uses this information to measure usage, diagnose problems and improve AR. Google services can communicate over the network. Camera permission controls access to the camera. It does not control all Google service communications. Planetenweg does not include advertising or a separate analytics or crash reporting service operated by Sergio Workshop.

## Sharing, backups and security

When you choose to share a result, Planetenweg prepares text and an image showing virtual destinations and statistics such as distance, duration and average speed. The card does not include GPS coordinates. The app you select receives temporary access to the image and can keep a copy under its own policies.

Android limits other apps' access to Planetenweg's private storage. In version 0.4.0, the standard Android backup and device transfer rules allow only ordinary preferences. They exclude journey history, active sessions, the last arrival, notice choices and temporary sharing cards. Restoring preferences does not start tracking. Older backups may contain previous records. Backup availability depends on your settings and provider. Google reports that ARCore encrypts collected data in transit using HTTPS on devices originally supplied with Google Play Store.

## How to delete your data

- **Journey history.** Ending a journey leaves its record in place. In Planetenweg, choose **Settings → Delete All Walk Data** to clear journeys, discoveries and logbook entries. This also stops an active journey and removes the cached result image. General preferences are retained.
- **Shared image.** A result image may remain in the cache until replaced or cleared. Use **Clear cache** in Android's app settings to remove it. This does not erase journey history.
- **All local data.** Use **Clear storage** in Android's app settings to remove history, preferences and cached files. Uninstalling normally removes these local files too.
- **Other copies.** These steps do not remove copies kept by recipients, backup providers or Google services. Manage backups with your provider. See [Google's retention information](https://policies.google.com/technologies/retention) and [Google Account controls](https://myaccount.google.com/).

## Age and privacy

Planetenweg is intended for people aged 13 and over. It is not directed at children under 13. Where local law requires a parent or guardian's permission, obtain it before using the relevant features. Parents and guardians can contact us about privacy concerns.

## Privacy requests and your rights

If you email us, we receive your address, message and any attachments you send. We use them to respond and handle your request. Please avoid sending precise locations, identity documents or other sensitive information. The retention period for correspondence depends on how long it takes to resolve the request and any applicable record-keeping duties.

We use location and camera data to provide the journey and AR features you choose. We store progress and preferences to keep your experience consistent between sessions. Where we need your consent, you can withdraw it. You can switch off location and camera access in Android settings at any time and continue using the atlas and simulation.

Where the GDPR or similar privacy laws apply, you may request access, correction, erasure, restriction or portability of your data. You may object to processing based on legitimate interests and withdraw consent at any time without affecting earlier lawful processing. You can complain to your local data protection authority. We cannot remotely retrieve or delete records held only on your phone. For help, write to [sergio.workshop.liable900@slmail.me](mailto:sergio.workshop.liable900@slmail.me).

## Service providers and international processing

Google describes its own processing, the entities responsible and the legal grounds it uses in its [privacy policy](https://policies.google.com/privacy). Google may process information outside the European Economic Area, including in the United States. Its [international transfer information](https://policies.google.com/privacy/frameworks) explains applicable safeguards, including adequacy decisions and standard contractual clauses, and how to contact Google for details.

This page is hosted on GitHub Pages. When you visit it, GitHub logs your IP address for security. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) for details about its processing and international transfers.

## Updates

We will post changes here with a revised effective date and provide additional notice or seek consent where required.
