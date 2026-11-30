# AIBS Frontier Consultancy - Dynamics CE Delivery MCP

**Take the server you built in [Create Dataverse Schema MCP](Create%20Dataverse%20Schema%20MCP.md) from schema authoring to an end-to-end Dynamics 365 delivery toolbelt. Build a working coffee-roaster app first. Then extend your own MCP through advanced modules covering the capabilities of the DevBridge MCP.**

This is a **build-the-tool masterclass**, not an installation guide for DevBridge. You extend your participant-built server, keep its existing tools working, and use each new capability in a disposable environment. DevBridge is the architectural reference, not a package dependency or source-code handout.

> **Use this file with GitHub Copilot:** attach it in the existing Schema MCP workspace. Start with the shared working agreement and Core Prompt 1. Complete one stage at a time. Do not ask Copilot to implement every module in one pass.
>
> **Sandbox only.** Several modules can delete data, change permissions, deploy executable code, activate automation, or contact external services. Review each proposed write. Agent and Customer Insights authoring include version-sensitive surfaces: passing static validation is not proof of supported API status or working runtime behavior.

## Route and time

Allow **2-3 hours for the core**, after completing the schema exercise. Advanced modules are separate sessions, not a promise to reproduce a development platform in one workshop. Budget **45-120 minutes per module**, longer for plugins, agent authoring, and Customer Insights. Provisioning, licensing, and connector consent are additional.

| Route | Outcome |
|---|---|
| Prerequisite | A working local Schema MCP, including the account Coffee Purchasing Profile field. |
| Core, stages 1-3 | A solution-aware MCP that creates a sample-request model, form, app, and verified synthetic records. |
| Advanced, modules A-L | Extend the same MCP across every capability family in the coverage map. |
| Completion | Demonstrate each implemented capability with evidence. Mark unavailable modules **Blocked**, not Passed. |

### What "all skills" means here

DevBridge exposes MCP tools, guidance, and on-demand tool families. These are different from VS Code `SKILL.md` files and Copilot Studio inline agent skills.

This masterclass covers **all capability families** in the reference toolbelt. It does not require identical tool names, identical internal architecture, every parameter variant, or DevBridge's installer, telemetry, and distribution infrastructure. It includes inline agent skills in module H.

## Before you start

1. Complete [Create Dataverse Schema MCP](Create%20Dataverse%20Schema%20MCP.md), including the account field and form verification. Keep a recoverable baseline of your source and configuration.
2. Use VS Code with GitHub Copilot Chat in agent mode. Retain your project's working .NET SDK and package versions. The original lab uses .NET 8; the current DevBridge reference runs on .NET 10. **Do not upgrade your host just to follow this exercise.**
3. Use a disposable Dynamics 365 CE / Dataverse environment. Confirm customization rights and record its organization URL and Power Platform environment ID separately.
4. Create an unmanaged solution, for example display name **Coffee Delivery Lab**, unique name `CoffeeDeliveryLab`, with an approved publisher prefix. Examples below use `coffee`; substitute the actual prefix.
5. Keep the existing OAuth provider. Never put secrets, access tokens, customer data, or connection credentials in prompts, source control, or evidence.
6. Keep your schema server and the Microsoft Dataverse MCP under distinct configuration names. For this lab, explicitly select your participant-built server when testing its new tools.

### Extra prerequisites by module

| Modules | Additional prerequisite |
|---|---|
| A | AI prompt entitlement/capacity for AI columns; an approved provider and data source for virtual tables. |
| C-D | A compatible plugin compiler and Dataverse SDK. The reference targets .NET Framework 4.7.1 plugins, separately from the MCP host. On Windows, install the matching targeting pack if your compiler requires it. |
| E | Power Automate licensing, permitted connectors, delegated service access, and consented test connections. A custom connector needs an approved test API. |
| F-G | Business process flow privileges; a dedicated test security role and a separate test user. |
| H | Copilot Studio entitlement and a compatible modern agent experience. SharePoint/OneDrive test content for knowledge, and an approved remote connector for runtime MCP tools. |
| I | Customer Insights - Journeys installed, authoring privileges, approved test audiences, and a delivery sink for any live test. Custom channels also need an approved provider. |
| J | A compatible SQL4CDS integration for SQL tools. Do not silently substitute a different query engine. |
| K-L | A compatible console compiler; browser automation dependencies and interactive sign-in. |

