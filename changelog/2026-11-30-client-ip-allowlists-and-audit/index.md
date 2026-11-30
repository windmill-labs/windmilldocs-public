---
slug: client-ip-allowlists-and-audit
version: v1.892.0
title: Client IP in audit logs, token allowed IPs and an instance IP allowlist
tags: ['Enterprise', 'Security', 'Audit logs', 'Self-hosted']
description: Windmill resolves each request's real client IP behind reverse proxies, configurable from the Client IP instance settings page. On Enterprise Edition, audit entries record it with the user agent, API tokens can be restricted to allowed IPs, and an instance-wide IP allowlist refuses API requests from unlisted addresses before authentication.
features:
  [
    'Client IP resolved from trusted proxies only: the provided Docker compose setup and Helm chart need no configuration, and trusted proxies, Trust Cloudflare and a client IP header can be set on the Client IP instance settings page or by environment variable.',
    'Audit entries record the client IP and user agent of the request, plus the forwarding proxy and header when there is one (Enterprise).',
    'API tokens can be restricted to allowed IPs or CIDRs, at creation or later, and GET /api/client_ip returns the address to allow (Enterprise).',
    'An instance IP allowlist refuses every API request from an unlisted address before authentication, with exemptions for webhooks, HTTP routes and other public paths, and a save that would lock you out is refused (Enterprise).',
  ]
docs: /docs/advanced/self_host#client-ip-behind-a-reverse-proxy
---
