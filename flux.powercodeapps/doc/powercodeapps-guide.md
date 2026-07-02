# PowerCodeApps Guide

This guide supports the `flux-powercodeapps` skill. It helps an agent create, run, build, and publish PAC-first React-based Power Apps code apps from VS Code for enterprise Power Platform users.

Sources verified on 2026-07-02:

- Power Apps code apps overview: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/overview
- PAC-first quickstart: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/create-an-app-from-scratch
- Quickstart with the new npm CLI: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/npm-quickstart
- PAC CLI code command group: https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/code
- Power Apps code apps architecture: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/architecture
- System configuration: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/system-limits-configuration
- Power Platform CLI overview: https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction
- Connect to data: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/connect-to-data
- Connect to Dataverse: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/connect-to-dataverse
- Dataverse actions/functions: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/add-dataverse-action-function
- Dataverse metadata: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/get-table-metadata
- Connect to Azure SQL: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/connect-to-azure-sql
- SharePoint operations: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/sharepoint-operations
- Connect to Copilot Studio: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/connect-to-copilot-studio
- Add Power Automate flows: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/add-flows
- Telemetry settings: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/telemetry
- Azure Application Insights: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/set-up-azure-app-insights
- Content Security Policy: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/content-security-policy
- Embed in iframe: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/embed-iframe
- Analyze requests/responses: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/analyze-data-request-response
- Environment variables in data sources: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/use-environment-variables
- ALM for code apps: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/alm
- v1 migration: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/migrate-to-v1
- Custom API with Azure Functions: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/how-to/create-basic-asset-management-api-azure-functions
- Troubleshoot add data source: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/troubleshoot-add-datasource
- Troubleshoot Zscaler/proxy issues: https://learn.microsoft.com/en-us/power-apps/developer/code-apps/troubleshoot-zscaler-issues

## How VS Code Users Use This Skill

Users invoke this skill from Codex or a compatible agent surface in VS Code by naming it directly:

```text
Use $flux-powercodeapps to <task>.
```

Use these copy-paste prompts for common enterprise tasks:

```text
Use $flux-powercodeapps to scaffold a PAC-first React Power Apps code app named Expense Review in this VS Code workspace.
```

```text
Use $flux-powercodeapps to connect this code app to Dataverse table accounts and generate typed CRUD service usage.
```

```text
Use $flux-powercodeapps to connect this code app to Azure SQL table [dbo].[MobileDeviceInventory] using the shared_sql connector.
```

```text
Use $flux-powercodeapps to add a SQL stored procedure data source and show how to call the generated service from React.
```

```text
Use $flux-powercodeapps to connect this code app to a SharePoint list and implement read, create, update, delete, lookup, choice, and person-column handling.
```

```text
Use $flux-powercodeapps to connect this code app to a published Copilot Studio agent and invoke it from a React component.
```

```text
Use $flux-powercodeapps to add a Power Automate flow to this code app. Tell me if this requires the npm CLI instead of pac code.
```

```text
Use $flux-powercodeapps to configure telemetry with Azure Application Insights, CSP connect-src entries, and session correlation.
```

```text
Use $flux-powercodeapps to prepare a Dev to Test to Prod deployment plan using solutionName, connection references, environment variables, and Power Platform Pipelines.
```

The agent should ask for missing IDs and never invent tenant, environment, solution, connector, connection, app, flow, agent, table, list, or stored procedure identifiers.

## What This Skill Builds

Power Apps code apps let developers build custom web apps in code-first IDEs such as Visual Studio Code and run them on Power Platform. React/Vite is a practical default because Microsoft provides a Vite starter template and the local/build workflow is familiar to frontend teams.

The agent should produce or modify projects that:

- Use React, TypeScript, Vite, Node.js, and npm unless the user requests a different stack.
- Use Power Apps code app configuration such as `power.config.json`.
- Use PAC CLI commands for auth, initialization, local support, and publishing.
- Use the Power Apps client library for code apps when required by the generated project.
- Run locally from VS Code and publish compiled assets to Power Platform.
- Fit enterprise requirements for authentication, environment targeting, data governance, and ALM.

## PAC-First CLI Guidance

This skill is intentionally PAC-first for enterprise users who ask to spin up PAC-based projects. Default to these commands:

```powershell
pac auth create
pac auth list
pac auth select
pac code init
pac code run
pac code push
```

Important compatibility note: Microsoft documentation says the npm CLI reduces prerequisites and replaces the `pac code` commands, which are marked for future deprecation. Keep the PAC workflow as the default for this skill, but tell users about the newer npm CLI path when starting a new long-lived enterprise standard.

The newer npm CLI can be installed with:

```powershell
npm install -g @microsoft/power-apps
```

The npm CLI exposes these code-app commands:

