# Data safety for reusable skills and generated dashboards

## Separate package safety from artifact authorization

The reusable skill must contain no generated dashboard, source dataset, tenant identifier,
customer record, account list, confidential screenshot, internal URL, token, credential, or
proprietary metric value.

A generated dashboard is a separate artifact. It may contain tenant-local information only
within the authorization and intended recipient scope established for that generation.

## Tenant-local workflow

When each customer runs the agent in its own tenant:

1. Retrieve only information available to the signed-in user and connected tools.
2. State the tenant-local recipient scope when the dashboard includes tenant records.
3. Use tenant source URLs and record details when needed by that tenant's authorized
   administrators.
4. Do not copy one tenant's data, IDs, names, URLs, thresholds, or source payloads into the
   reusable skill, examples, logs, caches, or another customer's output.
5. Do not use hidden source arrays, comments, metadata, or scripts to include fields omitted
   from the visible dashboard.

## External or broader sharing

If the requested recipients extend beyond the authorized tenant-local scope, establish an
explicit field and record allowlist. Remove excluded data from visible markup, JavaScript,
tooltips, audit panels, flyouts, comments, and source metadata.

Never infer that renaming IDs or replacing customer names is sufficient anonymization.

## Package release scan

Reject or remove from the skill package:

- Generated dashboards and source HTML
- CSV, XLSX, JSON, JSONL, screenshots, or pasted source extracts
- Names, emails, tenant IDs, account IDs, record IDs, or internal URLs
- Tokens, credentials, connection details, or copied tool payloads
- Live URLs that encode customer or tenant context
- Proprietary targets, thresholds, business rules, or realistic sample records
- Cache, bytecode, temporary output, or test fixtures derived from real data

Synthetic examples are allowed only when explicitly synthetic and clearly generic.

## Generated artifact scan

Before delivery, inspect the HTML for:

- `fetch`, `XMLHttpRequest`, WebSocket, `sendBeacon`, analytics, and telemetry
- External script, stylesheet, font, image, or CDN references
- Credentials, tokens, connection strings, or copied authentication state
- Hidden fields or comments containing excluded information
- Recipient-inappropriate tenant details

Generated tenant-local dashboards may contain no remote code dependencies even when source
records contain links that authorized recipients can follow.
