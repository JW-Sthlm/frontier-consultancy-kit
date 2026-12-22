# Test the Coffee Roaster Drop-down with Playwright

**Turn the Coffee Purchasing Profile requirement into reviewable test cases and repeatable browser tests.** Use your Dynamics MCP for metadata and form discovery, then use Playwright to prove what a user sees and what actually persists.

This is a **Delivery Use Cases** exercise in the [Dynamics MCP section](../mcp/index.html). Complete [Create Dataverse Schema MCP](Create%20Dataverse%20Schema%20MCP.md) first. Use [company and project rules](define-company-and-project-specific-rules.md) where configured.

Allow **90-120 minutes after setup** for case creation, browser inspection, implementation, and a first run. This is a sandbox lab, not a prevalidated test suite or production certification.

## What is already in the Delivery MCP?

The [Delivery MCP masterclass](dynamics-ce-delivery-mcp-masterclass.md) already includes browser navigation, snapshots, interactions, and diagnostics in **module L**. Its browser dependency is `PuppeteerSharp` or an equivalent maintained library. The local DevBridge implementation inspected for this exercise also uses PuppeteerSharp. Those browser tools should not be described as a Playwright test runner.

This exercise adds the missing **Playwright test-authoring and execution workflow**. Keep the existing MCP browser tools working. You do not need to implement every masterclass module, replace its browser engine, or add a new MCP tool family.

| Responsibility | Tool |
|---|---|
| Discover actual field, choice values, and form IDs | Your participant-built Dynamics MCP |
| Inspect the live form and its accessible controls | Existing MCP browser tools, if implemented, or Playwright |
| Generate version-controlled automated browser tests | GitHub Copilot with Playwright Test |
| Execute tests and produce pass/fail evidence | Local Playwright Test runner |
| Identify approved lab records and verify stored values independently | Read-only record queries through your participant-built MCP or the Microsoft Dataverse MCP |

Playwright runs locally from your participant workspace, alongside the MCP workflow, not automatically inside the MCP server. A Playwright MCP connection is optional and separate from the Playwright Test runner. If you have one, inspect its actual tool list and approved origins; do not assume DevBridge exposes Playwright tools.

## Before you start