```powershell
power-apps init
power-apps run
power-apps push
power-apps find-dataverse-api
```

For the Microsoft React/Vite template, use the project scripts shown in `package.json`; the official quickstart uses `npm run dev` for local development and `npm run build` before publishing.

Use `power-apps` only when the user asks for the newer Microsoft CLI path, the existing project already uses it, or PAC code commands are unavailable.

## Prerequisites

Confirm these from the VS Code terminal:

```powershell
node --version
npm --version
git --version
pac
pac auth list
```

Required or commonly needed:

- Visual Studio Code or another code-first IDE.
- Node.js LTS and npm.
- Git.
- Power Platform CLI with `pac` available in the VS Code terminal.
- Power Apps npm CLI only if the project uses the newer `power-apps` path.
- A Power Platform environment where code apps are enabled by an admin.
- A Power Apps Premium license for end users who run the published app.
- Permission to create or publish apps in the target environment.

Environment admins enable code apps in Power Platform admin center under environment settings, product features, and the Power Apps code apps toggle.

## PAC-First New React Code App Workflow

Use this path for new PAC-based projects.

1. Choose project inputs.

   Required:

   - `appFolder`: local folder name, for example `contoso-expense-codeapp`.
   - `displayName`: Power Apps display name, for example `Contoso Expense Hub`.
   - `environmentId`: target Power Platform environment ID.

   Optional:

   - `solutionName`: Dataverse solution unique name.
   - `port`: local Vite port.
   - `description`: app purpose.

2. Authenticate to the target Power Platform environment.

   ```powershell
   pac auth create --environment "<environment-id-or-url-or-name>"
   pac auth list
   pac auth select --index <profile-index>
   ```

3. Scaffold from the Microsoft Vite template.

   ```powershell
   npx degit github:microsoft/PowerAppsCodeApps/templates/vite <appFolder>
   Set-Location <appFolder>
   ```

4. Install dependencies.

   ```powershell
   npm install
   ```

5. Initialize the code app with PAC.

   ```powershell
   pac code init --displayName "<displayName>" --environment "<environment-id-or-url>" --appUrl "http://localhost:5173" --buildPath "dist" --fileEntryPoint "index.html"
   ```

   Adjust `--appUrl` when Vite uses a different local port. Adjust `--buildPath` and `--fileEntryPoint` when the project build output differs from the Vite default.

6. Run locally.

   ```powershell
   npm run dev
   ```

   In a second VS Code terminal, run PAC local support when the Power Apps host or connector loading is required:

   ```powershell
   pac code run --appUrl "http://localhost:5173" --port 5173
   ```

   Use the same browser profile that is signed in to the Power Platform tenant.

7. Build.

   ```powershell
   npm run build
   ```

   The default Vite template build normally runs TypeScript compilation and emits compiled static assets under `dist`.

8. Publish with PAC.

   ```powershell
   pac code push --environment "<environment-id-or-url>" --solutionName "<solution-unique-name>"
   ```

   Save the returned Power Apps URL. Use `make.powerapps.com` to view, play, share, and inspect app details.

## PAC Code Command Reference

Use these command groups in PAC-first projects.

Authenticate:

```powershell
pac auth create --environment "<environment-id-or-url-or-name>"
pac auth list
pac auth select --index <profile-index>
```

Initialize:

```powershell
pac code init --displayName "<displayName>" --environment "<environment-id-or-url>" --appUrl "http://localhost:5173" --buildPath "dist" --fileEntryPoint "index.html"
```

Run local support:

```powershell
npm run dev
pac code run --appUrl "http://localhost:5173" --port 5173
```

Build and publish:

```powershell
npm run build
pac code push --environment "<environment-id-or-url>" --solutionName "<solution-unique-name>"
```

Useful `pac code` commands include:

- `pac code init`: initialize a code app in the current directory.
- `pac code run`: run a local server for connections loading locally in the app.
- `pac code push`: publish a new version of the code app.
- `pac code list`: list code apps in the current environment.
- `pac code add-data-source`: add a data source to the app.
- `pac code delete-data-source`: delete a data source from the current app.
- `pac code list-connection-references`: list connection references for a solution.
- `pac code list-datasets`, `pac code list-tables`, and `pac code list-sql-stored-procedures`: inspect data-source assets.

## Newer Npm CLI Alternative

Use this path when the user asks for the current Microsoft CLI path, when enterprise standards allow moving off `pac code`, or when PAC code commands are unavailable.

```powershell
npx degit github:microsoft/PowerAppsCodeApps/templates/vite <appFolder>
Set-Location <appFolder>
npm install -g @microsoft/power-apps
npm install
power-apps init --display-name "<displayName>" --environment-id <environmentId>
npm run dev
npm run build
power-apps push
```

## Project Structure Expectations

A typical React/Vite code app should contain:

