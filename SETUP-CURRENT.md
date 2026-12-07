# Set up the Admin Updates Agent

Recreate the current agent in your own Copilot Studio environment. The instructions are reusable; set up your own tools, identities, and workflow. No solution import is required.

## 1. Create the agent and add the instructions

1. Create **Admin Updates Agent** in Copilot Studio with generative orchestration. Choose an available model and require Microsoft authentication. Keep access limited to approved administrators.
2. Copy [the full agent instructions](AGENT-INSTRUCTIONS.md) into the agent's instructions. Use the instruction editor's Power Fx expression support for the current-date expression. Test that the agent resolves the date at runtime, rather than treating the expression as literal text.
3. Add [Cross-Source Investigation](behaviors/cross-source-investigation/SKILL.md) and [Shareable Dashboard Builder](behaviors/copilot-exec-dashboard/SKILL.md). Follow [Microsoft's skill upload guide](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing). For the dashboard skill, place `SKILL.md` at the root of the ZIP and include its `references/` folder with the four Markdown files. Do not include generated YAML metadata. Confirm that the agent can select the dashboard skill when requested.

## 2. Connect the three MCP servers

Follow [Add an existing MCP server to a Copilot Studio agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent). Create connections in the target environment; do not reuse exported IDs, URLs specific to another tenant, or credentials. Where a server guide shows VS Code, use it for the server prerequisites and settings, not for Copilot Studio OAuth callback configuration.

| Name used in the instructions | Setup and evidence role |
| --- | --- |
| `MCP-Server-for-Enterprise` | [Microsoft MCP Server for IT Admins](https://learn.microsoft.com/en-us/graph/mcp-server/get-started?tabs=vscode) is Microsoft's successor to the Enterprise server. Follow its registration and migration guidance, but do not assume the managed endpoint is a drop-in replacement: its [documented scope](https://learn.microsoft.com/en-us/graph/mcp-server/overview) does not list Message Center or Service Health. For this agent, connect an organization-approved MCP endpoint that exposes those read operations. The [Microsoft Graph service communications guide](https://learn.microsoft.com/en-us/graph/api/resources/service-communications-api-overview?view=graph-rest-1.0) documents the operations and permissions. If you do not have such an endpoint, tenant lookups are not configured. |
| `Release Communication Server` | [Microsoft Release Communications MCP Server](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/mrc-mcp?view=o365-worldwide) for public roadmap and Azure Updates records. Use the server URL and authentication guidance in the article. |
| `Microsoft Learn Docs MCP Server` | [Microsoft Learn MCP Server](https://learn.microsoft.com/en-us/training/support/mcp) for official documentation, prerequisites, known issues, and remediation. Use the published endpoint and authentication requirements. |

Configure only the read operations needed by the agent. If you use agent-author authentication, every authorized caller can access data available to that shared identity. Limit what the connection can read and test with an approved user and a nonmember before sharing. See the [security policy](SECURITY.md).

Test a tenant Message Center or Service Health lookup, a public release lookup, and an official documentation lookup. Then test a past-dated roadmap item and confirm the agent checks tenant and Microsoft Learn evidence before describing its current state. Inspect the tool activity as well as the answer.

### Evaluate natural-language routing

1. In your development agent, open **Evaluate > New evaluation > Single response** and upload only the [routing test set](evals/routing-test-set.csv). The [routing expectations](evals/routing-expectations.csv) are a rubric, not an import file.
2. Use **General quality** to assess the answer and **Capability use** to check the required sources. Inspect the run trace for the operation and query target, including conditional searches for past-dated roadmap items. For forbidden sources, confirm no call was made.
3. Keep routing failures distinct from permission or connection failures. An empty result can be valid if the query was correct and the response states the limitation. Do not publish tenant-specific evaluation results or raw traces.

From the repository root, check the CSV files before importing:

```powershell
.\evals\Test-RoutingEvalSet.ps1 -TestSetPath .\evals\routing-test-set.csv -ExpectationsPath .\evals\routing-expectations.csv
```

## Optional weekly report workflow

Power Automate invokes the agent. The agent doesn't create the recurrence. For chat or report preparation without email, leave the email tool disconnected.

1. Start with a manual cloud flow in the target environment. Add the [Microsoft Copilot Studio connector](https://learn.microsoft.com/en-us/connectors/microsoftcopilotstudio/) action **Execute Agent and wait**. Select the published agent and the matching environment. Use an authorized connection. Leave **Conversation ID** unset so each run starts fresh.
2. Set **Message** to the requested report scope and put the task marker on its first nonempty line. Start with `PREPARE_COPILOT_WEEKLY_REPORT` to test report generation without delivery. The task markers and behavior are from the agent instructions; the message below is a reusable example, not an export of an existing flow.

   ```text
   PREPARE_COPILOT_WEEKLY_REPORT
   Prepare an executive dashboard for Microsoft 365 Copilot administrators for
   [start inclusive] through [end exclusive] in [time zone]. Replace these
   placeholders with resolved values before invoking the agent.
   Cover relevant public releases, authorized tenant communications, and supporting
   Microsoft Learn guidance. Separate the evidence types, include source links,
   and clearly label incomplete retrievals. Validate a self-contained HTML file.
   ```

3. Verify that the intended runtime can create and return a real `.html` file. Inspect the agent's result and the file itself. The connector's documented `lastResponse` and `responses` fields are text; do not treat them as attachment bytes or assume a file generated in interactive chat can be passed to a tool in a flow run.
4. For delivery, add [Office 365 Outlook **Send an email (V2)**](https://learn.microsoft.com/en-us/connectors/office365/#send-an-email-v2) to the **agent**, not as a second send action in the flow. Configure the approved sender and recipient scope. Use the generated file's actual name and content as attachment inputs. Restrict agent access to callers allowed to send, or use a separately access-controlled deployment for sending. A task marker alone does not authorize a caller or recipient.
5. Test the same message with `SEND_COPILOT_WEEKLY_REPORT` as the first line and an approved test recipient. Confirm that the generated attachment opens, the run shows connector acceptance, and the test recipient actually received it. If the runtime cannot supply attachment content or validate the file, keep email and recurrence off. Disable automatic retries of the send-capable invocation where available; do not replay a run with an uncertain delivery outcome. Use run history to inspect failures, and do not mistake connector acceptance for inbox delivery.
6. Once validated, configure a [scheduled cloud flow](https://learn.microsoft.com/en-us/power-automate/run-scheduled-tasks) with **Recurrence**, interval `1`, and frequency `Week`. Set the approved day, time, and time zone. Supply the exact reporting boundaries and time zone in each invocation. Keep recipients and tenant data out of the repository.
