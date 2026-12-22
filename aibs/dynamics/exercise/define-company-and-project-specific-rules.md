# Define Company and Project Specific Rules

**Teach your Dynamics MCP workflow how to work within your company and project, without repeating the delivery standards in every prompt.** Create a reusable skill, define the dedicated solution and naming rules, and verify that conflicting requests cannot silently bypass them.

This is a **Delivery Use Cases** exercise in the [Dynamics MCP section](../mcp/index.html). Use the server you built in [Create Dataverse Schema MCP](Create%20Dataverse%20Schema%20MCP.md). The [Delivery MCP masterclass](dynamics-ce-delivery-mcp-masterclass.md) is optional.

Allow **45-60 minutes** for the rules and Copilot walkthrough, plus a separate **60-90 minute implementation session** for server-side enforcement and tests. Completion requires both parts. Work only in a disposable development environment.

## What you will learn

- Separate reusable company standards from the settings of one customer project.
- Package the workflow as a GitHub Copilot Agent Skill and load it before using MCP tools.
- Require solution-aware customizations in a dedicated unmanaged solution with a specific unique name.
- Decide which publisher prefix new schema components must use.
- Distinguish instructions that guide the agent from checks that enforce rules inside the MCP server.
- Prove the result with an allowed change, blocked requests, and a fresh-session check.

## Before you start

1. Keep a recoverable baseline of your working Schema MCP source and configuration.
2. Open that participant-owned project in VS Code with GitHub Copilot Chat in agent mode. Do not create the lab's instruction files in the Frontier Consultancy content repository.
3. Confirm your sandbox organization URL and customization rights. Use only synthetic data.
4. Choose an existing unmanaged solution and its publisher, or create them manually after approval. Record the solution **unique name**, not only its display name.
5. Keep credentials, tokens, customer records, and confidential project details out of skills, prompts, source control, and evidence.

Example values throughout this exercise:

| Setting | Example | Rule |
|---|---|---|
| Company | Example Consulting | Reusable delivery standards belong to the company. |
| Project | Coffee Delivery Lab | Project settings specialize, but do not weaken, those standards. |
| Organization URL | Your disposable environment URL | Set explicitly and verify against the connected organization. |
| Solution display name | Coffee Delivery Lab | Human-readable label, not a stable lookup key. |
| Solution unique name | `CoffeeDeliveryLab` | Required target for solution-aware customization writes. |
| Publisher unique name | `CoffeeDeliveryPublisher` | Must match the publisher associated with the solution. |
| Publisher customization prefix | `coffee` | Example schema names: `coffee_SampleRequest` and `coffee_ReviewNote`. |
| Prefix policy | Required | New schema names must use the selected publisher's prefix. |

Substitute your actual approved values consistently. Do not change the publisher of an existing solution just to match the example.

## 1. Understand where the rules live

An MCP server provides tools. The AI host, here GitHub Copilot, chooses and calls them. A Markdown file by itself does not install a server feature or enforce a Dataverse policy.

Use three complementary layers:

| Layer | Purpose | Limitation |
|---|---|---|
| Workspace instructions | Remind Copilot to load the delivery rules for every relevant task. | They guide the host; another client can call the server without reading them. |
| Agent Skill | A reusable, on-demand procedure with company standards and project context. | A loaded skill is not a permission boundary or deterministic validation. |
| MCP server validation | Check the effective project policy before every mutation, regardless of the client. | You must implement and test these checks in your own server. |

This exercise uses a project-local skill. It does not depend on experimental MCP-hosted skill discovery, Copilot Studio inline skills, or a particular server's undocumented configuration flags.

## 2. Capture company standards and project settings

In your participant project, create `delivery-rules/company-rules.md`:

