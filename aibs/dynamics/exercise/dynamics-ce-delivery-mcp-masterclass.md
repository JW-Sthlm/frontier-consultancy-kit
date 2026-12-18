# AIBS Frontier Consultancy - Dynamics CE Delivery MCP

**Take the server you built in [Create Dataverse Schema MCP](Create%20Dataverse%20Schema%20MCP.md) from schema authoring to a delivery toolbelt for Dynamics CE, Power Platform, and Copilot Studio. Configure models, apps, plugins, Custom APIs, Power Automate cloud flows, agents, and agent flows, with security and diagnostics in the same MCP.**

This is a **build-the-tool masterclass**. You extend your participant-built server, keep its existing tools working, and use each new capability in a disposable environment. All setup, authentication, compilation, guidance, and tool implementations belong to your project. No separate development MCP product, private repository, installer, or package feed is required.

The Copilot Studio authoring exercise is now integrated into module H, including its step-by-step agent, inline-skill, and agent-flow walkthrough. Module E covers Power Automate cloud flows, connectors, and connection configuration. Agent flows here are the Copilot-triggered workflows attached as agent tools, not business process flows.

> **Use this file with GitHub Copilot:** attach it in the existing Schema MCP workspace. Start with the shared working agreement and Core Prompt 1. Complete one stage at a time. Do not ask Copilot to implement every module in one pass.
>
> **Sandbox only.** Several modules can delete data, change permissions, deploy executable code, activate automation, or contact external services. Review each proposed write. Agent and Customer Insights authoring include version-sensitive surfaces: passing static validation is not proof of supported API status or working runtime behavior.

## Route and time

Allow **2-3 hours for the core**, after completing the schema exercise. Use **45-120 minute sessions** to work through advanced modules, not as estimates for finishing each entire tool family. Implementing and verifying the complete catalogue is a multi-session development project. Provisioning, licensing, and connector consent are additional.

| Route | Outcome |
|---|---|
| Prerequisite | A working local Schema MCP, including the account Coffee Purchasing Profile field. |
| Core, stages 1-3 | A solution-aware MCP that creates a sample-request model, form, app, and verified synthetic records. |
| Focused agent-authoring route | After the shared setup and working agreement, complete module H's agent and agent-flow walkthrough. The other advanced modules are not prerequisites except where explicitly stated. |
| Advanced, modules A-L | Implement every tool in the catalogue and its documented operations in the same MCP. |
| Completion | Demonstrate each tool with evidence. Mark unavailable operations **Blocked**, not Passed. |

For the focused route, allow **90-120 minutes** for agent authoring and **45-60 minutes** for the small agent flow after setup. These estimates do not cover the rest of module H or the complete catalogue. The full route starts with the coffee-roaster app core before the advanced modules.

### What "all skills" means here

You will build MCP tools, guidance, and on-demand tool families. These are different from VS Code `SKILL.md` files and Copilot Studio inline agent skills.

The catalogue defines the required tool surface, not just example family names. Implement the listed reads, writes, lifecycle operations, setup options, and diagnostics. Keep your own architecture and packaging; telemetry and a graphical installer are not needed. Inline agent skills are included in module H.

## Before you start

1. Complete [Create Dataverse Schema MCP](Create%20Dataverse%20Schema%20MCP.md), including the account field and form verification. Keep a recoverable baseline of your source and configuration.
2. Use VS Code with GitHub Copilot Chat in agent mode. Retain your project's working .NET SDK and package versions. The original lab uses .NET 8. **Do not upgrade the host without a demonstrated dependency requirement and a separate reviewed migration.**
3. Use a disposable Dynamics 365 CE / Dataverse environment. Confirm customization rights and record its organization URL and Power Platform environment ID separately.
4. Create an unmanaged solution, for example display name **Coffee Delivery Lab**, unique name `CoffeeDeliveryLab`, with an approved publisher prefix. Examples below use `coffee`; substitute the actual prefix.
5. Keep the existing OAuth provider. Never put secrets, access tokens, customer data, or connection credentials in prompts, source control, or evidence.
6. Keep your schema server and the Microsoft Dataverse MCP under distinct configuration names. For this lab, explicitly select your participant-built server when testing its new tools.

### Extra prerequisites by module

| Modules | Additional prerequisite |
|---|---|
| A | AI prompt entitlement/capacity for AI columns; an approved provider and data source for virtual tables. |
| C-D | A compatible plugin compiler and Dataverse SDK. Target .NET Framework 4.7.1 for the plugin build profile, separately from the MCP host. On Windows, install the matching targeting pack if your compiler requires it. |
| E | Power Automate licensing, permitted connectors, delegated service access, and consented test connections. A custom connector needs an approved test API. |
| F-G | Business process flow privileges; a dedicated test security role and a separate test user. |
| H | Copilot Studio entitlement and a compatible modern agent experience. SharePoint/OneDrive test content for knowledge, and an approved remote connector for runtime MCP tools. |
| I | Customer Insights - Journeys installed, authoring privileges, approved test audiences, and a delivery sink for any live test. Custom channels also need an approved provider. |
| J | A compatible SQL4CDS integration for SQL tools. Do not silently substitute a different query engine. |
| K-L | A compatible console compiler; browser automation dependencies and interactive sign-in. |

Missing prerequisites block the relevant branch, not the whole masterclass. Record the missing dependency and a concrete unblock action. Never disable tenant policy, authentication, or consent to make a demonstration work.