Missing prerequisites block the relevant branch, not the whole masterclass. Record the missing dependency and a concrete unblock action. Never disable tenant policy, authentication, or consent to make a demonstration work.

## The scenario

The coffee roaster already classifies its accounts using **Coffee Purchasing Profile**. Its sales team now needs **Coffee Sample Requests**: log a customer request, record quantity and preferences, and track preparation and dispatch.

Start with this small contract. These are proposed names, not permission to overwrite matching existing components.

| Component | Proposed contract |
|---|---|
| Existing account column | Discover the Coffee Purchasing Profile column created in the prerequisite. Reuse its logical name and five existing option values. |
| Sample Request table | `coffee_samplerequest`, user/team owned, primary name `coffee_name`. |
| Customer | `coffee_accountid`, required lookup to `account`. Review relationship cascade behavior before creation. |
| Request number | `coffee_requestnumber`, AutoNumber; add an alternate key in module A. |
| Quantity | `coffee_quantitykg`, decimal greater than zero, default example quantity 2 kg. Client guidance is not server-side enforcement; add that in module C. |
| Requested date and notes | `coffee_requestedon`, date; `coffee_notes`, multiline text. |
| Fulfilment stage | `coffee_fulfilmentstage`, local choice: Requested, Preparing, Dispatched. This is not a custom Dataverse state/status implementation. |
| Model-driven app | **Coffee Sample Desk (MCP Lab)**, initially with Accounts and Sample Requests. |
| Test data | Two synthetic accounts ending in `(MCP Lab)` and three sample requests. No real email addresses or recipients. |

Later modules add a quantity-validation plugin, a routing Custom API, a flow, a business process, and a Coffee Purchasing Adviser agent. Each extends this scenario rather than creating an unrelated demo.

## Shared working agreement

Paste this before the first implementation prompt. It applies to every module.

```text
Work only in my participant-built Schema MCP project and confirmed disposable environment.
Inspect the existing host, authenticated connection, tools, helpers, and tests first.
Preserve current tool names, signatures, OAuth behavior, and published schema behavior.
Reuse existing services; do not copy DevBridge source or install it as a shortcut.

For each stage:
1. Discover exact targets and capabilities read-only. Echo organization, project directory,
   solution unique name, publisher prefix, and component IDs before proposing writes.
2. Present ambiguous targets as selectable label + technical-ID options. Wait for my
   choice; also confirm a unique target before modifying it.
3. Present a bounded implementation and environment-change plan. Wait for approval.
4. Implement only this stage, build, and run focused tests, including a failure case.
5. After approval, use the new MCP tools in the sandbox. Read back the saved components
   and demonstrate the stated acceptance checks. Stop if the observed result disagrees.

Keep logs on stderr and stdout exclusively for MCP protocol traffic. Return structured
operation results with resource IDs, actual observed state, warnings, and actionable faults.
Use the SDK's tool-error mechanism for failures. Never turn failed queries into empty lists
or count an accepted write, static validation, or timeout as a successful runtime test.

Discover before create; reuse only confirmed lab-owned components with matching contracts.
Reject incompatible collisions. Do not blindly retry writes after an ambiguous response:
reconcile by recorded IDs and operation status first. Preserve IDs on updates.
Save original definitions before replacing forms, apps, workflows, or registrations.
Require explicit confirmation for deletion, permission changes, code deployment,
activation, publication, external calls, and irreversible replacement.

Keep an evidence ledger in my local lab workspace: stage, tool, environment, solution,
component IDs, expected and actual result, test/run IDs, original settings, cleanup action,
and Passed/Failed/Blocked/Not run. Redact tokens and sensitive data. Do not publish it.
```

### Minimum architecture

Keep the existing stdio host and connection provider. Add small services and tool classes by capability, following the original project conventions. Put payload validators beside the capabilities they validate. Reuse solution resolution, publishing, and metadata discovery across modules.

Resolve the configured solution to its ID, unmanaged status, and publisher before solution-bound writes. Verify component membership on read-back. Existing account customizations may belong to another lab solution: confirm that ownership before adding them to the new solution.

No selected solution must block customization, plugin/API registration, and flow/agent authoring. It must not be presented as a guarantee of read-only access: data HTTP/SQL writes, role changes, and tracing can operate without a solution. Enforce their own explicit write approval and privileges.

## Core walkthrough

### Stage 1 - Add connection context, discovery, and guidance

**Build:** configuration save/load, connection verification, solution resolution, metadata/relationship/choice discovery, and development guidance.

