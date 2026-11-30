# Security Policy

## Reporting a vulnerability

Please do not open a public GitHub issue for a security vulnerability. Report suspected vulnerabilities privately through GitHub Security Advisories or the repository owner's private contact channel. Include the affected component, impact, reproduction steps, and evidence that does not expose live credentials.

## Supported version

The main branch is the supported version for this training repository.

## Secrets

Never commit Azure storage keys, Azure client secrets, GitHub tokens, certificates, or other credentials. Use GitHub Actions OIDC for Azure deployments where possible.

## Response

Reports are triaged, credentials are revoked or rotated when necessary, affected systems are contained, and fixes are reviewed and tested before release.
