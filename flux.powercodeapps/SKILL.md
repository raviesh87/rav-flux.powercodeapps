---
name: flux-powercodeapps
description: Build, run, integrate, monitor, and publish PAC-first React-based Power Apps code apps for enterprise Power Platform users. Use when Codex needs to scaffold a Power Apps code app in VS Code, configure PAC CLI or pac code commands, authenticate to a Power Platform environment, add Dataverse, SQL, SharePoint, custom connector/custom API, Copilot Studio, or Power Automate integrations, configure telemetry or Azure Application Insights, embed code apps in iframes, troubleshoot data-source/proxy issues, run locally, build, publish, deploy to Power Platform, or prepare enterprise-ready guidance for app sharing, ALM, CSP, connection references, environment variables, and production governance.
---

# PowerCodeApps

Use this skill to help enterprise developers create PAC-first React-based Power Apps code apps from VS Code, run them locally, and publish them to Power Platform.

## Resource Map

- Read `doc/powercodeapps-guide.md` when creating, updating, integrating, monitoring, embedding, running, publishing, or troubleshooting a code app project. It contains the detailed playbooks for Dataverse, SQL, SharePoint, custom APIs/connectors, Copilot Studio, Power Automate flows, telemetry, CSP, iframe embedding, proxy troubleshooting, and ALM.
- Read `doc/powercodeapps-guidelines.txt` before making enterprise-impacting choices about environments, authentication, secrets, data connections, connection references, publishing, sharing, telemetry, ALM, or production readiness.
- Reference `assets/powercodeapps-workflow.mmd` when the user asks for a visual workflow or when documenting the project lifecycle.

## Example Invocation Prompts

Users can invoke this skill from VS Code or Codex-compatible surfaces with prompts like:

- `Use $flux-powercodeapps to scaffold a PAC-first React Power Apps code app named Expense Review in this workspace.`
- `Use $flux-powercodeapps to connect this code app to Dataverse table accounts and build typed CRUD UI.`
- `Use $flux-powercodeapps to connect this app to Azure SQL table [dbo].[MobileDeviceInventory] and a stored procedure.`
- `Use $flux-powercodeapps to connect this app to a SharePoint list with choice, lookup, and person fields.`
- `Use $flux-powercodeapps to connect this app to a published Copilot Studio agent.`
- `Use $flux-powercodeapps to add a Power Automate flow and explain any npm CLI requirement.`
- `Use $flux-powercodeapps to configure Azure Application Insights, CSP, and runtime telemetry.`
- `Use $flux-powercodeapps to prepare Dev/Test/Prod deployment commands with solutionName, connection references, environment variables, and pipelines.`
- `Use $flux-powercodeapps to troubleshoot PAC data-source, browser Local Play, proxy, or CSP issues.`

## Deliverables This Skill Can Produce

- A scaffolded React/Vite Power Apps code app project with PAC-first initialization commands.
- PAC and npm CLI command sequences for auth, local run, data-source setup, build, publish, and diagnostics.
- Generated or edited React/TypeScript UI, service wrappers, and usage examples for generated connector services.
- Data integration plans for Dataverse, SQL, SharePoint, custom connectors/APIs, Copilot Studio, and Power Automate flows.
- Telemetry and monitoring setup guidance for PAC telemetry, Azure Application Insights, `setConfig`, CSP, and browser diagnostics.
- Deployment and ALM plans for Dev/Test/Prod, solutions, connection references, environment variables, Power Platform Pipelines, and post-publish verification.
- Troubleshooting reports with missing IDs, permissions, network/proxy issues, unsupported features, and user/admin actions.

## Command Choice

