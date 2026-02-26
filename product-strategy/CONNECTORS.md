# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user connects in that category. For example, `~~project tracker` might mean Asana, Linear, Jira, or any other project tracker with an MCP server.

Plugins are tool-agnostic — they describe workflows in terms of categories rather than specific products.

## Connectors for this plugin

This plugin works standalone with no external tool connections required. All strategy frameworks, analysis, and deliverables are generated using Claude's built-in capabilities plus web search.

However, the plugin can be enhanced by connecting these optional tools:

| Category | Placeholder | Options |
|----------|-------------|---------|
| Analytics | `~~analytics` | Amplitude, Mixpanel, PostHog, Google Analytics |
| CRM | `~~crm` | Salesforce, HubSpot, Pipedrive |
| Project tracker | `~~project tracker` | Linear, Asana, Jira, Monday |
| Docs | `~~docs` | Google Docs, Notion, Confluence |

When analytics or CRM tools are connected, the `/pmf-assessment` and `/growth-model` commands can pull real metrics instead of relying on manually provided data.
