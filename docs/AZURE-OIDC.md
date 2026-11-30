# Azure OIDC Deployment Setup

Azure access is not assumed for this training repository. When Azure is available, replace the placeholders below with the real values.

## CLI commands

az login
az account set --subscription <SUBSCRIPTION_ID>

az group create --name <RESOURCE_GROUP> --location <REGION>

az functionapp create \
  --resource-group <RESOURCE_GROUP> \
  --consumption-plan-location <REGION> \
  --runtime node \
  --runtime-version 20 \
  --functions-version 4 \
  --name <FUNCTION_APP_NAME> \
  --storage-account <STORAGE_ACCOUNT_NAME>

az ad app create --display-name fleet-functions-github-actions

az ad sp create --id <APPLICATION_CLIENT_ID>

az role assignment create \
  --assignee <APPLICATION_CLIENT_ID> \
  --role "Website Contributor" \
  --scope /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>

## Federated credential

Create a federated credential on the Entra application/service principal for the GitHub repository and main branch. Use the issuer https://token.actions.githubusercontent.com, subject repo:LeratoDaisy/fleet-functions:ref:refs/heads/main, and audience api://AzureADTokenExchange.

The exact Entra CLI command depends on whether the tenant uses the current Microsoft Graph-backed az ad app federated-credential command. If that command is unavailable, create the same credential in Entra ID > App registrations > fleet-functions-github-actions > Certificates & secrets > Federated credentials.

## GitHub variables

Set AZURE_CLIENT_ID, AZURE_TENANT_ID, AZURE_SUBSCRIPTION_ID and AZURE_FUNCTIONAPP_NAME as repository/environment variables. Do not store an Azure client secret.
