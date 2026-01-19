---
name: terraform-docs
description: Use local provider documentation snapshots to design and implement Terraform infrastructure with accurate resource and data source arguments.
---
# Terraform Infrastructure Docs

## Overview
This skill uses the locally stored provider documentation to plan and build Terraform infrastructure. Use it to confirm required arguments, defaults, and attributes before you edit or propose Terraform resources and data sources. Keep context lean by loading only the sections you need.

## Provider references
- Google provider schema (v5.45.2): `references/google-provider-schema.json`
- Cloudflare provider docs (v5.15.0): `references/cloudflare-provider-docs` (see `resources/` and `data-sources/`)
- AzureAD provider docs (v3.7.0): `references/azuread-provider-docs` (see `resources/` and `data-sources/`)
- AzureRM provider docs (v4.57.0): `references/azurerm-provider-docs` (see `resources/` and `data-sources/`)

## Workflow
- Identify the Terraform resources and data sources needed for the infrastructure change.
- Consult the provider docs above to confirm required fields, optional fields, and defaults.
- Implement the configuration using the documented arguments and attributes.
- Validate assumptions against the docs before finishing the change.

## Notes
- Use `rg` to locate resource names and `jq` to extract schema blocks from the Google provider schema file.
- Load only the relevant sections into context when responding or coding.
