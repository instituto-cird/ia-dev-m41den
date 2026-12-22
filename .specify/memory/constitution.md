<!--
Sync Impact Report
Version change: uninitialized template -> 1.0.0 (initial adoption)
Modified principles:
- Template principle 1 -> I. Exact Monetary Arithmetic
- Template principle 2 -> II. Business-Rule Tests
- Template principle 3 -> III. Justified Dependencies
- Template principle 4 -> IV. Secrets and Environment Files
- Template principle 5 -> V. Green CI
Added sections: Additional Engineering Constraints; Development Workflow and Quality Gates
Removed sections: none
Follow-up TODO: confirm the original ratification date.
-->
# ia-dev-template Constitution

## Core Principles

### I. Exact Monetary Arithmetic
All monetary amounts and calculations MUST use `Decimal`; floating-point types MUST NOT
represent or calculate monetary values. This prevents rounding errors in financial rules.

### II. Business-Rule Tests
Every business rule MUST have at least one test executed with `pytest`. A change to a
business rule MUST update or add tests that verify its expected behavior.

### III. Justified Dependencies
Every new dependency MUST have a documented justification, including the need it addresses
and why existing project capabilities are insufficient. Unjustified dependencies MUST NOT
be added.

### IV. Secrets and Environment Files
Secrets and `.env` files MUST NOT be committed to or stored in the repository. Secret values
MUST NOT be embedded in tracked source, configuration, or test files.

### V. Green CI
The project's CI checks MUST pass before a change is merged. A change with failing or
unfinished required CI checks MUST NOT be merged.

## Additional Engineering Constraints

- Monetary values MUST remain `Decimal` through parsing, calculations, and persistence;
  conversions to floating-point types are prohibited.
- Dependency additions MUST include their justification in the change proposal or review.
- Repository changes MUST be checked for secret values and `.env` files before submission.

## Development Workflow and Quality Gates

- Tests for affected business rules MUST run with `pytest` and pass before merging.
- All required CI checks MUST complete successfully before merging.
- Reviews MUST verify compliance with these principles, including monetary representation,
  business-rule test coverage, dependency justification, and exclusion of secrets and
  `.env` files.

## Governance

This constitution governs project development practices. Amendments MUST be proposed and
reviewed as documented changes to this file. Each amendment MUST explain its impact, and
the approved change MUST update this constitution and its version/date metadata.

Constitution versions use semantic versioning: MAJOR for incompatible changes to existing
principles or governance, MINOR for new principles or materially expanded requirements,
and PATCH for clarifications or non-semantic corrections. Reviews and change proposals
MUST check applicable work against this constitution; deviations require an explicit,
reviewed amendment rather than silent non-compliance.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): confirm original adoption date | **Last Amended**: 2026-12-22
