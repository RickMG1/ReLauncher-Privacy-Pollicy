# Privacy Policy — ReLauncher

**Application:** ReLauncher (`com.re.launcher`)
**Effective date:** March 28, 2026
**Last updated:** March 28, 2026
**Version:** 1.0

---

## Overview

ReLauncher is a home screen launcher application for Android 12 and above. This Privacy Policy explains what information the app accesses, how it is used, and your rights as a user.

**Short version:** ReLauncher does not collect, store on any server, or transmit any personal data. There are no analytics, no advertising, no tracking SDKs, and no third-party data sharing of any kind.

---

## 1. Information We Do Not Collect

ReLauncher does **not** collect, process, or transmit:

- Personal identifiers (name, email address, phone number, device ID)
- Location data (precise or approximate)
- Browsing history or web activity
- Contacts, call logs, or messages
- Photos, videos, or personal files
- Payment or financial information
- Advertising identifiers (GAID or similar)
- Behavioral data or usage analytics
- Biometric data
- Health or fitness information
- Sensitive personal information of any kind

---

## 2. Information Stored Locally on Your Device

ReLauncher stores only the minimum data required for the app to function. **All data remains exclusively on your device** and is never transmitted to any server, cloud service, or third party.

| Data | Purpose | Storage mechanism |
|---|---|---|
| Tile layout configuration | Remember the position, size, and type of each tile on the home screen | Room database (local) |
| Theme preferences | Color accent, visual style, opacity, grid columns, and other customization options | DataStore (local) |
| Hidden apps list | Package names of apps the user chooses to hide, protected by biometric authentication | Room database (local) |
| App launch frequency | Count of how many times each app is opened, used solely to power the "suggested apps" section | SharedPreferences (local) |
| Language preference | The interface language selected by the user | SharedPreferences (local) |

None of this data is linked to any personal identity and none of it ever leaves the device.

---

## 3. Permissions and Why We Need Them

ReLauncher requests the following Android permissions. Each permission is used exclusively for the stated purpose.

### App and Device Permissions

| Permission | Why it is needed |
|---|---|
| `QUERY_ALL_PACKAGES` | Required for a home screen launcher to list all installed applications in the app drawer. Google Play explicitly exempts home screen launchers from the standard permission declaration requirement for this permission. |
| `RECEIVE_BOOT_COMPLETED` | Allows the launcher to restore the tile layout and configuration after the device is restarted. |
| `VIBRATE` | Provides haptic feedback when interacting with tiles and interface elements. |
| `EXPAND_STATUS_BAR` | Allows the user to open the system notification shade by swiping down from the home screen. |
| `INTERNET` | Used exclusively by the Coil image library to load application icons from the local package manager. No user data is transmitted over the internet. |

### Wallpaper Permissions

| Permission | Why it is needed |
|---|---|
| `READ_WALLPAPER_INTERNAL` | Reads the current system wallpaper bitmap to apply the glass and frosted visual effects on tiles. The wallpaper image is processed locally and never stored or transmitted. |
| `SET_WALLPAPER` | Allows the user to set a new wallpaper from their gallery directly from the launcher settings. |
| `SET_WALLPAPER_HINTS` | Provides the system with metadata about how the wallpaper should be displayed (offsets and scaling). |
| `READ_EXTERNAL_STORAGE` | Allows the user to select a wallpaper image from external storage on devices running Android 12 (API 32) or lower. Not requested on Android 13+. |

### Connectivity Tile Permissions

| Permission | Why it is needed |
|---|---|
| `ACCESS_WIFI_STATE` | Reads the current Wi-Fi connection status to display it on the Wi-Fi live tile. No network data is collected or stored. |
| `ACCESS_NETWORK_STATE` | Reads general network connectivity state for the internet speed live tile. |
| `BLUETOOTH` *(API ≤ 30)* | Reads Bluetooth state on Android 10 and earlier for the Bluetooth live tile. |
| `BLUETOOTH_CONNECT` *(API 31+)* | Reads Bluetooth device name and connection state on Android 12+ for the Bluetooth live tile. |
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
| `BIND_NOTIFICATION_LISTENER_SERVICE` | Allows reading the count of active notifications for each application in order to display numeric badge indicators on home screen tiles. **ReLauncher does not read the content, sender, or any details of notifications.** Only the numerical count per app is used, processed in memory, and never stored or transmitted. |