```text
<appFolder>/
  package.json
  power.config.json
  index.html
  src/
  public/
  dist/
```

Do not edit `power.config.json` casually. Treat it as CLI-managed metadata used by the Power Apps client library and publishing flow.

## Development Guidance

Build the React app as a normal enterprise SPA:

- Keep UI state local or in a project-approved state library.
- Keep API calls behind typed service wrappers where the project size justifies it.
- Use generated models/services for Power Platform connector access.
- Keep components accessible and responsive.
- Keep source code in normal Git repositories because code apps do not support Power Platform Git integration.
- Do not place secrets, bearer tokens, connection strings, private keys, or sensitive organization data in code that will be compiled into static assets.
- For Power Apps client library v1.0 and later, do not import or call the old `initialize()` function. Data calls, context retrieval, and platform interactions no longer need app code to wait on that initialization step.
- Use `setConfig` for optional platform configuration such as telemetry logging.

## Enterprise Integration Playbooks

Use these playbooks when users ask for enterprise data, AI, automation, observability, or deployment work. Keep the skill PAC-first where PAC supports the scenario. Switch to the npm CLI only for features Microsoft documents as npm-only.

## Generic Connector Data Sources

Use this for Office 365 Users, custom connectors, SQL, SharePoint, Copilot Studio, and other Power Platform connectors.

Collect:

- Connector API name, for example `shared_office365users`, `shared_sql`, `shared_sharepointonline`, or `shared_microsoftcopilotstudio`.
- Connection ID from `pac connection list` or the Power Apps connection URL.
- Whether to bind directly to a connection or to use a connection reference.
- Target environment and solution ID if using connection references.
- DLP approval and end-user consent/admin-consent expectations.

Connector caveat: treat Excel Online (Business) and Excel Online (OneDrive) as unsupported connector data sources for code apps unless Microsoft documentation changes.

Discover connections:

```powershell
pac auth list
pac auth select --index <profile-index>
pac connection list
```

Add a nontabular data source:

```powershell
pac code add-data-source -a <apiName> -c <connectionId>
```

Add a tabular data source:

```powershell
pac code add-data-source -a <apiName> -c <connectionId> -d <datasetName> -t <tableName>
```

After adding a data source, inspect generated files under `src/generated/models` and `src/generated/services` or the generated folder used by the project. Import generated services rather than hand-writing connector HTTP calls.

If a schema changes, delete and readd the data source because the PAC workflow does not provide a general refresh command for typed model and service files.

```powershell
pac code delete-data-source -a <apiName> -ds <dataSourceName>
pac code add-data-source -a <apiName> -c <connectionId> <other-args>
```

## Custom APIs And Custom Connectors

Use this when enterprise teams need a custom backend API behind a Power Platform custom connector.

Recommended shape:

- Host the backend API in an enterprise-approved platform such as Azure Functions, Azure App Service, or API Management.
- Expose the API through Azure API Management when enterprise policy requires governance, throttling, policies, or connector creation from API Management.
- Create or update the custom connector in the target Power Platform environment.
- Create a Power Apps connection for the custom connector.
- Add the custom connector to the code app using the generic connector data-source flow.

```powershell
pac connection list
pac code add-data-source -a <customConnectorApiName> -c <connectionId>
```

Rules:

- Do not leave sample APIs anonymous beyond development/testing.
- Use Microsoft Entra ID, managed identity, subscription keys, or another enterprise-approved auth scheme based on the API exposure model.
- Keep backend secrets in Azure or the connector, never in React source.
- After backend contract changes, update the custom connector, then readd or regenerate the code app data source as needed.

## Connection References And Environment Variables

Prefer connection references for enterprise ALM because they decouple the code app from a single maker's connection and make movement across Dev, Test, and Prod safer.

Collect:

- Environment URL.
- Solution ID.
- Connection reference logical name.
- Connector API name.

Discover the solution ID:

```powershell
pac solution list --json
```

Discover connection references:

```powershell
pac code list-connection-references -env <environmentUrl> -s <solutionId>
```

Add a data source with a connection reference:

```powershell
pac code add-data-source -a <apiName> -cr <connectionReferenceLogicalName> -s <solutionId>
```

Use solution environment variables for dataset and table values that differ by environment. Prefix schema names with `@envvar:`.

```powershell
pac code add-data-source --apiid shared_sharepointonline --connectionId <connectionId> --dataset "@envvar:<sharepointSiteVariableSchemaName>" --table "@envvar:<sharepointListVariableSchemaName>"
```

Verify `power.config.json` stores the `@envvar:` references, not concrete Dev-only values.

## Dataverse Tables

Use this path for Dataverse CRUD, formatted values, metadata-aware UI, paging, simple lookups, image/file preview scenarios, and standard table access.

Prerequisites:

