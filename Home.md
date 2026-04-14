# Welcome to the DatMail Developer Wiki

These pages describe the **current `master` branch** rather than the older PostgreSQL-only design documented in the root README.

## Pages

| Page | Purpose |
| --- | --- |
| [architecture.md](architecture.md) | System boundaries, runtime components, and how the services fit together |
| [message-flows.md](message-flows.md) | Step-by-step delivery, rejection, DSN, and resend flows |
| [code-map.md](code-map.md) | Where the important code lives and what each file is responsible for |

## Reading order

1. Start with [architecture.md](architecture.md) for the big picture.
2. Read [message-flows.md](message-flows.md) to understand what happens to a message in each path.
3. Use [code-map.md](code-map.md) when you need to jump into the implementation.

## At a glance

DatMail is an SMTP mailing-list forwarder for `@fredagscafeen.dk`, but the current branch is more than a simple alias expander:

- Postfix receives inbound mail and relays outbound mail.
- `datmail` applies mailing-list policy, spam checks, and header rewriting.
- Mailing-list membership and spam-filter rules come from a Django API.
- Raw inbound `.eml` files are archived to S3-compatible storage.
- Processed and dropped mail is reported back to the Django backend.
- A small authenticated HTTP control endpoint supports targeted resends from the archive.

That makes the runtime architecture a mix of **SMTP**, **HTTP APIs**, and **object storage**, with Postfix and SES still handling the final relay path.