1. Use a disposable Dataverse environment and the intended Dynamics 365 app, normally Customer Service Hub for the foundation exercise.
2. Verify that the published account main form has one **Coffee Purchasing Profile** choice field under **Details -> Company Profile**, directly below **Ownership**, or the explicitly approved alternative from the foundation lab.
3. Reserve two synthetic coffee-roaster accounts: one for sequential write tests and one as an untouched comparison record. Reuse the foundation lab accounts if you have them, or set up synthetic accounts using the [CE exercise](ce-readme.md#prompt-1---generate-demo-accounts). Record both IDs; do not select records by display name alone.
4. Confirm the test user's intended access and form assignment. An administrator's successful run does not prove a salesperson's permissions.
5. Use VS Code, GitHub Copilot, Node.js supported by the selected Playwright version, and an approved Chromium installation. Reuse an existing Playwright setup if the participant project already has one.
6. Approve the exact test record and field writes, including restoration, before executing write tests. No schema changes, publishing, role changes, or deletion are part of the test run.

If the field or form is missing, return to the foundation lab. Do not quietly recreate it as test setup.

## 1. Discover the contract, without changing it

Attach this exercise in your participant project and use:

```text
Use my participant-built Dynamics MCP for read-only schema and form discovery. Confirm the
connected organization, app, selected account form, test identity, and synthetic account IDs.
If my server does not expose record queries, use the Microsoft Dataverse MCP for read-only
record discovery and read-back after confirming it targets the same sandbox.
Discover the actual Coffee Purchasing Profile schema/logical name, column required level,
choice labels and numeric values, published FormXML, and the Ownership control location.
Do not assume a schema prefix, choice number, form ID, URL, or user permission.

The expected business labels are:
- Commercial / Bulk Coffee
- Classic / Everyday Coffee
- Premium Coffee
- Specialty Coffee
- Sustainable / Ethical Coffee

Compare these with the current metadata. Show any missing or unexpected business choices.
Record an approved alternative form location only if it was explicitly agreed in the
foundation exercise. Do not change metadata, forms, records, permissions, or publication.
Stop on mismatches and ask for resolution.
```

Keep the discovered organization/app/form IDs, field logical name, choice mapping, and reserved record IDs in a local test fixture. Include the test user's locale: this lab compares the five exact English labels and must report a locale mismatch, not treat translated labels as missing choices.

Record the initial profile value, including null, on both reserved accounts. Distinguish the control's blank placeholder from a sixth business choice.

## 2. Create and review the test cases

Optionally provide one or two approved examples of your team's existing test cases before asking Copilot to draft the plan. Use a sanitized sample or template from the participant project: remove customer names, record IDs, credentials, and confidential results. Point Copilot to the file or attach it in chat, and identify which headings, ID pattern, step format, terminology, evidence fields, and status values to follow. If no example is available, use the case fields below. The example controls **presentation**, not the required coverage, safety checks, or expected outcomes; ask for clarification if its conventions conflict with this exercise.

Ask Copilot to create a test-case document in your participant project before generating automation:

```text
Create a Coffee Purchasing Profile test plan from this exercise and the verified metadata.
If I provided an approved test-case example, inspect it and match its headings, ID pattern,
step style, terminology, evidence fields, and status format. Explain any differences
required to retain the cases and checks below. Do not copy its scenario or private data.
If no example was provided, use the case fields in this exercise.
For each case, include ID, requirement, preconditions, exact record ID, steps, expected UI
result, persisted-data check, cleanup, and status. Expand the five profile choices into
five named cases using the actual discovered values. Mark every case Not run initially.
Do not invent a rule that changing this profile changes price, discounts, or other fields.
Present the plan, a sample case showing how you matched my format, and all proposed
writes for approval before executing anything.
```

Required cases:

| ID | Test | Expected evidence |
|---|---|---|
| CPP-01 | Published field and placement | Exactly one control bound to the discovered field on the selected form, in the agreed tab/section directly below Ownership. Correlate published FormXML with the visible form; a screenshot alone is insufficient. |
| CPP-02 | Available choices | Exactly the five expected business labels, with the metadata label/value mapping. Treat any empty placeholder separately. |
| CPP-03a-e | Select, save, and reopen each profile | Five cases: choose each label through the UI, explicitly save, reopen the same account, assert the visible selection, and independently confirm its numeric stored value. |
| CPP-04 | Change an existing selection | Save one choice, change it to another, save and reopen. Only the approved profile field changes, apart from documented platform audit/modified fields. |
| CPP-05 | Empty value / required behavior | If optional, clear, save, reopen, and confirm null. If required, attempt clearing and verify it cannot persist; do not change requiredness to make the test pass. Document form-level rules that are stricter than column metadata. |
| CPP-06 | Other-record isolation | The untouched comparison account retains its original profile and the selected business fields used for comparison. |
| CPP-07 | Restoration and rerun | Restore the reserved account's original profile, read it back, rerun the suite, and confirm no new records, fields, or form controls were created. |

Keep each case traceable to a named automated test or an explicit manual check. Mark unsupported automation **Blocked**, not Passed. A permission-denial case is an optional extension requiring a separate approved identity; never alter a shared role to produce it.

## 3. Add Playwright to the participant test workspace

Have Copilot inspect the existing package manager, manifest, and test conventions first. Reuse them. If none exist, create a small participant-owned browser-test directory with:

- A private package manifest, a locked development dependency on `@playwright/test`, and a lockfile.
- A Playwright config for Chromium, an approved organization URL, one worker, and no automatic retries for mutating cases.
- A local fixture containing verified targets and choice mappings, without credentials or customer data.
- A spec for the cases above and a short run guide with the selected app/form and cleanup steps.

For an npm-based setup, after adding the dependency to the manifest, restore it with `npm install` and provision the required browser with `npx playwright install chromium` through an approved download route. Do not install a second toolchain into the MCP host or the Frontier Consultancy content repository.

Keep browser authentication state in `playwright\.auth` and exclude it from version control. Also exclude local environment configuration, reports, traces, screenshots, and videos that could expose authenticated URLs or record contents. Do not put credentials in the test fixture, commands, prompts, or source.

Use interactive sign-in, including MFA, under the intended test identity. Reuse state only if permitted by tenant policy. Expired authentication must stop the run with an actionable message, not trigger password automation, policy bypass, or a switch to an administrator. Browser state can impersonate the user; handle it as a secret.

## 4. Inspect the UI and generate real assertions

Use the existing MCP browser activation only if that capability has been implemented and discovered in your server. Otherwise inspect with Playwright's headed browser or inspector. Never claim a successful MCP activation merely because a tool name appears in the masterclass catalogue.

```text
Inspect only my approved sandbox app and reserved synthetic account. Wait for me to
complete interactive sign-in. Confirm the actual app and form selected at runtime.
Discover the Coffee Purchasing Profile control, its accessible role/label, the Details
tab, Company Profile section, Ownership control, and the explicit Save action.

Generate Playwright Test cases for the approved plan. Prefer unique accessible locators
scoped to the actual field/form. Do not assume the choice is a native HTML select:
use selectOption only for an observed select; otherwise open the observed combobox and
select its option by role/name. Assert uniqueness before acting.

Use awaited, auto-retrying assertions, not fixed sleeps, brittle generated IDs, screen
coordinates, forced clicks, or unchecked page.evaluate DOM writes. Changing the field
through JavaScript or the Dataverse API is not a UI selection test.
Parameterize the five label cases. Save through the UI, observe save completion, reopen
the exact account, and assert the stored selection, not just the pre-save control value.
If client-side APIs are used for read-only form identity or bound-field inspection,
document that separately from accessible UI assertions.

Enforce an allowlist of the organization, app/form, record IDs, and writable profile field.
Use one worker and no write retries. Capture the original profile before writes.
Restore it in teardown only if its current value still matches this run's last confirmed
write. Stop and report possible concurrent edits instead of overwriting them.
Report restoration failures explicitly without hiding the original test failure.
Do not execute the generated tests until I approve their code and mutation scope.
```

Build the same-form reopen URL from the discovered approved app and form IDs, not copied guesses. Recheck the runtime form after navigation because role-based form selection can change the result.

For CPP-01, compare the bound field/control identifiers and ordering in published FormXML with the visible **Company Profile** section. Do not confuse visual responsiveness or a similarly named header control with a duplicate body control.

## 5. Run, verify persistence, and report

After review and explicit write approval, run the focused spec from the participant test directory. For the npm/TypeScript route, a typical command is:

```powershell
npx playwright test coffee-purchasing-profile.spec.ts --project=chromium --workers=1 --retries=0 --headed
```

Use the project's actual spec path and configured project name. A syntax check, successful test discovery, or opening the app is not a passing field test.

For every profile case, pause after its save/reopen checkpoint and before the next write or restoration. Use a read-only MCP query to verify the reserved account's actual numeric value against the discovered mapping. Either integrate that checkpoint through an existing approved read-only test helper, or run one case at a time with a documented pause and facilitator MCP query. Preserve this checkpoint in teardown until read-back is recorded. Do not introduce a new credential flow merely to automate it.

If only the browser assertion ran, report **UI Passed / independent read-back Not run**, not full case completion. A single query after all five choices cannot prove each intermediate value persisted.

Keep a result table:

| Case ID | Automated test / manual check | UI result | MCP read-back | Evidence | Restoration |
|---|---|---|---|---|---|
| CPP-03a, example only | Actual generated test name | Not run | Not run | None yet | Not run |

Use **Passed / Failed / Blocked / Not run** honestly. Record actual observed results, runner exit code, test identity, environment/app/form, field mapping, and evidence references. Review diagnostic capture before enabling it: traces may contain cookies, tokens, network payloads, and personal data. Keep raw captures local and protected; share only reviewed, redacted evidence.

If a test fails, distinguish a missing field, wrong form, localization mismatch, bad locator, expired session, denied write, and actual persistence defect. Never change expected labels, suppress an assertion, or grant additional privileges just to turn the result green.

## Completion

- Reviewed test plan with five explicit profile cases and requirement-to-test traceability, following the provided team example's format when one was supplied.
- Playwright tests using observed controls, save completion, and same-record reopen assertions.
- Per-choice persisted-value verification using the Dynamics MCP.
- Evidence for correct placement, exact choices, empty-value behavior, and other-record isolation.
- Verified restoration and a repeat run without duplicates.
- Clear distinction between implemented tests, executed results, manual checks, and blocked work.

Leave the shared coffee-roaster schema and test accounts intact. Close only this run's browser/context and clean up only its specifically identified temporary artifacts, subject to your evidence retention policy.

## References

- [Delivery MCP browser module L](dynamics-ce-delivery-mcp-masterclass.md#l---browser-diagnostics-dynamic-activation-and-recovery)
- [Playwright Test introduction](https://playwright.dev/docs/intro)
- [Playwright locators](https://playwright.dev/docs/locators)
- [Playwright auto-retrying assertions](https://playwright.dev/docs/test-assertions)
- [Playwright authentication and storage-state safety](https://playwright.dev/docs/auth)
