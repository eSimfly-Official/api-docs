---
sidebar_position: 2
title: Get All Packages
---

import LlmPrompt from '@site/src/components/LlmPrompt';

# Get All Packages

Retrieve available eSIM packages with your pricing.

## Endpoint

```
GET /api/v1/business/esims/packages
```

<LlmPrompt id="packages" />

## Authentication

This endpoint requires HMAC authentication. See [Authentication](/docs/api-authentication) for details.

## Request Headers

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| RT-AccessCode | String | Yes | Your API access code |
| RT-RequestID | String | Yes | Unique request ID (UUID v4) |
| RT-Timestamp | String | Yes | Request timestamp in milliseconds |
| RT-Signature | String | Yes | HMAC-SHA256 signature |

## Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| search | String | - | Search packages by country name or destination |
| type | String | - | Filter by package type: `"local"` (single-country plans, **including** `"localesim"` and `"localip"`), `"localesim"` (only single-country plans on a local carrier profile — "Local eSIM"), `"localip"` (only "Local IP" plans — see the `type` field), `"regional"`, or `"global"`. Enterprise self-service accounts return `"enterprise"` instead — see [Enterprise accounts](/docs/enterprise-accounts) |
| page | Integer | 1 | Page number for pagination |
| limit | Integer | 50 | Number of results per page (max 100) |

## Response

### Success Response (200 OK)

**USD User Example:**
```json
{
  "success": true,
  "data": {
    "packages": [
      {
        "package_code": "1664775",
        "name": "United States 1GB 7Days",
        "region": "United States",
        "type": "local",
        "data_amount_gb": 1,
        "validity_days": 7,
        "cost": 1.44,
        "currency": "USD",
        "features": {
          "voice_minutes": 0,
          "sms_count": 0,
          "is_rechargeable": true
        },
        "is_unlimited": false,
        "has_voice": false,
        "has_sms": false,
        "countries": ["US"],
        "locationNetworkList": [
          {
            "locationName": "United States",
            "locationLogo": "/images/flags/us.png",
            "operatorList": [
              {
                "operatorName": "Verizon",
                "networkType": "5G"
              },
              {
                "operatorName": "T-Mobile",
                "networkType": "5G"
              }
            ]
          }
        ],
        "networks": [
          {
            "network_id": 310,
            "network_name": "Verizon",
            "network_type": "5G",
            "country_code": "us",
            "country_name": "United States",
            "country_iso2": "us",
            "continent": "North America",
            "mcc_code": "311",
            "mnc_code": "480"
          },
          {
            "network_id": 311,
            "network_name": "T-Mobile",
            "network_type": "5G",
            "country_code": "us",
            "country_name": "United States",
            "country_iso2": "us",
            "continent": "North America",
            "mcc_code": "310",
            "mnc_code": "260"
          }
        ],
        "has_hotspot": true,
        "apn": "plus",
        "breakout_country": "United Kingdom",
        "breakout_country_code": "GB"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 245,
      "total_pages": 5
    }
  }
}
```

**IQD User Example:**
```json
{
  "success": true,
  "data": {
    "packages": [
      {
        "package_code": "1664775",
        "name": "United States 1GB 7Days",
        "region": "United States",
        "type": "local",
        "data_amount_gb": 1,
        "validity_days": 7,
        "cost": 1901,
        "currency": "IQD",
        "features": {
          "voice_minutes": 0,
          "sms_count": 0,
          "is_rechargeable": true
        },
        "is_unlimited": false,
        "has_voice": false,
        "has_sms": false,
        "locationNetworkList": [
          {
            "locationName": "United States",
            "locationLogo": "/images/flags/us.png",
            "operatorList": [
              {
                "operatorName": "Verizon",
                "networkType": "5G"
              }
            ]
          }
        ]
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 245,
      "total_pages": 5
    }
  }
}
```

### Package Fields