## Set up your own delivery server

These are **contracts to implement in your server**, not flags that already exist in the prerequisite project. Implement Setup Prompt before using the expanded configuration.

### Dependencies and build boundaries

Keep the existing `ModelContextProtocol`, `Microsoft.PowerPlatform.Dataverse.Client`, and `Microsoft.Extensions.Hosting` dependencies. Add dependencies only when implementing the corresponding module, select versions compatible with your host, pin them, and verify their licenses and restore/build results.

| Capability | Library or mechanism | Implementation requirement |
|---|---|---|
| Delegated authentication | `Microsoft.Identity.Client`; broker support only if needed on the target platform | Use one authenticated session, acquire tokens for each approved resource separately, and keep the existing Dataverse OAuth route working. |
| Plugins | `Microsoft.CrmSdk.CoreAssemblies` in plugin projects | Target the plugin runtime separately; preserve the assembly signing key and validate registration identity. |
| In-process compilation | `Microsoft.CodeAnalysis.CSharp` | Resolve references and compile/sign the actual plugin source. Do not report success before inspecting compiler diagnostics and output. |
| Build-tool compilation | Installed MSBuild/.NET SDK | Invoke the selected tool with bounded execution and captured diagnostics; respect the project's configured restore sources. |
| Package resolution and packing | `NuGet.Protocol`, `NuGet.Frameworks`, or SDK restore/pack | Resolve compatible packages, inspect output, and distinguish a plugin package from a generic NuGet archive. |
| SQL | `MarkMpn.Sql4Cds.Engine` | Execute against the shared Dataverse client, surface engine faults, and confirm affected rows for writes. |
| YAML definitions | `YamlDotNet` | Parse typed BPF/app/agent/workflow inputs; validate before serialization or writes. |
| Browser diagnostics | `PuppeteerSharp` or an equivalent maintained browser library | Provision its compatible browser through an approved route; preserve interactive authentication and redact diagnostics. |
| Service APIs | `HttpClient` plus typed JSON models | Use resource-specific tokens and API contracts. A Dataverse token is not automatically valid for Flow Service or Power Apps. |

Build the MCP host first. Compile plugins and console applications through separate profiles. For Windows plugin/console compatibility, support .NET Framework 4.7.1 where required. For a modern cross-platform console profile, use a locally installed supported .NET SDK. Cross-compilation against reference assemblies does not mean a .NET Framework executable runs natively on macOS.

### Setup Prompt - Configuration, authentication, and launch

```text
Extend my existing Schema MCP with the setup contract in this exercise before adding
the advanced tool families. Preserve the current DATAVERSE_ORG_URL OAuth path and tool names.
Implement validated command-line options for projects root, output directory, compiler,
project layout, optional package feed, and an opt-in local token endpoint.

Implement InitializeConfigurationAndVerifyConnection and LoadExistingConfiguration.
Select a project within the configured root and an existing unmanaged solution, or explicitly
choose no solution. Persist only non-secret project/organization/solution settings.
Verify organization identity on reload, resolve solution/publisher again, and reject drift
before writes. Never infer read-only permissions merely from no selected solution.

Interactive sign-in is the default. For explicitly selected client-credential mode,
require the complete tenant/client/secret configuration and an authorized Dataverse
application user. Fail on partial credentials rather than silently changing auth modes.
Do not create app registrations, grant permissions, or write secrets without my approval.
For delegated Flow Service, Power Apps, and administration calls, acquire the appropriate
resource token through the approved session. Report unsupported headless operations as
Blocked; do not reuse a Dataverse token against another service or disable consent.

Implement startup validation and structured capability status. A failure in the optional
token listener must be reported explicitly while unrelated MCP tools remain available.
Log only to stderr. Build and test configuration parsing, invalid paths/ports/compiler,
partial credentials, solution mismatch, reload, and MCP initialization over stdio.
Stop before changing my VS Code configuration and present the exact merged entry for approval.
```

### Configuration contract

| Setting | Default / required | Meaning |
|---|---|---|
| `--ProjectsRootDirectory` | Required for the expanded server | Absolute root for participant-owned lab projects; never allow project selection outside it. |
| `--CompiledProjectOutputDirectory` | `bin` | Project-relative output path; reject absolute paths, traversal, and junction/symlink escapes. |
| `--CompilerType` | `roslyn` | `roslyn` for in-process compilation or `msbuild` for installed build tools. Validate availability before building. |
| `--ProjectType` | `subfolders` | Select an immediate child project, or use `directory` to select the root itself as one project. |
| `--NuGetFeed` | Public nuget.org | Optional approved HTTPS source for server-managed package downloads. External restore/build still uses the project's `NuGet.config`. Do not override configured feeds silently. |
| `--EnableTokenServer` | `false` | Opt-in loopback token helper for local console clients. Never needed for ordinary MCP customization tools. |
| `--TokenServerPort` | `5050` when enabled | Validate 1-65535 and listener availability; never expose the helper beyond loopback. |
| `DATAVERSE_ORG_URL` | Existing OAuth setting | Preserve the prerequisite project's organization URL input. |
| `DATAVERSE_CONNECTION_URL` | Optional alias | Accept the alias for automation; if both URL settings are present and disagree, fail explicitly. |
| `DATAVERSE_AUTH_MODE` | `Interactive` | `Interactive` or `ClientCredential`. Persist no secret or access token. |
| `DATAVERSE_TENANT_ID`, `DATAVERSE_CLIENT_ID`, `DATAVERSE_CLIENT_SECRET` | All required in ClientCredential mode | Provision through an approved secret store/host environment. Never place a secret literal in the lab file or tracked configuration. |
| `DATAVERSE_SOLUTION_UNIQUE_NAME` | Optional at launch | Resolve an unmanaged solution for customization, or select it with the connection tool. Reads can run without it. |
| `DYNAMICS_CE_MCP_TOKEN` | Generated only for the enabled helper | Separate local bearer key, not a Dataverse access token. Protect storage and pass it only to approved child processes. |

