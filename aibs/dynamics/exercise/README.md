# AIBS Dynamics 365 lane: hands-on exercises

These exercises belong to the **Dynamics 365 lane** and follow Success by Design across implementation planning, configuration, testing, and go-live readiness.

For custom apps, automations, agents, portals, or analytics, use the separate [Power Platform lane](../../power-platform/index.html). It follows HVE through ten evidence-led feature and schema decision scenarios.

## Dynamics 365 exercises

Choose an exercise below. For ERP, read the setup page before the workshop page.

For MCP-building, start with **Build your MCP in two steps** on the [Dynamics MCP overview](../mcp/index.html): the Schema MCP foundation and the Delivery MCP masterclass (including Power Automate, Copilot Studio, and agent-flow configuration). The separate **Delivery Use Cases** section adds company/project rules, Outlook agentic data capture, and Playwright tests for the coffee-roaster choice field.

| When | File | What it covers |
|---|---|---|
| **Day before** | [erp-setup-overview.md](erp-setup-overview.md) | Six prereq checks. Allow 20 minutes on your own machine. |
| **In the workshop** | [erp-readme.md](erp-readme.md) | The ERP exercise: turn nine D365 implementation workshops into a configuration runbook, then execute it. |
| **RFP track - day before** | [rfp-setup-overview.md](rfp-setup-overview.md) | Prereq checks for the RFP exercise: install Scout, the `rfp-processing` skill, and Microsoft Learn grounding. Allow 15 minutes. |
| **RFP track - in the workshop** | [rfp-exercise.md](rfp-exercise.md) | Turn a raw multi-file RFP into a structured, traceable, export-ready response, entirely in Microsoft Scout Co-create with the RFP processing skill. |
| **Contact Centre track** | [contact-center-business-skills.md](contact-center-business-skills.md) | Step-by-step guide, prompts, and reusable Business Skill templates for Copilot Studio with Dynamics 365 Contact Centre scenarios. |
| **CE tool building** | [Create Dataverse Schema MCP](Create%20Dataverse%20Schema%20MCP.md) | Build a custom MCP for Dataverse schema and form authoring. |
| **CE tool building - masterclass** | [Dynamics CE Delivery MCP](dynamics-ce-delivery-mcp-masterclass.md) | Extend the Schema MCP into a delivery toolbelt for Dynamics CE, Power Automate, Copilot Studio, and agent-flow configuration. Includes the merged agent-authoring walkthrough, a core coffee-roaster app, and advanced modules with separate prerequisites and verification. |
| **CE delivery standards** | [Define Company and Project Specific Rules](define-company-and-project-specific-rules.md) | Add a reusable rules skill, dedicated unmanaged solution, publisher-prefix policy, and server-side validation. Start after the Schema MCP foundation; the masterclass is optional. |
| **CE agentic app building** | [Outlook to Dynamics 365: Agentic Data Capture](outlook-d365-data-capture-exercise.md) | Build a coffee-roaster Outlook app using a read-only Copilot Studio agent, mailbox context, and guarded CRM saves. Includes setup, delivery MCP prompts, optional cases/Graph, and the data foundation for later agentic analysis. |
| **CE browser testing** | [Test the Coffee Roaster Drop-down with Playwright](coffee-roaster-playwright-testing.md) | Create test cases and Playwright tests for Coffee Purchasing Profile choices, form placement, save/reopen persistence, independent MCP read-back, and safe restoration. |

## Track

The ERP exercise is the most complete hands-on path in the Dynamics 365 lane.

You work in **VS Code with GitHub Copilot Chat in agent mode**, using the D365 ERP MCP server and the MS Learn MCP server. You need a live Dynamics 365 Tier 2 or UDE environment for Phase 2.

## Reference material

- [`client/`](client/) - the two source documents (decision log, workshop transcripts) you will attach to Copilot
- [`implementation-ip/`](implementation-ip/) - the Copilot instructions file and the WHS skill that go into your workspace before you start

## Help

Stuck on prereqs? Open [erp-setup-overview.md](erp-setup-overview.md) and work through the six checks, or ask your facilitator.

Stuck in the exercise? Ask Copilot first. Paste the error, ask "what does this mean and how do I fix it". Using Copilot to unstick itself is the muscle you are training.
