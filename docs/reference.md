# Profess0rPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `profess0rpay`
- Class: `Modules\PaymentGateways\Profess0rpay\Profess0rpayGateway`
- Installed path: `modules/payment-gateways/profess0rpay/Profess0rpayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `panel_url` (text), required — Panel URL. Your Profess0rPay installation, for example https://pay.example.com. Add this site's domain under Domains in Profess0rPay so the return and webhook URLs are accepted.
- `api_key` (password), required — API Key. From Brand Settings > API Settings. It needs the Create Payment and Verify Payment permissions.
- `webhook_secret` (password), required — Webhook Signing Secret. Shown in Brand Settings > API Settings. It is not the API Key. Webhooks with a missing or wrong X-PP-Signature are refused.
- `currency` (select) — Charge currency. Must be enabled for your brand in Profess0rPay. Invoices in other currencies are converted using your exchange rates.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
