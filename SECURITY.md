# Security policy

## Reporting a vulnerability

Please do not open a public issue for security problems.

Report them privately through GitHub's
[private vulnerability reporting](https://github.com/keepthebyte/aem-optel-clients/security/advisories/new)
(Security tab → "Report a vulnerability"). You should get a reply within a few working days.

Please include what you found, how to reproduce it, and what it could affect.

## Secrets and data

Never commit credentials, API keys, tokens or customer data. Secret scanning with push
protection is turned on for this repository and will block pushes that contain known secret
formats. If a secret does get committed, rotate it right away: removing it from history
is not enough.
