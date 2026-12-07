---
name: shareable-dashboard-builder
description: Builds polished, self-contained executive HTML dashboards from authorized user, file, or tenant data, with dynamic KPIs, synchronized filters, accessible tabs and charts, drilldowns, strategy views, calculation audits, and validation. Use for building or updating interactive HTML dashboards, especially reusable tenant-local dashboards.
---

# Shareable Dashboard Builder

Create a dashboard that is grounded in the supplied data and tailored to the requested
audience. Do not assume a product, schema, time zone, date range, metric, threshold,
classification, or source system.

## Activation and inputs

When activated:

1. Identify the output filename, intended audience, decisions to support, data sources,
   measures, dimensions, filters, reporting period, time zone, freshness expectation,
   data classification, and intended recipient scope.
2. Inspect only data available through the current authorized conversation, workspace,
   uploaded files, or connected tools. For tenant-local generation, tenant data may be
   embedded in the output when the signed-in user is authorized for it. Never copy that
   data, tenant identifiers, record IDs, URLs, or screenshots into the reusable skill.
3. Read `references/input-contract.md`, `references/design-system.md`, and
   `references/data-safety.md` before transforming data. Use
   `references/validation-checklist.md` before delivery.
4. Inventory every input and classify fields as identifier, dimension, date, measure,
   narrative, source, or sensitive. Record source provenance, extraction time, and
   freshness. Never infer a field's meaning from its name alone when a definition is
   materially ambiguous.
5. Ask one focused question only when a missing audience, output scope, measure definition,
   reporting period, join key, or other decision-critical input prevents reliable work.
   When a reasonable non-material assumption is used, state it in the audit view.

## Data preparation

1. Normalize dates, numbers, units, categories, and missing values without silently changing
   source meaning.
2. Reconcile joins and displayed totals. Detect duplicate identifiers, orphaned foreign keys,
   conflicting records, incompatible denominators, missing values, zero denominators, and
   overlapping date ranges.
3. Calculate every displayed metric deterministically from the current filtered dataset.
   Record its name, unit, numerator, denominator, aggregation, time window, exclusions,
   source, as-of date, and classification as observed, derived, target, projection, or
   recommendation.
4. Never hard-code row counts, totals, dates, thresholds, product scope, tenant details,
   statuses, themes, or recommendations in the dashboard template. Populate them from
   the input or derive them at render time.
5. Do not invent data, targets, forecasts, customer names, account lists, priorities, or
   strategic facts. Synthetic demonstration data requires explicit user approval and a
   visible synthetic-data label.

## Dashboard design

1. Build only views justified by the data and user decision. Preferred conditional views:
   - Executive Overview for grounded KPIs, distributions, exceptions, and decisions
   - Strategy for evidence-based actions, priorities, deadlines, and ownership
   - Entity Explorer for searchable, sortable, filterable records
   - Inspect or Trends when source data supports drilldown or temporal comparison
   - Audit for formulas, lineage, freshness, assumptions, exclusions, and quality flags
2. Keep KPI cards, charts, tables, filters, drilldowns, and strategy content synchronized to
   one filter state. Show active filters and provide a visible reset action.
3. Use accessible tab navigation, keyboard-operable sortable tables, labelled controls,
   focus-managed flyouts, Escape-to-close behavior, focus return, readable chart labels,
   reduced-motion support, and no color-only meaning.
4. Use responsive layouts that remain usable at narrow widths. Preserve existing tabs,
   interactions, and business definitions when revising a dashboard unless the user
   explicitly asks to remove them.
5. Show fresh-data warnings when the source age exceeds the user's requested threshold.
   If no threshold is supplied, show the source as-of date without inventing one.

## Artifact requirements

1. Produce one portable `.html` file with inline CSS and JavaScript unless the user
   explicitly requests another artifact.
2. Do not load remote fonts, scripts, stylesheets, images, analytics, telemetry, CDNs, or
   network APIs. The dashboard must be offline-capable.
3. Escape every untrusted string before insertion into HTML, attributes, URLs, or the DOM.
   Do not interpolate source text into executable JavaScript.
4. Embed only fields needed by the requested dashboard and audit/drilldown experience.
   Do not include credentials, tokens, hidden third-party payloads, or unrelated sensitive
   fields. Preserve authorized tenant-local source details when needed by that tenant's
   intended recipients.
5. Replace source URLs only with user-authorized values. A tenant admin URL can remain in a
   tenant-local dashboard; it must not be copied into the reusable skill package.

## Validation and delivery

Before delivery:

1. Recalculate KPI totals from the source and filtered subsets.
2. Test duplicate IDs, broken references, missing fields, empty states, zero denominators,
   filter reset, every tab, sorting, search, chart labels, flyouts, and focus restoration.
3. Verify narrow-screen layout, print behavior when relevant, keyboard navigation,
   reduced-motion behavior, and contrast.
4. Scan the generated HTML for unexpected `fetch`, `XMLHttpRequest`, WebSocket, beacon,
   analytics, external resource, credential, token, or hard-coded sample-data patterns.
5. Verify that no source dataset, customer record, tenant identifier, proprietary threshold,
   generated dashboard, or source HTML has been copied into the reusable skill package.
6. Deliver the HTML and a short summary of tabs, metric definitions, assumptions, data
   limitations, source freshness, and verification performed. Clearly state when tenant
   data is intended for the current tenant's authorized users.

## Updating an existing dashboard

- Preserve verified source facts and existing content unless the requested change conflicts.
- Reuse or improve the existing visual hierarchy instead of replacing it without reason.
- Re-run all validation and compare old/new KPI totals when a change affects data,
  calculations, filters, or interactions.
- Save the result as the requested new output or explicitly replace the existing file when
  the user approves replacement.
