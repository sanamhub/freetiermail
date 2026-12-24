# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- `FreeTierMail.Smtp` moves from MailKit 4.18.1 to 5.2.0, which includes security fixes in MailKit
  and MimeKit. MailKit 5 depends on `MimeKit.Core`, so the package no longer pulls in
  `System.Security.Cryptography.Pkcs`. MailKit 5 is a breaking release: if your code uses it
  directly, read its porting guide.

## [0.1.0-alpha.2] - 2026-10-15

### Security

- `FreeTierMail.Smtp` now depends on `System.Security.Cryptography.Pkcs` 10.0.13 or later, so
  consumers no longer receive 10.0.0 through MailKit, which has a high severity denial of service
  (CVE-2026-84008, GHSA-846f-f764-76mx).

## [0.1.0-alpha.1] - 2026-10-07

### Added

- `FreeTierMail` core: `FreeTierMailer` routes each message by the quota each provider has left
  (the soonest-resetting quota first by default), fails over on throttling, used-up quota,
  outages and account problems, and returns `Unknown` instead of resending when an answer was
  lost. Critical mail has a reserve. Idempotency keys, quota usage, tracing and metrics.
- Providers in the `FreeTierMail` package: Brevo, Resend, Mailjet, Mailgun, SMTP2GO, MailerSend
  and Elastic Email. Each maps the errors its API reference documents; where a reference is
  silent on quota errors, the quota is counted locally.
- `AddFreeTierMail()` in the `FreeTierMail` package, with configuration binding that works under
  Native AOT, and options validated at start.
- `FreeTierMail.Smtp`: any SMTP relay, through MailKit.
- `FreeTierMail.Testing`: a fake provider and the contract tests every provider passes.
- Suppression list: `ISuppressionStore` and `InMemorySuppressionStore`. A suppressed recipient
  stops the send before any provider, and `SendResult.Suppressed` says so.
- `Enabled` in a provider's configuration section: false leaves the provider out, so one
  registration serves every environment. `EmailProviderSettings.IsEnabled` reads it for provider
  packages.
- `FreeTierMail.Smtp` sends to a loopback host without a login, and with TLS only when the server
  offers it, for a local test inbox such as Mailpit. `EmailProviderOptions.RequiresApiKey` lets a
  provider say when it needs no key.
- Webhooks for Resend, Mailgun and MailerSend (signatures checked) and Brevo and Mailjet (shared
  secret), read by `WebhookReceiver` into the suppression list. `AddWebhook()` registers them.