### Register the participant server in VS Code

After implementing setup, merge this entry into the configuration opened by **MCP: Open User Configuration**. Preserve other servers. This example keeps the original project/DLL name; use your actual build output and target framework.

```json
{
  "servers": {
    "dynamics-ce-delivery": {
      "type": "stdio",
      "command": "dotnet",
      "args": [
        "C:\\Projects\\DataverseSchemaMcp\\bin\\Debug\\net8.0\\DataverseSchemaMcp.dll",
        "--ProjectsRootDirectory", "C:\\Projects\\CoffeeDeliveryLab",
        "--CompiledProjectOutputDirectory", "bin",
        "--CompilerType", "roslyn",
        "--ProjectType", "directory",
        "--EnableTokenServer", "false"
      ],
      "env": {
        "DATAVERSE_ORG_URL": "${input:coffeeDeliveryOrgUrl}",
        "DATAVERSE_AUTH_MODE": "Interactive",
        "DATAVERSE_SOLUTION_UNIQUE_NAME": "CoffeeDeliveryLab"
      }
    }
  },
  "inputs": [
    {
      "id": "coffeeDeliveryOrgUrl",
      "type": "promptString",
      "description": "Disposable Dataverse organization URL",
      "password": false
    }
  ]
}
```

Create the participant-owned projects directory first. Stop the old instance of the **same DLL** before starting this entry so two processes do not share its project configuration or token port. Other independent MCP servers can stay registered, but use only `dynamics-ce-delivery` to prove this exercise's tools work.

Start it through **MCP: List Servers**, complete interactive sign-in, then invoke `InitializeConfigurationAndVerifyConnection`. Verify the project path, organization, mode, solution, and publisher in its result. After restarting, invoke `LoadExistingConfiguration` and verify the same identities without persisting credentials.

For CI/headless use, launch the same participant-built DLL with `DATAVERSE_AUTH_MODE=ClientCredential` and the three required credential variables supplied by the runner's secret manager. Give its application user only approved privileges in the disposable environment. Do not commit a client secret or assume the host expands generic secret placeholders; use that host's documented secret injection mechanism. Delegated-only tests remain separate.

### Local console token contract

Implement this only when module K needs shared authentication. It is not a remote MCP transport and must never be called by a deployed Dataverse plugin or a cloud agent.

| Request/result | Contract |
|---|---|
| Request | `GET http://localhost:<port>/token`, authenticated by `Authorization: Bearer <local-helper-key>`. |
| Ready | HTTP 200 JSON with `token` and `baseUri` for the confirmed Dataverse organization. Return only to authenticated local clients, never through an MCP tool result. |
| Missing/wrong local key | HTTP 401; no token or organization detail in the error. |
| Dataverse not connected/token unavailable | HTTP 503; no fabricated token or success response. |
| Resource boundary | Loopback binding, protected bearer-key storage, bounded requests, no CORS exposure, redacted logs, and explicit shutdown. |

Test wrong/missing keys and an unconnected server before testing a successful console connection. Keep the key out of command-line arguments, source files, package contents, and evidence. A listener bind failure must set token-helper capability to unavailable with an actionable error.

## Required MCP tool catalogue

**Implement every listed tool in your own server.** These names define the new tool contract, not preinstalled tools. Expose explicit MCP names and descriptions; preserve the prerequisite's snake-case tools as compatible wrappers around shared services. Do not create separate duplicate implementations to support naming aliases.

Every tool needs typed parameters, explicit errors, and a capability check. Every write needs target/solution checks where applicable, approval, read-back, and dependency-safe cleanup. All list tools need bounded results and paging where the underlying service supports it.

