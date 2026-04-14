# SES Integration

This page documents the **current `master` branch** SES integration as implemented today.

## Summary

DatMail does **not** send mail directly through the AWS SES API.

The current outbound path is:

```text
DatMail SMTP -> host Postfix on host.docker.internal:25 -> AWS SES SMTP relay -> recipient
```

That makes SES an infrastructure concern handled by the host MTA rather than a direct DatMail API integration.

## Current implementation

### Relay target

DatMail is started with:

```python
relay_host = "host.docker.internal"
relay_port = args.port  # default 25
```

So outbound mail is handed to the host MTA by default.

### SES-compatible sender behavior

`DatForwarder` currently sets:

```python
MAIL_FROM = "mail@fredagscafeen.dk"
```

The implementation comment explains the reason: SES only accepts verified senders/domains, so DatMail uses a fixed local sender identity that is expected to be valid for the SES relay path.

For forwarded list mail the current behavior is:

- SMTP envelope sender: `mail@fredagscafeen.dk`
- visible `From`: `"<original name> via <list>" <mail@fredagscafeen.dk>`
- `Reply-To`: original sender

## Monitor mail

`python -m datmail.monitor` still sends through local SMTP on `127.0.0.1:25`, so monitor digest mail depends on the same host relay path being available.

## Infrastructure assumptions

The current setup assumes:

1. DatMail runs in Docker
2. `host.docker.internal` resolves from the container
3. Postfix or another SMTP relay is listening on host port `25`
4. that host MTA relays through SES
5. the relevant `fredagscafeen.dk` sender identity is verified in SES

## Postfix-to-SES shape

The implementation matches the normal SES SMTP smarthost model:

```text
relayhost = [email-smtp.<region>.amazonaws.com]:587
smtp_sasl_auth_enable = yes
smtp_sasl_security_options = noanonymous
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_use_tls = yes
smtp_tls_security_level = encrypt
smtp_tls_note_starttls_offer = yes
```

With:

```text
[email-smtp.<region>.amazonaws.com]:587 SMTP_USERNAME:SMTP_PASSWORD
```

## Not currently implemented

The current branch does **not** use direct SES API sending from Python.

It does not:

- call `boto3` for outbound mail delivery
- manage SES API send credentials in DatMail
- handle SES API throttling in the DatMail send path
- give the monitor script its own SES API send implementation

If the project moves to direct SES API sending later, that should be documented as a future architecture change.