---

## 4. Notification Access — Additional Disclosure

ReLauncher may request access to the Notification Listener Service. This access is used **solely** to count how many notifications are pending for each app so that numeric badges can be shown on tiles (for example, "3 unread messages" on a messaging app tile).

ReLauncher does **not**:
- Read the title or content of any notification
- Read the sender or source of any notification
- Store notification data of any kind
- Transmit notification data to any external service

You can revoke this permission at any time in **Settings → Apps → Special app access → Notification access → ReLauncher**.

---

## 5. Biometric Data

The hidden apps vault uses Android's `BiometricPrompt` API. All biometric processing (fingerprint matching, face recognition) is performed entirely within the device's Trusted Execution Environment (TEE) or Secure Enclave, managed by Android and the device hardware manufacturer. ReLauncher **never receives, processes, or stores** any biometric data.

---

## 6. Children's Privacy

ReLauncher is not directed at children under the age of 13 (or the applicable age of digital consent in your region). We do not knowingly collect any information from children. Since ReLauncher collects no personal data from any user, there is no special risk to children's privacy. If you believe a child has provided personal information through this app, please contact us so we can investigate, although we have no mechanism to receive such data.

---

## 7. Third-Party Services and SDKs

ReLauncher does not integrate any third-party SDKs that collect user data, including:

- No advertising networks
- No analytics platforms (e.g., Firebase Analytics, Mixpanel, Amplitude)
- No crash reporting services that transmit data externally (e.g., Crashlytics, Sentry)
- No social media SDKs
- No attribution or marketing tracking tools

**Coil** (an open-source image loading library) is used to render application icons. It operates entirely locally, loading images from the Android package manager. No network requests for user data are made.

---

## 8. Data Sharing

ReLauncher does not share any data with any third party, because no data is collected. Specifically:

- No data is sold to any party
- No data is shared for advertising purposes
- No data is shared with analytics providers
- No data is transferred outside the device for any reason

---

## 9. Data Retention and Deletion

All data stored by ReLauncher (tile configuration, theme preferences, hidden apps list, app usage frequency) is stored locally on your device within the application's private sandbox. This data persists only as long as the application is installed.

**To delete all data stored by ReLauncher:**

1. Go to **Settings → Apps → ReLauncher → Storage**
2. Tap **Clear Data** — this removes all locally stored preferences and configuration
3. Alternatively, uninstall ReLauncher — Android will automatically remove all associated data

---

## 10. Security

ReLauncher stores all local data within Android's application sandbox, which restricts access from other applications. The Room database used to store the hidden apps list is protected by Android's standard file-level encryption on supported devices. No sensitive data is written to external storage or shared storage locations accessible by other apps.

---

## 11. Your Rights

Depending on your location, you may have the right to:

- **Access** the data stored about you (all of it is accessible directly on your device)
- **Delete** your data (by clearing app data or uninstalling the app)
- **Object** to or restrict processing (by revoking individual permissions via Android Settings)

Since all data is stored exclusively on your device and no data is transmitted externally, you have complete direct control over your data at all times.

---

## 12. Changes to This Policy

If we make material changes to this Privacy Policy, we will update the "Last updated" date at the top of this document and publish the revised version at the same URL. Continued use of ReLauncher after changes are posted constitutes acceptance of the updated policy.

We encourage you to review this page periodically.

---

## 13. Contact

If you have questions, concerns, or requests related to this Privacy Policy, please open an issue in the ReLauncher GitHub repository.

---

## 14. Governing Law

This Privacy Policy is governed by applicable data protection laws. For users in the European Union, the processing described in this policy is based on the legitimate interest of providing core launcher functionality, entirely within the user's device, with no external data transmission.

---

*This Privacy Policy is effective as of March 28, 2026.*

