# Privacy Policy — AreWeBusy.Now (Roku Channel)

**Effective Date:** December 13, 2026

This Privacy Policy describes how the **AreWeBusy.Now** Roku channel (part of the **FamilyCalendar** platform) handles information when installed and used on your Roku device.

## 1. Deployment Modes & Data Collection

**AreWeBusy.Now** is a companion display client that can connect to either:

1. **A Self-Hosted Server:** A private FamilyCalendar server operated by you or your household.
2. **A Hosted (SaaS) Account:** An official hosted AreWeBusy.Now cloud service operated by us (when available).

Across all modes:
- The Roku channel contains **no** third-party advertising SDKs, tracking pixels, or third-party ad networks.
- We do **not** sell or rent your personal information or household calendar data.

### Self-Hosted Mode
When connected to your own self-hosted server, the developer does **not** operate the backend, and does **not** collect, receive, store, or have access to your personal information or calendar data.

### Hosted (SaaS) Mode
If you choose to sign in to a hosted AreWeBusy.Now account (when offered), we process and store only the information necessary to provide the service—such as account identifiers, device pairing tokens, household configuration, and calendar/schedule data you choose to sync or create—on our hosted infrastructure.

## 2. Information Stored Locally on Your Roku Device

To function across launches, the channel stores a minimal set of configuration and session values locally on your Roku device using the Roku Registry (`roRegistrySection("AreWeBusy.Now")`):

- **Connection & Pairing Data:** Your configured server URL (`serverUrl`), a device-specific authentication token (`deviceToken`), and your household display name (`householdName`).
- **Display Preferences:** Selected calendar view (`activeView`), rolling day count (`rollingDays`), TV overscan adjustment (`overscanPct`), theme (`theme`), auto-refresh interval (`autoRefreshMin`), and server-synced appearance settings (`appearanceJson`).

Calendar events, schedules, and household member details fetched from your connected server are held only in volatile memory while the channel is running and are not written to persistent Roku storage.

## 3. Network Communication

When active, the channel communicates only in the following ways:

- **Local Network Discovery (LAN):** On your local network, the channel may send and listen for UDP discovery broadcasts (port `7370`) to locate a local FamilyCalendar server on the same network.
- **Server / Service API Requests:** The channel sends authenticated HTTP/HTTPS requests solely to the `serverUrl` you select or enter during setup (whether your self-hosted server or our hosted AreWeBusy.Now service) in order to pair the device, retrieve calendar events, and refresh display configuration.

No network requests are made to third-party marketing or advertising endpoints.

## 4. Roku Platform Data

Your use of a Roku streaming device and the Roku Channel Store is also governed by [Roku's Privacy Policy](https://docs.roku.com/published/userprivacypolicy). Roku, Inc. may independently collect platform-level device, network, or usage information in accordance with its own policies.

## 5. Data Retention and Deletion

- **Unpairing / Disconnecting:** You can clear your stored server URL, device token, and household name from the Roku device at any time using the **Disconnect / Unpair** option inside the channel's settings.
- **Removing the Channel:** Uninstalling the AreWeBusy.Now channel from your Roku device removes its local registry data from the device.
- **Server-Side & Account Data:**
  - *Self-Hosted:* Calendar data retention is controlled entirely by you and your household administrator.
  - *Hosted (SaaS):* You may request deletion of your hosted account and associated calendar data at any time via your account settings or by contacting us below.

## 6. Children's Privacy

The channel is a family calendar display intended for household use under the supervision of a parent or household administrator, and does not knowingly collect personal information directly from children without parental/guardian consent. Household member names or family events displayed on screen come solely from your connected self-hosted server or authorized household account.

## 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect updates to the channel or legal requirements. Any changes will be posted with an updated effective date.

## 8. Contact

If you have questions about this Privacy Policy, please contact:

- **Developer / Publisher:** `[Your Name or Organization]`
- **Email:** `[support@example.com]`
- **Project / Support URL:** `[https://example.com/support]`
