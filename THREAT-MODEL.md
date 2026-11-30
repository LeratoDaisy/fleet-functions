# Fleet Functions STRIDE Threat Model

Scope: Azure Functions backend, authentication/authorization, storage queues/tables, scheduled jobs, Microsoft Graph/MCP integration, CI/CD and deployment.

| # | STRIDE | Component | Threat | Control | Status |
|---|---|---|---|---|---|
| 1 | Spoofing | HTTP auth | Attacker impersonates a fleet user | Validate authenticated identity and role before protected operations | Planned |
| 2 | Tampering | Vehicle API | Unauthorized vehicle/service changes | Role checks and authorization tests | Planned |
| 3 | Repudiation | HTTP/queue | User actions cannot be traced | Correlation IDs and structured audit logging | Planned |
| 4 | Information disclosure | HTTP API | Data returned to wrong role | Deny-by-default authorization and least privilege | Planned |
| 5 | Denial of service | HTTP API | Excessive requests exhaust resources | Platform throttling, bounded payloads and validation | Planned |
| 6 | Elevation of privilege | Auth layer | Viewer obtains dispatcher rights | Centralized role validation and explicit allow-lists | Planned |
| 7 | Spoofing | Graph/MCP webhook | Forged webhook accepted | Validate webhook/authentication contract and reject malformed requests | Planned |
| 8 | Tampering | Graph delta worker | Crafted delta corrupts state | Schema validation and idempotency | Planned |
| 9 | Repudiation | Graph/MCP sync | Sync cannot be reconstructed | Correlation IDs and structured logs | Planned |
| 10 | Information disclosure | Graph/MCP | Credentials/data leak through logs | Secret masking and minimal Graph scopes | Planned |
| 11 | Denial of service | Graph/MCP queue | Malicious messages create unbounded workload | Validation, poison handling and bounded retries | Planned |
| 12 | Elevation of privilege | Azure deployment | CI identity has excessive Azure rights | OIDC and least-privilege Azure role scope | Planned |
| 13 | Tampering | GitHub Actions | Compromised action changes deployment | Pin third-party actions to immutable SHAs and require review | Planned |
| 14 | Information disclosure | Repository | Secret accidentally committed | Secret scanning, push protection and leak runbook | Planned |