#### Core Prompt 1

```text
Extend the Schema MCP with a connection-context result and non-secret configuration
save/load for the current project. Reuse the working OAuth provider. Resolve the configured
unmanaged solution and publisher; distinguish connected-without-solution from Solution mode.
Return the verified organization identity, solution identity, and available capabilities.

Add development guidance and read-only discovery tools for tables, columns, relationships,
and choice value/label mappings. Use bounded results and paging where needed. Keep existing
schema and publishing tools working. Make a missing solution an explicit tool error for
solution-bound writes, without preventing metadata inspection.

Build and run focused tests for missing/managed solutions, an unknown table, and configuration
reload without saved credentials. Demonstrate read-only discovery of account and my existing
Coffee Purchasing Profile column. Do not create model components yet.
```

**Accept when:** connection reload identifies the same organization; discovery returns the actual account column and five choice values; a solution-bound write without a selected solution fails without creating anything. Existing schema tool tests still pass.

### Stage 2 - Extend the model and form

**Build:** table creation, missing column types including AutoNumber, lookup creation, and reusable form discovery/placement. Extend existing tools instead of duplicating them.

#### Core Prompt 2

```text
Implement the missing schema and form operations needed by the scenario contract in this
exercise. Keep my existing create_field, choice, form, and publish contracts compatible.
Validate publisher-prefixed names and compatible existing metadata before any create.
Discover exact form, tab, and section IDs; do not assume English labels.

After I approve the discovered targets and plan, create the Sample Request table and its
columns in the selected solution. Review lookup cascades; never cascade-delete accounts.
Create a dedicated lab main form showing customer, request number, quantity, requested date,
notes, and fulfilment stage. Publish only the required changes and read back the metadata,
relationship, solution membership, and saved FormXML. Do not modify the existing account
form or recreate its Coffee Purchasing Profile column.

Test invalid column input and an incompatible name collision before creating live components.
Report which positive-quantity check is still only guidance until the plugin module.
```

**Accept when:** the saved table contract matches the scenario, the account lookup targets `account`, all requested fields appear exactly once on the selected form, and the original account choice is unchanged.

### Stage 3 - Deliver and test the app

**Build:** app discovery, creation, and app-scoped navigation; bounded data creation/read-back using the participant MCP's approved HTTP tool.

#### Core Prompt 3

```text
Add tools to list/inspect model-driven apps and create an app with app-scoped navigation.
Validate referenced tables before changing an app. Work from the current unpublished sitemap;
preserve unrelated navigation. Re-adding an existing page must not duplicate it.
Add an HTTP tool with explicit method/target validation and write approval for non-read calls.
Keep requests bound to the confirmed Dataverse organization; never return authorization headers.

After approval, create Coffee Sample Desk (MCP Lab) with Accounts and Sample Requests.
Include the lab form and required components. Publish the scoped app changes.
Using my participant MCP, create exactly two synthetic accounts and three Sample Requests
linked to them. Record returned IDs before subsequent actions. Use the existing choice
mapping, not guessed numeric values. Reconcile existing test records before a repeated run.

Read the records back and provide the environment-specific app URL from discovered IDs.
Ask me to open the app and confirm form visibility and record navigation. Record that manual
result separately from metadata checks. Re-add the Sample Requests page and verify no duplicate.
```

**Accept when:** all three requests have the intended account links, the app opens with both pages and the lab form, a repeated page addition is a no-op, and the prerequisite account field remains visible. Do not mark the visual check Passed without observing it.

### Core checkpoint

The core ends here. You have built and exercised an extended MCP, not implemented every advanced capability.

Before moving on, rebuild and run the project's focused tests:

```powershell
dotnet build
if ($LASTEXITCODE -eq 0) { dotnet test }
```

Use the actual test-project path or runner arguments established for your project. Do not treat `dotnet test` finding no tests as a pass. At minimum, demonstrate a valid operation, invalid input, no selected solution, and a safe repeated operation for the core tools.

## Advanced modules

Run the shared working agreement for each module. All modules depend on the core; additional dependencies are stated explicitly. Each prompt means **implement the tools first, then use them after approval**, not bypass the participant MCP with portal clicks or unrelated host tools. Portals remain useful for consent, publication, and independent verification.

### A - Complete schema and metadata authoring

**Adds:** remaining scalar formats, choices, relationships, alternate keys, file/image, Power Fx, AI prompt columns, virtual tables, and confirmed schema deletion.

