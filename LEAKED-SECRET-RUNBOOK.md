# Leaked Secret Runbook

## 1. Contain

1. Stop automation using the exposed credential.
2. Never paste the secret into an issue, PR, chat, log, or support ticket.
3. Preserve alert and commit metadata without copying the credential.

## 2. Azure Storage keys

Identify the affected storage account, rotate the exposed key, update consumers, restart affected services, and review storage access logs. Prefer managed identity where possible.

Example: az storage account keys renew --account-name <storage-account> --resource-group <resource-group> --key primary

## 3. Azure client secrets

Disable or delete the affected application credential, create a replacement only if still required, update consumers, and review Entra ID audit/sign-in logs. Prefer GitHub OIDC instead of stored client secrets.

Example: az ad app credential delete --id <application-client-id> --key-id <credential-key-id>

## 4. GitHub tokens

Revoke the exposed PAT immediately. Rotate GitHub App credentials if applicable. Inspect Actions, commits, PRs and audit logs for misuse. Removing a token from Git history is cleanup, not revocation.

## 5. After rotation

1. Confirm the old credential no longer works.
2. Run tests and smoke checks.
3. Search repository and workflow logs for the exposed value or fragments.
4. Record detection time, credential type, revocation, impact and remediation.
5. Add a regression control.

Never use a real production secret for a push-protection demonstration. Use a revoked/non-production test token and hide it in screenshots.
