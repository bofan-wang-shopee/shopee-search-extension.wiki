# Privacy Policy for Shopee Search Debugger

**Effective Date:** October 30, 2025  
**Last Updated:** September 24, 2026

## Overview

Shopee Search Debugger is an internal debugging tool designed exclusively for Shopee Backend developers. This extension is not intended for public use and is only accessible to authorized Shopee employees.

## Data Collection

### Email Address (Personally Identifiable Information)

- **What we collect:** Your Chrome profile email address, or the verified email address of a Google account you explicitly select for sign-in.
- **Purpose:** To check access through Shopee's internal Soup authorization system (`soup.shopee.io`).
- **How we use it:** Your email is sent to Soup for an authorization check. A Chrome profile email is read when needed and is not stored by the extension. If you sign in with Google, the extension stores only the verified email address in `chrome.storage.local` until you sign out or remove the extension. It does not store the short-lived Google OAuth access token.
- **Sharing:** Google sign-in uses Google's OpenID Connect service (`openidconnect.googleapis.com`) to verify the selected account; the verified email is sent to Shopee's Soup service for access control. The extension does not sell this information.

### Local Data Processing

The extension also processes the following data locally in your browser for debugging purposes:

- **Watchlist Item IDs:** Stored in the Shopee tab's `sessionStorage` so each tab has its own watchlist. You can manage the watchlist through the extension's controls.
- **Shopee User ID:** Fetched from Shopee's API and displayed in the popup. Not stored by the extension.
- **Search Requests, API Responses, and Item/Shop Details:** Search request context and returned content are processed locally to show debugging information. Selected details or raw responses are temporarily held in `chrome.storage.session` for the side panel and removed when the tab closes.
- **Display and Simulation Preferences:** Trace panel preferences and App simulation version settings can be stored in the Shopee site's `localStorage`.

**Important:** Debugging data remains in your browser and is not uploaded by the extension to an external analytics service. Authentication requests to Google and Shopee Soup are described above.

## Data Sharing and Third Parties

- We do NOT sell user data or transfer it for unrelated purposes
- We do NOT use user data for creditworthiness or lending purposes
- Google account verification communicates with Google's OpenID Connect service when you choose Google sign-in
- The email address used for authorization is sent to Shopee's internal Soup service; search debugging data is processed locally

## Permissions

The extension requests these host permissions for authentication:

- `soup.shopee.io` - Check whether an email is authorized through Shopee's internal Soup system.
- `openidconnect.googleapis.com` - Verify the email of a Google account explicitly selected for sign-in.

It also uses content scripts with declarative matches to provide debugging tools on Shopee regional domains (PH, SG, MY, ID, TH, VN, TW, BR, MX, CO, CL, PL, AR, LA, MM, KH). The extension uses `activeTab`, `sidePanel`, and browser storage permissions for its debugging interface.

## Your Control

- Uninstall the extension at any time to stop its operation and remove its extension storage.
- Sign out of Google in the extension to remove the stored verified Google email.
- Manage or clear watchlist items in each Shopee tab; closing the tab clears its session storage.
- Clear Shopee site storage to remove saved display or App simulation preferences.

## Contact

For questions regarding this privacy policy:
- **Contact:** Shopee Backend Team
- **Internal Use Only:** This tool is for authorized Shopee employees only

## Updates

We may update this privacy policy from time to time. Changes will be reflected in the "Last Updated" date above.

---

**Note:** This extension is designed for internal use by Shopee Backend developers only.