**Prompt**

```text
Extend my existing schema tools to cover text/multiline and rich text, numeric types,
money, date/time and date-only, boolean, email/URL/phone, AutoNumber, duration, time-zone
and language formats where supported. Add file/image columns, existing-global-choice binding,
choice value insert/update/delete, N:N relationships, alternate keys, formula columns,
AI prompt columns, virtual tables, and confirmed column/table deletion.
Use metadata to distinguish missing capability from invalid input.

On disposable lab components, demonstrate a global choice shared by two columns, an N:N
Sample Request-to-Tasting Note relationship, and the request-number alternate key reaching
Active status. Verify a duplicate key value is rejected rather than just checking key creation.
Add a file column and image column and verify their metadata; add a decimal formula for an
illustrative sample cost and verify its computed value. Formula support must reject unsupported
output types rather than silently changing them.

For an AI prompt column, first verify entitlement and a compatible prompt-column template;
create/publish the backing model and column, then verify generation on synthetic notes.
For a virtual table, first discover an approved provider/data source and verify a read from
the external test source. Block these branches if prerequisites are missing; do not fabricate
a provider or call metadata creation a successful generation/query test.
Preview and confirm deletion only of named disposable test columns/tables and dependencies.
```

**Evidence:** metadata and relationship IDs, Active key status plus a rejected duplicate, formula input/output, file/image metadata, AI generation and external-read results or explicit Blocked status. Preserve existing choice values used by the prerequisite.

### B - Forms, web resources, navigation, and command bars

**Adds:** form templates, tabs/sections/fields, subgrids, embedded web resources, event handlers, raw/delta FormXML edits, app pages/icons, and ribbon buttons.

**Prompt**

```text
Extend form discovery with a compact outline, template-based main/quick-create forms,
tab/section/field operations, a related Sample Requests subgrid, and embedded web-resource
controls. Support validated full FormXML replacement and targeted delta edits. Require each
delta target to match exactly once and validate the assembled XML before saving.

Create a lab JavaScript web resource that displays a non-blocking quantity hint. Register
its handler once on the lab form; list registrations and demonstrate removal/re-registration
without duplicates. Add an approved static HTML lab-help resource to a form and the app.
Add safe SVG table and per-app page icons. Explain that table icons affect every app.
List command-bar buttons and available icons, then create a lab button calling the hint
handler. Verify the button in the app before confirmed deletion.

Exercise add/remove operations on a disposable tab, field control, app page, group, and area.
Preserve unrelated form/navigation XML and distinguish removing a control from deleting a
column. An invalid or ambiguous FormXML delta must leave the saved document unchanged.
Do not claim support for editing the organization-wide sitemap: this module is app-scoped.
```

**Evidence:** before/after XML, unchanged XML after a rejected delta, one handler registration, working subgrid/help/button, and scoped navigation removal. Validate icons and layout in the actual app, not just stored metadata.

### C - Plugins, compilation, packaging, registration, and traces

**Adds:** plugin project compilation, assembly/package deployment, types, steps/images, export/import, download, tracing, and removal. Module K can supply the project-file tools; ordinary workspace editing is sufficient to start C.

**Prompt**

```text
Add plugin compilation, NuGet packaging, assembly/package registration, type registration,
step and pre/post image registration, enumeration, registration export/re-registration,
assembly download, and explicitly confirmed unregister operations.
Keep host and plugin target frameworks separate. Persist and reuse the signing key; never
replace a key for an existing assembly. Validate the built binary and complete registration
plan before deployment. Select exact assembly/type IDs; reject ambiguous names.

Build a SampleRequestQuantityValidator plugin rejecting quantity <= 0 on Create and Update.
Handle sparse Update targets by merging the configured pre-image. Register filtering
attributes to avoid unrelated updates and select the correct pipeline stage.
After deployment approval, test valid creation, zero/negative rejection, quantity update
rejection, and an unrelated field update. Test server-side, not only through form JavaScript.

Read and save the original tracing level, enable lab tracing temporarily, retrieve today's
trace logs for this type, and restore the original level. Export registrations, inspect the
manifest, and demonstrate additive import without duplicates. Explain that wipe/re-register
can remove omitted registrations and requires separate approval. Download the lab assembly
and compare its identity. Exercise package deployment separately with a compatible disposable
package; do not deploy the same handler twice. Remove only confirmed lab-owned registrations.
```

