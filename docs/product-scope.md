# Product scope

## Product boundary

BuildQualityMesh is intended to support construction quality assurance from site inspection through deficiency/nonconformance handling, corrective-action ownership, evidence-backed closure, and handover records.

Its focus is the quality workflow around project findings. It is not a complete construction-management system or an authority for engineering, regulatory, safety, or contractual acceptance.

## Capability areas in the product concept

| Capability area | Intended purpose | Documentation status |
|---|---|---|
| Site inspections | Record observations and findings in an authorized project context. | Part of the stated product concept; inspection types and forms remain open. |
| Deficiencies and nonconformances | Classify and organize findings for review and action. | Part of the stated product concept; taxonomy and severity rules remain open. |
| Corrective actions | Assign responsibility and track actions intended to address findings. | Part of the stated product concept; ownership and review rules remain open. |
| Closure evidence | Preserve the evidence used to review and close a finding. | Part of the stated product concept; adequacy criteria depend on project context. |
| Handover records | Keep relevant quality records available for project handover. | Part of the stated product concept; handover requirements remain open. |
| Visual evidence support | Provide advisory assistance when reviewing visual evidence. | Product direction only; it is not a final inspector or compliance determination. |
| Optional BIM context | Consider BIM information where already available on a project. | Optional context only; no required dependency or integration is selected. |

## Product-level expectations

Future workflows should be:
- tied to an authorized project and relevant inspection context;
- clear about the distinction between an observation, a classified finding, and an accepted nonconformance;
- explicit about who owns each corrective action;
- traceable to the evidence used for review and closure;
- reviewable by the people responsible for quality decisions; and
- careful not to claim compliance or acceptance beyond the evidence and authority available.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human decision boundary

Responsible site and quality personnel retain control over:
- whether an observation is a confirmed deficiency or nonconformance;
- interpretation of applicable standards and project requirements;
- assignment and acceptance of corrective actions;
- whether closure evidence is adequate;
- approval of completed work; and
- project handover and acceptance decisions.

Visual-analysis output is advisory and does not replace professional inspection or engineering judgment.

## Non-goals and boundaries

- **Not a complete construction-management suite.** The product focus is the quality-assurance lifecycle around inspections and findings.
- **Not an engineering certification service.** No structural, technical, or engineering approval is provided by this concept.
- **Not an automated safety authority.** The product does not certify site safety or replace safety procedures.
- **Not automatic regulatory compliance.** An inspection record or visual suggestion does not establish code or contractual compliance.
- **Not a universal handover approval.** Handover requirements remain project- and authority-specific.
- **Not a contractor ranking by raw counts.** Any future comparative analysis must account for work volume and inspection coverage.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, or measured construction-quality outcomes.

## Scope still to be resolved

Initial project types and user roles; inspection categories and applicable standards; deficiency/nonconformance taxonomy; corrective-action ownership and review; evidence and retention requirements; human approval boundaries; visual-analysis use cases and validation; optional project/BIM context; contractor metric normalization; privacy, project confidentiality, access, and retention; and evaluation fixtures remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe mobile architecture, computer-vision models, databases, BIM connectors, project-system integrations, schemas, APIs, synchronization, or deployment topology.
