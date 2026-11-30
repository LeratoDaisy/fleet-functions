# fleet-functions

Secure CI/CD and Azure Functions backend for the Module 6 fleet exercise.

## Security baseline

- node_modules, local.settings.json and .azurite are ignored.
- Main branch changes require pull requests and required checks.
- CODEOWNERS covers authentication, workflows and infrastructure.
- CI is designed to run tests with Azurite and the practice Graph server.
- Dependency review, Dependabot, CodeQL and secret scanning are repository controls.
- Azure deployment uses GitHub OIDC rather than stored Azure client secrets.
- Threat modelling and leaked-secret response are documented here.

## One-person repository relaxation

This is a one-person training repository. The ruleset requires a pull request and one approval, but the owner cannot provide an independent second-person review. In a real team, require an independent reviewer and preferably enforce CODEOWNERS review for sensitive paths. Deletion/force-push protections and automated checks are not relaxed.

## Azure deployment

Azure access is not assumed. The deployment workflow documents the OIDC setup and exact CLI pattern needed once an Azure subscription, resource group and Function App are available.