**Evidence:** compiler result, deployed assembly identity, step/image IDs, valid/invalid record outcomes, trace correlation, registration round-trip, and restored tracing setting. A compiled DLL is not a deployment or runtime pass.

### D - Custom APIs and typed business operations

**Depends on:** C.

**Prompt**

```text
Add Custom API guidance, project-based registration, request/response parameter tools,
invocation via the approved Dataverse HTTP tool, and confirmed unregistration.
Validate names, binding, plugin type, parameter types, and solution membership before writes.

Implement a pure illustrative RecommendCoffeeProfile API. Accept quantityKg as a decimal,
qualityPreference as a string, and sustainabilityPreferred as a boolean. Return one of the
five existing purchasing-profile labels and an explanation; document and approve the
deterministic routing rules first. Do not update account data or conflate quantity rules
with real commercial advice. Discover Dataverse's actual wire contract instead of guessing it.

Register and invoke the API with inputs for every routing branch and an invalid quantity.
Read back its request/response definitions and verify output types. Preserve API identity
when updating the handler. Confirm API removal only after dependent consumers are removed.
```

**Evidence:** actual wire names, API/type IDs, input/output examples, branch tests, and an actionable invalid-input fault.

### E - Power Automate, connections, and custom connectors

**Adds:** guidance, capability probing, flow lifecycle, nested validation, run diagnostics, connection/reference management, connector catalog/schema inspection, and custom connector authoring.

**Prompt**

```text
Implement Power Automate guidance and capability discovery separately for Dataverse,
Flow Service, Power Apps connector catalog, and environment administration access.
Add solution-scoped flow list/get/create/update/delete/activate/deactivate tools;
validate/run/test/run-action/diagnose tools; connector search and action-schema tools;
connection list/create and connection-reference list/create/bind tools.
Connection creation must expose required interactive consent and observed readiness,
not claim a connection is usable just because a resource was created.

Build a manually triggered lab flow that reads a selected synthetic Sample Request using
a discovered Dataverse connector operation and returns or composes an internal summary.
No email, Teams posts, or external recipients. Discover actual connector operation schemas.
Keep connector ID, connection-reference logical name, and flow-definition reference key
distinct. Bind an approved connection and validate before activation and execution.
Replace definitions atomically while preserving flow identity.

Validate dependencies and expressions inside nested scopes/conditions/loops, not only at
the root. Test a valid definition plus a dangling runAfter reference, a dependency cycle,
an invalid expression/action reference, and an unbound connection reference. Invalid
definitions must fail before creation/update and identify the payload path.
Verify expression-bearing object payloads keep their intended runtime values.

Add custom connector list/get/create/update/delete and OpenAPI import. Use an approved HTTPS
test API and validated operations/auth configuration. Keep secrets in the connection,
not the connector document. Exercise both operation-based creation and OpenAPI import on
separate disposable connectors. Read back an update and inspect operation schemas.
Execute one consented synthetic request; without an approved API mark runtime testing Blocked.
Remove dependent flows/connections/references before confirmed connector deletion as required.
```

**Evidence:** permission probe, actual reference binding, static validation issues with paths, successful terminal run and action output. Introduce a controlled failure only in a lab flow to demonstrate per-action diagnosis. No run history means **Not run**, not Healthy.

### F - Business process flows

**Prompt**

```text
Implement business process flow guidance, create/update, and state management.
Create a Sample Request BPF with Request, Prepare, and Dispatch stages using discovered
table and column IDs. Validate the definition before writing, preserve the BPF ID on update,
and activate only after approval. Verify the process is available in the lab app.
Advance a synthetic request through the stages and record actual process state.
Deactivate it after the test. Do not mistake a choice-column update for BPF progression.
```

**Evidence:** stages/steps read-back, app visibility, actual process instance progression, and confirmed deactivation.

### G - Least-privilege security

**Prompt**

```text
Implement current/specified-user role discovery, confirmed role assignment/removal, and
table-level privilege grant/revoke with explicit depth. Use a dedicated test role created
through approved administration, never modify a shared built-in role.
Snapshot its starting privileges and the test user's memberships.

Propose the least privileges needed for the Sample Request app, including relationship
Append/Append To requirements and access to required account records. After approval,
configure the role and assign it to the separate non-admin test user.
Verify allowed request creation and a deliberately forbidden operation while signed in
as that user. Check all inherited team/direct roles; an admin test does not prove isolation.
Restore the original memberships and privileges and read them back.
```

