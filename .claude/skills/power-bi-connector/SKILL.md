---
name: power-bi-connector
description: Connect, fix or remove the Power BI (Microsoft Fabric) MCP connector in Claude. Use when the user wants to connect Claude to Power BI, hits AADSTS700016 / "application not found in directory", or wants to remove the connector.
---

# Power BI connector (Microsoft Fabric MCP)

Server URL: `https://api.fabric.microsoft.com/v1/mcp/powerbi`
The user signs in with a company Microsoft account (Power BI Online).

## Key facts
- Claude cannot add, remove or sign in to connectors from a cloud session. The user does it at https://claude.ai/customize/connectors, then starts a NEW session (connectors are read at session start).
- Tools that appear once connected: GetSemanticModelSchema, GenerateQuery, ExecuteQuery, GetReportMetadata.

## Connect
1. https://claude.ai/customize/connectors -> Add custom connector -> paste the URL above (or use the directory listing).
2. Open Advanced settings and leave OAuth Client ID / Secret BLANK.
3. Connect, sign in with the company Microsoft account.
4. Start a new session.

If the "Finish connecting a connector?" page appears, only click Continue if the user started the connection themselves.

## Known error: AADSTS700016 "Application 'sales_enquiry' was not found in the directory"
Cause: a non-GUID value (here `sales_enquiry`) was typed into the OAuth Client ID field. Entra client IDs are GUIDs.
Fix: remove the connector, re-add it with Client ID blank. If a client ID is then required, the company IT admin must create an Entra app registration and give the Application (client) ID (GUID); the redirect URI is the one shown on Claude's connector form.
Other blockers: admin consent required ("Admin approval required"), or the Fabric admin has not enabled MCP/API access for the tenant. Send IT the Request ID and Correlation ID from the Microsoft error page.

## Remove
1. https://claude.ai/customize/connectors -> Power BI -> Disconnect/Remove.
2. Optional: revoke Microsoft-side access at https://myapps.microsoft.com (admin may control it in Entra enterprise apps).
