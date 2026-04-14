# API Reference

This page documents the APIs DatMail **exposes** and the APIs it **depends on**.

## Overview

DatMail sits between SMTP infrastructure and a Django backend. The API surface is split into:

1. the **DatMail control API** used to trigger resends
2. the **Django backend API** used for mailing-list lookups, spam-filter rules, and monitoring updates

## DatMail control API

DatMail exposes a small authenticated HTTP server alongside the SMTP listener.

### `POST /control/resend`

Trigger a resend of one archived inbound message to one specific target.

**Auth**

- Header: `Authorization: Bearer <DATMAIL_CONTROL_TOKEN>`

**Request body**

```json
{
  "request_uuid": "request-123",
  "target": "alice@example.com",
  "sender": "sender@example.com",
  "original_target": "best@fredagscafeen.dk"
}
```

**Field meanings**

| Field | Meaning |
| --- | --- |
| `request_uuid` | Archive identifier and `X-Fredagscafeen-Envelope-ID` value for the original message |
| `target` | Single final recipient for the resend |
| `sender` | Envelope sender to use when replaying the message |
| `original_target` | Original Fredagscafeen list address, used to rebuild list headers |

**Success response**

```json
{
  "status": "queued"
}
```

- Status: `202 Accepted`

**Error responses**

| Status | Meaning |
| --- | --- |
| `400` | Invalid or incomplete JSON body |
| `401` | Missing or wrong bearer token |
| `404` | Wrong path |
| `502` | Resend failed after request parsing, for example archive lookup failure |

**Behavior notes**

- Resend is intentionally **one archived message to one target**.
- DatMail loads `archive/<request_uuid>.eml` from S3-compatible storage before replaying it.
- The resend path reuses DatMail header helpers before relaying via Postfix.

## Django backend API consumed by DatMail

`datmail.django_api_client.DjangoAPIClient` expects:

- `DJANGO_API_URL`
- `DJANGO_API_TOKEN`

The client sends `Authorization: Bearer <token>` and `Content-Type: application/json` on every request.

### `GET /mail/lists/<list_name>/`

Used for:

- recipient expansion
- admin mailing-list resolution
- internal-only authorization checks

**Expected response shape**

```json
{
  "id": 12,
  "name": "best",
  "isOnlyInternal": true,
  "members": [
    {
      "id": 101,
      "email": "alice@example.com"
    }
  ]
}
```

**DatMail assumptions**

- `members` must be a JSON list
- each member email must be a string
- `id` values used by `get_mailinglist_members()` must be integers
- an empty member list is treated as invalid for admin-email resolution

### `GET /mail/spamfilter/`

Used before list expansion to decide whether the sender domain is allowed.

**Expected response shape**

```json
[
  {
    "tld": "dk",
    "allowed": true
  },
  {
    "tld": "cheapwatches.com",
    "allowed": false
  }
]
```

**DatMail interpretation**

- entries with `allowed: false` go to the blocked list
- all other entries go to the allowed list
- `tld` must be a string

### `POST /monitoring/incoming-mails/`

Used to upsert DatMail processing outcomes back into Django.

**Headers**

- `Authorization: Bearer <DJANGO_API_TOKEN>`
- `Content-Type: application/json`

**Payload shape**

```json
{
  "request_uuid": "request-123",
  "received_at": "2026-04-11T15:00:00Z",
  "sender": "Sender Name <sender@example.com>",
  "target": "best@fredagscafeen.dk",
  "mailing_list": "best",
  "status": "PROCESSED",
  "reason": "",
  "s3_object_key": "archive/request-123.eml",
  "expanded_recipients": [
    "alice@example.com",
    "bob@example.com"
  ]
}
```

**Field meanings**

| Field | Meaning |
| --- | --- |
| `request_uuid` | Stable envelope identifier |
| `received_at` | UTC timestamp in ISO 8601 form with trailing `Z` |
| `sender` | Parsed sender display value or fallback sender string |
| `target` | First original SMTP recipient seen by DatMail |
| `mailing_list` | Local-part name when the original target was local, otherwise `null` |
| `status` | `PROCESSED` or `DROPPED` |
| `reason` | Empty for processed mail, human-readable drop reason for dropped mail |
| `s3_object_key` | Archive key for the stored `.eml` |
| `expanded_recipients` | Sorted recipient list for processed mail, empty list for dropped mail |

## Storage contract

Although not HTTP, the archive object contract matters to both the control API and monitoring integration.

- Object key format: `archive/<request_uuid>.eml`
- Stored content: raw original inbound message bytes
- Read path: `DatForwarder.resend_archived_mail()`
- Write path: `DatForwarder.store_envelope()`

## Current config mismatch

There is an implementation mismatch worth knowing about:

- `datmail/config.local.py` currently shows `DJANGO_MONITORING_API_URL` and `DJANGO_MONITORING_API_TOKEN`
- `datmail/django_api_client.py` actually imports `DJANGO_API_URL` and `DJANGO_API_TOKEN`

Treat that as a current-code discrepancy rather than intentional dual naming.
