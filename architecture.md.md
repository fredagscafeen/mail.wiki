# Architecture

## System overview

The current `master` branch runs DatMail as an SMTP forwarder with two side channels:

1. **HTTP calls to Django** for list membership, spam-filter rules, and status reporting.
2. **S3-compatible object storage** for archival of the original inbound `.eml`.

Postfix remains the boundary service on both sides: it hands inbound mail to DatMail on port `9000`, and DatMail hands outbound mail back to Postfix for relay to AWS SES.

## High-level architecture

<img  alt="mermaid-diagram-2026-04-14-213254" src="https://github.com/user-attachments/assets/eb45e7aa-32c0-47a1-9c04-1ad0326413ac" />

<details>
<summary>See mermaid code</summary>

```mermaid
---
config:
    flowchart:
        defaultRenderer: "elk"
    look: handDrawn
    theme: redux
---
flowchart TD
    DNS["(Internet)<br>MX fredagscafeen.dk"]
    SES["(AWS SES)<br>Outbound relay"]

    subgraph Internal["Internal"]
        PF["(Postfix)<br>Inbound receive + outbound relay"]
        Storage["(Garage S3)<br>Archive of inbound .eml"]
        Backend["(Django backend)<br>Mailing lists, spam filter,<br>incoming-mail status, resend UI"]
        subgraph DatMail["DatMail container"]
            DM_SMTP["(DatMail SMTP)<br>Port 9000<br>DatForwarder"]
            DM_CTRL["(Control endpoint)<br>Port 9001<br>/control/resend"]
            DM_MON["(Monitor job)<br>Reads error/ and mails digests"]
        end
        Err["error/ + errorarchive/<br>Local failure storage"]
    end

    DNS -->|"Inbound SMTP :25"| PF
    PF -->|"Forward to DatMail :9000"| DM_SMTP

    DM_SMTP -->|"Archive original message"| Storage
    DM_SMTP -->|"Fetch list members + spam filter"| Backend
    DM_SMTP -->|"Report PROCESSED / DROPPED status"| Backend
    Backend -->|"Resend request"| DM_CTRL
    DM_CTRL -->|"Reuse DatForwarder resend flow"| DM_SMTP

    DM_SMTP -->|"Store rejects, DSNs, exceptions"| Err
    DM_MON -->|"Read + archive reports"| Err
    DM_MON -->|"Digest mail via Postfix"| PF

    DM_SMTP -->|"Relay expanded recipients"| PF
    PF -->|"Outbound relay"| SES
```

</details>


## Runtime boundaries

| Component | Owned by this repo? | Responsibility |
| --- | --- | --- |
| Postfix | No | Receives inbound SMTP and relays outbound mail |
| DatMail SMTP | Yes | Core policy engine and forwarding pipeline |
| DatMail control endpoint | Yes | Authenticated resend trigger for archived mail |
| Django backend | No | Source of mailing lists and spam-filter rules, sink for mail status, source of resend actions |
| S3-compatible storage | No | Stores archived `.eml` payloads |
| AWS SES | No | Final outbound delivery |

## Core DatMail responsibilities

`datmail.server.DatForwarder` is the center of the runtime. It is responsible for:

- assigning an `X-Fredagscafeen-Envelope-ID`
- archiving the raw inbound message to object storage
- rejecting malformed or unwanted mail early
- fetching spam-filter rules from Django
- checking whether senders may post to internal-only lists
- expanding local recipients into external target addresses
- rewriting headers and sender identity when relaying
- reporting processed or dropped mail back to Django
- storing local failure artifacts under `error/`
- replaying archived mail for resend requests

## Startup model

`python -m datmail` starts two servers in the same process:

- **SMTP listener** on `0.0.0.0:9000`
- **HTTP control server** on `DATMAIL_CONTROL_HOST:DATMAIL_CONTROL_PORT` (default sample config: `0.0.0.0:9001`)

The control server is created in `datmail.__main__` and runs in a daemon thread next to the SMTP loop.

## Data dependencies

### Django API

DatMail no longer reads mailing-list membership directly from PostgreSQL in the current branch. Instead it uses `datmail.django_api_client.DjangoAPIClient` to call:

- `GET /mail/lists/<list>/` for mailing-list membership and `isOnlyInternal`
- `GET /mail/spamfilter/` for allow/block domain rules
- `POST /monitoring/incoming-mails/` for `PROCESSED` and `DROPPED` mail status updates

### Object storage

Every inbound message is archived as:

```text
archive/<request_uuid>.eml
```

The request UUID is the same value written into `X-Fredagscafeen-Envelope-ID`, which makes the archive key, monitoring payloads, and resend API all line up around one identifier.

## Failure handling paths

DatMail still keeps a local filesystem-based failure path alongside the newer API reporting:

- rejected mail is written to `error/`
- delivery reports to `admin@fredagscafeen.dk` are parsed and written to `error/`
- unhandled exceptions are written to `error/` and also forwarded to admins
- `python -m datmail.monitor` turns accumulated `error/` entries into an admin digest and moves processed reports to `errorarchive/`

This means the repo currently has **two observability paths**:

1. structured status reporting to Django for normal message outcomes
2. local `error/` artifacts plus digest mail for exceptional paths

## Architectural notes for future developers

- The root README still describes older direct-DB behavior; treat this `docs/` folder as the source of truth for the current branch.
- The Django backend owns list metadata and spam-filter configuration. Changes to list semantics usually need coordinated backend work.
- The resend path is intentionally narrow: it replays one archived message to one target at a time.
- Postfix remains an external dependency. This repo assumes it exists but does not configure it.