- PAC CLI version that supports Dataverse code app data sources.
- Environment with Dataverse enabled.
- Authenticated PAC profile pointed at the environment.
- Dataverse table logical name, not display name.

Add a Dataverse table:

```powershell
pac code add-data-source -a dataverse -t <table-logical-name>
```

Use generated services:

```ts
import { AccountsService } from './generated/services/AccountsService';
import type { Accounts } from './generated/models/AccountsModel';

const created = await AccountsService.create({ name: 'New Account' } as Omit<Accounts, 'accountid'>);
const one = await AccountsService.get('<account-guid>');
const many = await AccountsService.getAll({
  select: ['name', 'accountnumber'],
  filter: "address1_country eq 'USA'",
  orderBy: ['name asc'],
  top: 50,
});
await AccountsService.update('<account-guid>', { telephone1: '555-0123' });
await AccountsService.delete('<account-guid>');
```

Rules:

- Exclude system-managed and read-only columns when creating records.
- Include only changed fields when updating records.
- Use `select` to limit columns.
- Use pagination options for larger result sets.
- Check generated service names because table logical names and generated file names can differ.
- Use metadata calls to build labels, validation, and lookup UI when the app must adapt to customizations or localization.

Metadata pattern:

```ts
const metadata = await AccountsService.getMetadata({
  metadata: ['LogicalName', 'DisplayName'],
  schema: { columns: ['name', 'telephone1'], manyToOne: true },
});
```

Limitations to call out:

- Polymorphic lookups, FetchXML, alternate keys, schema metadata CRUD, and deleting Dataverse data sources through PAC CLI are not currently supported in the documented Dataverse code-app flow.
- Dataverse action/function generation is npm CLI only; see the next section.

## Dataverse Actions And Functions

Use this when a user needs operations such as `WhoAmI`, bound actions, or custom Dataverse actions/functions.

Important: Microsoft documents this capability as available in the npm CLI, not classic `pac code`. Say this plainly in PAC-first projects.

Discover operations:

```powershell
power-apps find-dataverse-api --search "<operation-name>"
power-apps find-dataverse-api --search "<operation-name>" --json
```

Add an operation:

```powershell
power-apps add-dataverse-api --api-name <OperationName>
```

Use generated services:

```ts
import { WhoAmIService } from './generated/services/WhoAmIService';

const result = await WhoAmIService.WhoAmI();
```

Rules:

- Bound operations use a record GUID as the first argument.
- Re-run `power-apps add-dataverse-api --api-name <OperationName>` after operation signatures change.
- Do not ask PAC CLI to add action/function schema files; PAC may skip unsupported Dataverse operation schemas.

## Azure SQL

Use this for Azure SQL tables, views exposed as tables, and stored procedures through the SQL connector.

Collect:

- SQL connector API name, usually `shared_sql`.
- Connection ID for the SQL connection.
- Dataset name. For Azure SQL this commonly includes server and database, for example `<server>.database.windows.net,<database>`.
- Schema-qualified table name, for example `[dbo].[MobileDeviceInventory]`.
- Stored procedure name, for example `[dbo].[GetRecordById]`.
- Gateway and firewall requirements, if the SQL source is not directly reachable by the connector.

Discover datasets, tables, and stored procedures:

```powershell
pac code list-datasets -a "shared_sql" -c <connectionId>
pac code list-tables -a "shared_sql" -c <connectionId> -d <datasetName>
pac code list-sql-stored-procedures -c <connectionId> -d <datasetName>
```

Add a SQL table:

```powershell
pac code add-data-source -a "shared_sql" -c <connectionId> -d "<datasetName>" -t "[dbo].[TableName]"
```

Add a SQL stored procedure:

```powershell
pac code add-data-source -a "shared_sql" -c <connectionId> -d "<datasetName>" -sp "[dbo].[StoredProcedureName]"
```

Use generated table services:

```ts
const rows = await MobileDeviceInventoryService.getAll();
const one = await MobileDeviceInventoryService.get('<record-id>');
await MobileDeviceInventoryService.create(record);
await MobileDeviceInventoryService.update('<record-id>', changedFields);
await MobileDeviceInventoryService.delete('<record-id>');
```

Use generated stored procedure services by checking the generated service file for the exact method and result shape. SQL stored procedures often return result sets, so normalize arrays defensively.

Rules:

- Copy exact dataset, table, and stored procedure names from PAC output. Names are case-sensitive and may contain brackets or special characters.
- Prefer stored procedures for business operations that should remain server-side.
- Avoid embedding SQL secrets in React; connection security belongs in the Power Platform connection.
- Rebuild after adding data sources and verify in browser DevTools with the `apihub.net` filter.

## SharePoint Operations

Use this for SharePoint list CRUD and list-column helpers. Code apps do not support SharePoint forms integration, and the documented generated SharePoint services do not support document-processing APIs, item synchronization, or permission changes.