**Evidence:** privilege depths, allowed/denied test results under the intended identity, and restored settings. An authorization failure must not trigger automatic privilege escalation.

### H - Copilot Studio agents, inline skills, knowledge, and tools

**Depends on:** D for the optional API-backed service; E only for connector-backed branches, not basic Dataverse agent authoring.

Start with [Build a Copilot Studio authoring MCP](copilot-studio-authoring-mcp.md). Its compatibility gate, core tool contracts, payload validation, and manual publish/runtime checks apply here. Implement that lab rather than maintaining a second conflicting recipe.

**Prompt**

```text
Complete the linked Copilot Studio authoring lab in this same Schema MCP project.
Preserve its compatibility gate and reuse its services. Then extend capability coverage:
agent/model-series/component-type discovery; create/get/list and instruction updates;
model selection and conversation starters; inline-skill add/update; SharePoint/OneDrive
knowledge add/update; workflow, remote MCP, and connected-agent tools; validation and the
published invocation endpoint; confirmed component/agent/workflow deletion.

Create Coffee Purchasing Adviser (MCP Lab), with an inline purchasing-profile interview
skill. Read back partial updates and verify that IDs/schema names and unrelated settings
are preserved. Add only approved synthetic knowledge; test retrieval separately from
successful component creation or indexing status.

Implement Copilot workflow guidance, list/get, tile-based creation/update, raw-definition
creation/update for validated unsupported tile shapes, static validation, and deletion.
Keep executable actions, designer graph, and node mappings consistent. Attach the workflow
with its required agent association; updating it must preserve the workflow ID and binding.
Test a deterministic routing workflow directly and through the published agent.

Add a second lab agent as a specialist and test delegation. Add a remote MCP tool using a
supported connector and connection reference, then test an actual invocation after consent.
A local stdio server is not remotely reachable from Copilot Studio. Never expose the local
token endpoint or publish an unauthenticated bridge to bypass this requirement.

Use the tenant-verified modern template/settings/skill shapes. Do not invent model tokens.
Keep agent publishing manual in Copilot Studio, and perform delegated connection binding
through an approved flow. Validate before publishing, then use the returned published
endpoint with its required authentication. Static validation alone is not a conversation test.
Before deletion, detach dependencies; reject deleting a referenced workflow or mandatory settings.
```

**Evidence:** stable agent/component/workflow IDs; inline skill behavior; knowledge retrieval; workflow output; specialist delegation; remote MCP invocation; authenticated published conversation. Give unavailable branches their own Blocked status rather than counting a draft agent as the whole module.

### I - Customer Insights - Journeys and custom channels

**Depends on:** C-D for custom-channel prerequisites. This is an optional-environment module, not an optional coverage item.

**Prompt**

```text
Add an on-demand Customer Insights family with separate channel and journey guidance.
Verify CIJ installation and the current supported authoring profile before any write.
For custom channels implement read-only plan/validate and explicit apply through native
solution export/augmentation/import, retaining operation IDs for resumable import status.
Prepare the channel's provider contract and supporting components with existing lab tools;
do not fabricate provider endpoints or send messages as part of channel configuration.

Implement journey plan/createDraft/validate/status/publish/stop plus
planUpdate/updateDraft/createVersionDraft. Plan returns the organization identity, reviewed
definition, dependencies, and concurrency information. Require the reviewed identity and
row version for draft replacement. Preserve IDs and reject stale edits.

Author a synthetic coffee-sample follow-up journey. Across separate draft fixtures cover
contact/lead event entry, segment entry and recurring schedules, relative waits, nested
ordered first-match branches with AND/OR and fallback, percentage splits, and a winner-based
A/B experiment. Use existing active Ready-to-send native/custom-channel assets only.
Validate email, SMS, push, and custom-channel references only when corresponding assets
exist. Keep channel-specific and unsupported constructs explicit, not silently simplified.

Read back and inspect drafts in the designer. Update one draft, and show that a stale
version is rejected unchanged. Live journeys must get a new version draft rather than an
in-place edit. Retain the operation journal and reconcile ambiguous results before retrying.
Publication and any live send require separate approval plus synthetic eligible/negative
audiences, consent checks, and a delivery sink. Never alter consent to force delivery.
```

**Evidence:** channel import status, draft graph read-back, concurrency rejection, version lineage where available, and separate static/runtime results. Do not promise deterministic recipient quotas from percentage weights. Actual delivery, exclusions, continuation, and experiment winner attribution need observed runtime evidence; otherwise mark them Not run or Blocked.

