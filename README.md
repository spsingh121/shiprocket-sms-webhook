# Shiprocket SMS Webhook

Lightweight Node.js/Express webhook listener that receives Shiprocket shipment status updates and automatically sends customer SMS notifications via the Fast2SMS API.

## Overview

E-commerce sellers using Shiprocket often need simple, customizable SMS alerts for key shipment milestones without paying for a full notification platform. This service exposes a single webhook endpoint that maps shipment statuses to clear customer messages and triggers Fast2SMS over HTTP, plus a health check endpoint for uptime monitoring.

## Features

- **Webhook listener (`POST /webhook/shiprocket`):** Accepts Shiprocket payload variants (`current_status`/`status`, `awb_code`/`awb`, `customer_phone`/`phone`, `customer_name`/`name`).
- **Input guard:** Returns `400 Bad Request` if no customer phone number is present in the payload.
- **Status-to-message mapping:** Formats customer-friendly messages for pickup, in-transit, out-for-delivery, delivered, RTO/return, and fallback updates.
- **Fast2SMS integration:** Sends SMS messages via `https://www.fast2sms.com/dev/bulkV2` using `process.env.FAST2SMS_API_KEY`.
- **Health check (`GET /health`):** Returns `{ status: "OK", timestamp }` for deployment readiness checks.
- **CI checks:** GitHub Actions verifies dependency installation, `package.json` validity, and JavaScript syntax on every push and pull request.

## Status Message Mapping

| Incoming Status Keyword | SMS Sent |
| :--- | :--- |
| `pickup` / `picked` | Order picked up notification with AWB and `shiprocket.in` tracking note |
| `transit` / `in-transit` | Order in-transit notification with AWB |
| `out for delivery` / `out-for-delivery` | Same-day delivery notification with AWB |
| `delivered` | Delivery confirmation thank-you message |
| `rto` / `return` | Failed delivery / return notice with AWB |
| Any other status | Generic status update with AWB and raw status |

## Tech Stack

- **Runtime & Server:** Node.js, Express (`^4.18.2`)
- **HTTP Client:** Axios (`^1.4.0`)
- **SMS Provider:** Fast2SMS (`bulkV2` API)
- **CI:** GitHub Actions (Node.js 20)

## Installation

### Prerequisites

- Node.js 20+ (recommended for built-in `--env-file` support)
- A Fast2SMS account and API key

### Local Setup

```bash
git clone https://github.com/spsingh121/shiprocket-sms-webhook.git
cd shiprocket-sms-webhook
npm install
cp .env.example .env
```

Set `FAST2SMS_API_KEY` (and optionally `PORT`) inside `.env`.

### Run Locally

```bash
# Node.js 20.6+ (loads .env directly without extra packages)
node --env-file=.env index.js

# Or pass environment variables directly via shell
FAST2SMS_API_KEY=your_key PORT=3000 npm start
```

## Usage

### Health Check

```bash
curl http://localhost:3000/health
```

Example response:

```json
{
  "status": "OK",
  "timestamp": "2026-12-18T19:00:00.000Z"
}
```

### Trigger Shipment Webhook

```bash
curl -X POST http://localhost:3000/webhook/shiprocket \
  -H "Content-Type: application/json" \
  -d '{
    "current_status": "Out for Delivery",
    "awb_code": "1234567890",
    "customer_phone": "9876543210",
    "customer_name": "Aarav"
  }'
```

Success response (`200 OK`):

```json
{
  "success": true,
  "message": "SMS triggered"
}
```

Missing phone response (`400 Bad Request`):

```json
{
  "error": "No phone number provided"
}
```

### Quick Syntax Check

```bash
node --check index.js
```

## Challenges, Tradeoffs & Known Limitations

- **Webhook payload variations:** Different Shiprocket events and test payloads use slightly different field names (`awb_code` vs. `awb`, `customer_phone` vs. `phone`). Normalizing these at the route boundary keeps `getMessage()` small and predictable.
- **No `dotenv` dependency by design:** Keeping `package.json` minimal (just `express` and `axios`) avoids extra dependencies; Node 20.6+ loads `.env` natively via `--env-file=.env`, or hosts inject env vars directly.
- **Known security & reliability gaps (next improvements):**
  - `POST /webhook/shiprocket` does not yet verify a shared webhook secret/token header.
  - Full request bodies (which can contain customer phone numbers and PII) are currently logged to stdout—production deployments should redact PII.
  - `sendSMS()` logs provider errors without retrying or propagating delivery failures back in the HTTP response.

## Roadmap

- [x] Express webhook listener with status-to-SMS mapping
- [x] Health check endpoint (`/health`)
- [x] `.env.example`, MIT license, and GitHub Actions syntax/dependency CI
- [ ] Add webhook secret token verification middleware
- [ ] Redact customer phone numbers in request logs
- [ ] Extract `getMessage()` and add automated unit tests (`node --test`)
- [ ] Return structured delivery status and add retry/backoff for transient Fast2SMS errors

## License

Released under the [MIT License](LICENSE).
