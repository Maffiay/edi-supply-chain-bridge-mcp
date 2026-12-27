# EDI Supply-Chain Bridge MCP Server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/maffiay/edi-supply-chain-bridge-mcp)

Zero-latency (`<15ms`), stateless, zero-external-network **ANSI X12 (850, 855, 856, 810, 997)** & **UN/EDIFACT (ORDERS, DESADV, INVOIC)** parser, chargeback compliance auditor, reverse 856 ASN / 810 Invoice compiler, and 997 ACK generator hosted on Apify MCP Gateway.

## Hosted MCP Endpoint (Ready for Claude, Cursor, n8n AI Agent & VS Code)

```
https://mcp.apify.com/?actors=recallradar-hq/edi-supply-chain-bridge
```

## Available MCP Tools
1. `parse_and_audit_edi` — Parse X12 & EDIFACT into clean semantic JSON + run exact integer-cent chargeback auditing (ISA 106-byte length, SE01 segment counts, CTT01/CTT02, TDS01 invoice totals, GS1 Mod-10 SSCC-18) + optional auto 997 ACK.
2. `compile_json_to_edi` — Reverse-compile clean ERP JSON into 100% retailer-compliant ANSI X12 **856 ASN** (automatic HL tree + SSCC-18 + `carton_label_payloads` ready for Label & DocuForge ZPL/PDF printing) or **810 Commercial Invoice**.
3. `generate_997_ack` — Generate strictly valid X12 997 Functional Acknowledgments (AK1/AK2/AK3/AK5/AK9) with automatic sender/receiver swap.

## Apify Store & Documentation
- **Apify Store**: https://apify.com/recallradar-hq/edi-supply-chain-bridge
- **Pricing**: Pay-Per-Event (`$0.005` per EDI transaction / `$0.01` per MCP tool call; every Apify account includes `$5/mo` free credits).

## Free n8n Cloud Workflows

Import directly from [`n8n-templates/`](./n8n-templates/):
- [`02-edi-856-to-zpl-warehouse-pipeline.json`](./n8n-templates/02-edi-856-to-zpl-warehouse-pipeline.json) — Enterprise 31-node dual-meter pipeline: Webhook + SFTP ANSI X12 856 ingestion, segment/SSCC-18 chargeback audit + S3 quarantine gate, offline ZPL-to-4x6-PDF rendering via Label & DocuForge, parallel Google Drive + AWS S3 archival, Slack manifest & `Error Trigger`.
- [`dual-meter-edi-850-to-856-asn-and-gs1-zpl-carton-labels.json`](./n8n-templates/dual-meter-edi-850-to-856-asn-and-gs1-zpl-carton-labels.json)
- [`erp-invoices-to-x12-810-compiler-chargeback-guard.json`](./n8n-templates/erp-invoices-to-x12-810-compiler-chargeback-guard.json)
- [`retail-edi-850-810-chargeback-audit-auto-997.json`](./n8n-templates/retail-edi-850-810-chargeback-audit-auto-997.json)

## Free Live Browser Tools & Related MCP Servers by RecallRadar HQ

- **Free Browser Tools Hub (Zero Login, HTTPS)**: https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/
  - [OutboundArmor Email Gateway Checker](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/) · [Polymarket vs. Kalshi Arbitrage Calculator](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/polymarket-kalshi-arbitrage/) · [GEO/AEO & `llms.txt` Auditor](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/geo-aeo-llms-auditor/) · [2026–2027 LLM API & GPU Cost Calculator](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/llm-gpu-cost-calculator/) · [SupplyGuard Agentic Mesh](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/supplyguard-mesh/)
- **All Live Apify MCP Actors (`recallradar-hq`)**: [Apify Storefront](https://apify.com/recallradar-hq) · [RecallRadar FDA/CPSC](https://apify.com/recallradar-hq/recall-radar-us-gov-monitor) · [Label & DocuForge ZPL/PDF](https://apify.com/recallradar-hq/label-docuforge-zpl-pdf) · [OutboundArmor KYB](https://apify.com/recallradar-hq/outbound-armor-domain-kyb-probe)