### J - SQL and raw Dataverse HTTP

**Prompt**

```text
Extend the approved HTTP tool to needed GET/POST/PATCH/DELETE and batch operations, with
per-operation results and actionable faults. Add SQL4CDS SELECT/WITH and bounded explicit
INSERT/UPDATE/DELETE/MERGE support. Read-only classification must use the actual query
semantics; a WITH prefix alone is not proof of a read. Require approved targets and explicit
write confirmation independently of whether a solution is selected.

Query the three synthetic requests and their account names through SQL and HTTP, compare
the results, and exercise paging. Create/update/delete one disposable lab record through
each write path and verify affected records by ID. Test a failed query and a failing item
in a batch: neither may become an empty result or whole-batch success.
Bound and review write scope before execution; refuse unscoped destructive statements.
Keep the core records and unrelated rows unchanged.
```

**Evidence:** matching read results, paging continuity, affected IDs/counts, explicit partial batch failure, and confirmed removal of only temporary records.

### K - Project files, console apps, and packaging

**Prompt**

```text
Implement project-root-scoped file write/read/search/list-by-search, exact targeted edit,
and confirmed file/directory deletion. Allow bounded line reads and search results.
Canonicalize paths and reject traversal, absolute-path escape, symlink/junction escape,
and deletion of the project root. A non-unique exact edit must fail without modifying files.
Serialize writes to the same path; do not clobber concurrent edits.

Add console-app guidance and compilation plus NuGet packaging, reusing compiler services
from module C. Build a console that counts only the synthetic lab Sample Requests.
Discover the platform's supported target rather than forcing the MCP host framework onto it.
Use a reviewed authenticated connection approach. If implementing the reference's shared
local token server, bind loopback only, protect access, never log tokens, and keep it opt-in;
do not expose it through a network listener or disable authentication to simplify the lab.

Create, inspect, search, and edit the console source through my MCP file tools; compile and
run it against the sandbox with approval. Verify its count matches module J's query.
Inspect the package for accidental secrets before any distribution; do not publish it.
Preview cleanup of the exact generated files, then delete only those confirmed paths.
```

**Evidence:** rejected path escapes and ambiguous edit without file changes, successful compilation/execution, matching count, inspected package contents, and scoped cleanup. Local compilation does not prove Dataverse connectivity.

### L - Browser diagnostics, dynamic activation, and recovery

**Prompt**

```text
Implement browser activation and navigation, wait-for-interactive-auth, snapshot, click,
fill/type/key actions, scoped JavaScript evaluation, manual page debugging, console capture,
network diagnostics, and browser close. Restrict targets to approved lab origins and keep
sign-in human-driven. Redact authorization/cookie headers, token-bearing URLs, and sensitive
request/response data before returning or persisting traces.

Open the lab app, navigate to one recorded request, inspect its fields and exercise its
quantity hint. Capture console/network evidence for a controlled lab-only script failure,
repair it, and verify the failure is gone. Close the browser and release its resources.

As the toolset grows, add idempotent on-demand activation for Forms, App Modules, Power
Automate, Copilot Studio, Browser, and CIJ. Announce tool-list changes through the MCP SDK;
verify the client actually discovers a newly loaded tool. Copilot Studio activation must
not require Power Automate service access. Start a fresh session and verify hidden families
are reset. Do not add a separate organization-sitemap family that the reference does not expose.

Add documented stale-tool-list recovery. Prefer the editor's server restart; an explicit
restart tool is recovery-only, rejects new work during shutdown, and prevents restart loops.
Reconnect, reload non-secret configuration, reactivate, and retry only after reconciling any
previous write. Demonstrate a read-only retry, never automatically replay a deployment/delete.
```

**Evidence:** an observed UI check, redacted diagnostic output, fixed controlled failure, browser resource cleanup, one-time activation with no duplicates, client tool discovery, and successful read-only recovery after restart.

## Capability coverage map

Use this as the masterclass checklist, not a claim that one successful core run covers every row. Tool names in DevBridge can change or consolidate; the acceptance behavior is the contract for your custom implementation.

