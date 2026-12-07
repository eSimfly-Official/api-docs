---
sidebar_position: 8
title: Renew Phone-Number Line
---

import LlmPrompt from '@site/src/components/LlmPrompt';

# Renew Phone-Number Line

Keep a **phone-number line** (a package with `can_extend: true` in [Get All Packages](/docs/api/packages)) alive by buying more time on the **same number**, paid from your balance. Phone-number lines are sold for one period, so renewing is how your customer keeps their number.

Two steps:

1. **Quote** (`GET`): the price of one period, whether the line can be renewed right now, and how many periods one call may buy. Nothing is charged.
2. **Renew** (`POST`): buys 1 period, or several periods with `months` where the quote allows it. Charged as `price` × `months`.

How many periods one call may buy depends on the line. The quote tells you:

| `maxMonths` | How the line renews |
|-------------|---------------------|
| `12` | 1 to 12 months per call. Each month adds one calendar month. You are charged **only after** the network extended the line. |
| `1` | One period (usually 30 days) per call. Any other `months` value is rejected with `INVALID_MONTHS`. |

## Endpoint

```
GET  /api/v1/business/esims/renew?iccid={iccid}
POST /api/v1/business/esims/renew
```

<LlmPrompt id="renew" />

## Authentication

This endpoint requires HMAC authentication. See [Authentication](/docs/api-authentication) for details. For the `GET` quote, sign an empty body (`""`).

## Request Headers

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| RT-AccessCode | String | Yes | Your API access code |
| RT-RequestID | String | Yes | Unique request ID (UUID v4) |
| RT-Timestamp | String | Yes | Request timestamp in milliseconds |
| RT-Signature | String | Yes | HMAC-SHA256 signature |
| Content-Type | String | POST | Must be "application/json" |
| Idempotency-Key | String | POST, recommended | Your own unique id for this renewal (max 100 characters). A retry with the same key returns the first renewal instead of charging again |

## 1. Get the price (GET)

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| iccid | String | Yes* | The ICCID of the line |
| esimId | Integer | Yes* | The eSIM `id` (from the eSIM list/order response). Used if `iccid` is not provided |

\* Provide **either** `iccid` or `esimId`.

```
GET /api/v1/business/esims/renew?iccid=8934071234567890123
```

### Success Response (200 OK)

