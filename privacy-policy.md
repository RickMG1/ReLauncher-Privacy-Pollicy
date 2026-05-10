# Privacy Policy — ReLauncher

**Application:** ReLauncher (`com.re.launcher`)
**Effective date:** March 28, 2026
**Last updated:** May 10, 2026
**Version:** 1.2

---

## Overview

ReLauncher is a home screen launcher application for Android 12 and above. This Privacy Policy explains what information the app accesses, how it is used, and your rights as a user.

**Short version:** ReLauncher does not collect, store on any server, or transmit any personal data. The only external network request made by the app is to Open-Meteo (open-meteo.com) to display weather information on the weather live tile; this request uses your approximate location (city-level) and does not include any personal identifier. There are no analytics, no advertising, no tracking SDKs, and no third-party data sharing of any kind.

---

## 1. Information We Access

### Data that never leaves your device

ReLauncher does **not** collect, process, or transmit:

- Personal identifiers (name, email address, phone number, device ID)
- Precise location data (GPS-level coordinates)
- Browsing history or web activity
- Contacts, call logs, or messages
- Photos, videos, or personal files
- Payment or financial information
- Advertising identifiers (GAID or similar)
- Behavioral data or usage analytics
- Biometric data
- Health or fitness information

### Approximate location (coarse, optional)

ReLauncher requests the `ACCESS_COARSE_LOCATION` permission **solely** to fetch weather data for the weather live tile. This permission provides a city-level location (not GPS precision). The location is sent to a public weather API in a single network request to retrieve current weather conditions. It is **not** stored, logged, or used for any other purpose. As an alternative to granting location permission, you can enter a city name manually in the launcher settings — in that case no location permission is required. You can deny this permission at any time; the weather tile will not function, but all other features of the app remain available.

### Notification content (in-memory, filtered, optional)

If you grant notification listener access, ReLauncher reads the title and body of incoming notifications **in memory only** in order to filter out system-internal and low-signal notifications before counting unread badges per app. The title and body are never written to disk, never transmitted to any external service, and are discarded immediately after the badge count is updated. Only the numeric count per app is retained in memory.

---

## 2. Information Stored Locally on Your Device

ReLauncher stores only the minimum data required for the app to function. **All data remains exclusively on your device** and is never transmitted to any server, cloud service, or third party.

| Data | Purpose | Storage mechanism |
|---|---|---|
| Tile layout and page configuration | Remember the position, size, type, and page assignment of each tile on the home screen | Room database (`tiles_db`, local) |
| Theme and display preferences | Color accent, visual style, opacity, grid columns, status bar visibility, dock visibility, haptics, and other customization options | DataStore (`relauncher_prefs`, local) |
| Dock app packages | Package names of apps pinned to the dock bar | DataStore (`relauncher_prefs`, local) |
| Hidden apps list | Package names, labels, and entry points of apps the user chooses to hide, protected by biometric authentication | Room database (`relauncher_db`, local) |
| App launch frequency | Per-hour launch count for each app over a rolling 7-day window, used solely to power the time-aware suggested apps section | SharedPreferences (`metro_app_usage`, local) |
| Language preference | The interface language selected by the user | SharedPreferences (`metro_language`, local) |
| Weather city override | An optional city name entered by the user as a manual alternative to automatic location detection | DataStore (`relauncher_prefs`, local) |
| Onboarding state | Whether the user has completed the initial permissions walkthrough | SharedPreferences (`relauncher_onboarding`, local) |

None of this data is linked to any personal identity and none of it ever leaves the device.

---

## 3. Permissions and Why We Need Them

ReLauncher requests the following Android permissions. Each permission is used exclusively for the stated purpose.

### App and Device Permissions

| Permission | Why it is needed |
|---|---|
| `QUERY_ALL_PACKAGES` | Required for a home screen launcher to list all installed applications in the app drawer. Google Play explicitly exempts home screen launchers from the standard permission declaration requirement for this permission. |
| `REQUEST_DELETE_PACKAGES` | Allows the user to uninstall an application directly from the app drawer long-press menu. The system uninstall dialog is shown; ReLauncher does not uninstall apps silently. |
| `RECEIVE_BOOT_COMPLETED` | Allows the launcher to restore the tile layout and configuration after the device is restarted. |
| `VIBRATE` | Provides haptic feedback when interacting with tiles and interface elements. |
| `EXPAND_STATUS_BAR` | Allows the user to open the system notification shade by swiping down from the home screen. |
| `INTERNET` | Used to fetch weather data from a public weather API for the weather live tile. No personal data is transmitted. |
| `ACCESS_COARSE_LOCATION` | Used exclusively to obtain a city-level location for the weather live tile. Not stored, not shared, not used for any other purpose. |

