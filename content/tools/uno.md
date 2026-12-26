---
title: 'Uno'
name: 'Uno'
subtitle: 'Firecracker microVM cloud computers and sandboxes for AI agents'
slug: 'uno'
description: 'Uno provides managed Firecracker microVM cloud computers, keyless air-gapped Instant Sandboxes, static hosting, and Spark serverless functions accessible via REST API and Remote MCP.'
website: 'https://uno.place'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Freemium'
featured: false
alternatives:
  - daytona
  - e2b-ai
  - modal-ai
date: '2026-12-26'
tags: [developer_tools, infrastructure, deployment, devops, cloud, api, ai_agents]
---

Uno is a managed cloud platform running persistent Linux computers and ephemeral AI-agent sandboxes inside hardware-isolated Firecracker microVMs. Teams and coding agents interact with Uno through a REST API or a Streamable HTTP Remote MCP server (`https://console.uno4.dev/api/v1/mcp`, OAuth 2.1).

Keyless Instant Sandboxes (`POST https://console.uno.place/api/v1/sandboxes`) boot air-gapped by default (`egress_policy: "deny"`, 1 vCPU / 512 MB RAM / 4 GB disk, 30-minute TTL) with no account or credit card required. Persistent computers sleep when idle while preserving memory and running programs, and wake on incoming requests (note: long polling does not wake a sleeping VM).

Uno also includes free static site hosting with forms and passwords, Spark serverless functions (JavaScript or Python), and Uno Drive S3-compatible storage.

Pricing uses a monthly Cloud Hours Pool: Free ($0: 50 cloud hours/month for Instant VMs, static sites, 10 GB storage, 3 Sparks — no credit card required), Small 750h/$5, Plus 3,000h/$20, Pro 12,000h/$70, and Max 36,000h/$200 (+ VAT; Americas $10/$30/$90/$200 + VAT on a server in the Netherlands with a clean US exit IP), with over-pool usage at $0.012/hr. Full details are published at [uno.place/pricing](https://uno.place/pricing). In the December 18, 2026 ComputeSDK Dax benchmark, Uno ranked #11/51 providers with a 49.96s median runtime and an estimated $0.0011/workload.
