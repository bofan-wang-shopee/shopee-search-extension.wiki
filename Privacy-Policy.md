# Privacy Policy for Shopee Search Debugger

**Effective Date:** October 30, 2025  
**Last Updated:** October 30, 2025

## Overview

Shopee Search Debugger is an internal debugging tool designed exclusively for Shopee Backend developers. This extension is not intended for public use and is only accessible to authorized Shopee employees.

## Data Collection

### Email Address (Personally Identifiable Information)

- **What we collect:** Your Chrome profile email address
- **Purpose:** To authenticate users through Shopee's internal Soup authorization system (`soup.shopee.io`)
- **How we use it:** Sent in real-time to verify access permissions. Not stored by the extension.
- **Sharing:** Only transmitted to Shopee's internal authentication service. Never shared with third parties.

### Local Data Processing

The extension also processes the following data locally in your browser for debugging purposes:

- **Watchlist Item IDs:** Stored locally in your browser's localStorage. You can manage these through the extension popup.
- **Shopee User ID:** Fetched from Shopee's API and displayed in the popup. Not stored.
- **Search API Responses:** Temporarily cached in browser memory to display debug information. Cleared when you close the tab.

**Important:** All local data remains in your browser and is never transmitted to external services.

## Data Sharing and Third Parties

- We do NOT sell or transfer user data to third parties
- We do NOT use user data for purposes unrelated to debugging functionality
- We do NOT use user data for creditworthiness or lending purposes
- Email addresses are only sent to Shopee's internal authentication service for authorization

## Permissions

The extension requires the following host permission:

- `soup.shopee.io` - For user authentication through Shopee's internal authorization system

The extension also uses content scripts with declarative matches to inject debugging tools on Shopee regional domains (PH, SG, MY, ID, TH, VN, TW, BR, MX, CO, CL, PL, AR). These content scripts work in combination with the `activeTab` permission and do not require broad runtime host permissions.

## Your Control

- Uninstall the extension at any time to stop all data collection
- Manage or clear watchlist items through the extension popup
- Clear browser localStorage to remove locally stored data

## Contact

For questions regarding this privacy policy:
- **Contact:** Shopee Backend Team
- **Internal Use Only:** This tool is for authorized Shopee employees only

## Updates

We may update this privacy policy from time to time. Changes will be reflected in the "Last Updated" date above.

---

**Note:** This extension is designed for internal use by Shopee Backend developers only.

