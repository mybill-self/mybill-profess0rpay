# Profess0rPay for MyBill

Self-hosted payment automation for bKash, Nagad, Rocket, Upay and more through your own Profess0rPay panel. Webhooks are signed and every payment is verified with your panel before the invoice is marked paid.

This is the official Profess0rPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Profess0rPay website: https://github.com/profess0r-null/profess0rpay
- Profess0rPay API documentation: https://github.com/profess0r-null/profess0rpay/blob/main/docs/API_DOCUMENTATION.md

## What it does

- Signed webhook notifications

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Profess0rPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Profess0rPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Panel URL | text | Yes |
| API Key | password | Yes |
| Webhook Signing Secret | password | Yes |
| Charge currency | select | No |

- **Panel URL** — Your Profess0rPay installation, for example https://pay.example.com. Add this site's domain under Domains in Profess0rPay so the return and webhook URLs are accepted.
- **API Key** — From Brand Settings > API Settings. It needs the Create Payment and Verify Payment permissions.
- **Webhook Signing Secret** — Shown in Brand Settings > API Settings. It is not the API Key. Webhooks with a missing or wrong X-PP-Signature are refused.
- **Charge currency** — Must be enabled for your brand in Profess0rPay. Invoices in other currencies are converted using your exchange rates.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-profess0rpay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