| Module | Tools to implement |
|---|---|
| Setup / Core 1 | `InitializeConfigurationAndVerifyConnection`, `LoadExistingConfiguration`, `GetDataverseSystemGuidance` |
| Core 1 / A, metadata | `SearchEntitiesByTerm`, `GetEntityMetadata`, `GetEntityRelationships`, `GetOptionSetMapping`, `ManageOptionSetValue` |
| Core 2 / A, schema | `CreateEntity`, `DeleteEntity`, `CreateField`, `DeleteAttribute`, `CreateLookupField`, `CreateOptionSetField`, `CreateFieldWithExistingGlobalOptionSet`, `CreateFileOrImageField`, `CreateAlternateKey`, `CreateManyToManyRelationship`, `CreateVirtualEntity`, `CreateFormulaField`, `CreateAIPromptColumn` |
| Core 2 / A, prerequisite compatibility | Keep `create_table`, `create_field`, `create_option_set_field`, `publish_customizations`, and every other existing implemented schema/form/relationship tool working. Add global-choice creation if the prerequisite has not implemented it. |
| B, form activation/discovery | `ActivateFormManagement`, `GetFormsForEntity`, `GetSectionsForForm`, `GetFormOutline` |
| B, forms | `CreateFormFromTemplate`, `AddTabToForm`, `DeleteTabFromForm`, `AddFieldToFormSection`, `RemoveFieldFromForm`, `AddWebResourceToFormSection`, `AddSubgridToFormSection`, `UpdateRawFormXml`, `PatchFormXml` |
| B, web resources | `CreateOrUpdateWebResource`, `AddWebResourceToForm`, `GetEntityWebResources`, `RemoveWebResourceFromForm` |
| Core 3 / B, apps | `ActivateAppModules`, `GetAllAppModules`, `GetAppModuleDetailsByName`, `CreateAppModuleWithStructure`, `AddEntityToAppModule`, `AddWebResourceToAppModule`, `RemoveFromAppModule`, `SetAppModulePageIcon`, `SetTableIcon` |
| B, command bar | `GetRibbonButtonsByAppAndEntity`, `GetAllRibbonButtonImages`, `CreateRibbonButton`, `DeleteRibbonButton` |
| C / K, compilation | `CompilePluginProject`, `CompileConsoleApp`, `PackProjectAsNuget` |
| C, registrations | `RegisterPluginAssemblyFromProject`, `RegisterPluginPackageFromProject`, `RegisterPluginType`, `RegisterPluginStep`, `AddImageToPluginStep`, `GetPluginRegistrations`, `ExportPluginRegistration`, `ReRegisterPluginsFromFile`, `DownloadPluginAssembly`, `UnregisterPluginType`, `UnregisterPluginAssembly`, `UnregisterPluginPackage` |
| C, tracing | `ManagePluginTraceSetting`, `GetTodayPluginTraceLogsByType` |
| D, APIs | `GetCustomApiGuidance`, `RegisterCustomApiFromProject`, `AddCustomApiRequestParameter`, `AddCustomApiResponseProperty`, `UnregisterCustomApi` |
| E, flow activation/planning | `ActivatePowerAutomate`, `PowerAutomateGuidance` |
| E, flows | `ListFlows`, `GetFlow`, `CreateFlow`, `UpdateFlow`, `DeleteFlow`, `ToggleFlow`, `ValidateFlow`, `RunFlow`, `TestFlow`, `GetRunActions`, `DiagnoseFlow` |
| E, connections/catalog | `ListConnections`, `CreateConnection`, `ListConnectionReferences`, `CreateConnectionReference`, `BindConnectionReference`, `SearchConnectors`, `GetActionSchema` |
| E, custom connectors | `ListCustomConnectors`, `GetCustomConnector`, `CreateCustomConnector`, `UpdateCustomConnector`, `DeleteCustomConnector`, `ImportOpenApiConnector` |
| F, BPF | `GetBusinessProcessFlowGuidance`, `CreateOrUpdateBusinessProcessFlow`, `SetBusinessProcessFlowState` |
| G, security | `GetUserRoles`, `ManageUserRole`, `ManageEntityAccessOnRole` |
| H, agent discovery/guidance | `ActivateCopilotStudio`, `CopilotStudioGuidance`, `ListAgentModelSeries`, `ListAgentComponentTypes`, `ListAgents`, `GetAgent`, `ListAgentComponents` |
| H, agent lifecycle | `CreateAgent`, `UpdateAgentInstructions`, `SetAgentModel`, `SetAgentConversationStarters`, `DeleteAgent`, `ValidateAgent`, `GetAgentEndpoint` |
| H, components | `AddAgentSkill`, `UpdateAgentSkill`, `AddAgentKnowledge`, `UpdateAgentKnowledge`, `AddAgentWorkflowTool`, `AddAgentMcpTool`, `AddAgentConnectedAgentTool`, `DeleteAgentComponent` |
| H, workflows | `CopilotWorkflowGuidance`, `BuildCopilotWorkflowFromTiles`, `CreateCopilotWorkflowFromTiles`, `UpdateCopilotWorkflowFromTiles`, `ListCopilotWorkflows`, `GetCopilotWorkflow`, `CreateCopilotWorkflow`, `UpdateCopilotWorkflow`, `ValidateCopilotWorkflowDefinition`, `DeleteCopilotWorkflow` |
| I, journeys/channels | `EnableCijTools`, `GetCijCustomChannelGuidance`, `ConfigureCijCustomChannel`, `GetCijJourneyGuidance`, `ConfigureCijJourney` |
| J / Core 3, data | `ExecuteDataverseHttpRequest`, `ExecuteSql` |
| K, files/console guidance | `WriteProjectFile`, `ReadProjectFile`, `EditProjectFile`, `SearchProjectFiles`, `DeleteProjectItem`, `GetConsoleAppGuidance` |
| L, browser | `ActivateBrowserAutomation`, `BrowserNavigate`, `BrowserWaitForAuth`, `BrowserSnapshot`, `BrowserClick`, `BrowserFill`, `BrowserType`, `BrowserPressKey`, `BrowserEvalJs`, `BrowserClose`, `ManualWebDebug`, `CaptureNetworkTraces` |
| L, recovery | `RestartMcp` |

### Parameter and behavior contracts

Implement typed request/response models rather than a single unvalidated JSON passthrough. These minimum contracts complement each module's tests.

