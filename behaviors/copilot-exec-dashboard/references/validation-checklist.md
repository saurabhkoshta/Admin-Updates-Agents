# Dashboard validation checklist

Use this checklist for every generated or updated dashboard.

## Data and calculations

- [ ] Every source has provenance, an as-of date, and an extraction scope.
- [ ] Duplicate identifiers are detected and reported.
- [ ] Join keys and unmatched records are checked.
- [ ] Displayed totals reconcile to the source and filtered subsets.
- [ ] Every KPI definition includes numerator, denominator, window, exclusions, and unit.
- [ ] Zero denominators and missing values have explicit handling.
- [ ] Targets, projections, and recommendations are labeled and grounded.
- [ ] No source-specific count, date, threshold, status, category, or title is hard-coded in
      the template.

## Interactions

- [ ] Search, filters, reset, sorting, tabs, charts, tables, KPIs, and flyouts use the same
      filter state.
- [ ] Empty states explain the zero-result condition.
- [ ] Every row or card that appears interactive supports click and keyboard activation.
- [ ] Tabs have a selected state and keyboard navigation.
- [ ] The flyout moves focus inside, traps focus, closes with Escape, and returns focus.
- [ ] Applied filters and current result count remain visible.
- [ ] Filter and sort state are preserved after opening and closing a flyout.

## Visual and accessible output

- [ ] Narrow-screen layout has no clipped controls or unreadable table-only content.
- [ ] Essential chart values and status meanings are available without hover.
- [ ] Text and controls meet readable contrast and do not rely on color alone.
- [ ] Headings, labels, buttons, tabs, dialogs, and tables use semantic markup.
- [ ] Reduced-motion preferences are respected.
- [ ] Print output is reviewed when printing is offered.

## Security and package hygiene

- [ ] No remote scripts, fonts, stylesheets, images, CDNs, analytics, telemetry, or network
      APIs are required to render.
- [ ] No credentials, tokens, connection strings, or authentication state are embedded.
- [ ] Excluded fields are absent from HTML, JavaScript arrays, tooltips, comments, and metadata.
- [ ] The generated dashboard's tenant and recipient authorization is stated.
- [ ] The reusable package contains no source dataset, generated dashboard, tenant record,
      tenant identifier, internal URL, proprietary threshold, cache, or bytecode file.

## Delivery evidence

Record which checks were performed and which could not be completed. Do not claim browser,
keyboard, responsive, or calculation validation without performing it.