| Field | Type | Description |
|-------|------|-------------|
| package_code | String | Unique package identifier. Treat it as an opaque string — formats vary by provider (for example `"1648812"`, `"1654977"`, or `"ent_1234567"` for an enterprise account's own package). Pass it back exactly as received |
| name | String | Package display name |
| region | String | Region or country name |
| type | String | Package type: `"local"`, `"localesim"` (single-country plan on a local carrier profile), `"localip"` ("Local IP": a single-country roaming plan whose internet exits in that country, `breakout_country` — e.g. "United States 5 GB 30 Days" roams on AT&T / Verizon with a US IP address; data roaming must be on. Multi-country plans with one IP country are `"regional"`), `"regional"`, `"global"`, or `"enterprise"` for an enterprise self-service account's own packages |
| data_amount_gb | Number | Data allowance in GB |
| validity_days | Integer | Validity period in days, counted from the moment `activation_policy` says validity starts. `100000` means the plan does not expire (Non-Expiring and Cruise Satellite plans) |
| activation_policy | String | When validity starts: `"on_first_connection"` / `"first_use"` = when the eSIM first connects to a network; `"install"` = when the eSIM is installed on the device; `"immediate"` = at purchase. `"on_first_connection"` on every eSIMfly package; returned on Local eSIMs and phone-number lines too. Omitted when the provider does not say |
| cost | Number | Your buy price, in `currency` — the price an order charges |
| currency | String | Your account (wallet) currency: `USD`, `IQD`, `EUR`, `CHF` or `NOK` (`EUR` for an [enterprise account](/docs/enterprise-accounts)) |
| cost_usd | Number/null | The same buy price in USD before conversion (some providers only) |
| flag_url | String/null | Flag image for the destination (some providers only) |
| features | Object | Package features object |
| features.voice_minutes | Integer or `"unlimited"` | Voice minutes included (0 if none) |
| features.sms_count | Integer or `"unlimited"` | SMS messages included (0 if none) |
| features.is_rechargeable | Boolean | Whether package can be recharged |
| is_unlimited | Boolean | Unlimited data flag |
| has_voice | Boolean | Has voice minutes included |
| has_sms | Boolean | Has SMS included |
| countries | Array | ISO country codes covered by the package, e.g. `["AT","BE","DE"]`. Useful for regional/global packages to see exactly which countries are included. For a local plan that includes roaming (e.g. a UK plan with roaming in Europe) this lists the home country **and** every roaming country |
| locationNetworkList | Array | Detailed network coverage by location |
| networks | Array | Raw per-network coverage rows with MCC/MNC and continent detail (eSIMfly packages). See [Networks Structure](#networks-structure) |
| has_hotspot | Boolean | Personal hotspot / tethering: `true` = allowed, `false` = not supported. `true` on every eSIMfly package, on the phone-number lines (UK, France, Spain) and on Russia Local plans; set per package elsewhere. Omitted when the provider does not say |
| apn | String | The APN to enter in the phone's mobile data settings if data does not connect by itself. eSIMfly packages: `"plus"` or `"internet"`, depending on the package (phones normally set it automatically). Also set on the few packages whose provider requires a manual APN, e.g. `"netmon.vodafone.it"`. Omitted when the APN is set automatically. The same value is returned on the eSIM by [`GET /esims`](/docs/api/esims) |
| fair_usage | Object | Unlimited packages only: the fair usage policy. See [Unlimited Plans and Fair Usage](#unlimited-plans-and-fair-usage) |

### Unlimited Plans and Fair Usage

Unlimited packages (`is_unlimited: true`) carry a `fair_usage` object that says whether, and when, the speed is reduced:

| Field | Type | Description |
|-------|------|-------------|
| applies | Boolean | `true`: full speed up to an allowance, then reduced speed. `false`: truly unlimited, never slowed down |
| full_speed_gb | Number/null | Full-speed data before the speed is reduced. `null` when `applies` is `false` |
| period | String/null | `"day"`: the allowance resets every day. `"plan"`: one allowance for the whole plan. `null` when `applies` is `false` |
| speed_after | String/null | Speed once the allowance is used, e.g. `"1 Mbps"`. `null` when `applies` is `false`, or when the speed is not stated |

eSIMfly unlimited packages: full speed for the first 3 GB each day, then 1 Mbps until the day resets. Other unlimited packages give their own values in the same fields:

```json
"fair_usage": { "applies": true, "full_speed_gb": 3, "period": "day", "speed_after": "1 Mbps" }
```

Unlimited plans with a high-speed allowance for the whole plan, such as `United States Unlimited (25 GB high-speed) 30 Days`:

```json
"fair_usage": { "applies": true, "full_speed_gb": 25, "period": "plan", "speed_after": "512 kbps" }
```

Truly unlimited packages: Local eSIMs (`type: "localesim"`, e.g. Russia Local Unlimited `rl_RU-3D`, `rl_RU-7D`, …), unlimited plans that come with their own phone number, and plans named "No-Throttling":

```json
"fair_usage": { "applies": false, "full_speed_gb": null, "period": null, "speed_after": null }
```

`fair_usage` is omitted on limited packages, and on the few unlimited packages whose provider states no policy (for example a plan with a fixed speed such as `Japan Unlimited-10Mbps`). Check the package's `notes` for those.

### Additional Fields (Phone-Number Line Packages)

These fields are included for packages that come with a phone number (UK, France, Spain and other phone-number lines):

| Field | Type | Description |
|-------|------|-------------|
| phone_number | Object/null | Included phone number (`country`, `prefix`) |
| network_carrier | String/null | Carrier name (e.g., "O2", "Vodafone") |
| has_5g | Boolean | 5G support |
| has_hotspot | Boolean | Hotspot/tethering support (eSIMfly packages carry it too, see above) |
| can_extend | Boolean | Phone-number line that can be renewed on the same number, see [Renew Phone-Number Line](/docs/api/renew) |
| is_recurring | Boolean | Legacy flag. Lines are always sold for one period; use `can_extend` to decide whether renewals are offered |
| activation_policy | String | `"immediate"`, `"install"`, `"first_use"` or `"on_first_connection"` (see [Package Fields](#package-fields)) |
| data_breakdown | Object/null | UK vs roaming data split (`uk_data_gb`, `roaming_data_gb`) |
| roaming | Object/null | `{ data_gb, zone }`. On these lines `data_amount_gb` is the **home-country** allowance; `roaming` is the allowance usable while roaming in `zone` (e.g. `"EU"`, `"EU27 + UK"`) |
| voice_description | String/null | The voice allowance in the provider's own words, e.g. `"Unlimited Spain + 1'000 min International"` |
| voice_details | Object/null | Call and text details (see below) |

### Plan Details (Some Providers)

Packages from some providers carry extra detail. These fields are omitted when a provider does not supply them, so treat a missing field the same as `null`:

| Field | Type | Description |
|-------|------|-------------|
| speed | String/null | Network generation, e.g. `"4G"`, `"5G"` or `"4G/5G"` (5G where available, 4G elsewhere) |
| breakout_country | String/null | Country the data breaks out to the internet in, i.e. the country the eSIM's IP address appears to be in, e.g. `"Netherlands"`. Can differ from the country you are in. Every eSIMfly package breaks out in the `"United Kingdom"` (`GB`), and the `Global 20/50/100 GB 31 Days` packages in `"France"` (`FR`), wherever the eSIM is used. Phone-number lines and Local eSIMs break out in their home network's country: O2 / Vodafone UK lines in the United Kingdom, French lines (Bouygues Telecom, SFR) in France, Spanish lines in Spain, Russia Local in Russia. Local IP packages (`type: "localip"`) break out in their own country, e.g. `"United States"` (`US`) for the United States Local IP plans |
| breakout_country_code | String/null | ISO code of `breakout_country`, e.g. `"NL"` |
| daily_data_gb | Number/null | Day-based plans: high-speed data per day in GB (e.g. `5` for a "5 GB/day" plan). `null` when the plan states no daily cap |
| notes | Array of strings | Provider-stated restrictions and setup steps, in English — show them to your customer before purchase. Examples: `"Hotspot / tethering is not supported"`, `"After 50 GB, speed drops to 128 kbps"`, `"If mobile data doesn't work, set the APN manually to netmon.vodafone.it"`, `"Installing asks for a 6-digit ePIN - it is shown on your eSIM page after purchase"`. Empty when there is nothing to note |

:::tip Installation ePIN and SIM PIN
When a package's `notes` mention an installation ePIN or a SIM PIN, read the code from the eSIM after ordering: [`GET /esims`](/docs/api/esims) returns it as `install_pin` / `sim_pin`. The ePIN is entered on the phone while installing the eSIM.
:::

### Voice Details Structure

| Field | Type | Description |
|-------|------|-------------|
| uk_calls_unlimited | Boolean | Unlimited UK calls |
| uk_texts_unlimited | Boolean | Unlimited UK texts |
| eu_minutes | Number/"unlimited"/null | EU call minutes included |
| eu_texts | Number/"unlimited"/null | EU texts included |
| international_minutes | Number/"unlimited"/null | International call minutes |
| international_texts | Number/"unlimited"/null | International texts |
| sms_inbound_only | Boolean | SMS receive only (no outbound) |

### LocationNetworkList Structure

| Field | Type | Description |
|-------|------|-------------|
| locationName | String | Country or location name |
| locationLogo | String | Flag image URL |
| operatorList | Array | List of network operators |
| operatorList[].operatorName | String | Network operator name |
| operatorList[].networkType | String | Network technology (e.g., "4G/5G") |

### Networks Structure

The `networks` array provides the raw, per-network coverage detail for **eSIMfly packages**. Each entry is one operator in one country, including MCC/MNC codes — useful for low-level network matching or building your own coverage views.

| Field | Type | Description |
|-------|------|-------------|
| network_id | Integer/null | Internal network identifier |
| network_name | String/null | Operator name (e.g., "MCI Iran") |
| network_type | String/null | Network technology (e.g., "4G", "5G") |
| country_code | String/null | Lowercase country code (e.g., "ir") |
| country_name | String/null | Country name (e.g., "Iran") |
| country_iso2 | String/null | ISO 3166-1 alpha-2 code (e.g., "ir") |
| continent | String/null | Continent name (e.g., "Asia") |
| mcc_code | String/null | Mobile Country Code (e.g., "432") |
| mnc_code | String/null | Mobile Network Code (e.g., "11") |

:::note
`countries` and `networks` are populated for **eSIMfly** packages. For regional/global packages, `countries` lists every covered country and `networks` enumerates each operator per country. Other providers expose coverage via `locationNetworkList`.
:::

## Examples

### Search for United States Packages

```javascript
const queryParams = new URLSearchParams({
  search: 'United States',
  limit: 20
});

const response = await fetch(
  `https://esimfly.net/api/v1/business/esims/packages?${queryParams}`,
  {
    headers: generateHMACHeaders() // Your HMAC function
  }
);
```

### Search for Regional Packages

```javascript
const queryParams = new URLSearchParams({
  search: 'Europe',
  limit: 50
});

const response = await fetch(
  `https://esimfly.net/api/v1/business/esims/packages?${queryParams}`,
  {
    headers: generateHMACHeaders()
  }
);
```

### Filter by Package Type

Get all local packages:
```javascript
const queryParams = new URLSearchParams({
  type: 'local',
  limit: 50
});

const response = await fetch(
  `https://esimfly.net/api/v1/business/esims/packages?${queryParams}`,
  {
    headers: generateHMACHeaders()
  }
);
```

Get all regional packages:
```javascript
const queryParams = new URLSearchParams({
  type: 'regional',
  limit: 50
});

const response = await fetch(
  `https://esimfly.net/api/v1/business/esims/packages?${queryParams}`,
  {
    headers: generateHMACHeaders()
  }
);
```

Get all global packages:
```javascript
const queryParams = new URLSearchParams({
  type: 'global',
  limit: 50
});

const response = await fetch(
  `https://esimfly.net/api/v1/business/esims/packages?${queryParams}`,
  {
    headers: generateHMACHeaders()
  }
);
```

### Combine Search and Type Filter

Search for United States packages with local type only:
```javascript
const queryParams = new URLSearchParams({
  search: 'United States',
  type: 'local',
  limit: 20
});

const response = await fetch(
  `https://esimfly.net/api/v1/business/esims/packages?${queryParams}`,
  {
    headers: generateHMACHeaders()
  }
);
```

## Pricing

The `cost` field shows your cost price. Apply your own profit margin when displaying prices to your customers.

## Package Types

### Local Packages (type: "local")
- Coverage for a single country
- Most cost-effective for single-destination travel
- Example: "United States 1GB - 7 Days"

### Regional Packages (type: "regional")
- Coverage for multiple countries in a region
- Ideal for multi-country travel
- Example: "Europe 5GB - 30 Days" (covers 40+ countries)

### Global Packages (type: "global")
- Worldwide coverage
- Premium pricing for maximum flexibility
- Example: "Discover Global 10GB - 30 Days" (covers 170+ countries)

## Filtering Best Practices

1. **For destination search**: Use `search` parameter with country name
2. **For package type filtering**: Use `type` parameter with values "local", "regional", or "global" (enterprise self-service packages return "enterprise")
3. **Combine filters**: You can use both `search` and `type` together for precise results
4. **Pagination**: Use `page` and `limit` for large result sets (default 50, max 100)
5. **Sync, don't proxy**: copy the catalogue into your own database on a schedule (every 6–12 hours, `limit=100`, paced at 1 request/second) and serve your storefront from it. The endpoint assembles and prices the full 7,000+ package catalogue on every call, so per-request use is slow for you and expensive for everyone. See the AI prompt above or the [AI / LLM Integration guide](/docs/llm-integration)

## Error Responses

### 400 Bad Request

Invalid request ID format:
```json
{
  "success": false,
  "error": "Invalid or missing RT-RequestID header. Must be a valid UUID v4.",
  "code": "INVALID_REQUEST_ID"
}
```

Duplicate request ID:
```json
{
  "success": false,
  "error": "Request ID has already been used",
  "code": "DUPLICATE_REQUEST"
}
```

### 401 Unauthorized

Missing authentication:
```json
{
  "success": false,
  "error": "Authentication required",
  "message": "Please provide either Bearer token or complete HMAC signature authentication"
}
```

Invalid API key:
```json
{
  "success": false,
  "error": "Invalid API key",
  "code": "INVALID_API_KEY"
}
```

Invalid HMAC signature:
```json
{
  "success": false,
  "error": "Invalid HMAC signature",
  "code": "INVALID_SIGNATURE"
}
```

Incomplete HMAC authentication:
```json
{
  "success": false,
  "error": "HMAC signature authentication required",
  "message": "Missing required headers: RT-Signature, RT-Timestamp, and RT-RequestID are mandatory when using RT-AccessCode",
  "code": "HMAC_REQUIRED"
}
```

### 403 Forbidden

Not a business account:
```json
{
  "success": false,
  "error": "Invalid user or not a business account",
  "code": "INVALID_USER"
}
```

### 500 Internal Server Error

```json
{
  "success": false,
  "error": "Failed to fetch packages"
}
```

## Notes

- **Multi-Currency Pricing**: Prices are shown in your account (wallet) currency — `USD`, `IQD`, `EUR`, `CHF` or `NOK` — and orders and top-ups charge exactly that amount
- **Currency Conversion**: IQD prices use the stored IQD rate; EUR / CHF / NOK prices use the daily charge rate
- **Currency Preference**: Set your preferred currency in the business dashboard settings
- Packages are sorted: local plans first (sorted by GB, then unlimited by days), followed by regional, then global
- Only packages with 1GB or more data are returned (small packages under 1GB are filtered out)
- Same-spec packages are collapsed: for each destination, data amount (or daily allowance) and validity only the cheapest package is listed. Local eSIM (`localesim`), Local IP (`localip`) and plans with a phone number are never collapsed into a plain roaming plan. This is an account setting, on by default — ask your account manager if you want every package listed instead. A package code you already store can still be ordered.
- The `cost` field shows your cost price (your profit margin is not exposed)
- Package availability may change based on provider stock
- Use the `type` parameter to filter packages by coverage type (local/regional/global)
- Combine `search` and `type` parameters for more precise filtering
- Use pagination for large result sets (7000+ packages available)
- Sync the catalogue into your own database (every 6–12 hours) instead of calling this endpoint per customer request; never delete synced rows, mark them inactive
- Use `locationNetworkList` for detailed network coverage information by location
- For eSIMfly packages, use `countries` for the full list of covered ISO country codes and `networks` for raw per-operator detail (MCC/MNC). Both are especially useful for regional and global packages