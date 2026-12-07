# Dashboard input contract

The skill accepts structured records from files, pasted tabular data, or authorized tools.
It does not require a fixed schema.

## Required decisions

Resolve these before generating:

| Decision | Required detail |
|---|---|
| Audience and purpose | Who will use the dashboard and which decisions it supports |
| Source scope | Files, tables, tenant tools, date range, and systems included |
| Recipient scope | Current tenant only, internal team, or explicitly approved external audience |
| Measures | Name, unit, numerator, denominator, aggregation, and exclusions |
| Dimensions | Fields used for grouping, filtering, sorting, and drilldown |
| Time | Reporting period, time zone, source as-of date, and freshness expectation |
| Output | Filename, single-file HTML, and any print or presentation requirement |

## Record inventory

For each candidate field, record:

- Source field name and inferred role
- Identifier, dimension, measure, date, narrative, source, or sensitive classification
- Data type, unit, allowed values, and missing-value behavior
- Whether it is displayed, used in a calculation, used only for filtering, or omitted
- Its recipient authorization

## Metric definition

Each KPI must include:

- Display name and business meaning
- Formula or aggregation
- Numerator and denominator
- Date window and time zone
- Inclusion and exclusion rules
- Source and as-of date
- Observed, derived, target, projection, or recommendation classification
- Missing and zero-denominator handling

## Inferred values

Inference is allowed only when it is low risk and does not change business meaning. Mark
material assumptions in the audit view. Never infer:

- Customer or tenant identity
- Targets or thresholds
- Forecasts or commitments
- Product availability
- Security or compliance posture
- Missing source facts

## Optional source formats

- CSV or TSV
- JSON or JSONL
- XLSX or tabular worksheet data
- HTML that exposes structured records
- Authorized connected-tool results
- Pasted tables or records

If formats conflict, document the selected source of truth and why.
