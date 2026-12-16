# Release notes

## December 16, 2026 — Simulated and posted are kept apart

For product owners, reviewers and future developers (RF-SPEC-1). The specification now has a separate `simulated` state for records that only went through the placeholder demo sync, shown as "Simulated (not sent to QuickBooks)". "Posted" is reserved for records QuickBooks has confirmed. The real sync picks up both classified and simulated records. This changes planned requirements only; no application exists and nothing is implemented.

## October 5, 2026 — Project manual

Added a source-based manual covering the project's current workflows, operation and limitations. Contributor instructions now require a manual update and dated release note in the same commit as every code change, including a maintenance record for changes that leave behaviour unchanged. Application behaviour is unchanged.
