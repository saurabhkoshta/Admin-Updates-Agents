# Contributing

## Before opening a change

- Use a development Power Platform environment.
- Pull the latest agent state before editing.
- Keep `.mcs/`, tokens, connection state, and local environment files out of Git.
- Keep local editor MCP configuration (`.mcp.json` and `.vscode/`) out of Git. Work IQ is for local VS Code use, not an agent dependency.
- Do not commit tenant data, user destinations, credentials, or raw tool output.
- Preserve the evidence roles defined in `settings.mcs.yml` and the behavior skills.

## Making changes

Keep changes focused and use the existing Copilot Studio YAML structure. Generated schema names, connector IDs, and connection references must remain internally consistent. Avoid hand-editing one generated identifier without updating every dependent reference.

Behavior changes should preserve these guarantees:

- Tenant impact comes only from Microsoft MCP Server for IT Admins.
- Public roadmap information does not prove tenant availability.
- Microsoft Learn provides documentation, not tenant applicability.
- Conflicting source values remain visible and attributed.
- The agent does not save subscriptions, schedule work, or post to Teams. Only the explicit weekly send task can use the optional email tool. Document workflow setup without committing exports.
- Product scope is conversational. Do not claim to save preferences across conversations.
- Any administrator can request a specific product or all products without subscribing.
- Briefings state the reporting window and source limitations. Do not claim exhaustive coverage without evidence.

## Validation

Before submitting a pull request:

1. Validate the workspace with the Copilot Studio extension.
2. Review the extension's local-to-remote changes.
3. Test the affected behavior in a development agent.
4. Confirm no `.mcs/` files or credentials are staged.
5. Keep the copyable agent instructions in sync with the public instruction block in `settings.mcs.yml`.
6. Describe any required connection or model changes in the pull request.

For routing or evaluation changes, run the local CSV validator and verify actual tool use against the paired routing expectations as described in the [manual setup guide](SETUP-CURRENT.md#evaluate-natural-language-routing). Keep prompts independent of server names. Record runtime routing failures separately from connection failures, and never commit tenant-specific responses or raw tool traces.

Do not publish a test agent that is shared with production users.
