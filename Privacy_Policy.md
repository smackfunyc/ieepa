# Privacy Policy — IEEPA Duty Refunds

**Extension name:** IEEPA Duty Refunds  
**Version:** 4.0  
**Effective date:** March 17, 2026  
**Last updated:** March 17, 2026

---

## 1. Overview

IEEPA Duty Refunds is a Chrome browser extension that helps importers estimate potential duty refunds following the Supreme Court's February 2026 ruling on IEEPA tariffs. This policy explains exactly what data the extension collects, how it is used, where it is stored, and what is never collected or transmitted.

We are committed to a simple principle: **your import data stays on your device.** We do not operate servers that receive, process, or store your trade data, API credentials, or personal information.

---

## 2. Data We Collect and Store

All data collected by this extension is stored exclusively in `chrome.storage.local` on your device. It is never transmitted to the developer or any third party other than as described in Section 3.

### 2.1 Session and Plan Data

When you choose a plan or activate the free trial, the extension stores:

| Data | Purpose | Where stored |
|---|---|---|
| Plan type (free, apikey, starter, pro, payg) | To display your current plan and enforce submission limits | `chrome.storage.local` |
| Submission count | To track usage against your plan's monthly limit | `chrome.storage.local` |
| License key | To validate your subscription | `chrome.storage.local` |

This data does not include your name, email address, billing information, or any personally identifiable information. Payment and billing are handled entirely by Stripe — we never see or store your credit card details.

### 2.2 Anthropic API Key (API Key Plan Only)

If you subscribe to the API Key Plan ($1.99/mo), you provide your own Anthropic API key. This key is:

- Stored only in `chrome.storage.local` on your device
- Never transmitted to our servers
- Sent only to `https://api.anthropic.com` directly from your browser, solely to perform analysis you explicitly initiate
- Never logged, shared, or retained by this extension outside of your local storage

You can remove your API key at any time by clicking **Sign out** in the extension footer, which clears all locally stored session data.

---

## 3. Data Transmitted to Third Parties

### 3.1 Anthropic API (API Key Plan only)

When you have provided an Anthropic API key and click **Analyze Entries**, the extension sends the following data directly from your browser to `https://api.anthropic.com`:

- HTS codes, countries of origin, customs values, and entry dates from your uploaded file
- PDF text content (if you uploaded a PDF document)
- Your Anthropic API key (in the request header, to authenticate)

This data is sent to Anthropic solely to perform the analysis you requested. It is governed by [Anthropic's Privacy Policy](https://www.anthropic.com/privacy) and [Terms of Service](https://www.anthropic.com/terms). We have no access to this data and do not receive any information from Anthropic about your requests.

**No API calls are made without your explicit action** (clicking Analyze Entries). If you have not provided an API key, no data is sent to Anthropic.

### 3.2 Stripe (Paid Plans)

Payment processing for paid plans is handled by Stripe. When you click a subscription or pay-per-use button, you are directed to a Stripe-hosted payment page. We receive only a license key from Stripe confirming your purchase. We do not receive your payment card number or full billing details. Stripe's data practices are governed by [Stripe's Privacy Policy](https://stripe.com/privacy).

### 3.3 Google Fonts

The extension loads fonts (Lora, Source Sans 3, Roboto Mono) from Google Fonts. Google may log font request metadata. See [Google's Privacy Policy](https://policies.google.com/privacy) for details.

---

## 4. Data We Do Not Collect

We want to be explicit about what this extension does **not** do:

- We do not collect your import data, HTS codes, customs values, or entry details on our servers
- We do not collect your name, email address, or contact information
- We do not use analytics, tracking pixels, or behavioral monitoring
- We do not read any web pages you visit
- We do not share any data with advertisers or data brokers
- We do not retain any data when you sign out or uninstall the extension

---

## 5. File Uploads

Files you upload (CSV, Excel, or PDF) are processed entirely within your browser. File contents are:

- Read into memory by the extension's JavaScript
- Never uploaded to our servers
- Sent to Anthropic's API only if you have provided an API key and clicked Analyze Entries
- Discarded from memory when you close the extension or clear the file

The extension enforces a 10MB file size limit and a 500-row limit as a performance safeguard, not for any data collection purpose.

---

## 6. Permissions Justification

The extension requests the following Chrome permissions:

**`storage`** — Used exclusively to save your plan type, submission count, license key, and (for API Key Plan) your Anthropic API key in `chrome.storage.local`. No data leaves your device via this permission.

**`activeTab`** — Used only to open your exported analysis report in a new browser tab. The report is generated locally from your own data. We do not read the content of any tab you are browsing.

**`host_permissions: https://api.anthropic.com/*`** — Required to make AI analysis requests directly from your browser to Anthropic's API when you have provided an API key. No other hosts are contacted by this extension.

---

## 7. Children's Privacy

This extension is designed for business and trade compliance use by adults. It is not directed at children under 13, and we do not knowingly collect any information from children.

---

## 8. Legal Disclaimer

The analysis provided by this extension is for **estimation purposes only** and does not constitute legal advice. IEEPA duty refund eligibility is subject to determination by U.S. Customs and Border Protection. You should consult a licensed customs attorney before filing any refund claims. We make no representations or warranties about the accuracy of refund estimates, HTS classifications, CROSS corpus lookups, or filing deadline calculations.

---

## 9. Changes to This Policy

If we materially change how data is handled, we will update the effective date of this policy and note the changes below. Continued use of the extension after changes are posted constitutes acceptance of the updated policy.

---

## 10. Contact

Questions about this privacy policy or data practices:

**Email:** [your-email@domain.com]  
**Website:** [your-website.com]  
**Extension support:** [support page or GitHub URL]

---

*This privacy policy applies solely to the IEEPA Duty Refunds Chrome extension. It does not apply to any linked third-party services including Anthropic, Stripe, or Google Fonts.*
