# Dashboard design system

## Visual hierarchy

- Use readable text, restrained accessible colors, subtle borders and shadows, generous
  whitespace, and consistent spacing.
- Start with a compact masthead containing the title, reporting period, source freshness,
  audience, and scope classification.
- Use a clearly visible active tab and responsive tab wrapping.
- Keep the top KPI row contextual. Include units, definitions, source scope, and trends only
  when comparable historical data exists.
- Use tables with accessible headers, visible sort state, zebra striping, meaningful empty
  states, and search/filter feedback.
- Use explicit chart titles, values, axes, units, legends, notes, and text alternatives.
- Avoid excessive panels, glass effects, decorative gradients, and dense text.

## Conditional navigation

Choose only tabs justified by the input:

1. Executive Overview
2. Strategy and Actions
3. Entity Explorer or Change Register
4. Trends or Timeline
5. Inspect
6. Audit and Methodology

Do not create empty or decorative tabs.

## Interaction contract

- Global filters update every relevant KPI, chart, table, flyout, and action view.
- Local filters must be labelled as local and must not imply global scope.
- Show applied-filter chips or an equivalent persistent filter summary.
- Sorting is keyboard operable and exposes ascending/descending state.
- Flyouts open from explicit controls. Move focus into the flyout, trap focus while open,
  close with Escape, and return focus to the trigger.
- Tabs support keyboard navigation with visible focus and selected state.
- Hover or focus may add definitions and calculation context, but essential information must
  also be available visibly.
- Honor `prefers-reduced-motion`.

## Metric discipline

For every KPI and chart:

- Define name, unit, numerator, denominator, time window, aggregation, exclusions, source,
  as-of date, and observed/derived/target/projected classification.
- Recompute totals and deltas from current filtered source values.
- Handle null, zero, duplicate, stale, and non-comparable records explicitly.
- Never imply causality, trend, target achievement, forecast, or severity without grounded
  evidence.

## Accessibility

- Use semantic headings, tables, labels, buttons, dialogs, and tab roles.
- Ensure keyboard access to every interactive control.
- Keep text and controls high contrast in light and dark environments.
- Do not use color alone for status, severity, or category.
- Provide labels for charts and complex controls.
- Keep generated HTML usable at narrow mobile widths.

## Privacy-sensitive presentation

- Show the recipient and data classification only when supplied or needed for safe handling.
- Treat tenant-local details as authorized within the current tenant workflow, not as
  reusable package content.
- Avoid hiding excluded fields in JavaScript, tooltips, source comments, or DOM attributes.
