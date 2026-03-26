# DatMail Architecture

An SMTP mailing-list forwarder for `@fredagscafeen.dk`. It listens for inbound mail, expands list recipients via a shared PostgreSQL database, applies policy checks, and relays to a downstream MTA.

**Stack:** Python 3.8, [emailtunnel](https://github.com/TK-IT/emailtunnel) + aiosmtpd, psycopg2 (PostgreSQL), Docker.

## Architecture

```mermaid
flowchart LR
    Sender["Sender"] -->|"SMTP"| Datmail["datmail :9000"]
    Datmail -->|"SQL"| DB["PostgreSQL"]
    DB -->|"member emails"| Datmail
    Datmail -->|"SMTP relay :25"| MTA["Downstream MTA"]
    MTA --> Inbox["Recipient inboxes"]
    Datmail -->|"on failure"| ErrDir["error/"]
    Monitor["monitor.py"] -->|"reads"| ErrDir
    Monitor -->|"digest email"| MTA
```

The database is owned by a sibling Django project and contains the tables `mail_mailinglist`, `mail_mailinglist_members`, `bartenders_bartender`, and `auth_user`. datmail reads from these via raw SQL -- it does not use Django's ORM.

## Message Flow

1. **Entry** -- `python -m datmail` starts `DatForwarder` listening on port 9000 ([datmail/\_\_main\_\_.py](datmail/__main__.py))
2. **DSN check** -- if the message is a delivery status notification to `admin@`, it is parsed and stored under `error/` ([datmail/server.py](datmail/server.py) `handle_delivery_report`)
3. **Reject** -- encoding errors, invalid `From` headers, null reverse-path, and spam heuristics (TLD allow/deny lists) cause the message to be rejected and stored ([datmail/server.py](datmail/server.py) `reject`, `handle_envelope`)
4. **Authorization** -- internal-only lists require the sender to be `@fredagscafeen.dk` or a list member ([datmail/server.py](datmail/server.py) `is_sender_authorized_for_list`)
5. **Recipient expansion** -- the local part is resolved to member email addresses via the DB ([datmail/address.py](datmail/address.py) `translate_recipient`)
6. **Headers** -- `List-Id`, `List-Unsubscribe`, `Sender`, etc. are added ([datmail/headers.py](datmail/headers.py))
7. **Forward** -- optional SRS rewrite of `MAIL FROM` for external domains, optional HTML stripping, then relay via `emailtunnel` to the downstream MTA ([datmail/server.py](datmail/server.py) `forward`)
8. **Failure storage** -- undeliverable messages are written to `error/` as `.json` + `.txt` pairs

```mermaid
flowchart TD
    Receive["Receive SMTP envelope"] --> DSN{"DSN to admin@?"}
    DSN -->|yes| StoreDSN["Parse & store in error/"]
    DSN -->|no| Reject{"reject() checks"}
    Reject -->|rejected| StoreReject["Store in error/"]
    Reject -->|pass| Auth{"Internal-only list?"}
    Auth -->|"unauthorized"| StoreAuth["Store in error/"]
    Auth -->|"authorized / not internal"| Expand["translate_recipient()"]
    Expand --> Headers["Add list headers"]
    Headers --> Forward["forward() with SRS"]
    Forward --> Relay["emailtunnel relay to MTA"]
```

## Recipient Expansion

Recipients like `best@fredagscafeen.dk` are resolved by looking up the name `best` in the `mail_mailinglist` table and fetching member bartender IDs from `mail_mailinglist_members`, then resolving those IDs to email addresses via `bartenders_bartender`.

The `+` and `-` operators combine lists: `best+alle` unions both groups, `alle-best` subtracts `best` members from `alle`. This algebra is implemented in [datmail/address.py](datmail/address.py) `parse_recipient`.

## Key Files

| File | Role |
|------|------|
| [datmail/\_\_main\_\_.py](datmail/__main__.py) | Entry point -- CLI args for listen/relay ports, starts `DatForwarder` |
| [datmail/server.py](datmail/server.py) | `DatForwarder`: forwarding policy, SRS, spam filter, admin alerts, DSN handling |
| [datmail/address.py](datmail/address.py) | Alias/list expansion, `+`/`-` algebra, admin email resolution |
| [datmail/database.py](datmail/database.py) | Raw SQL against `mail_mailinglist`, `bartenders_bartender`, `auth_user` |
| [datmail/headers.py](datmail/headers.py) | Builds `List-Id`, `List-Unsubscribe`, `Precedence`, etc. |
| [datmail/delivery_reports.py](datmail/delivery_reports.py) | RFC 3464 DSN parsing and classification |
| [datmail/dmarc.py](datmail/dmarc.py) | DMARC policy lookup (optional dependency) |
| [datmail/monitor.py](datmail/monitor.py) | Cron-style: scans `error/`, emails digest to admins, archives to `errorarchive/` |
| [datmail/config.local.py](datmail/config.local.py) | Example config (real `config.py` is gitignored) |
| [docker-compose.yml](docker-compose.yml) | Container: port 9000, bind-mounts for config, logs, error dirs |

## Configuration

`datmail/config.py` is gitignored and must be created before running. Copy the example and fill in real values:

```
cp datmail/config.local.py datmail/config.py
```

Required keys:

| Key | Purpose |
|-----|---------|
| `HOSTNAME` | PostgreSQL host |
| `USERNAME` | PostgreSQL user |
| `PASSWORD` | PostgreSQL password |
| `DATABASE` | PostgreSQL database name |
| `SRS_SECRET` | HMAC key for SRS encoding (generate with `openssl rand -hex 32`) |
| `ADMINS` | Fallback admin email list when DB is unreachable |
| `CC_MAILLISTS` | `bool` -- if `True`, CC `datcafe-{list}.cs@maillist.au.dk` on `best@`/`alle@` mail |

## Running

```bash
cp datmail/config.local.py datmail/config.py   # edit with real values
docker-compose up --build
```

The container listens on port 9000 and relays to `host.docker.internal:25` (the host's MTA).

**Monitor** (run via cron, not inside Docker):

```bash
python -m datmail.monitor
```

Sends an admin digest and archives errors when there are >10 reports or the oldest is >2 days old.
