---
slug: generic-http-secret-store
version: v1.854.0
title: Generic HTTP secret store backend
tags: ['Enterprise', 'Instance settings']
description: Read Windmill secrets from any secret store with an HTTP API, read-only, authenticated with a static header, a token file or a TLS client certificate.
features:
  [
    'Fourth external secret backend, next to HashiCorp Vault, Azure Key Vault and AWS Secrets Manager.',
    'Secret variables with an empty value reference a key in the store, derived from the workspace id and the variable path.',
    'Authentication with a static header, a bearer token file or a TLS client certificate, re-read from disk when they rotate.',
    'Read-only: Windmill never writes to the store, and existing database secrets keep working.',
    'Test connection and one-way migration from the store to the database.',
  ]
docs: /docs/core_concepts/variables_and_secrets#generic-http-store-backend
---