### Wallpaper Permissions

| Permission | Why it is needed |
|---|---|
| `READ_WALLPAPER_INTERNAL` | Reads the current system wallpaper bitmap to apply the glass and frosted visual effects on tiles. The wallpaper image is processed locally and never stored or transmitted. |
| `SET_WALLPAPER` | Allows the user to set a new wallpaper from their gallery directly from the launcher settings. |
| `SET_WALLPAPER_HINTS` | Provides the system with metadata about how the wallpaper should be displayed (offsets and scaling). |
| `READ_EXTERNAL_STORAGE` *(API ≤ 32)* | Allows the user to select a wallpaper image from external storage on devices running Android 12L (API 32) or lower. Not requested on Android 13+. |
| `READ_MEDIA_IMAGES` *(API 33+)* | Allows the user to select a wallpaper image from the media store on devices running Android 13 (API 33) or higher. Replaces `READ_EXTERNAL_STORAGE` on modern devices. |

### Connectivity Tile Permissions

| Permission | Why it is needed |
|---|---|
| `ACCESS_WIFI_STATE` | Reads the current Wi-Fi connection status and connected network name (SSID) to display on the Wi-Fi live tile. No network data is collected or stored. |
| `ACCESS_NETWORK_STATE` | Reads general network connectivity state. Used by the internet speed live tile to determine whether a connection is active. |
| `BLUETOOTH` *(API ≤ 30)* | Reads Bluetooth state on Android 10 and earlier for the Bluetooth live tile. |
| `BLUETOOTH_CONNECT` *(API 31+)* | Reads Bluetooth adapter state, paired device names, and device battery levels on Android 12+ for the Bluetooth live tile. All data is displayed locally and never stored or transmitted. |
| `FLASHLIGHT` | Controls the device flashlight (torch) via the camera hardware API. No camera images are captured. |

### Widget Permission

| Permission | Why it is needed |
|---|---|
| `BIND_APPWIDGET` | Required to embed native Android widgets inside home screen tiles. |

### Biometric and Security Permissions

| Permission | Why it is needed |
|---|---|
| `USE_BIOMETRIC` | Protects access to the hidden apps vault with fingerprint, face recognition, or device PIN/pattern. Biometric data is managed entirely by Android and the device hardware (Trusted Execution Environment). ReLauncher never accesses or stores biometric data. |
| `USE_FINGERPRINT` | Backward compatibility alias for `USE_BIOMETRIC` on devices running Android 8 (API 26) or lower. |

### Notification Permission

| Permission | Why it is needed |
|---|---|
| `BIND_NOTIFICATION_LISTENER_SERVICE` | Allows reading active notifications to display numeric badge indicators on home screen tiles. ReLauncher briefly reads notification titles and body text in memory solely to filter out system-internal and low-signal notifications before counting the badge number. Only the numeric count per app is retained in memory. No notification content is written to disk or transmitted externally. |

---

## 4. Notification Access — Additional Disclosure

ReLauncher may request access to the Notification Listener Service. This access is used **solely** to count how many notifications are pending for each app so that numeric badges can be shown on tiles (for example, "3 unread messages" on a messaging app tile).

To apply filtering rules (e.g., excluding silent system notifications), ReLauncher reads notification title and body text transiently in memory. This content is processed once per notification event and is discarded immediately after the badge count for that app is updated.

ReLauncher does **not**:
- Persist the content, title, or body of any notification to disk
- Transmit notification data to any external service
- Use notification content for any purpose other than the filtering step described above

You can revoke this permission at any time in **Settings → Apps → Special app access → Notification access → ReLauncher**.

---

## 5. Location Access — Additional Disclosure

ReLauncher requests `ACCESS_COARSE_LOCATION` permission only when you enable the weather live tile. The approximate location is sent to a public weather API solely to retrieve current weather conditions for your area. As an alternative, you can enter a city name manually in the launcher settings; in that case location permission is not required.

ReLauncher does **not**:

- Track your location over time
- Store your location on the device beyond the active API call
- Share your location with any party other than the weather API provider
- Use location for advertising, analytics, or profiling of any kind

You can deny or revoke this permission at any time in **Settings → Apps → ReLauncher → Permissions → Location**. Denying location will disable automatic weather detection; all other features, including the weather tile with a manually-entered city, remain fully functional.

---

## 6. Biometric Data

The hidden apps vault uses Android's `BiometricPrompt` API. All biometric processing (fingerprint matching, face recognition) is performed entirely within the device's Trusted Execution Environment (TEE) or Secure Enclave, managed by Android and the device hardware manufacturer. ReLauncher **never receives, processes, or stores** any biometric data.