- Default to a PAC-first workflow for this skill: use `pac auth`, `pac code init`, `pac code run`, and `pac code push`.
- Still tell the user that Microsoft documentation marks `pac code` as preview and says the `@microsoft/power-apps` npm CLI is the newer path intended to replace `pac code` commands.
- Use PAC CLI for connector data sources, Dataverse tables, SQL tables/stored procedures, SharePoint lists, Copilot Studio connector data sources, connection references, and publishing.
- Use the npm CLI path when the user asks for the current Microsoft-recommended CLI path, the existing project already uses `power-apps`, PAC commands are unavailable, or the requested feature is npm-only.
- Treat Power Automate flow commands and Dataverse action/function generation as npm CLI features. Do not claim `pac code` supports them.

## Required Context

Collect or infer these values before generating commands or files. Do not invent tenant, environment, app, connection, or solution identifiers.

- App display name and local folder name.
- Target Power Platform environment ID, URL, unique name, or friendly name.
- Tenant and cloud context when sovereign cloud or multi-tenant access matters.
- Whether code apps are enabled in the target environment.
- Preferred CLI path, defaulting to PAC-first unless the user chooses npm CLI.
- Local dev port, if the default Vite port is not acceptable.
- Solution name for publishing, if enterprise ALM requires one.
- Data sources, connector API names, connection IDs, connection references, and solution IDs.
- Dataverse table logical names, desired CRUD operations, metadata needs, and action/function names.
- SQL server, database, dataset name, schema-qualified table names, stored procedures, and gateway requirements if applicable.
- SharePoint site URLs, list names, choice/lookup/person columns, and unsupported operations such as permissions or document-processing APIs.
- Custom connector API name, backend API host, authentication model, and API Management requirements.
- Copilot Studio connection ID, published agent name, expected message shape, and response parsing requirements.
- Power Automate flow ID, solution ownership, Power Apps trigger use, access to underlying connections, and whether the project can use npm CLI for flow commands.
- Telemetry target, Application Insights connection string handling, CSP requirements, and whether PAC CLI telemetry should be remote, console-only, or disabled.
- Iframe host origin, frame permissions, tenant access model, and CSP `frame-ancestors` needs for embedding.
- Corporate proxy, Zscaler, firewall, and certificate trust constraints when PAC or Node commands fail with network errors.
- Whether the operation may publish to a shared or production environment.

## Integration Routing

- For generic connectors, run `pac connection list`, collect the API name and connection ID, then use `pac code add-data-source`.
- For tabular SQL or SharePoint, discover datasets/tables with `pac code list-datasets` and `pac code list-tables`, then add the table with `pac code add-data-source -a <apiId> -c <connectionId> -d <datasetName> -t <tableName>`.
- For SQL stored procedures, discover them with `pac code list-sql-stored-procedures`, then add them with `pac code add-data-source -a shared_sql -c <connectionId> -d <datasetName> -sp <storedProcedureName>`.
- For Dataverse tables, use `pac code add-data-source -a dataverse -t <table-logical-name>`.
- For Copilot Studio agents, add the `shared_microsoftcopilotstudio` connector with PAC, then call the generated service with the published agent name.
- For Power Automate flows, switch to the npm CLI commands `power-apps list-flows`, `power-apps add-flow`, and generated flow services. Warn that these commands are not available in `pac code`.
- For telemetry, distinguish PAC CLI command telemetry from app runtime telemetry. Use `userSettings.json` for PAC code telemetry and use Azure Application Insights or another logger for runtime app metrics.

## Operating Workflow

1. Read the relevant bundled resource before acting: use the guide for implementation details and the guidelines for enterprise policy decisions.
2. Collect missing identifiers and approvals. Never invent tenant, environment, solution, app, connector, connection, table, list, stored procedure, flow, agent, telemetry, or CSP values.
3. Choose the CLI path. Default to PAC-first, but switch to npm CLI for documented npm-only features such as Power Automate flows and Dataverse action/function generation.
4. Generate or update commands and code using the existing project structure. Prefer generated services over handwritten connector HTTP calls.
5. Run safe local validation where possible. Do not publish to production or shared environments without explicit confirmation.
6. Report the deliverables, commands run, commands still requiring user auth/admin action, verification status, and remaining enterprise risks.

