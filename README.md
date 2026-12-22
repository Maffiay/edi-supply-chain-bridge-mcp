# EDI Supply-Chain Bridge MCP Server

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
