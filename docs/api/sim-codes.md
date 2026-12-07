---
sidebar_position: 8
title: SIM PIN & PUK
---

import LlmPrompt from '@site/src/components/LlmPrompt';

# SIM PIN & PUK

Get the **SIM lock codes** of one of your phone-number lines: PIN, PUK, PIN2 and PUK2, plus the 6-digit installation ePIN some eSIMs ask for while installing.

The codes are read **live from the network operator** on every call. eSIMfly never stores them, so fetch them when your customer asks instead of on every page load.

Your customer only needs them in two cases:

- **PIN**: the phone asks for a SIM PIN (only when SIM PIN is switched on).
- **PUK**: the SIM locked after 3 wrong PIN attempts.

## Endpoint

```
POST /api/v1/business/esims/sim-codes
```

<LlmPrompt id="sim-codes" />

## Authentication

This endpoint requires HMAC authentication. See [Authentication](/docs/api-authentication) for details.

## Request Headers

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| RT-AccessCode | String | Yes | Your API access code |
| RT-RequestID | String | Yes | Unique request ID (UUID v4) |
| RT-Timestamp | String | Yes | Request timestamp in milliseconds |
| RT-Signature | String | Yes | HMAC-SHA256 signature |
| Content-Type | String | Yes | Must be "application/json" |

## Request Body

Identify the eSIM by `iccid` (recommended) or `esimId`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| iccid | String | Yes* | The ICCID of the eSIM |
| esimId | Integer | Yes* | The eSIM `id` (from the eSIM list/order response). Used if `iccid` is not provided. |

\* Provide **either** `iccid` or `esimId`.

```json
{
  "iccid": "8934071234567890123"
}
```

## Response

### Success Response (200 OK)

```json
{
  "success": true,
  "message": "SIM codes retrieved",
  "data": {
    "iccid": "8934071234567890123",
    "pin": "1234",
    "puk": "12345678",
    "pin2": "5678",
    "puk2": "87654321",
    "install_pin": null
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| success | Boolean | Whether the codes were retrieved |
| message | String | Human-readable summary |
| data.iccid | String | The ICCID of the eSIM |
| data.pin | String/null | SIM PIN. Entered if the phone asks for a SIM PIN |
| data.puk | String/null | PUK. Unlocks the SIM after 3 wrong PIN attempts |
| data.pin2 | String/null | PIN2 (rarely used: fixed dialling, some network services) |
| data.puk2 | String/null | PUK2. Unlocks PIN2 |
| data.install_pin | String/null | 6-digit ePIN some eSIMs ask for **while installing**. Not a SIM PIN |

Each field is `null` when the operator has no such code for the line.

### Error Responses

#### 400 Bad Request

Missing identifier:
```json
{ "success": false, "message": "Provide either iccid or esimId", "code": "MISSING_IDENTIFIER" }
```

The eSIM has no SIM codes (data-only eSIMs):
```json
{ "success": false, "message": "SIM codes are not available for this eSIM", "code": "NOT_SUPPORTED" }
```

#### 403 Forbidden

eSIM does not belong to your account:
```json
{ "success": false, "message": "You do not have permission to access this eSIM", "code": "FORBIDDEN" }
```

#### 404 Not Found

```json
{ "success": false, "message": "eSIM not found", "code": "ESIM_NOT_FOUND" }
```

The operator returned no codes for this line:
```json
{ "success": false, "message": "The provider has no SIM codes for this eSIM", "code": "SIM_CODES_NOT_AVAILABLE" }
```

#### 409 Conflict

The line is paid for but not delivered yet:
```json
{ "success": false, "message": "The eSIM is still being prepared. Try again once it is delivered.", "code": "ESIM_PENDING" }
```

#### 502 Bad Gateway

The operator could not be reached. Safe to retry:
```json
{ "success": false, "message": "Failed to fetch the SIM codes from the provider", "code": "PROVIDER_ERROR" }
```

## Example

With the [Node.js SDK](https://github.com/eSimfly-Official/esimfly-sdk-nodejs) (0.6.0+):

```javascript
const codes = await esimfly.esims.simCodes({ iccid: '8934071234567890123' });
console.log(codes.pin, codes.puk);
```

Raw HTTP:

```javascript
const crypto = require('crypto');
const { v4: uuidv4 } = require('uuid');

async function getSimCodes(iccid) {
  const accessCode = 'esf_your_access_code';
  const secretKey = 'sk_your_secret_key';

  const body = JSON.stringify({ iccid });
  const timestamp = Date.now().toString();
  const requestId = uuidv4();
  const signData = timestamp + requestId + accessCode + body;
  const signature = crypto.createHmac('sha256', secretKey)
    .update(signData)
    .digest('hex')
    .toUpperCase();

  const response = await fetch('https://esimfly.net/api/v1/business/esims/sim-codes', {
    method: 'POST',
    headers: {
      'RT-AccessCode': accessCode,
      'RT-RequestID': requestId,
      'RT-Timestamp': timestamp,
      'RT-Signature': signature,
      'Content-Type': 'application/json'
    },
    body
  });

  const data = await response.json();
  if (!data.success) {
    console.error(`Lookup failed: ${data.code} ${data.message}`);
  }
  return data;
}
```

## Notes

- Show the codes only to the line's owner, and only when they ask. Treat them like a password: don't log them or send them in plain email.
- The response is never cached (`Cache-Control: no-store`). Don't build your own long-lived copy unless you must.
- `NOT_SUPPORTED` is normal for data-only eSIMs: hide your "Show codes" button for them.
- The eSIM list ([`GET /esims`](/docs/api/esims)) does not carry PIN/PUK, so listing eSIMs never waits on the operator. It does return `install_pin` / `sim_pin` for the few data eSIMs that ship one.