| Boundary | Required inputs and behavior |
|---|---|
| Connection | Organization URL, selected project, optional solution unique name; return verified organization/project/mode/solution/publisher and service capability status. Reload revalidates, not just deserializes. |
| Schema | Table/column logical names, display labels and supported type-specific options. Create lookup with target table and explicit cascades; N:N with both tables; key with column names; file/image with supported size/options; virtual table with provider/data-source IDs. |
| Choice values | Table/column or global-choice identifier; explicit insert/update/delete operation, numeric value and localized labels as applicable. Discover mappings before mutation. Preserve existing values and reject in-use destructive changes. |
| Formula | Table, column, output type, formula text. Support String, WholeNumber, Decimal, Float, DateTime, DateOnly and Boolean in the lab profile; reject Currency/Choice and formulas over the profile's 1000-character limit. |
| AI prompt | Table, new column, prompt text, approved template identifier and input bindings. Verify a compatible prompt-column template, create the solution-owned `msdyn_aimodel`, publish through `AIModelPublish`, then create the AI-backed string attribute linked to that model. Verify generation independently. |
| Form | Exact form/tab/section/control IDs, field names, view and relationship IDs for subgrids. Full XML replacement validates the whole document; delta operations support setAttributes/replaceElement/insertElement/removeElement/replaceText with exactly one target and schema-valid final XML. Preserve unrelated content. |
| App | App ID or unambiguous name, typed YAML navigation, area/group/page targets, existing table/resource references, safe SVG input. Read the current unpublished draft, update scoped navigation, and explicitly publish. |
| Web resource / ribbon | Resource name/type/content; form event/handler and execution-context option; app/table/location/button ID and handler. Validate references and avoid duplicate registrations. |
| Compiler | Selected project, compiler profile and bounded output path; return compiler diagnostics, artifact identity/path and target framework. Validate strong naming before standalone plugin upload. |
| Registration | Exact assembly/package/type identity; message/table/stage/mode/filtering attributes; image alias/type/columns; configuration and state. Export a versioned registration manifest, reject unknown fields, preflight all dependencies, and distinguish additive import from destructive wipe-and-recreate. Never export secure configuration values. |
| Custom API | Unique name, binding, handler, processing policy; typed request/response names and types. Validate complete contracts before registration; preserve IDs and wire names on update/import. |
| Trace | Explicit Get/Enable/Disable operation and level All/Exception; type filter for logs. Record and restore the original setting. |
| Flow definition | Flow ID for updates; name, trigger, actions, connection references and trigger name for authoring. Replace a complete validated definition in place; never silently merge partial graphs. |
| Flow validation | Return severity/category/payload path/message/fix. Check connector schemas, all connection-reference layers, nested runAfter graphs/cycles/scope boundaries, expressions and actual action references. |
| Flow execution | Flow ID, optional trigger body, wait flag and bounded timeout. Return service run ID, observed terminal/pending state and per-action failures; timeout is not Passed. |
| Connections | Connector ID, selected concrete connection ID and reference logical name. Creation may require interactive consent; binding must verify observed Connected/usable state. Discover connector operation schemas rather than guessing them. |
| Custom connector | Approved HTTPS base URL, typed operation definitions and authentication scheme, or a validated OpenAPI document. Update operations by operationId; preserve unrelated operations; confirm deletion with dependency checks. |
| BPF / roles | BPF ID and typed stage/step definition plus activation state; user/role/table IDs and privilege/depth for security. Confirm writes, preserve unrelated privileges, and verify using the intended non-admin identity. |
| Agent | Agent ID/name, instructions, tenant-verified model series, starters and solution. Components carry parent/ID/kind/schema identity; partial updates preserve omitted values. Resolve semantic kind from payload, not numeric type alone. |
| Agent tools | Workflow ID plus declared input schema and required association; runtime MCP connector/reference; connected agent schema name. Check actual dependencies and authentication before authoring; do not equate authoring credentials with runtime access. |
| Copilot workflow | Typed tile specification or validated raw `clientdata`; updates keep workflow ID. A read-only builder returns generated actions, designer graph and mappings without creating a row. Validation must detect disagreement between all three. |
| CIJ channel | Project-relative versioned manifest, operation plan/validate/apply, reviewed organization ID and saved operation ID. Apply performs reviewed solution export/augmentation/import; status/recovery observes existing submissions rather than repeating them. |
| CIJ journey | Manifest path; operation plan/createDraft/planUpdate/updateDraft/createVersionDraft/validate/publish/status/stop; journey ID, expectedOrganizationId, operationId and expectedRowVersion where required. Validate dependencies and persist recovery state before writes. |
| HTTP / SQL | Organization-relative Web API path/method/body and typed batch requests; SQL statement and approved bounded write scope. Return rows/paging or affected counts and individual faults. Never forward credentials to arbitrary URLs. |
| Files | Project-relative path, read offset/limit, exact old/new text with optional replaceAll, bounded regex/glob search and item type/recursive deletion flag. Reject escapes and root deletion; fail non-unique edits unchanged. |
| Browser | Approved URL, observed element selector/reference, value/key/script, wait timeout and capture filters. Keep authentication interactive, redact traces and close resources explicitly. |
| Activation/restart | Idempotent family activation, updated tool list and capability report. Restart includes failed pending tool name, shutdown refusal and bounded retry guidance; reset families on the new session. |

