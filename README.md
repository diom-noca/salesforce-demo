# Salesforce: update an opportunity stage and download the record

The [Salesforce integration](https://noca.ai/integrations/salesforce/) connects Noca to Salesforce records and workflows. This demo is a public page with a fictional opportunity list. The same connection can be used from Claude or ChatGPT through the [Salesforce MCP server](https://noca.ai/mcp/salesforce/).

## What the demo does

The list has three fictional opportunities: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a stage. Changing a stage downloads an updated record. It does not sign in to a live Salesforce account.

Open the live page at https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea915c0ad7a220b542c6c0110de6e581fcad7cffc7f33.

## Flow

```mermaid
flowchart LR
  list[Sample opportunity list] --> stage[Change a stage]
  stage --> file[Download updated record]
```

## Quick start

1. Open the live demo: https://app.noca.ai/web/view/2e32b01bb6a1c2708c3f1644b38af87d66fc0c2301de6b82604ad73e2fdc59d42abb658b424ea915c0ad7a220b542c6c0110de6e581fcad7cffc7f33
2. Change one stage and download the record.
3. To rebuild it, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=salesforce-demo).

## The exact prompt

```text
Create a public page that shows a sample Salesforce opportunity list. Prefill three fictional opportunities: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a stage. Changing a stage downloads an updated record. Do not connect a live Salesforce account. No login.
```

## How it works

The prompt asks for the opportunity list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Salesforce API. A real Salesforce connection can replace the sample opportunities after the page works. The published view link above is the live demo.

## FAQ

### Where is the live demo?

Open the live page linked in this repo. It shows the fictional Salesforce opportunities and does not connect to a live account.

### Does this demo connect to a live Salesforce account?

No. It uses three fictional opportunities so the demo does not need a Salesforce sandbox. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a stage changes?

The page should download an updated opportunity record. A dialog with only Done is not enough for this demo.

### Can I run Salesforce actions from Claude or ChatGPT?

Yes, through the Noca MCP Server Salesforce tools, once a real connection exists. Do not paste a workspace URL or a Salesforce token into this repo.

### Why is there no Salesforce API script?

A local script would not show the Noca Salesforce integration. The published page is the demo. A live account can replace the sample opportunities later.

### How is this different from the monday.com demo?

The monday.com demo shows board items and statuses. This demo shows Salesforce opportunities and stages, using fictional data.

## Related Noca products

- [Salesforce Integration](https://noca.ai/integrations/salesforce/)
- [Salesforce MCP Server](https://noca.ai/mcp/salesforce/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- Solution: [Quote-to-cash automation](https://noca.ai/solutions/quote-to-cash/)
- Customer story: [Nayax](https://noca.ai/customers/nayax/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
