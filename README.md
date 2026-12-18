# CampusCare – University Maintenance & Facilities Request Platform

Software Requirements and Design Document (SRDD) for **CSC455 – Software Engineering, Fall 2026**
Holy Spirit University of Kaslik (USEK) · Instructor: **Dr. Elie Chicha**

## Group members

| Member | Student ID | Scrum role | Main responsibilities |
|---|---|---|---|
| Neemtallah Chidiac | 202301977 | Product Owner, Developer | Sections 1, 2, 5, 6, 7 · Activity diagrams · Ticket state machine · State pattern · ERD · README |
| Rayan Abi Frem | 202400044 | Scrum Master, Developer | Sections 3, 4, 8, 12, 13 · Use case and sequence diagrams · Strategy and Observer patterns · SLA matrix · Traceability matrix |

Sections 10, 14, and 15 and the final consistency review were completed jointly.

## About CampusCare

Campus maintenance problems at USEK are reported through WhatsApp, e-mail, and verbal requests, so reports are lost or duplicated, requesters never learn the status, and repairs sometimes disturb classes and exams. **CampusCare** is a campus-aware web platform that:

- captures each problem with its exact location and **space type** (classroom, laboratory, office, residence, shared area);
- lets the Facilities Supervisor triage, prioritize (Critical / High / Medium / Low), link duplicates, and assign an Internal Technician or obtain and approve **External Contractor quotations**;
- checks proposed visits against **class timetables, exams, and room bookings** (read-only) and space rules, with audited overrides;
- tracks each ticket through nine states (`Submitted` → `Under Review` → `Waiting for Quotation` → `Assigned` → `Scheduled` → `In Progress` → `Completed - Awaiting Confirmation` → `Reopened` / `Closed`) with SLA monitoring and notifications;
- gives the Facilities Manager SLA, workload, and cost reports.

The project focuses on **analysis and design** (requirements, UML models, design patterns, architecture), not on a full implementation.

## Repository structure

```text
campuscare-srdd/
├── README.md
├── docs/
│   ├── CampusCare_SRDD.docx         editable SRDD (official CSC455 template, Sections 1–15)
│   ├── CampusCare_SRDD.pdf          submitted PDF
│   ├── appendices.md                ERD notes, traceability matrix, validation log
│   ├── elicitation/
│   │   └── elicitation_summary.md   questionnaire and interview data
│   └── wireframes/                  prototype screens used in validation
└── diagrams/
    ├── diagrams_guide.md            Mermaid sources + draw.io drawing steps
    ├── 01_use_case.drawio
    ├── 02_activity_ticket_lifecycle.drawio
    ├── 03_activity_quotation.drawio
    ├── 04_sequence_schedule.drawio
    ├── 05_sequence_quotation.drawio
    ├── 06_state_ticket.drawio
    ├── 07_pattern_state.drawio
    ├── 08_pattern_strategy.drawio
    ├── 09_pattern_observer.drawio
    ├── 10_architecture.drawio
    ├── 11_erd.drawio
    └── png/                         exported figures inserted in the SRDD
```

## Viewing and editing the diagrams

1. Open any `.drawio` file at <https://app.diagrams.net> (*File → Open from → Device*) or in the draw.io desktop app / VS Code extension.
2. Export with *File → Export as → PNG*, zoom 300%, and save to `diagrams/png/` using the same file name.
3. The Mermaid equivalents in `diagrams/diagrams_guide.md` render directly on GitHub.

## Git workflow

- `main` is protected: direct pushes are blocked and every change reaches `main` through a pull request.
- Work is done on feature branches: `feature/requirements`, `feature/uml-models`, `feature/architecture-patterns`, `feature/validation-git`, `docs/final-review`.
- All repository files were uploaded and merged through pull requests via the `Neemtallah` account on behalf of the team, **without a separate approving review**.
- Releases are tagged `v1.0-progress-review` (Week 13) and `v2.0-final` (December 4, 2026).

### Commit message convention

```text
type(scope): short summary in the imperative
```

Types: `docs`, `diagram`, `fix`, `refactor`, `chore`. Examples:

```text
docs(nfr): add measurable metrics to NFR-01..NFR-20
diagram(state): label all Ticket transitions event [guard] / action
fix(uc-03): align alternate flows with sequence diagram
```

## Deliverables

| Deliverable | Location |
|---|---|
| SRDD (PDF) | `docs/CampusCare_SRDD.pdf` |
| SRDD (editable) | `docs/CampusCare_SRDD.docx` |
| Appendices (ERD, traceability, validation log) | `docs/appendices.md` |
| UML diagram sources | `diagrams/*.drawio` |
| Elicitation data | `docs/elicitation/elicitation_summary.md` |

## Course information

CSC455 – Software Engineering · Fall 2026 · Final submission: Friday, December 4, 2026.