```json
{
  "success": true,
  "data": {
    "iccid": "8934071234567890123",
    "esimId": 15757,
    "renewable": true,
    "reason": null,
    "price": 9.50,
    "currency": "USD",
    "days": 30,
    "expiresAt": "2027-01-06T23:59:59.000Z",
    "pendingRenewal": false,
    "minMonths": 1,
    "maxMonths": 12
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| data.renewable | Boolean | Whether the line can be renewed right now |
| data.reason | String/null | Why it cannot be renewed, when `renewable` is `false` |
| data.price | Number | Price of **one** period, in `currency` (your balance currency). The same price as buying the plan today |
| data.currency | String | Your balance currency: `USD`, `IQD`, `EUR`, `CHF` or `NOK` |
| data.days | Integer | Validity of one period of the plan |
| data.expiresAt | String/null | Current end of the line (ISO 8601) |
| data.pendingRenewal | Boolean | A paid renewal of this line is still being completed |
| data.minMonths | Integer | Fewest periods one renewal buys (`1`) |
| data.maxMonths | Integer | Most periods one renewal may buy (`12` or `1`, see the table above) |

## 2. Renew (POST)

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| iccid | String | Yes* | The ICCID of the line |
| esimId | Integer | Yes* | The eSIM `id`. Used if `iccid` is not provided |
| months | Integer | No | Periods to buy, from `minMonths` to `maxMonths` (default `1`) |
| idempotencyKey | String | No | Same as the `Idempotency-Key` header, if you cannot send headers |

\* Provide **either** `iccid` or `esimId`.

```json
{
  "iccid": "8934071234567890123",
  "months": 3
}
```

### Success Response (200 OK)

```json
{
  "success": true,
  "message": "eSIM renewed",
  "data": {
    "status": "completed",
    "iccid": "8934071234567890123",
    "esimId": 15757,
    "renewalReference": "cg_biz_renew_1796660000000_k3x9a",
    "orderId": 54700,
    "newExpiryDate": "2027-04-06T23:59:59.000Z",
    "amount": 28.50,
    "currency": "USD",
    "months": 3,
    "duplicate": false
  }
}
```

### Payment received, extension in progress (202 Accepted)

Only on lines with `maxMonths: 1`. You were charged, and eSIMfly is completing the extension, usually within hours. The new expiry appears on the eSIM ([`GET /esims`](/docs/api/esims)) once it is done. If the line cannot be extended, the amount goes back to your balance.

```json
{
  "success": true,
  "message": "Payment received. The line is being extended by our team - the new expiry appears on the eSIM once it is done.",
  "data": {
    "status": "processing",
    "iccid": "8934071234567890123",
    "esimId": 15757,
    "renewalReference": "business_renewal_1796660000000_q7w2e",
    "orderId": 54701,
    "newExpiryDate": null,
    "amount": 9.50,
    "currency": "USD",
    "months": 1,
    "duplicate": false
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| data.status | String | `completed`: the line was extended. `processing`: charged, extension being completed (202) |
| data.renewalReference | String | Reference of this renewal |
| data.orderId | Integer | The renewal order, also listed in [`GET /orders`](/docs/api/orders) |
| data.newExpiryDate | String/null | New end of the line (`null` while `processing`) |
| data.amount | Number | Amount charged: `price` × `months` |
| data.currency | String | Your balance currency |
| data.months | Integer | Periods bought |
| data.duplicate | Boolean | `true` when this is the replay of an earlier renewal with the same idempotency key (nothing charged again) |

### Error Responses

| Status | Code | Meaning |
|--------|------|---------|
| 400 | `MISSING_IDENTIFIER` | Neither `iccid` nor `esimId` was sent |
| 400 | `INVALID_MONTHS` | `months` is outside `minMonths`–`maxMonths` |
| 400 | `NOT_RENEWABLE` | The line cannot be renewed right now (`message` says why, e.g. expired more than 7 days ago, cancelled, or the plan is no longer sold) |
| 400 | `INSUFFICIENT_BALANCE` | Your balance is too low. The response adds `currentBalance`, `requiredBalance` and `currency` |
| 403 | `ACCOUNT_SUSPENDED` | Your account is suspended |
| 404 | `ESIM_NOT_FOUND` | Unknown eSIM, not yours, or not a phone-number line |
| 409 | `RENEWAL_IN_PROGRESS` | Another renewal of this line is running. Wait and check the eSIM before trying again |
| 409 | `RENEWAL_PENDING` | A paid renewal of this line is still being completed by eSIMfly |
| 502 / 500 | `RENEW_FAILED` | The line was not renewed. **You have not been charged** |
| 500 | `RENEW_ERROR` | Unexpected error. Retry with the **same** `Idempotency-Key` |

Example:
```json
{
  "success": false,
  "message": "Insufficient USD balance. Required: 28.50, Available: 12.00",
  "code": "INSUFFICIENT_BALANCE",
  "currentBalance": 12.00,
  "requiredBalance": 28.50,
  "currency": "USD"
}
```

## Example

With the [Node.js SDK](https://github.com/eSimfly-Official/esimfly-sdk-nodejs) (0.6.0+):

```javascript
const quote = await esimfly.esims.renewQuote({ iccid });
if (quote.renewable) {
  const months = Math.min(3, quote.maxMonths ?? 1);
  const renewal = await esimfly.esims.renew({ iccid }, {
    months,
    idempotencyKey: `renew-${iccid}-${quote.expiresAt}-${months}`,
  });
  console.log(renewal.status, renewal.newExpiryDate, renewal.amount, renewal.currency);
}
```

Raw HTTP:

```javascript
const crypto = require('crypto');
const { v4: uuidv4 } = require('uuid');

const accessCode = 'esf_your_access_code';
const secretKey = 'sk_your_secret_key';
const BASE = 'https://esimfly.net/api/v1/business';

function signedHeaders(body) {
  const timestamp = Date.now().toString();
  const requestId = uuidv4();
  const signature = crypto.createHmac('sha256', secretKey)
    .update(timestamp + requestId + accessCode + body)
    .digest('hex')
    .toUpperCase();
  return {
    'RT-AccessCode': accessCode,
    'RT-RequestID': requestId,
    'RT-Timestamp': timestamp,
    'RT-Signature': signature,
    'Content-Type': 'application/json'
  };
}

async function renewLine(iccid, months, renewalId) {
  // 1. Quote (GET: sign an empty body)
  const quoteRes = await fetch(`${BASE}/esims/renew?iccid=${encodeURIComponent(iccid)}`, {
    headers: signedHeaders('')
  });
  const quote = await quoteRes.json();
  if (!quote.success || !quote.data.renewable) {
    throw new Error(quote.data?.reason || quote.message);
  }

  // 2. Renew - your own renewal id as Idempotency-Key, so a retry never charges twice
  const body = JSON.stringify({ iccid, months: Math.min(months, quote.data.maxMonths) });
  const res = await fetch(`${BASE}/esims/renew`, {
    method: 'POST',
    headers: { ...signedHeaders(body), 'Idempotency-Key': renewalId },
    body
  });
  return res.json(); // data.status: 'completed' (200) or 'processing' (202)
}
```

## Notes

- **Always send an `Idempotency-Key`.** On a timeout or a 5xx, retry with the same key and a new `RT-RequestID`: you get the first renewal back (`duplicate: true`) instead of a second charge.
- Show your customer the quote first: `price` × the months they choose, in your balance currency.
- Lines can be renewed before they expire, and some up to 7 days after. Check `renewable` and `reason` in the quote rather than guessing.
- `RENEW_FAILED` (502) never charges you. `processing` (202) has charged you: don't renew the same line again until its new expiry appears.
