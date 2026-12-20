## 1. Normal inbound forwarding

This is the main happy path for a message sent to a Fredagscafeen mailing list.

<img alt="mermaid-diagram-2026-04-14-213247" src="https://github.com/user-attachments/assets/07d73fc4-dca7-4ca7-92b4-5462fe590e0a" />


<details>
<summary>See mermaid code</summary>

```mermaid
---
title: Email forwarding flow
---
sequenceDiagram
    participant Sender as Sender<br/>john@doe.com
    box Internal
    participant Postfix as Postfix<br/>Port 25
    participant DatMail as DatMail SMTP<br/>Port 9000
    participant S3 as S3 storage
    participant WEB as Django backend<br/>/api
    end
    participant SES as AWS SES
    participant Target1 as Target 1<br/>jane@doe.com
    participant Target2 as Target 2<br/>test@example.com

    Sender->>+Postfix: SMTP to best@fredagscafeen.dk
    Postfix->>+DatMail: Forward inbound envelope
    DatMail->>S3: Store archive/<request_uuid>.eml
    DatMail->>+WEB: Fetch spam-filter rules
    WEB-->>-DatMail: Allowed / blocked domains
    DatMail->>+WEB: Fetch mailing-list members
    WEB-->>-DatMail: Members + list metadata
    DatMail->>WEB: Report outcome as PROCESSED or DROPPED
    DatMail->>-Postfix: Relay expanded recipients
    Postfix->>+SES: Outbound relay
    SES->>Target1: Deliver
    SES--xTarget2: Bounce
    SES->>WEB: Delivery/bounce webhook handled outside this repo
```

</details>

### What DatMail does in this path

1. Accepts the SMTP envelope from Postfix.
2. Assigns an envelope UUID and stores the original `.eml` to object storage.
3. Detects and diverts DSNs before normal list processing.
4. Runs local rejection checks (`reject()`), converting raw UTF-8 header bytes to RFC 2047 encoding when possible.
5. Applies the spam-filter rules from Django.
6. Verifies internal-only posting rights when needed.
7. Expands the local list address through the Django mail-list API.
8. Adds list headers and rewrites `From` / `Reply-To` when configured.
9. Relays the final recipient set back to Postfix.
10. Reports the final DatMail-side outcome to Django.

## 2. Decision tree inside `handle_envelope`

```mermaid
flowchart TD
    Receive["Receive SMTP envelope"] --> Archive["Assign request UUID and archive .eml to S3"]
    Archive --> DSN{"Delivery-status notification to admin@?"}
    DSN -->|yes| StoreDSN["Parse DSN and store failure under error/"]
    DSN -->|no| Reject{"reject() checks pass?"}
    Reject -->|no| DropReject["Store failure under error/ and report DROPPED"]
    Reject -->|yes| Spam{"Spam-filter allows sender domain?"}
    Spam -->|no| DropSpam["Store failure under error/ and report DROPPED"]
    Spam -->|yes| Auth{"Allowed to post to internal-only list?"}
    Auth -->|no| DropAuth["Store failure under error/ and report DROPPED"]
    Auth -->|yes| Expand["Expand list via Django API"]
    Expand --> Headers["Apply list / From / Reply-To headers"]
    Headers --> Forward["Relay via Postfix"]
    Forward --> Report["Report PROCESSED with expanded recipients"]
```

## 3. Rejection and drop behavior

Mail can be dropped before forwarding for several reasons:

- DSN-looking mail that is not the supported `admin@` delivery-report path
- header bytes that cannot be decoded as UTF-8 for RFC 2047 normalization
- null reverse-path in a message that DatMail would otherwise need to forward
- malformed or missing `From`
- sender domain rejected by the spam-filter rules from Django
- sender not authorized for an internal-only list
- invalid or empty mailing-list expansion

When DatMail rejects a message during normal processing it usually does **both**:

1. stores local failure artifacts under `error/`
2. reports the message to Django as `DROPPED`

## 4. Resend flow

The resend path is a separate control-plane flow. It does not depend on the original sender retrying delivery.

```mermaid
sequenceDiagram
    participant Admin as Django admin / backend
    participant Control as DatMail control server<br/>/control/resend
    participant SMTP as DatMail SMTP logic
    participant S3 as S3 storage
    participant Postfix as Postfix
    participant SES as AWS SES
    participant Target as Selected recipient

    Admin->>+Control: POST /control/resend with bearer token
    Control->>+SMTP: resend_archived_mail(request_uuid, target, sender, original_target)
    SMTP->>+S3: Read archive/<request_uuid>.eml
    S3-->>-SMTP: Raw .eml
    SMTP->>SMTP: Rebuild envelope + apply list headers
    SMTP->>+Postfix: Relay only to selected target
    Postfix->>+SES: Outbound relay
    SES->>Target: Deliver resent copy
    Control-->>-Admin: 202 {"status": "queued"}
```

### Important resend constraints

- Resend is **one archived message to one target**.
- The request must include `request_uuid`, `target`, `sender`, and `original_target`.
- The original archive object must still exist in S3-compatible storage.
- Header rebuilding goes through the same DatMail helper methods used for normal forwarding.

## 5. Failure monitoring flow

The legacy monitoring path still matters for operators.

```mermaid
flowchart LR
    Err["error/"] --> Monitor["python -m datmail.monitor"]
    Monitor --> Digest["Admin digest email"]
    Monitor --> Archive["errorarchive/"]
    Digest --> Postfix["Postfix relay :25"]
```

`datmail.monitor` sends a digest when there are more than 10 reports or when the oldest report is more than 2 days old.
