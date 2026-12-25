# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the BuildQualityMesh product concept. It is not an approved execution plan, engineering specification, architecture, inspection standard, or release gate.

## Users and project context

- Who is the primary buyer and day-to-day user?
- Which construction project types and delivery contexts should be considered first?
- Which roles record inspections, review findings, own corrective work, and approve closure?
- Which existing quality-management and project-record workflows are used?
- What current manual work should the product reduce, and how would that improvement be measured?

## Inspections and finding classification

- Which inspection types and project standards are relevant to the initial use cases?
- What distinguishes an observation, a deficiency, and a formal nonconformance?
- Which categories and severity levels are needed?
- What evidence is required to support a finding?
- How should uncertain, duplicate, incomplete, or conflicting findings be handled?
- Who is authorized to confirm a finding and its classification?

## Corrective actions and closure

- Who may be assigned corrective ownership?
- Which states and transitions are meaningful for corrective actions?
- What completion evidence is required for different finding types?
- Who reviews and accepts the proposed correction?
- How should rejected evidence, reopened findings, and repeated issues be recorded?
- What project or contractual requirements govern closure and handover?

## Visual evidence and optional project context

- Which visual observations would be useful to surface for human review?
- How should advisory visual analysis communicate uncertainty and limitations?
- What evidence is needed before relying on any visual suggestion?
- When is BIM information relevant, and when should the workflow operate without it?
- Which existing project documents or records may provide context, and under what permissions?

## Contractor and project-level analysis

- Which measures are useful for understanding quality performance across projects?
- How should differences in work volume, project type, and inspection coverage be normalized?
- Which denominators are needed before comparing contractor or project findings?
- How should under-reporting, incomplete inspections, or inconsistent classification affect interpretation?
- What information must remain contextual rather than being reduced to a score or ranking?

## Privacy, security, and trust

- Which project, contractor, worker, and site records are sensitive?
- Who owns each inspection record and supporting image or document?
- What access controls, retention, deletion, and audit expectations apply?
- How should project and contractor boundaries be protected?
- What contractual, regulatory, or safety obligations apply in supported jurisdictions?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative project inputs, the workflow should preserve the context of an inspection observation and its associated evidence.
2. Findings, classifications, corrective actions, and closure records should be traceable to the relevant project and supporting evidence.
3. Missing, malformed, unauthorized, stale, or contradictory records should be surfaced rather than silently converted into a confirmed finding.
4. Visual suggestions should be distinguishable from human-confirmed observations and must not be presented as certification or final acceptance.
5. Corrective-action closure and handover decisions should remain with the responsible authorized people.
6. Any project or contractor comparison should use explicit, normalized work and inspection denominators and disclose limitations.
7. Project and contractor access boundaries, evidence retention, and deletion expectations should be testable.

## Evidence required before claims are made

Do not claim defect-detection accuracy, regulatory compliance, engineering approval, improved site safety, reduced rework, contractor performance, or handover readiness without evidence appropriate to the exact claim, project context, and applicable authority.

Useful evidence may eventually include representative inspection records, human-reviewed finding classifications, corrective-action histories, closure-evidence examples, visual-review cases, project-level denominator data, security tests, and feedback from intended construction users. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose a technology stack, mobile or web application structure, visual model, defect taxonomy, inspection standard, BIM integration, project-system integration, data model, database, API, contractor metric, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, project and evidence obligations, human review requirements, and measurable evaluation criteria rather than being inferred from this discovery note.
