# Code Map

## Runtime entrypoints

| File | What it does |
| --- | --- |
| `datmail/__main__.py` | Starts `DatForwarder`, starts the `/control/resend` HTTP server in a background thread, and wires listen/relay ports |
| `datmail/server.py` | Main SMTP forwarding pipeline: archive, reject, authorize, expand, rewrite, relay, report, and resend |
| `datmail/control.py` | Minimal authenticated HTTP control endpoint for resend requests |
| `datmail/monitor.py` | Cron-style failure digest job for `error/` and `errorarchive/` |

## Core support modules

| File | Responsibility |
| --- | --- |
| `datmail/address.py` | Mailing-list alias parsing and `+` / `-` address algebra backed by the Django API |
| `datmail/django_api_client.py` | HTTP client for mail-list lookups, spam-filter fetches, and monitoring updates |
| `datmail/storage.py` | S3-compatible archive reads and writes |
| `datmail/headers.py` | `List-*`, `Sender`, and related helper headers |
| `datmail/email_utils.py` | Sender extraction and DSN redirect helpers |
| `datmail/delivery_reports.py` | Parses DSNs for the failure-monitoring path |
| `datmail/dmarc.py` | DMARC lookup helper (currently only lightly used) |

## Where the main flows live

### Inbound receive and archive

- `DatForwarder.log_receipt`
- `DatForwarder.store_envelope`
- `DatForwarder.get_raw_eml`

These methods assign the request UUID, attach `X-Fredagscafeen-Envelope-ID`, and archive the raw message to S3-compatible storage.

### Message acceptance and policy

- `DatForwarder.handle_envelope`
- `DatForwarder.handle_delivery_report`
- `DatForwarder.reject`
- `DatForwarder.is_sender_authorized_for_list`

This is the gatekeeping layer: DSN handling, malformed-message rejection, spam-filter evaluation, and internal-only authorization all happen here before list expansion.

### Recipient expansion

- `DatForwarder.translate_recipient`
- `datmail.address.translate_recipient`
- `datmail.address.parse_recipient`
- `datmail.address.parse_alias_group`

The current branch resolves lists through Django rather than direct SQL. The `+` and `-` address algebra is still implemented in `datmail.address`.

### Header rewriting and final forward

- `DatForwarder.get_extra_headers`
- `DatForwarder.get_from_header`
- `DatForwarder.get_envelope_mailfrom`
- `DatForwarder.srs_encode`
- `DatForwarder.forward`

These methods control how the delivered message is shaped: list headers, `From` rewriting, optional SRS logic, and the final relay call to `emailtunnel`.

### Monitoring and failure paths

- `DatForwarder.store_failed_envelope`
- `DatForwarder.handle_error`
- `DatForwarder.forward_to_admin`
- `datmail.monitor.get_report`
- `datmail.monitor.archive_report`

DatMail still keeps a local file-based error path even though normal outcomes are also reported to Django.

### Resend path

- `create_control_server` in `datmail.control`
- `DatForwarder.resend_archived_mail`

The HTTP endpoint validates the bearer token, then asks the shared forwarder instance to fetch the archived `.eml`, rebuild headers, and resend to a single target.

## Configuration notes

### Sample config keys

`datmail/config.local.py` shows the intended runtime knobs:

- `SRS_SECRET`
- `CC_MAILLISTS`
- `S3_ENDPOINT_URL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`
- `DATMAIL_CONTROL_HOST`, `DATMAIL_CONTROL_PORT`, `DATMAIL_CONTROL_TOKEN`

### Important mismatch to know about

There is currently a naming mismatch between documentation/sample config and runtime code:

- `datmail/config.local.py` defines `DJANGO_MONITORING_API_URL` and `DJANGO_MONITORING_API_TOKEN`
- `datmail/django_api_client.py` imports `DJANGO_API_URL` and `DJANGO_API_TOKEN`

Future developers should treat that as a current-code discrepancy, not intentional dual naming.

## Tests worth reading first

| File | Why it helps |
| --- | --- |
| `tests/test_server_monitoring.py` | Best high-level executable reference for processed/dropped reporting and resend behavior |
| `tests/test_control.py` | Shows the expected `/control/resend` contract |
| `tests/test_address.py` | Shows how alias expansion is expected to behave |
| `tests/test_django_client.py` | Documents the Django API client contract |
| `tests/test_main.py` | Shows startup wiring for the SMTP and control servers |