---

## 7. Internet Speed Tile

The internet speed live tile measures current download and upload speeds using Android's `TrafficStats` API. This API provides system-wide cumulative byte counters; it does **not** perform packet inspection, URL monitoring, or per-application traffic analysis. The data is sampled once per second, displayed on the tile, and discarded. No network traffic data is stored or transmitted.

---

## 8. Music Tile

The music live tile displays the currently playing track (song title, artist, and album art) by reading the active media session via Android's `MediaSessionManager` API. This information is obtained from the same system source used by the notification shade and lock screen. ReLauncher does **not** access audio content, control playback without user action, or store or transmit any media metadata.

---

## 9. Bluetooth and Wi-Fi Tiles

The Bluetooth live tile reads the adapter's enabled state, the names of paired (bonded) devices, and, where available, the battery level of connected devices. The Wi-Fi live tile reads the adapter's enabled state and the name (SSID) of the currently connected network. All of this data is sourced locally from the Android system, displayed in the tile, and never stored on disk or transmitted externally.

---

## 10. Children's Privacy

ReLauncher is not directed at children under the age of 13 (or the applicable age of digital consent in your region). We do not knowingly collect any personal information from children. If you believe a child has provided personal information through this app, please contact us so we can investigate.

---

## 11. Third-Party Services and SDKs

ReLauncher integrates the following third-party components:

| Component | Purpose | Data sent |
|---|---|---|
| Open-Meteo (open-meteo.com) | Fetches current weather conditions for the weather live tile | Approximate location (city-level); no personal identifier |
| Coil 3 (open-source image library) | Renders application icons and images locally | No user data; no remote image URLs are used |
| Google Play Services — Location | Obtains coarse device location for the weather API call | Approximate location, used only for weather API call |

ReLauncher does **not** integrate:
- Advertising networks
- Analytics platforms (e.g., Firebase Analytics, Mixpanel, Amplitude)
- Crash reporting services that transmit data externally (e.g., Crashlytics, Sentry)
- Social media SDKs
- Attribution or marketing tracking tools

---

## 12. Data Sharing

ReLauncher does not sell, rent, or share personal data with any third party. The only external data transmission is the city-level location sent to Open-Meteo (open-meteo.com), which does not include any personal identifier and is not retained by ReLauncher.

---

## 13. Data Retention and Deletion

All data stored by ReLauncher (tile configuration, theme preferences, hidden apps list, app usage frequency, language preference, dock configuration) is stored locally on your device within the application's private sandbox. This data persists only as long as the application is installed.

App usage frequency data is organized in hourly buckets and automatically purged after a 7-day rolling window.

**To delete all data stored by ReLauncher:**

1. Go to **Settings → Apps → ReLauncher → Storage**
2. Tap **Clear Data** — this removes all locally stored preferences and configuration
3. Alternatively, uninstall ReLauncher — Android will automatically remove all associated data

---

## 14. Device Backup

ReLauncher participates in Android's standard system backup (`android:allowBackup="true"`). Your tile layout, theme preferences, and other settings may be included in encrypted device backups managed by Android (e.g., Google One Backup). This backup is encrypted by Android and is governed by Google's backup policies; ReLauncher has no control over or access to backed-up data.

---

## 15. Security

ReLauncher stores all local data within Android's application sandbox, which restricts access from other applications. The Room database used to store the hidden apps list is protected by Android's standard file-level encryption on supported devices. No sensitive data is written to external storage or shared storage locations accessible by other apps.

---

## 16. Your Rights

Depending on your location, you may have the right to:

- **Access** the data stored about you (all of it is accessible directly on your device)
- **Delete** your data (by clearing app data or uninstalling the app)
- **Object** to or restrict processing (by revoking individual permissions via Android Settings)

Since all data is stored exclusively on your device and no personal data is transmitted externally, you have complete direct control over your data at all times.

---

## 17. Changes to This Policy

If we make material changes to this Privacy Policy, we will update the "Last updated" date at the top of this document and publish the revised version at the same URL. Continued use of ReLauncher after changes are posted constitutes acceptance of the updated policy.

---

## 18. Contact

If you have questions, concerns, or requests related to this Privacy Policy, please open an issue in the ReLauncher GitHub repository.

---

## 19. Governing Law

This Privacy Policy is governed by applicable data protection laws. For users in the European Union, the processing described in this policy is based on the legitimate interest of providing core launcher functionality. Location data used for weather is processed under your explicit consent (permission grant) and is not retained beyond the immediate API call.

---

*This Privacy Policy is effective as of March 28, 2026. Last updated May 10, 2026.*