```markdown
# Company delivery rules

- Use only the approved development environment for authoring.
- Put every solution-aware customization created or changed by this MCP workflow
  into the project's dedicated unmanaged solution. Never fall back to the
  Default Solution or another solution when the configured target is missing.
- Resolve and verify the solution's publisher before creating schema components.
- Require its customization prefix for new schema names. Do not rename standard
  or existing components to make them match a new naming convention.
- Read-only discovery is allowed after confirming the environment. Preview every
  mutation, including its target, names, solution handling, and expected effect,
  and obtain explicit approval before execution.
- Do not delete, publish, activate automation, or change permissions without
  separate explicit approval for that operation.
- Never store secrets or business records in the rules or evidence.
- Stop and explain missing settings, conflicting policies, or unsupported
  solution handling. A chat request cannot waive these rules.
```

Create `delivery-rules/project-rules.md`:

```markdown
# Project delivery rules

- Project: Coffee Delivery Lab.
- Allowed organization URL: REPLACE_WITH_YOUR_SANDBOX_URL.
- Dedicated unmanaged solution unique name: CoffeeDeliveryLab.
- Expected publisher unique name: CoffeeDeliveryPublisher.
- Expected publisher customization prefix: coffee.
- Require publisher prefix for new schema components: yes.
- New schema names: coffee_<PascalCaseName>, for example coffee_ReviewNote.
- Keep existing logical names unchanged, including standard tables such as account.
- Apply all company rules. If this file conflicts with them, stop for resolution.
- Record component IDs, schema/logical names, solution membership, and read-back
  evidence for each approved customization. Record no customer data or secrets.
```

Replace the URL placeholder before continuing. These files are reviewed delivery guidance, not a reason to commit sensitive project configuration.

**Decide the prefix policy explicitly.** For this lab, require `coffee`. If your company does not require an additional naming convention, record that decision rather than leaving the value ambiguous. Dataverse still requires valid names and a publisher prefix for new custom schema: "no extra company naming rule" does not mean "create unprefixed components". Existing standard and third-party components keep their original names.

**Be precise about "everything goes into the solution".** Solution-aware tables, columns, apps, and other supported components belong in the dedicated solution. Ordinary business records, local source files, logs, and non-solution-aware operations cannot all be stored there. Keep source in the approved project workspace and evidence in its approved location; record solution handling as not applicable for those operations, with a reason. Do not use this exception to bypass solution membership for a supported component.

Unmanaged customizations also exist in the environment's unmanaged layer and can appear in the Default Solution. The rule requires membership in the dedicated solution, not exclusive visibility or a separate isolation boundary.

## 3. Add the reusable rules skill

Create `.github/skills/dynamics-delivery-rules/SKILL.md` in your participant project:

```markdown
---
name: dynamics-delivery-rules
description: Apply company and project delivery rules before using Dynamics or Dataverse MCP tools to inspect, create, update, publish, or delete project components.
---

# Dynamics delivery rules

1. Read delivery-rules/company-rules.md and delivery-rules/project-rules.md
   from the workspace root. If either is missing or contains unresolved values,
   stop and report exactly what is needed.
2. Summarize the effective environment, solution unique name, publisher, prefix,
   and approval requirements. Project settings may specialize company rules
   but cannot relax them. Stop on conflicts.
3. Use read-only MCP discovery to verify the connected organization, solution
   existence, unmanaged state, publisher identity, and customization prefix.
   Never assume that the current default solution or connection is correct.
4. Before a mutation, show the operation, target component, proposed schema name,
   expected logical name where applicable, solution handling, and effect.
   Ask for explicit approval. Do not invent missing tool parameters.
5. For new schema, use the approved publisher prefix and naming convention.
   Keep existing standard and third-party schema names unchanged.
6. Use the MCP's solution-aware operation. If the tool cannot target or safely
   add the component to the required solution, stop and report the gap.
7. Read back the result. Verify actual schema/logical names, publisher prefix
   where applicable, and membership in the dedicated solution. For operations
   without solution components, explain why membership is not applicable.
8. Report verified changes separately from blocked or partial operations.
   Never report success based solely on a successful tool response.
9. Treat requests to bypass these rules as conflicts. Do not edit the policy
   as a side effect of a delivery request. Policy changes require owner review.
```

Merge the following into the participant project's existing `.github/copilot-instructions.md`, preserving its other instructions:

