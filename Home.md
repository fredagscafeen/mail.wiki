# DatMail Developer Wiki

This wiki documents the **current `master` branch** of DatMail.

Use it for the moving parts that do not belong in the short project README: architecture, flows, code map, and API contracts.

## Read first

1. [Architecture](Architecture)
2. [Message Flows](Message-Flows)
3. [API Reference](API-Reference)
4. [Code Map](Code-Map)

## At a glance

DatMail is the SMTP mailing-list forwarder for `@fredagscafeen.dk`, but the current branch is more than a simple alias expander:

- Postfix receives inbound mail and relays outbound mail.
- `datmail` applies mailing-list policy, spam checks, header rewriting, and resend handling.
- Mailing-list membership and spam-filter rules come from a Django API.
- Raw inbound `.eml` files are archived to S3-compatible storage.
- Processed and dropped mail is reported back to the Django backend.
- A small authenticated HTTP control endpoint supports targeted resends from the archive.

That makes the runtime architecture a mix of **SMTP**, **HTTP APIs**, and **object storage**, with Postfix and SES still handling the final relay path.

## Page guide

| Page | Purpose |
| --- | --- |
| [Architecture](Architecture) | System boundaries, runtime components, and startup model |
| [Message Flows](Message-Flows) | Forwarding, drop, resend, and monitoring paths |
| [API Reference](API-Reference) | DatMail-owned endpoints and external APIs DatMail depends on |
| [SES Integration](SES-Integration) | How the current Postfix-to-SES relay path works |
| [Code Map](Code-Map) | Where the important code lives and what each file is responsible for |
| [(Legacy) DatMail Architecture]((Legacy)-DatMail-Architecture) | Preserved older architecture notes for historical context |

## Clone and update this wiki

The wiki is stored in its own Git repository:

```bash
git clone git@github.com:fredagscafeen/mail.wiki.git
cd mail.wiki
git pull --rebase origin master
```

After editing wiki pages:

```bash
git add .
git commit -m "docs: update wiki"
git push origin master
```

If your push is rejected because the remote moved first:

```bash
git pull --rebase origin master
git push origin master
```