Collect:

- SharePoint connection ID.
- Site URL as the dataset value.
- List name as the table value. URL-encode spaces when needed, for example `Travel%20Request`.
- Choice, lookup, and person/group column names.
- Content type requirements.

Add a SharePoint list:

```powershell
pac code add-data-source -a "shared_sharepointonline" -c <connectionId> -d "https://contoso.sharepoint.com/sites/<site>" -t "<ListName>"
```

Import generated services:

```ts
import { TravelRequestService } from './generated/services/TravelRequestService';
import type { TravelRequest } from './generated/models/TravelRequestModel';
```

Read:

```ts
const allItems = await TravelRequestService.getAll();
const item = await TravelRequestService.get('<item-id>');
```

Create or update:

```ts
const payload = {
  Title: titleValue,
  Choices1: selectedChoiceObject,
  person: selectedPersonObject,
  lookup: selectedLookupObject,
} as Partial<Omit<TravelRequest, 'ID'>>;

await TravelRequestService.create(payload as Omit<TravelRequest, 'ID'>);
await TravelRequestService.update('<item-id>', payload);
```

Delete:

```ts
await TravelRequestService.delete('<item-id>');
```

Choice, lookup, and person/group columns:

```ts
const res = await TravelRequestService.getReferencedEntity('', '<ColumnName>');
const options = Array.isArray(res.data) ? res.data : (res.data as { value?: unknown[] })?.value ?? [];
```

Rules:

- Omit generated internal `#` properties from create/update payloads.
- Send expanded objects for choice, lookup, and person/group columns rather than only IDs.
- Convert numeric SharePoint item IDs to strings when the service expects string IDs.
- Use a custom service file only for unsupported SharePoint operations such as permissions, item sync, or document processing.

## Copilot Studio Agents

Use this when a code app needs to invoke a published Microsoft Copilot Studio agent.

Collect:

- Published Copilot Studio agent in the same environment.
- Copilot Studio connection ID.
- Agent name from the Web app channel connection string. The agent name is case-sensitive and often includes a publisher prefix.
- Input shape expected by the agent and output shape expected by the UI.

Find or create the connection:

```powershell
pac connection list
```

Look for `shared_microsoftcopilotstudio`. If missing, create the connection in the Power Apps maker portal.

Add the connector:

```powershell
pac code add-data-source -a "shared_microsoftcopilotstudio" -c <connectionId>
```

Invoke the agent with the generated service:

```ts
import { CopilotStudioService } from './generated/services/CopilotStudioService';

const response = await CopilotStudioService.ExecuteCopilotAsyncV2({
  message: JSON.stringify({ query: 'monthly sales' }),
  notificationUrl: 'https://notificationurlplaceholder',
  agentName: '<publishedAgentName>',
});

const answer = response.data?.lastResponse ?? response.data?.responses?.[0];
```

Rules:

- Use `ExecuteCopilotAsyncV2` for synchronous responses.
- Keep `notificationUrl` as the documented placeholder unless the API contract changes.
- Parse JSON responses defensively.
- Check response property casing if a tenant or connector version returns casing variants.
- Verify the agent is published and has topics/actions configured for the expected input.

## Power Automate Flows

Use this when a code app must execute a Power Automate cloud flow from the app.

Important: Microsoft documents flow support as npm CLI only. Flow commands are not available in `pac code`. Keep the app PAC-first for build/push if required, but use `power-apps` for flow discovery/generation.

Prerequisites:

- Initialized code app that can use the npm CLI.
- `@microsoft/power-apps` version that supports flow commands.
- Solution-aware instant cloud flow.
- Flow uses the Power Apps trigger. Scheduled, automated, and instant flows with non-Power Apps triggers are not supported.
- Maker has read access to the flow and underlying connections.
- End users have runtime Dataverse/security permissions needed to invoke the flow.

List flows:

```powershell
power-apps list-flows
power-apps list-flows --search <name>
```

Add a flow:

```powershell
power-apps add-flow --flow-id <flowId>
```

Call a generated flow service:

```ts
import { ApprovalWorkflowService } from './services/ApprovalWorkflowService';

const result = await ApprovalWorkflowService.Run({
  requester: 'Alex',
  amount: 1500,
});
```

Refresh a changed flow by rerunning `add-flow` with the same flow ID. Remove a flow with:

```powershell
power-apps remove-flow --flow-id <flowId>
power-apps remove-flow --flow-name <flowDataSourceName>
```

Deployment note: Microsoft documents flow deployment with `power-apps push`. If the enterprise mandates PAC-first publishing, validate the mixed CLI workflow in a development environment before adopting it as a standard.

## Telemetry, Monitoring, And Diagnostics

Separate three concerns:

- PAC CLI command telemetry.
- Runtime app telemetry.
- Browser/network troubleshooting.

PAC CLI telemetry:

- PAC code commands collect limited command telemetry for reliability and diagnostics.
- Organization policy can use PAC telemetry commands globally.
- For code command-specific telemetry, configure `%USERPROFILE%\.powerapps-cli\userSettings.json` on Windows or `$HOME/.powerapps-cli/userSettings.json` on Linux/macOS.

Windows example:

```json
{
  "enabled": true,
  "consoleOnly": false,
  "outputToConsole": false
}
```

Set `enabled` to `false` to disable remote telemetry. Set `consoleOnly` to `true` to keep telemetry in the terminal. Set `outputToConsole` to `true` when capturing logs for support.

Runtime app telemetry:

Use Azure Application Insights or an enterprise monitoring tool. The app can initialize Application Insights and then provide a logger through `setConfig` so platform metrics such as session load and network load summaries are forwarded.

```ts
import { ApplicationInsights } from '@microsoft/applicationinsights-web';
import { setConfig } from '@microsoft/power-apps/app';

const appInsights = new ApplicationInsights({
  config: { connectionString: '<app-insights-connection-string>' },
});

appInsights.loadAppInsights();

setConfig({
  logger: {
    logMetric: (value) => {
      appInsights.trackEvent({ name: value.type }, value.data);
    },
  },
});
```

Rules:

- Avoid logging personal, confidential, or regulated data.
- Correlate logs with `getContext()` values such as `sessionId`, `appId`, `environmentId`, tenant ID, and user principal name when policy allows.
- Store per-environment telemetry values in Dataverse settings or choose values based on `getContext()`. Do not hard-code production keys casually.
- If CSP blocks telemetry, add the monitoring endpoint to the environment CSP `connect-src` settings.

Browser diagnostics:

- Use DevTools Network filters: `apihub.net` for connector calls and `dynamics.com` for Dataverse calls.
- Check Console for CSP violations, local network access prompts, connector consent errors, and failed generated-service calls.

## Content Security Policy

Use CSP playbooks when apps load external scripts/assets, embed iframes, call APIs, or send telemetry.

Rules:

- CSP is environment-level for code apps.
- Admins can configure CSP in Power Platform admin center under the environment's Product and Privacy + Security settings.
- If a directive's default is not `'none'`, custom sources are appended to defaults; if default is `'none'`, custom values replace it.
- Add telemetry endpoints to `connect-src`.
- Add iframe hosts to `frame-src` and embedding parents to `frame-ancestors` only after security review.
- Use reporting endpoints to detect blocked sources before enforcing stricter policy in production.

## Embedding Code Apps

Use this when a user wants to embed a published code app in a model-driven app, Dynamics 365 page, custom website, or another iframe host.

Collect:

- Published code app play URL.
- Environment ID, app ID, and tenant ID if the URL requires it.
- Host origin that will frame the app, for example a Dynamics 365 org URL or custom domain.
- Any required iframe permissions such as geolocation, microphone, camera, fullscreen, or clipboard-write.

Example iframe:

```html
<iframe
  width="1200"
  height="800"
  src="https://apps.powerapps.com/play/e/<environmentId>/app/<appId>?tenantid=<tenantId>"
  title="Power Apps code app">
</iframe>
```

Rules:

- Only users in the same tenant can access an embedded code app unless a documented tenant access pattern applies.
- Do not represent native desktop/mobile app embedding as supported.
- Add the host origin to CSP `frame-ancestors`; otherwise the browser blocks the iframe.
- If the embedded app needs browser capabilities, include the right iframe `allow` attributes.

## Deployment And ALM

Use this for Dev, Test, UAT, and Prod rollout.

Prerequisites:

- Environment with Dataverse.
- Latest PAC CLI.
- Non-default solution for the app.
- Preferred solution configured where possible.
- Connection references and environment variables for data sources.

PAC-first publish:

```powershell
npm run build
pac code push --environment "<environment-id-or-url>" --solutionName "<solution-unique-name>"
```

ALM rules:

- Save code apps to a preferred or explicit non-default solution.
- Use `--solutionName` when the app must land in a specific solution.
- If already deployed, add the code app to a solution from Power Apps by using Add existing > App > Code app.
- Use Power Platform Pipelines after the app is in a solution to promote Dev to Test to Prod.
- Use connection references and environment variables before promotion.
- Do not rely on Power Platform Git integration or solution packager for code apps because the docs list these as unsupported for code apps.
- Keep source code in normal Git and treat `power.config.json` as source-controlled configuration.

Pre-deployment checklist:

- Confirm target environment and app display name.
- Confirm production/shared-environment approval.
- Run `npm install`, `npm run build`, and available test/lint/typecheck scripts.
- Confirm connector consent/admin consent strategy.
- Confirm DLP policies allow all connectors used by the app.
- Confirm CSP allows required telemetry/API/iframe endpoints.
- Confirm end users have Power Apps Premium and required Dataverse, connector, SharePoint, SQL, flow, and agent permissions.

Post-deployment checklist:

- Open the returned Power Apps URL.
- Verify app load, authentication, and host context.
- Verify connector consent prompts.
- Verify Dataverse/SQL/SharePoint CRUD paths.
- Verify Copilot Studio responses and flow execution if used.
- Verify telemetry events and CSP reports.
- Add sharing through `make.powerapps.com` according to enterprise policy.

## Local Run Notes

When running locally:

- Use `npm run dev` first, then `pac code run` in another terminal when host integration or connector loading is needed.
- Open the `Local Play` URL, not just the raw Vite URL, when the Power Apps host context is required.
- Use the same browser profile as the signed-in Power Platform tenant.
- If Chrome or Microsoft Edge blocks local network access from a public origin to localhost, follow enterprise browser prompts or policy guidance.
- For embedded scenarios, iframe hosts may need `allow="local-network-access"`.

## Publishing Notes

Publishing uploads compiled app assets to Power Platform. The published app can then be played from Power Apps and shared with users based on enterprise policy.

Before publishing:

```powershell
npm install
npm run build
```

Also run project-local scripts when present:

```powershell
npm run lint
npm run test
npm run typecheck
```

Do not publish to production without explicit confirmation. When the user asks to publish, echo the target environment and app display name before running the push command.

For PAC-first projects, publish with:

```powershell
pac code push --environment "<environment-id-or-url>" --solutionName "<solution-unique-name>"
```

After publishing:

- Capture the returned app URL.
- Verify the app opens.
- Verify connector consent and data access behavior for an enterprise user.
- Instruct the user to share or govern the app from `make.powerapps.com`.

## Architecture Summary

Power Apps code app architecture has four main parts:

- The developer's React/TypeScript app.
- The Power Apps client library for code apps.
- Generated models and services for connectors.
- The Power Apps host and `power.config.json` metadata.

At runtime, the Power Apps host handles end-user authentication, app loading, and context messages. The app code uses the client library and generated services to call Power Platform data sources and connectors.

The lifecycle is shown in `../assets/powercodeapps-workflow.mmd`.

## Enterprise Constraints

Apply these constraints in every enterprise workflow:

- Code apps run under Microsoft Entra authentication.
- Published compiled assets are hosted from a publicly accessible endpoint; do not store sensitive data in the app bundle.
- Use Conditional Access for IP or location restrictions rather than relying on IP restrictions for hosted assets.
- Expect DLP, sharing limits, tenant isolation, app quarantine, admin consent policies, and Conditional Access to apply.
- End users need appropriate Power Apps licensing.
- Service principals cannot create or become owners of code apps in the documented limitations.
- Code apps are not supported in Power Apps for Windows.
- Code apps do not support Power Platform Git integration.

## Troubleshooting

`pac` is not recognized:

- Install PAC through the Power Platform Tools VS Code extension, .NET tool, or Windows MSI.
- If installed only through the VS Code extension, run commands from a VS Code PowerShell terminal unless PAC is enabled for other shells.

Authentication points to the wrong tenant or environment:

```powershell
pac auth list
pac auth select --index <profile-index>
pac auth create --environment "<environment-id-or-url-or-name>"
```

`pac code init` fails:

- Confirm code apps are enabled in the environment.
- Confirm the account has permission to create apps.
- Confirm the environment ID or URL is correct.
- Confirm `--appUrl`, `--buildPath`, and `--fileEntryPoint` match the React/Vite project.

Local Play URL fails:

- Use the same browser profile as Power Platform.
- Confirm Vite is still running.
- Check browser local network access prompts or enterprise policy.
- Confirm the local port matches project configuration.

Publish fails:

- Run `npm run build` and resolve TypeScript or Vite errors first.
- Confirm the active Power Platform environment.
- Confirm app ownership and publish permissions.
- Confirm the target solution name, when provided.
- If using PAC-first workflow, confirm `pac code push` is supported by the installed PAC CLI version.

Data source add fails:

- Open `power.config.json` and confirm `environmentId` matches the intended environment. If `region` is missing, use the expected region for the environment, commonly `prod`.
- Run `pac env who` and compare the environment ID with `power.config.json`.
- Run `pac connection list` and confirm the connector API name and connection ID.
- For tabular connectors, run `pac code list-datasets` and `pac code list-tables`; copy exact dataset and table names.
- For connection references, confirm the solution ID and connection reference logical name.
- Confirm DLP allows the connector and the maker has access to the connection.
- If generated service files are stale after a schema change, delete and readd the data source.
- If the command fails with network symptoms such as `fetch failed`, `ETIMEDOUT`, `ENOTFOUND`, or `ECONNRESET`, validate corporate proxy/firewall rules and Power Platform endpoint access.
- Use the same account in browser and PAC CLI to confirm the user can access the Dataverse environment, SharePoint site, SQL connection, or target connector.