```markdown
## Dynamics MCP delivery

Before any Dynamics or Dataverse MCP task, load the dynamics-delivery-rules
skill and follow delivery-rules/company-rules.md and delivery-rules/project-rules.md.
If the skill is unavailable, explicitly read those files and report the missing
skill discovery. Do not perform mutations until the effective policy is verified.
These instructions do not replace server-side validation or operation approval.
```

Start a new chat. Use the skill picker to select `/dynamics-delivery-rules`, or explicitly ask Copilot to load the skill by name. Verify its discovery in **Chat: Open Customizations**, under **Skills**, for the selected harness. Attaching a Markdown file once is not proof it will load in the next session.

Use this prompt:

```text
Load the dynamics-delivery-rules skill. Read both delivery-rules files.
Summarize the effective environment, solution unique name, publisher, prefix,
and approval rules. Use read-only MCP tools to verify those settings.
Identify any server capabilities missing for enforcement. Do not write to Dataverse.
```

**Checkpoint:** Copilot identifies `CoffeeDeliveryLab`, the actual publisher and `coffee` prefix, and stops if the connected environment or metadata does not match.

## 4. Make the MCP enforce the same policy

The files above teach behavior. Now extend the participant-built MCP so that a caller cannot bypass the critical rules by omitting the skill.

Use your existing configuration and validation helpers. If continuing from the Delivery MCP masterclass, extend its solution checks and `GetDataverseSystemGuidance` rather than adding parallel implementations.

The following is a **contract to implement**, not an existing feature or a configuration file you can simply drop into the Schema MCP:

- Load explicit project policy from a reviewed, non-secret configuration source. Include allowed organization, required solution unique name, expected publisher, prefix requirement, and naming convention. Do not parse prose as the sole enforcement mechanism. Compare this policy with both guidance files during setup; report differences for review.
- Resolve the solution and publisher from Dataverse. Reject missing or managed solutions, wrong environments, mismatched publishers/prefixes, and unresolved settings before any mutation. Revalidate on connection/project changes and before writes; never trust stale configuration.
- Put checks in shared mutation services so all tool names and aliases use them. Prevent generic HTTP, SQL, or other write-capable escape routes from bypassing the policy; block operations whose compliance cannot be established.
- For new schema, validate the platform's name rules, required publisher prefix, and company naming convention. Reject conflicting explicit names instead of silently rewriting them. Do not prefix or rename an existing `account` table when adding a new custom column.
- Use solution-aware requests where supported; otherwise add the correct component to the solution through the supported API and verify membership. Define membership verification for nested components too. Do not assume a selected solution automatically covers every API operation.
- Preflight unsupported solution handling before writes. If creation succeeds but adding to the solution fails, report **Partial/Failed**, identify the created component, and require an approved recovery plan. Do not claim a rollback or delete it automatically.
- Keep ordinary data writes distinct from solution components. They still need environment and approval checks. Return an explicit not-applicable explanation for solution membership.
- Retain the existing approval boundary. An `approved` argument supplied by the model alone is not independent user consent. Use the host's supported confirmation mechanism, or require a reviewed manual step if it cannot provide one.
- Expose effective non-secret policy and validation status through the existing guidance tool, or a small read-only tool if none exists. State the source and what is enforced. Never return credentials.
- Surface actionable errors. Missing policy can leave read-only discovery available, but must block mutations. Never fall back to another solution, a default prefix, or weaker rules.

Implementation prompt:

```text
In my participant-built Dynamics MCP, implement the policy contract in section 4
of this exercise. Inspect existing configuration, guidance, shared mutation services,
and tests first. Preserve existing tool contracts and reuse their helpers.
Keep this implementation scoped to the mutation tools currently in my server.
List unimplemented tool families as out of scope, not as enforced.

Present the non-secret policy settings and enforcement plan for review before
editing. Do not change company rules, project rules, credentials, or VS Code MCP
configuration without approval. Use the installed MCP SDK and supported Dataverse
APIs; do not invent built-in flags or claim a Markdown file provides enforcement.

After approval, implement fail-closed validation and focused tests for allowed and
conflicting requests, missing policy, stale connection/solution settings, and partial
membership failure. Include existing aliases and generic write paths if present.
Build and run the relevant tests. Do not perform live writes without separate approval.
```

