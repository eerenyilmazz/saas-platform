# Security Policy

## Supported versions

Only the latest version on `main` is supported. There are no released versions yet.

## Reporting a vulnerability

- **Do not open a public issue, pull request or discussion** for a security problem.
- Email **<eerenyilmazz1@gmail.com>** with the subject `[Security] saas-platform`.
- Include what is affected (component, version or commit), the impact you expect, and steps to reproduce or a proof of concept. Suggested fixes are welcome.

## What to expect

- Acknowledgement within 7 days. This is a small project; later steps are best effort.
- An assessment of the report and, if it is confirmed, a fix plan. You are kept informed until it is resolved.
- Please do not disclose the issue publicly until a fix is released, or for 90 days after your report, whichever comes first.
- Credit in the release notes, unless you prefer otherwise.

## Scope

In scope:

- Tenant isolation: any way to read or change another tenant's data, including gaps in row-level security.
- Authentication and sessions: JWT access tokens, refresh tokens, QR check-in tokens.
- Authorisation and object ownership in the API (`apps/api`) and the web app (`apps/web`).
- Secrets or personal data committed to this repository; infrastructure in `infra/`.

Out of scope:

- Vulnerabilities in third-party dependencies or services; report them to their maintainers.
- Findings that need an already compromised device or operating-system account.
- Denial of service by volume, social engineering and physical attacks.

## Security design

Tenant isolation is enforced as described in [`docs/platform/tenant-isolation-enforcement.md`](docs/platform/tenant-isolation-enforcement.md); business rules that must never break are in [`docs/platform/domain-invariants.md`](docs/platform/domain-invariants.md).