SQL calls fail:

- Confirm the SQL connector connection is healthy in Power Apps.
- Confirm the dataset name matches the server/database shown by PAC.
- Confirm table names are schema-qualified and bracketed when PAC lists them that way.
- Confirm stored procedure parameters and result sets match the generated service.
- Check gateway, firewall, and SQL permissions if the connector can list metadata but runtime calls fail.

SharePoint calls fail:

- Confirm the dataset is the SharePoint site URL and the table is the list name.
- For list names with spaces, try the URL-encoded list name shown by PAC.
- Remove generated internal `#` properties from create/update payloads.
- Send expanded objects for choice, lookup, and person/group columns.
- Confirm the signed-in user has list permissions.

Copilot Studio calls fail:

- Confirm the `shared_microsoftcopilotstudio` connection exists and is added to the app.
- Confirm the agent is published.
- Copy the agent name exactly from the Web app channel connection string.
- Use `ExecuteCopilotAsyncV2` for synchronous results.
- Check for `lastResponse`, `responses`, and casing variations in the returned payload.

Power Automate flow calls fail:

- Confirm the project uses the npm CLI flow commands; `pac code` does not provide flow commands.
- Confirm the flow is solution-aware and uses the Power Apps trigger.
- Confirm the maker has access to the flow and underlying connections.
- Re-run `power-apps add-flow --flow-id <flowId>` after flow input/output or connection changes.
- Confirm end users have required environment and Dataverse permissions at runtime.

Telemetry or App Insights does not show events:

- Confirm the app initializes the monitoring SDK once.
- Confirm `setConfig` receives a logger with `logMetric`.
- Confirm CSP allows telemetry ingestion endpoints in `connect-src`.
- Query Application Insights `customEvents` for `sessionLoadSummary` and `networkRequest`.
- Check that telemetry values do not contain sensitive data before expanding logging.

Corporate proxy or Zscaler issues:

- Symptoms include `fetch failed`, empty request failures, TLS/certificate chain errors, or commands working off VPN but failing on the corporate network.
- Ask the network/security team to allow PAC CLI and Node.js HTTPS traffic to required Microsoft Power Platform endpoints.
- If SSL inspection is required, configure Node.js to trust the corporate root CA using `NODE_EXTRA_CA_CERTS` according to enterprise policy.
- Never commit proxy certificate paths or TLS workarounds into project scripts.
- Avoid `NODE_TLS_REJECT_UNAUTHORIZED=0`. Use it only as a short-lived diagnostic if security policy explicitly permits it, then remove it immediately.
- Collect escalation data before filing support requests: `pac --version`, `node --version`, OS/shell, sanitized command, sanitized error, redacted `power.config.json`, and relevant proxy certificate details.

## Prompt Patterns For VS Code Users

Good user prompts for this skill:

- "Use $flux-powercodeapps to scaffold a PAC-first React Power Apps code app named Expense Review in my current VS Code workspace."
- "Use $flux-powercodeapps to convert this React/Vite app into a PAC code app and publish it to my dev environment."
- "Use $flux-powercodeapps to add a Dataverse action to this code app."
- "Use $flux-powercodeapps to connect this app to Dataverse table accounts and build typed CRUD UI."
- "Use $flux-powercodeapps to connect this app to Azure SQL table [dbo].[MobileDeviceInventory] and a stored procedure."
- "Use $flux-powercodeapps to connect this app to a SharePoint list with choice, lookup, and person fields."
- "Use $flux-powercodeapps to connect this app to a published Copilot Studio agent."
- "Use $flux-powercodeapps to add a Power Automate flow and explain the npm CLI requirement."
- "Use $flux-powercodeapps to configure Azure Application Insights and CSP for runtime telemetry."
- "Use $flux-powercodeapps to prepare an ALM plan with connection references, environment variables, solutionName, and pipelines."
- "Use $flux-powercodeapps to diagnose why Local Play is failing in Edge."
- "Use $flux-powercodeapps to prepare production publishing commands, but do not push yet."

## Agent Output Checklist

When finishing a task, include:

- Files created or changed.
- Commands run.
- Commands the user still needs to run, if credentials or tenant prompts prevented execution.
- Target environment and app display name, if known.
- Data source, connection reference, SQL, SharePoint, Copilot Studio, flow, telemetry, and CSP identifiers used or still needed.
- Build and publish status.
- Returned Power Apps URL, if a publish command succeeded.
- Any enterprise risks or approvals still needed.