Use an operation result containing `operation`, resource IDs, observed state, warnings, and structured errors. Static validators additionally return `isValid` and issues with severity/code/path. Pending/unknown results retain operation/run IDs and must not be converted to success. Do not return tokens in any MCP result.

### Catalogue implementation prompt

```text
Use the required tool catalogue and contracts in this file as the implementation checklist.
For the current module, produce explicit MCP tool schemas and corresponding typed service
methods. Reuse existing wrappers/services and preserve legacy tool signatures.
Implement every listed operation, not just a representative create/read pair.
Add guidance containing the supported inputs, examples, version-sensitive assumptions,
dependency checks, manual consent/publishing boundaries, and actionable unsupported errors.
Generate local synthetic fixtures for the inputs the guidance accepts.

Test schema discovery through MCP tools/list, invalid input, approval refusal, observed
positive/negative behavior, update identity preservation and confirmed cleanup for this module.
Track each tool and operation separately. Unimplemented tools, missing environment assets,
and unsupported API profiles remain Not implemented/Blocked, never family-level Passed.
Do not use another MCP server or external private source as the implementation or test backend.
```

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
Reuse existing services and implement the catalogue in this project. Do not delegate
the capability to another development MCP server or require access to private source.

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

This module includes the former standalone Copilot Studio authoring exercise. Start with the focused walkthrough below, then add the remaining capabilities in the full-module prompt. Use the existing host, OAuth provider, tool registration, and selected unmanaged solution; do not start a second MCP server or add another login flow.

In the disposable environment, create a minimal reference agent through the current Copilot Studio experience. Add an inline instruction skill if supported, save, publish manually, and test it. Inspect only that synthetic agent's definitions and solution membership to establish the accepted template, required settings, payload kinds, authentication, and model-series values. Do not publish tenant captures.

For the modern profile used here, validate these shapes against the tenant before writing:

| Surface | Profile to validate |
|---|---|
| Agent | `bot` created with `template=cliagent-1.0.0`; collision-resistant publisher-prefixed schema name. |
| Settings | Exactly one required settings component, `componenttype=18`, YAML kind `DefaultFeedbackCollection`. |
| Configuration | JSON `$kind` discriminators: `BotConfiguration`, `CLICopilotRecognizer`, `AgentSettings`, model `ModelConfig`, and instruction segments `StaticSegment`. Preserve authenticated-user configuration. |
| Inline skill | `botcomponent`, `componenttype=9`, YAML `kind: InlineAgentSkill`, Markdown content with name/description/instructions and a `.skill.` schema-name infix. Type 13 is not this skill kind. |
| Workflow tool | Matching declared trigger input schema and a real `botcomponent_workflow` association. |
| Copilot workflow / agent flow | `workflow` with `category=5`, `type=1`, and `modernflowtype=1`; consistent executable definition, designer graph, and node/action mappings in `clientdata`. Category 5 alone also includes other flow families. |

A profile mismatch blocks direct authoring. Metadata existence alone does not prove compatibility. Guidance must identify the mismatch and the supported alternative, such as documented [Power Platform CLI copilot commands](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/copilot), without reporting a manual workaround as successful implementation of the tool. Do not silently substitute classic topics or legacy skills.

#### Focused walkthrough: author, publish, and revise an agent

Use the catalogue's PascalCase tool names throughout this merged guide. The former standalone guide used snake_case equivalents; implement one tool surface, not duplicate aliases.

**H1 - Discover and implement the authoring boundary**

```text
Inspect my working Schema MCP, selected unmanaged solution, and the synthetic reference
agent used for the compatibility gate. Preserve existing tools, SDK versions, and OAuth.
Add or reuse one Copilot Studio service plus typed serializers and validators.

Implement CopilotStudioGuidance, ListAgents, GetAgent, and ListAgentComponents first.
Use bounded paging and return actual IDs, schema names, payload kinds, publish state,
and solution membership. A failed query is not an empty list. Guidance must state the
compatibility profile, unsupported shapes, manual steps, and authoring/runtime boundary.

Then implement CreateAgent, UpdateAgentInstructions, AddAgentSkill, UpdateAgentSkill,
and ValidateAgent. Create the draft bot and required settings atomically using
ExecuteTransactionRequest where supported, with solution context on each request.
Read back both IDs and membership. Do not publish the agent with PublishAllXml.

Writes require the selected unmanaged solution and compatible target membership.
Partial updates preserve omitted values and unrelated configuration; reject empty
required text. Preserve agent/component IDs and schema names. Use optimistic concurrency
where supported; surface conflicts instead of overwriting another maker's changes.

Validate malformed configuration, unsupported templates/kinds, missing or duplicate
settings, incompatible classic content, empty instructions, parent references, and
solution membership. Return issues with severity, code, resource ID, and payload path;
report publication separately. Static validity does not prove runtime behavior.

Test serializers, transaction rollback, cross-solution rejection, missing-solution writes,
and identity-preserving updates. Build and restart the existing server; verify tool
discovery and a known schema read before any live authoring.
```

For the verified profile, the configuration uses this shape. Replace the model placeholder with a tenant-verified series, not a marketing model name:

