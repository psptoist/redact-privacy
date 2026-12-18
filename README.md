# Redact Privacy Policy

**Effective date:** December 18, 2026

This Privacy Policy explains how the Redact Chrome extension ("Redact", "the Extension") handles information. Redact is designed to work entirely in your browser.

## Information Redact handles

**Website content.** To redact words and phrases you choose, Redact reads visible text on HTTP and HTTPS web pages that you visit. This text is processed locally in your browser only to find and hide the terms you have configured. Redact does not transmit page text to the developer or any third party, and does not store page text.

In Blur mode, the original text remains in the page's DOM. In Black bar and Replace modes, the original text is held in the Extension's memory so it can be restored when you change settings or turn redaction off. This in-memory data is not saved or transmitted and is discarded when the page is closed or reloaded.

**Site information.** When you open the Redact popup, Redact reads the current tab's hostname so it can show the current site and apply any site-specific rules. Redact does not keep a browsing history log. A site's hostname is stored locally only if you create site-specific rules or pause redaction for that site.

**Settings and rules.** Redact stores your redaction settings locally using `chrome.storage.local`. This includes your selected appearance mode, default replacement text, global rules, site-specific rules, and pause states.

## How information is used

Information handled by Redact is used only to provide the Extension's single purpose: hiding user-selected words and phrases on web pages.

Redact does not:

- Send page content, browsing activity, settings, or other data to the developer or third parties.
- Use analytics, tracking, advertising, or profiling.
- Sell, rent, or transfer user data.
- Use or transfer user data to determine creditworthiness or for lending purposes.
- Make network requests.

Redact's use of user data is limited to providing its user-facing redaction features and complies with the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Data storage and deletion

All rules and settings are stored locally on your device. You can change or delete them at any time in the Redact popup. Removing the Extension from Chrome deletes its locally stored settings.

## Permissions

- **storage** — saves your rules and settings locally in your browser.
- **activeTab** — lets the popup identify the current site and check whether the page script is available.
- **Host access to HTTP and HTTPS pages** — required to automatically apply your redaction rules to pages you visit.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a new effective date.

## Contact

For questions about this Privacy Policy, contact: mail.kaustubhkadu@gmail.com.