| Reference capability family | Stage | Required demonstration |
|---|---|---|
| Connection/configuration and solution/no-solution context | Core 1 | Verify, save/load, reject solution-bound writes without a solution. |
| Development guidance | Core 1, D, F, H, I, K | Guidance explains scope, dependencies, and authoring sequence. |
| Entity/field management and publishing | Core 2, A | Create/read back supported metadata; scoped publish and confirmed disposal. |
| Metadata, relationships, and option sets | Core 1-2, A | Discover actual identifiers; reusable choices and N:N relationship. |
| File/image, alternate keys, formula, AI prompt, virtual tables | A | Each branch has its own evidence or explicit blocker. |
| Forms and full/delta FormXML | Core 2, B | Visible form plus an invalid edit rejected without saving. |
| Web resources and event registrations | B | Embedded content and one working handler, with safe removal. |
| App modules, app sitemap pages, and icons | Core 3, B | App navigation, duplicate prevention, scoped removal, visible icons. |
| Ribbon/command bar | B | Discover, create, invoke, and remove a lab button. |
| Compilation and NuGet packaging | C, K | Inspectable build/package and separate runtime checks. |
| Plugin assembly/package/type management | C | Deploy, inspect, download, export/import, and scoped removal. |
| Plugin steps and images | C | Server-side Create/Update validation including sparse updates. |
| Custom APIs and request/response properties | D | Typed API contract and positive/negative invocation. |
| Trace settings and plugin logs | C | Filtered diagnostics and restoration of the original setting. |
| Power Automate flow authoring, validation, execution, diagnostics | E | Invalid nested definition rejection and observed run/action results. |
| Connections, references, connector catalog, action schemas | E | Real schema discovery and consented binding, not guessed IDs. |
| Custom connectors and OpenAPI import | E | Both authoring routes, update/read-back, runtime test, scoped removal. |
| Business process flows | F | Definition lifecycle and observed process progression. |
| User roles and table privileges | G | Actual non-admin allowed/denied checks and restored access. |
| Copilot Studio agents, inline skills, knowledge, and tool types | H | Stable identity plus runtime evidence for each implemented branch. |
| Copilot workflow authoring, validation, endpoint discovery | H | Consistent designer/runtime model and published invocation. |
| Customer Insights custom channels and journey lifecycle | I | Reviewed plans, operation recovery, draft concurrency, gated runtime checks. |
| SQL4CDS and raw HTTP/batch | Core 3, J | Matching reads and scoped writes with explicit failure reporting. |
| Project file read/write/edit/search/delete and console apps | K | Root boundary checks plus a compiled app's verified count. |
| Page inspection, browser automation, console/network diagnostics | L | Real UI evidence, redacted traces, and closed browser resources. |
| On-demand activation and stale-tool recovery | L | Client refresh, session reset, reload/reactivation, safe retry. |

## Final acceptance and cleanup

For every selected module, show the implementation build, focused test results, and the evidence above. **Full masterclass completion requires every coverage-map row to pass.** A useful partial workshop can finish the core with advanced rows explicitly Blocked or Not run.

Before leaving the sandbox:

1. Export the lab definitions and record component dependencies. Exclude credentials and secure configuration values.
2. Disable lab flows/BPFs, stop eligible running lab journeys, and remove agent tool dependencies before deleting their workflows or services.
3. Restore original trace levels, role assignments, and privileges. Read back the restored settings.
4. Preview removal by exact IDs: agent components/agents, workflows, plugin steps/images/types/assemblies/packages, APIs, command buttons, app pages, forms/resources, records, then schema components in dependency order. Use only confirmed lab-owned targets.
5. Keep the prerequisite account choice and existing data unless the participant explicitly approves removing them. Removing a solution is not a promise to remove all its components.
6. Confirm deletion and disabled state by querying again. Close browsers and any local token helper; delete only named generated files.

### If something goes wrong

1. Ask Copilot to interpret the actual tool fault and identify the failed boundary: local build, authentication, solution, authorization, payload validation, service call, or runtime.
2. Reconcile actual component/operation state before retrying. An unknown-tool response is a discovery issue only when that tool should actually exist in your build and activated family.
3. For incompatible agent/CIJ payloads, stop the branch and record the tenant/version mismatch. Use a supported portal/CLI route if appropriate, but do not claim that manual route validates the unimplemented MCP tool.
4. Ask the facilitator with the redacted fault, resource IDs, and reproduction steps. Never paste tokens or private customer definitions.

## Take this home

You started with a field-and-form MCP. You now have a route to a delivery toolbelt that can build the model, app, logic, automation, and agents, then verify and troubleshoot what it created.

The reusable pattern is not "give an assistant every permission." It is **discover, plan, approve, implement, verify, and preserve evidence**, one capability at a time.
