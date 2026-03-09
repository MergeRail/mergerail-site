# MergeRail Security and Responsible Disclosure

Status: internal draft prepared for external publication.

## Purpose

Provide a short public security and responsible disclosure statement.

## Reporting a vulnerability

Do not publish sensitive details in a public issue.

Send a private report including:

- impact
- reproduction steps
- affected endpoints or files
- suggested mitigation, if available

Official security contact: `codessavio@gmail.com`

## Current technical baseline

- HMAC validation for GitHub webhooks
- idempotent delivery and job processing
- queue locking with `FOR UPDATE SKIP LOCKED`
- least-privilege GitHub App permissions

## Related

- `SECURITY.md`
- `public-site/support.md`
- `public-site/privacy-policy.md`
