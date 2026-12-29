# Admin Updates Agent

<img src="icon.png" alt="Admin Updates Agent icon" width="180">

A Copilot Studio agent for Microsoft 365 and Azure administrators. Ask about a specific product, investigate a change across sources, build an HTML dashboard, or optionally run a weekly report from Power Automate.

This is an independent community reference implementation. It is not developed, endorsed, or supported by Microsoft.

## What it does

- Search tenant Message Center posts and Service Health incidents or advisories.
- Search public Microsoft 365 Roadmap items and Azure Updates.
- Find official Microsoft Learn documentation, limitations, and remediation guidance.
- Correlate public changes with tenant evidence without confusing their authority.
- Produce an on-demand briefing in chat for the products and time range you ask for.

The agent does not create schedules, save subscriptions, or post to Teams. Only the explicit weekly send task can use the optional email tool. Power Automate owns the schedule.

Product choices apply to the conversation. They are not saved as subscription preferences across conversations. No product selection is required before chatting.

## Examples

- "What changed for Microsoft Teams in the last seven days?"
- "Show admin-impact updates across all products this week."
- "Is this roadmap feature rolling out to our tenant?"
- "Find the documented prerequisites and known issues for this change."

An all-products request means no product filter, not a guarantee that a source returned every record. The agent should state its date range, source coverage, and any limitations.

## Routing evaluations

Use the [25 natural-language test cases](evals/routing-test-set.csv) to check that ordinary admin questions reach the right sources without naming a server. The [capability expectations](evals/routing-expectations.csv) cover single-source lookups, combined investigations, past-dated roadmap verification, clarification, and unsupported delivery requests.

See [evaluation setup](SETUP-CURRENT.md#evaluate-natural-language-routing) for import instructions and actual tool-trace checks. Response quality alone does not prove correct tool routing.

## Set up the current agent

Follow the [manual setup guide](SETUP-CURRENT.md). It includes the [exact agent instruction text](AGENT-INSTRUCTIONS.md), links to Microsoft's instructions for all three MCP servers, and instructions for [calling the agent from Power Automate](SETUP-CURRENT.md#optional-weekly-report-workflow). No new connector exports, connection references, solution packages, or workflow artifacts are needed.

## Chat evidence routing

```mermaid
flowchart LR
    User[Administrator in chat] --> Agent[Admin Updates Agent]
    Agent --> ITAdmins[Microsoft MCP Server for IT Admins]
    Agent --> Release[Release Communication Server]
    Agent --> Learn[Microsoft Learn Docs MCP Server]
    ITAdmins --> Tenant[Message Center and Service Health]
    Release --> Public[Microsoft 365 Roadmap and Azure Updates]
    Learn --> Docs[Official documentation]
    Agent --> Answer[Source-attributed answer in chat]
```

| Source | Evidence role |
| --- | --- |
| Microsoft MCP Server for IT Admins | Tenant communications and service health |
| Release Communication Server | Public releases and roadmap timing |
| Microsoft Learn Docs MCP Server | Documented behavior, prerequisites, known issues, and procedures |

Public information alone does not prove tenant impact. Source IDs, dates, status, links, and conflicts stay visible.

### HTML architecture view

**[View the architecture dashboard](https://saurabhkoshta.github.io/Admin-Updates-Agents/)** for evidence routing, examples, and the manual setup checklist.

The dashboard source is [docs/index.html](docs/index.html). GitHub's file browser shows HTML as source code, so use the live link above. It is served by GitHub Pages from the `docs/` folder on `main`.

## Repository layout

| Path | Contents |
| --- | --- |
| `SETUP-CURRENT.md` | Manual setup and optional weekly report workflow |
| `AGENT-INSTRUCTIONS.md` | Current agent instructions to copy into Copilot Studio |
| `settings.mcs.yml` | Current instruction block in the existing public YAML; other settings are not a tenant export |
| `behaviors/cross-source-investigation/` | Cross-source investigation behavior |
| `behaviors/copilot-exec-dashboard/` | Dashboard skill instructions and reference text |
| `capabilities/tools/` | Existing chat-only MCP tool bindings, not used by the manual setup |
| `connectors/` | Existing sanitized chat-only connector definitions |
| `infrastructure/connections/` | Existing chat-only connection reference mappings |
| `settings/` | Additional Copilot Studio settings |
| `docs/` | HTML architecture dashboard |
| `evals/` | Natural-language routing evaluation CSV, capability expectations and local validation |

## Security and contributions

Require Microsoft sign-in and restrict access to approved administrators. If you configure **Agent author authentication**, agent users share the connection's data access, not their individual tenant permissions. Create your own connections using the [MCP setup steps](SETUP-CURRENT.md#2-connect-the-three-mcp-servers).

Read [SECURITY.md](SECURITY.md) before deployment and [CONTRIBUTING.md](CONTRIBUTING.md) before making changes.

## License

Licensed under the [MIT License](LICENSE).