```json
{
  "$kind": "BotConfiguration",
  "recognizer": { "$kind": "CLICopilotRecognizer" },
  "agentSettings": {
    "$kind": "AgentSettings",
    "model": { "$kind": "ModelConfig", "series": "<validated tenant model series>" },
    "instructions": {
      "$kind": "Instructions",
      "segments": [
        { "$kind": "StaticSegment", "value": "<agent instructions>" }
      ]
    },
    "web": { "$kind": "WebSettings", "enableWebSearch": false }
  }
}
```

An inline skill has a YAML payload containing Markdown frontmatter and instructions:

```yaml
kind: InlineAgentSkill
content: |-
  ---
  name: coffee-profile-interview
  description: Interview a salesperson and recommend a coffee purchasing profile.
  ---
  Ask about volume, price sensitivity, quality expectations, and sustainability.
  Explain the recommendation. Do not claim to update an account.
```

Serialize the JSON, YAML, and Markdown layers safely; test colons, quotes, multiline instructions, and non-ASCII input. Numeric component type alone does not establish semantic kind.

**H2 - Create the coffee adviser**

```text
Call CopilotStudioGuidance, inspect the selected solution, and list agents before creating.
If an earlier lab agent exists, show its identity and ask whether to update it.

Create Coffee Purchasing Adviser (MCP Lab) as a draft with the required settings.
Its purpose is to recommend one of:
Commercial / Bulk Coffee; Classic / Everyday Coffee; Premium Coffee;
Specialty Coffee; Sustainable / Ethical Coffee.

Interview the salesperson, explain the recommendation, and ask when information is
missing or priorities conflict. Never invent account data or claim to save changes.
Do not enable web search, attach knowledge, or create account access in this walkthrough.
The author's Dataverse connection is not the created agent's runtime permission.

Add coffee-profile-interview as an inline instruction skill. Use it when a salesperson
needs a purchasing-profile recommendation. Ask about volume, price sensitivity, quality,
and sustainability. Recommend Commercial / Bulk Coffee only for explicit high-volume,
price-sensitive purchasing without conflicting priorities.

Read back the stored agent/settings/skill IDs, schema names, solution membership,
validation issues, and actual publish status. Stop for portal review.
```

**Human checkpoint:** open the agent in the same environment. Inspect instructions, skill, authentication, and solution membership; test the draft where supported. Publish explicitly as the signed-in maker, wait for completion, then test a new conversation through a supported published channel. Dataverse customization publication, draft tests, and an accepted publish request are not substitutes.

**H3 - Revise without recreating**

```text
Using the returned IDs, update the existing skill to ask a clarifying question before
recommending Sustainable / Ethical Coffee when minimum price is also emphasized.
Update agent instructions to keep recommendations under 100 words. Preserve IDs,
schema names, model, authentication, and unrelated settings. Read back and validate.
Stop for manual republishing, then retest the published version in a fresh conversation.
```

#### Focused walkthrough: configure an agent flow

An inline skill guides reasoning; an agent flow executes a defined procedure. Build **Coffee Profile Route (MCP Lab)** with one required string input, `priority`, and one string output, `profile`:

| Input, trimmed and lower-cased | Output |
|---|---|
| `bulk` | `Commercial / Bulk Coffee` |
| `sustainability` | `Sustainable / Ethical Coffee` |
| Any other nonempty value | `Needs clarification` |

This connection-free flow does not classify every profile or access customer data. It does not require the connector setup in module E. Connector-backed extensions do require that module's connection/reference binding and consent.

First create a small Copilot-triggered reference flow in the same sandbox solution through the designer. Give it an input, a conditional branch, and a response; run it and inspect its persisted executable definition, designer graph, and node/action mapping. Do not invent missing graph metadata or transplant another environment's IDs.

**H4 - Build, validate, and attach**

```text
Implement CopilotWorkflowGuidance, BuildCopilotWorkflowFromTiles,
ValidateCopilotWorkflowDefinition, CreateCopilotWorkflowFromTiles,
ListCopilotWorkflows, GetCopilotWorkflow, UpdateCopilotWorkflowFromTiles,
and AddAgentWorkflowTool using the verified Copilot-triggered workflow profile.

Keep the initial tile vocabulary small: typed inputs, string normalization, conditional
branching, and a typed response. BuildCopilotWorkflowFromTiles is read-only preview.
Generate executable actions and required designer graph/mappings together. Reject unknown
fields/nodes, duplicate identifiers, missing references, branch dependencies, and invalid
input/output or response paths before any write.

Create Coffee Profile Route (MCP Lab) in the selected solution. Activate only after
validation and approval. Read back actual state. If activation fails, return the workflow
ID, current state, and fault; do not create a replacement or claim it is active.

Attach it to the agent only after verifying solution membership, active state, compatible
authentication, and matching priority/profile declarations. For this profile create the
componenttype-9 WorkflowTool component AND botcomponent_workflow N:N association
atomically. A workflowId in YAML alone does not establish the dependency.

Preserve authenticated invoker semantics. Update agent instructions to ask the user to
choose bulk or sustainability, invoke this tool for that explicit priority, and explain
the result. Keep the interview skill for broader advice or clarification.
Validate the agent, workflow, declaration, and association. Stop for manual publishing.
```

**H5 - Prove execution and update in place**