## PAC-First Standard Workflow

1. Verify prerequisites from a VS Code terminal:

   ```powershell
   node --version
   npm --version
   git --version
   pac
   pac auth list
   ```

2. Authenticate to the right Power Platform environment when needed:

   ```powershell
   pac auth create --environment "<environment-id-or-url-or-name>"
   pac auth list
   pac auth select --index <profile-index>
   ```

3. Scaffold the React/Vite app, then install dependencies:

   ```powershell
   npx degit github:microsoft/PowerAppsCodeApps/templates/vite <app-folder>
   Set-Location <app-folder>
   npm install
   ```

4. Initialize the Power Apps code app with PAC:

   ```powershell
   pac code init --displayName "<app-display-name>" --environment "<environment-id-or-url>" --appUrl "http://localhost:5173" --buildPath "dist" --fileEntryPoint "index.html"
   ```

5. Run locally. Keep the Vite server running in one terminal:

   ```powershell
   npm run dev
   ```

   In another VS Code terminal, run PAC local support when connector loading or host integration is needed:

   ```powershell
   pac code run --appUrl "http://localhost:5173" --port 5173
   ```

   Open the local play URL in the same browser profile used for the Power Platform tenant.

6. Build and publish:

   ```powershell
   npm run build
   pac code push --environment "<environment-id-or-url>" --solutionName "<solution-unique-name>"
   ```

   Capture the returned Power Apps URL and tell the user where to review, play, share, or inspect the app in `make.powerapps.com`.

## Modern Npm CLI Alternative

Use this path when the user asks for the newer Microsoft CLI path or the project already uses `power-apps`:

```powershell
npx degit github:microsoft/PowerAppsCodeApps/templates/vite <app-folder>
Set-Location <app-folder>
npm install -g @microsoft/power-apps
npm install
power-apps init --display-name "<app-display-name>" --environment-id <environment-id>
npm run dev
npm run build
power-apps push
```

Adjust all IDs, URLs, ports, build paths, entry points, and solution names to match the project.

## Enterprise Safety

- Confirm before publishing to production or a shared environment.
- Keep secrets, tokens, connection strings, and sensitive business data out of bundled React assets.
- Use managed data sources and connectors so data is retrieved after Microsoft Entra authentication and authorization.
- Respect Conditional Access, DLP, tenant isolation, sharing limits, and licensing requirements.
- Note that code apps do not support Power Platform Git integration; use normal source control and solution/ALM practices around the code app project.
- End users who run code apps need appropriate Power Apps licensing.
- If the browser blocks local access to `localhost`, guide the user through browser local network access prompts or enterprise browser policy review.

## Verification Checklist

Before declaring a project ready, verify:

- The skill package itself passes `quick_validate.py`.
- The local project has `node`, `npm`, `git`, and `pac` available when using PAC-first commands.
- The target Power Platform environment has code apps enabled and the user has create/publish permissions.
- `pac auth list` and `pac auth select` point to the intended tenant and environment.
- Required data-source IDs are real: connector API name, connection ID, connection reference, solution ID, dataset, table, list, stored procedure, flow ID, or agent name.
- The app does not store secrets, tokens, connection strings, private keys, or sensitive data in React-bundled assets.
- Build and project checks pass:

```powershell
npm install
npm run build
```

Also run any project-local lint, format, test, or type-check scripts present in `package.json`.

After publishing, verify:

- The returned Power Apps URL opens for the target user profile.
- Dataverse, SQL, SharePoint, custom connector, Copilot Studio, or flow calls work for intended users.
- Consent, DLP, Conditional Access, licensing, and tenant restrictions behave as expected.
- Telemetry reaches the intended destination and CSP does not block required endpoints.
- The app is in the correct solution and ready for sharing or pipeline promotion.
