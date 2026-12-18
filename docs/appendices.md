# CampusCare SRDD – Appendices (repository companion)

CSC455 – Software Engineering, Fall 2026 · Neemtallah Chidiac (202301977), Rayan Abi Frem (202400044)

These appendices accompany the SRDD (`docs/CampusCare_SRDD.pdf`). They were moved from the SRDD body to keep the submission within the 20–30 page guideline; the SRDD references them in Sections 13 and 14. The SLA & Campus Priority Matrix is included in the SRDD itself as Table 5.3.

## Appendix A – Logical Data Model (ERD)

*Figure A.1 – CampusCare logical ERD: see `diagrams/11_erd.drawio` and the Mermaid source in `diagrams/diagrams_guide.md`.*

The ERD contains 20 entities: User, Role, Contractor, SpaceType, SpaceRule, Location, Category, Ticket, TicketAttachment (kind REPORT | EVIDENCE), TicketLink, Assignment, WorkNote, QuotationRequest, Quotation, Schedule, AcademicEvent, AuditLog, Rating, Notification, and SlaTarget. Ticket.status takes exactly the nine states of Section 9.4 and Ticket.closure_reason one of Confirmed, Auto-Confirmed, Duplicate, Rejected; attributes are shown in Figure A.1 and in `diagrams/diagrams_guide.md`.

**Main relationships:** Role 1–* User; SpaceType 1–* Location and 1–* SpaceRule; Location 1–* Ticket and 1–* AcademicEvent; User (Requester) 1–* Ticket; Ticket 1–* TicketAttachment, Assignment, Schedule (one confirmed at a time), QuotationRequest, AuditLog; QuotationRequest 1–0..1 Quotation; Ticket 1–0..1 Rating. **Constraints:** an Assignment references exactly one of technician_id or contractor_id (CHECK); AuditLog has no UPDATE/DELETE grant; AcademicEvent is written only by the adapter.

## Appendix B – SLA & Campus Priority Matrix (also Table 5.3 of the SRDD)

| Priority | Indicators | Response / resolution | Escalation | Scheduling guidance |
|---|---|---|---|---|
| Critical | Immediate risk to people, security, or a major service | 30 min (24/7) / 4 h | Facilities Manager alerted at triage; 80% → Supervisor; 100% → Manager | Campus Security first; any conflict overridable with justification, including exams. |
| High | Essential room or service unusable; many users affected | 4 working h / 2 working days | 80% → Supervisor; 100% → Manager | Earliest conflict-free window; class/booking and residence quiet-hour overrides permitted. |
| Medium | Localized fault with a workaround | 1 / 5 working days | 80% → Supervisor; 100% → Manager | Conflict-free windows only; overrides of class or booking conflicts with reason. |
| Low | Minor inconvenience, no safety risk | 3 / 10 working days | 100% → Supervisor | Low-disruption windows; batch similar work in the same building. |

Priority reflects risk and impact, not space type alone; space rules constrain *when* work happens.

## Appendix C – Requirements Traceability Matrix

| Requirement | Source | User story | Use case | Design element | Verification |
|---|---|---|---|---|---|
| FR-01, FR-28 | UR-09 | US-19 | UC-13, UC-14 | M1 AuthService, RoleGuard | NFR-08 tests |
| FR-02 – FR-05 | F1, F3, F4 | US-01, US-02, US-03 | UC-01 | M2 Ticket; M3 Location, SpaceType | US-01 AC, TC-01 |
| FR-06 | F6 | US-04 | UC-02, UC-03 | M3 SpaceRuleEngine | Rule display test |
| FR-07, FR-09 | F7 | US-05 | UC-17 | M2 TicketLink; T5 | Duplicate test |
| FR-08, FR-10 | UR-04 | US-04 | UC-02 | UnderReviewState; T3, T6 | Triage test |
| FR-11, FR-16 | F6 | US-06, US-07 | UC-05, UC-06 | Assignment; AssignedState; T7, T14–T16 | Assignment test |
| FR-12 – FR-15 | F8 | US-11, US-12, US-13 | UC-04 | M6; WaitingForQuotationState; Fig. 9.3, 9.5 | US-13 AC, TC-04 |
| FR-17 – FR-20 | F5 | US-08, US-09, US-10 | UC-03, UC-15, UC-16 | M4, M5; Strategy pattern; Fig. 9.4 | US-08 AC, TC-02 |
| FR-21 | F9 | US-14 | UC-07 | InProgressState; T19–T20 | Evidence test |
| FR-22 | F2 | US-03 | UC-01 – UC-04 | M7 Observer pattern | NFR-07 log test |
| FR-23 | F11 | US-17 | – (time event) | SlaMonitorObserver; Appendix B | SLA timer test |
| FR-24, FR-25 | F9 | US-15, US-16 | UC-09, UC-10 | CompletedAwaitingConfirmationState; T21–T23 | US-15 AC |
| FR-26 | F2 | US-03 | UC-08 | M2 TicketService; Requester views | Tracking test |
| FR-27 | F11 | US-18 | UC-11 | M8 ReportService | Report test |
| FR-29 | UR-08 | US-20 | UC-12 | M3 SpaceRule; SlaTarget | Configuration test |
| FR-30 | F1 | US-10 | all | AuditLogObserver; append-only AuditLog | NFR-11 test |

## Validation issue log (SRDD Section 13)

| # | Issue | Resolution |
|---|---|---|
| V1 | Ticket states differed between the state table and the activity flow (“On Hold”, “Declined”, “Confirmed / Closed”). | Single list of nine states; declining is an Assigned → Under Review transition. |
| V2 | The lab rule required 24 h notice, contradicting same-day High-priority repairs. | Lab contact is notified at confirmation; only safety authorization is non-overridable. |
| V3 | Overrides of exam conflicts were unrestricted. | Exam conflicts overridable only for Critical tickets (Table 1.1, FR-20). |
| V4 | No path when a technician discovers that external work is needed. | releaseAssignment transition and FR-16 extension. |
| V5 | Conflict checking undefined when timetable data is unavailable. | Stale-data alternate flow (UC-03 A3) with audited manual confirmation. |
| V6 | NFRs used “should” and unmeasurable terms; contractors could see Requester contact data. | Metrics added to all NFRs; NFR-17 restricts contractor views. |