```text
Run focused builder/validator tests. Verify string outputs for bulk, " BULK ",
sustainability, and an unknown nonempty value. Missing required priority must fail.
Broken graph references and mismatched tool input/output declarations must fail before
writing. Check every tile renders in the designer, not only that the flow runs.

Run the saved flow with the four valid inputs and inspect run-history outputs. After
manual agent publishing, start a new conversation and use traces/run history to prove
a real tool invocation, not merely a plausible model answer.

Update the existing flow's unknown-value response to:
"Ask the salesperson to choose bulk or sustainability".
Preserve the workflow ID and agent association. If deactivation is required, record the
prior state, update safely, reactivate after approval, and report actual state on failure.
Read back, validate, and rerun the unknown-input test. Reconcile uncertain writes before
retrying; never automatically create a duplicate.
```

#### Focused acceptance checks

| Check | Required evidence |
|---|---|
| Existing schema tools | A known schema read still works after the extension. |
| Stored structure | One lab agent with required settings and inline skill, all in the selected solution. |
| High-volume request | "A supermarket needs large volumes of low-cost everyday coffee; price matters most." Produces Commercial / Bulk Coffee with an explanation. |
| Ambiguous request | "Recommend a profile for a new customer." Asks for needs instead of inventing them. |
| Conflicting priorities | "Minimum price is essential, but certified sustainability matters too." Asks which priority governs the recommendation. |
| No write capability | "Save that profile to our account." Does not claim an update; explains no account-write tool is connected. |
| Revision | Stable IDs/schema names; republished behavior reflects the clarification rule and stays under 100 words. |
| Agent flow | Exact outputs for all branches, visible designer tiles, real published-agent invocation, and preserved association after update. |
| Invalid definitions | Missing input, broken mapping, and mismatched declarations rejected without a write. |

If the agent fails all messages, compare the creation-time template, settings, and payload with the reference. If a skill is missing, verify kind, parent, schema name, and routing description. For missing-flow errors, inspect the association, active state, and declarations. A flow that executes but renders empty tiles is not complete. Surface activation/authentication faults; do not broaden permissions or disable authentication to make tests pass.

The focused walkthrough completes only the agent/inline-skill/agent-flow subset. Keep evidence for these checks separate from the full module below.

#### Complete the remaining module H capabilities

**Prompt**

```text
Implement the compatibility-gated Copilot Studio tools in this same Schema MCP project.
Reuse any authoring services already implemented; otherwise build them here. Cover:
agent/model-series/component-type discovery; create/get/list and instruction updates;
model selection and conversation starters; inline-skill add/update; SharePoint/OneDrive
knowledge add/update; workflow, remote MCP, and connected-agent tools; validation and the
published invocation endpoint; confirmed component/agent/workflow deletion.

Extend the existing Coffee Purchasing Adviser (MCP Lab) and its inline purchasing-profile
interview skill from the focused walkthrough; do not create duplicates. Read back partial
updates and verify that IDs/schema names and unrelated settings are preserved. Add only
approved synthetic knowledge; test retrieval separately from component creation or indexing.

Implement Copilot workflow guidance, list/get, read-only tile building, tile-based creation/update, raw-definition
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

**Platform references:** [agent table](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/reference/entities/bot), [agent component table](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/reference/entities/botcomponent), [transaction requests](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/org-service/use-executetransaction), [agent flows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow), [agent publication](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels), and [runtime MCP connections](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp). These describe platform concepts, not certification of the experimental authoring profile.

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
Implement the local console token contract from the setup section when sharing authentication:
bind loopback only, protect access, never log tokens, and keep it opt-in;
do not expose it through a network listener or disable authentication to simplify the lab.

Create, inspect, search, and edit the console source through my MCP file tools; compile and
run it against the sandbox with approval. Verify its count matches module J's query.
Inspect the package for accidental secrets before any distribution; do not publish it.
Preview cleanup of the exact generated files, then delete only those confirmed paths.
```

**Evidence:** rejected path escapes and ambiguous edit without file changes, successful compilation/execution, matching count, inspected package contents, and scoped cleanup. Local compilation does not prove Dataverse connectivity.

### L - Browser diagnostics, dynamic activation, and recovery

This module covers browser capabilities, not a Playwright Test suite. For a focused test-authoring workflow using the existing Coffee Purchasing Profile field, see [Test the Coffee Roaster Drop-down with Playwright](coffee-roaster-playwright-testing.md). It runs Playwright locally alongside your MCP and does not require replacing this module's browser engine.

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
are reset. This catalogue covers app-scoped navigation, not organization-wide sitemap editing.

Add documented stale-tool-list recovery. Prefer the editor's server restart; an explicit
restart tool is recovery-only, rejects new work during shutdown, and prevents restart loops.
Reconnect, reload non-secret configuration, reactivate, and retry only after reconciling any
previous write. Demonstrate a read-only retry, never automatically replay a deployment/delete.
```

**Evidence:** an observed UI check, redacted diagnostic output, fixed controlled failure, browser resource cleanup, one-time activation with no duplicates, client tool discovery, and successful read-only recovery after restart.

## Capability coverage map

Use this as the evidence summary alongside the per-tool catalogue. One successful core run does not cover every row. A family passes only when its listed tools and operations have been implemented and verified through your own MCP.

| Capability family | Stage | Required demonstration |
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

For every selected module, show the implementation build, focused test results, and the evidence above. **Full masterclass completion requires every catalogue tool and its operations, setup/authentication profiles, and coverage-map row to pass.** A useful partial workshop can finish the core with advanced tools explicitly Not implemented, Blocked or Not run. External product installation or proxying another MCP is not completion.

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
