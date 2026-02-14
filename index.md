---
layout: default
title: Privacy Policy
---

# SafePath — Privacy Policy

**Effective Date:** February 13, 2026  
**Last Updated:** February 13, 2026

## Overview

SafePath ("the App") is an emergency preparedness app developed by SafePath Team. Your privacy is important to us. This policy explains what data we collect, how we use it, and your choices.

## Information We Collect

### Location Data
- We access your device location to provide relevant emergency alerts, evacuation routes, and nearby shelter information.
- Location data is processed on-device and used to query public safety APIs (USGS, NOAA, FEMA, EPA).
- We do not store your precise location on our servers.

### Device Token
- If you enable push notifications, we store your device's push notification token to deliver emergency alerts.
- This token is stored on our servers (AWS) solely for alert delivery.

### Household Information
- Emergency kit settings, household size, and preparedness data are stored locally on your device.
- This data is not transmitted to our servers.

### Usage Data
- We do not collect analytics, usage data, or tracking information.

## How We Use Your Data

- **Emergency alerts:** Your approximate location is used to filter relevant alerts from USGS, NOAA, FEMA, EPA, and NASA FIRMS.
- **Push notifications:** Your device token is used to send emergency alerts.
- **AI Health Guidance:** If you use the AI health guidance feature, your queries are sent to Google Gemini's API. We do not store these queries.

## Third-Party Services

We use the following third-party services to provide emergency data:

- **USGS** — Earthquake data
- **NOAA National Weather Service** — Weather alerts
- **FEMA** — Disaster declarations
- **EPA AirNow** — Air quality data
- **NASA FIRMS** — Wildfire data
- **Google Gemini** — AI-powered health guidance
- **Mapbox** — Offline map tiles
- **Apple Push Notification Service** — Push notifications

These services have their own privacy policies. We send only the minimum data necessary (location coordinates) to retrieve relevant alerts.

## Data Storage & Security

- Local data is stored on your device using Core Data.
- Push notification tokens are stored in AWS DynamoDB with encryption at rest.
- All network communication uses HTTPS.

## Data Retention

- Device tokens are retained as long as your app is registered for notifications.
- We do not retain location data.
- Local app data persists until you delete the app or use the "Fresh Start" feature.

## Children's Privacy

SafePath does not knowingly collect information from children under 13. The app is designed for general audiences to help families prepare for emergencies.

## Your Choices

- **Location:** You can disable location access in iOS Settings. Some features will be limited.
- **Notifications:** You can disable push notifications in iOS Settings.
- **Data deletion:** Use the "Fresh Start" option in the app to clear all local data, or simply delete the app.

## Changes to This Policy

We may update this policy from time to time. Changes will be reflected by the "Last Updated" date above.

## Contact Us

If you have questions about this privacy policy, contact us at:

**Email:** safepathteam@gmail.com

---

*SafePath is not affiliated with any government agency. Emergency data is sourced from publicly available government APIs.*
