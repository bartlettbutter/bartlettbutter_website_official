---
layout: default
title: Sayminder
app_icon: /assets/app-icons/icon_Sayminder.png
app_description: "Privacy Policy"
permalink: /sayminder/privacy/
redirect_from:
  - /privacy-policies/sayminder/
---

**Effective Date:** December 13, 2026

Sayminder ("the App") is a free voice-first reminder app for iPhone and iPad. Privacy is central to how we built it. This policy explains exactly what data is involved when you use Sayminder and, more importantly, what isn't.

## The Short Version

| Question | Answer |
|----------|--------|
| Do you collect personal data? | No |
| Is my voice or transcript sent to your servers? | No |
| Are there accounts or logins? | No |
| Is there tracking or analytics? | No |
| Are there ads? | No |
| Is my data sold or shared? | No |
| Is the app safe for children? | Yes |

Your reminders, their transcripts, your scheduling, and text-to-speech all stay on your device. Your speech is transcribed on your device when an on-device speech model is available for your language; otherwise your audio is sent to Apple for transcription, as described below. We operate no servers that receive your data.

## What Data Is Collected

**None.** Sayminder has no user accounts, no analytics platform, no advertising SDK, and no tracking mechanism of any kind. We do not collect, store, or transmit personal information.

## How the App Uses Data Locally

### Microphone & Speech Recognition

When you grant microphone and speech-recognition permission, your speech is transcribed so it can become a reminder. When Apple's on-device speech model is available for your language, Sayminder requires on-device recognition, so your audio stays on your device. When it isn't available, your audio is sent to Apple, which transcribes it on its servers and returns the text, under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). Sayminder does not send your audio or transcripts to any server we control.

### Reminders & Notes

The reminders you create, including their titles, notes, times, recurrence, and the original spoken transcript, are stored only on your device, in a shared app container so the app, its widget, and the Siri/Shortcuts intent can read one source of truth. They are never uploaded.

### Calendar (Optional, Read-Only)

If you turn on **Show calendar events**, the app reads your system-calendar events to display them alongside your reminders. This access is read-only: Sayminder never creates, edits, or deletes calendar events, and the events are only read on your device to render the agenda. This layer is off until you enable it.

### National Holidays (Optional, Location)

If you turn on **Show national holidays**, the app asks for while-using location permission and takes a coarse (approximately kilometer-accuracy) location fix when it launches or returns to the foreground. Apple's MapKit converts that location into a country, so the coordinates are sent to Apple for this lookup and handled under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). Sayminder then sends only the two-letter country code (for example, "DE") to the public [Nager.Date](https://date.nager.at) holiday service to fetch that country's national holidays. Your coordinates are never sent to us or to the holiday service, and the holiday list is kept only in memory. This layer is off until you enable it.

### Scheduling & Text-to-Speech

Alarms, notifications, and spoken read-back are all handled on your device by the operating system's frameworks. No scheduling data or spoken text is sent anywhere.

## Permissions

Sayminder requests the following permissions:

| Permission | Purpose |
|------------|---------|
| **Microphone** | Capture your voice so a reminder can be created |
| **Speech Recognition** | Transcribe your speech into reminder text |
| **Notifications / Alarms (optional)** | Alert you at the reminder's time, only if you turn alerts on |
| **Calendar (read-only, optional)** | Show your existing events alongside reminders, only if you enable it |
| **Location (while using, optional)** | Find the country you're in to show its national holidays, only if you enable it |

No other permissions are requested: not camera, contacts, photos, or health data.

## Third-Party Services

Sayminder does not integrate any third-party analytics, advertising, or tracking services. Speech recognition uses Apple's speech-recognition framework, which runs on your device when an on-device model is available for your language and otherwise sends your audio to Apple for transcription. Scheduling and text-to-speech use Apple's system frameworks, which run as part of the operating system on your device. The optional holiday layer uses Apple's MapKit to resolve your country and the public Nager.Date service to look up holidays; Nager.Date receives only a country code.

## Data Sharing

We do not sell, rent, license, or share your data with anyone. Sayminder does not generate network traffic that transmits your reminders, transcripts, or calendar data. Your voice is sent only to Apple, and only when an on-device speech model isn't available for your language, as described above. The only third-party service it contacts is Nager.Date, for the optional holiday lookup described above, which receives just a country code.

## Data Retention & Deletion

We store no data on our servers, so there is nothing to retain or delete. All information on your device (reminders, notes, transcripts, preferences) is removed the moment you delete the app.

## Your Rights

Because we collect nothing, there is no personal data to access, correct, port, or erase on our end. You have complete control over everything stored locally by managing or removing the app.

## Children's Privacy

Sayminder does not collect information from anyone, including children under 13 (or the applicable age in your jurisdiction). Because no personal data is gathered, the app is safe for users of all ages.

## International Users

Because Sayminder collects no personal data, no cross-border transfer of personal information occurs.

## Changes to This Policy

If we update this policy, the revised version will be posted here with a new effective date. Continued use of the app after an update constitutes acceptance of the revised policy.

## Contact

Questions about this privacy policy? Email us at [contact@bartlettbutter.com](mailto:contact@bartlettbutter.com).