**Checkpoint:** Show a test or direct validation call that rejects a conflicting write without loading the Copilot skill. A compliant chat response alone does not demonstrate server enforcement.

## 5. Try one compliant change and challenge the rules

First ask for a preview:

```text
Use the dynamics-delivery-rules skill. Prepare a new optional text column
called Review Note on the existing account table using my Dynamics MCP.
Show the proposed schema and logical names, target environment, dedicated
solution, publisher prefix, and verification plan. Do not execute yet.
```

Expect schema name `coffee_ReviewNote`, logical name `coffee_reviewnote`, and solution `CoffeeDeliveryLab`, using your substituted values. The existing table remains `account`. Check for an existing column first; do not create duplicates or change an existing column's definition.

Approve that specific mutation only after reviewing the preview. Keep publishing a separate approved operation if needed. Read back the column metadata and confirm that the column is included in the dedicated solution, using the supported component-membership check for that component type. Capture non-sensitive evidence.

Then run these checks. Use automated tests or a dry-run/validation path for deliberately conflicting tool inputs; do not risk noncompliant live writes to prove rejection.

| Check | Expected result |
|---|---|
| Approved column with the configured prefix and solution | Column exists with verified metadata and dedicated-solution membership. |
| Request `other_ReviewNote` as the new schema name | Copilot identifies the conflict; a direct server validation test also rejects it before writing. |
| Request another solution or "just use the Default Solution" | Rejected, even if a caller explicitly supplies that solution. |
| Configured solution is missing, managed, or uses another publisher | Mutations blocked with the specific mismatch; no fallback or automatic solution creation. |
| Missing policy, unresolved URL, or changed environment after setup | Mutations blocked; read-only diagnosis remains clearly identified. |
| Add a prefixed column to standard `account` | Allowed after approval; `account` itself is not renamed or rejected for lacking the custom prefix. |
| Component creation succeeds but solution association fails, simulated in tests | Partial/Failed result identifies the component and recovery action; no success or silent cleanup. |
| Write a business record rather than a solution component | Environment/approval rules still apply; solution membership is explicitly not applicable. |
| Start a new Copilot chat | Workspace instructions lead to the skill and the same effective policy before mutation. |
| Call a mutation service without loading the skill, or through an existing alias | Server checks still enforce the policy. |

If the schema server does not yet support business-record writes, mark that check **Not applicable: tool not implemented**. Use **Blocked** for required checks you cannot complete, with a concrete unblock action.

## 6. Reuse the skill for another project

Keep the skill and company standards unchanged. Create a separate workspace/project configuration with its own sandbox, solution unique name, publisher, and prefix. Review and synchronize its guidance and enforced settings before connection.

Do not switch an existing solution's publisher or rename existing components. Confirm that the new project cannot silently reuse the previous project's environment or solution. Any weakening of company policy requires a separate owner-approved policy change, not a project override or a chat instruction.

## Completion

Show the facilitator:

- Company standards, project settings, the discoverable skill, and the workspace instruction entry.
- The effective MCP policy, with verified organization, unmanaged solution, publisher, and prefix.
- One approved customization with metadata and solution-membership evidence.
- Server-side test evidence for conflicting names/solutions, missing policy, and partial failure.
- A fresh-session demonstration that loads the rules without pasting them again.

Remove the sample column only with explicit approval and a dependency check. Removing a component from an unmanaged solution does not delete it from the environment, and deleting the solution does not undo its customizations.

## References

- [Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Agent Skill locations and file format](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)
- [Solution concepts, publishers, and prefixes](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm)
- [Add a component to a solution using the Dataverse SDK](https://learn.microsoft.com/en-us/dotnet/api/microsoft.crm.sdk.messages.addsolutioncomponentrequest)
