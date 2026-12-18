# CampusCare – Diagram Guide (Mermaid sources + draw.io instructions)

Companion to the SRDD (CSC455, Fall 2026). Each section gives the Mermaid source of one figure and the steps to draw it in draw.io. **The draw.io file is the official source**; the Mermaid code is a validated textual equivalent (every block below renders with Mermaid CLI 11) and a quick fallback.

## General draw.io settings

- Open <https://app.diagrams.net> → *Device* → create a blank diagram; enable libraries via *More Shapes → UML* and *Entity Relation*.
- Font **Arial 11 pt**, black text, line width 1 pt; stereotypes in guillemets `«…»`.
- Save each file in `diagrams/` with the name given below (`File → Save as → .drawio`).
- Export: *File → Export as → PNG*, **zoom 300%**, border 10, *Transparent background* off, *Include a copy of my diagram* on → save to `diagrams/png/` (same base name, e.g. `01_use_case.png`) and paste into the matching dashed placeholder in the SRDD (select the placeholder text, Insert → Pictures; width 6.7 in for full-width figures, 2.2 in for Figures 11.1–11.3; if a figure comes out taller than its box, reduce its width rather than letting it push the page). The ERD (Figure A.1) is not in the SRDD body: it belongs in `docs/appendices.md` / the repository.
- Names must match the SRDD exactly: actors, use cases (Section 8.2), the nine Ticket states, and class names (Sections 10–11).

## Contents

- Figure 9.1 – Use Case Diagram → `diagrams/01_use_case.drawio`
- Figure 9.2 – Activity Diagram 1 (end-to-end ticket lifecycle) → `diagrams/02_activity_ticket_lifecycle.drawio`
- Figure 9.3 – Activity Diagram 2 (contractor quotation) → `diagrams/03_activity_quotation.drawio`
- Figure 9.4 – Sequence Diagram: Schedule Campus Maintenance → `diagrams/04_sequence_schedule.drawio`
- Figure 9.5 – Sequence Diagram: Request & Approve Contractor Quotation → `diagrams/05_sequence_quotation.drawio`
- Figure 9.6 – Ticket State Machine → `diagrams/06_state_ticket.drawio`
- Figure 11.1 – State pattern structure → `diagrams/07_pattern_state.drawio`
- Figure 11.2 – Strategy pattern structure → `diagrams/08_pattern_strategy.drawio`
- Figure 11.3 – Observer pattern structure → `diagrams/09_pattern_observer.drawio`
- Figure 12.1 – 4-tier architecture → `diagrams/10_architecture.drawio`
- Figure A.1 – Logical ERD → `diagrams/11_erd.drawio`

## Figure 9.1 – Use Case Diagram

**draw.io file:** `diagrams/01_use_case.drawio`

### Mermaid source

```mermaid
flowchart TB
  Student["«actor» Student"] -- generalizes --> Requester["«actor» Requester"]
  Faculty["«actor» Faculty Member"] -- generalizes --> Requester
  Staff["«actor» Administrative Staff"] -- generalizes --> Requester
  Tech["«actor» Internal Technician"] -- generalizes --> Assignee["«actor» Assignee"]
  Contr["«actor» External Contractor"] -- generalizes --> Assignee
  FS["«actor» Facilities Supervisor"]
  FM["«actor» Facilities Manager"]
  ITA["«actor» IT Administrator"]
  subgraph CC["CampusCare"]
    direction LR
    UC01(["UC-01 Submit Maintenance Ticket"])
    UC02(["UC-02 Review & Prioritize Ticket"])
    UC03(["UC-03 Schedule Campus Maintenance"])
    UC04(["UC-04 Request & Approve Contractor Quotation"])
    UC05(["UC-05 Assign Internal Technician"])
    UC06(["UC-06 Respond to Assignment"])
    UC07(["UC-07 Update Work Progress"])
    UC08(["UC-08 Track Ticket Status"])
    UC09(["UC-09 Confirm or Reopen Ticket"])
    UC10(["UC-10 Rate Service"])
    UC11(["UC-11 View Management Reports"])
    UC12(["UC-12 Configure Space Rules & SLA Targets"])
    UC13(["UC-13 Manage Users & Roles"])
    UC14(["UC-14 Authenticate User"])
    UC15(["UC-15 Check Schedule Conflicts"])
    UC16(["UC-16 Override Scheduling Conflict"])
    UC17(["UC-17 Link Duplicate Ticket"])
  end
  UTS["«system» University Timetabling System"]
  MAIL["«system» University Email Service"]
  Requester --- UC01 & UC08 & UC09 & UC10
  FS --- UC02 & UC03 & UC04 & UC05
  Assignee --- UC06 & UC07
  Contr --- UC04
  FM --- UC04 & UC11 & UC12
  ITA --- UC13
  UC01 & UC02 & UC03 & UC04 -. «include» .-> UC14
  UC03 -. «include» .-> UC15
  UC16 -. «extend» (Conflict detected) .-> UC03
  UC17 -. «extend» (Duplicate suspected) .-> UC02
  UC15 --- UTS
  UC01 & UC02 & UC03 & UC04 --- MAIL
```

### draw.io steps
1. **Boundary:** insert *UML → Frame* (or a plain rectangle), size ≈ 900 × 700 px, label it `CampusCare` at the top-left.
2. **Use cases:** insert 17 *UML → Use Case* ellipses inside the boundary with the exact names `UC-01 Submit Maintenance Ticket` … `UC-17 Link Duplicate Ticket` (Section 8.2). Place UC-01, UC-08, UC-09, UC-10 near the Requester; UC-02 – UC-05 in the centre; UC-14 and UC-15 to the right of the core use cases; UC-16 and UC-17 near the use cases they extend.
3. **Primary actors (left of boundary):** *UML → Actor* stick figures `Requester`, `Facilities Supervisor`, `Assignee`, `Facilities Manager`, `IT Administrator`.
4. **Specialized actors:** place `Student`, `Faculty Member`, `Administrative Staff` to the far left of `Requester`, and `Internal Technician`, `External Contractor` below `Assignee`. Connect each with a **Generalization** arrow (solid line, hollow triangle head *pointing to the general actor*).
5. **Secondary actors (right of boundary):** actors `University Timetabling System` and `University Email Service`; set the label to `«system»` on a second line (or use a rectangle with `«system»`).
6. **Associations:** plain solid lines (*no arrowheads*): Requester – UC-01, UC-08, UC-09, UC-10; Facilities Supervisor – UC-02, UC-03, UC-04, UC-05; Assignee – UC-06, UC-07; External Contractor – UC-04; Facilities Manager – UC-04, UC-11, UC-12; IT Administrator – UC-13; University Timetabling System – UC-15; University Email Service – UC-01 … UC-04.
7. **«include»:** dashed line with open arrowhead (*UML → Dependency*), label `«include»`, **from** UC-01, UC-02, UC-03, UC-04 **to** UC-14 Authenticate User, and from UC-03 to UC-15. Add a *Note* shape attached to UC-14: “«include» applies to every actor-initiated use case (UC-01 … UC-13).”
8. **«extend»:** dashed open-arrow **from** UC-16 **to** UC-03 labelled `«extend»` and **from** UC-17 **to** UC-02 labelled `«extend»`. Add the extension points inside the base ellipses as a second line: `extension points: Conflict detected` (UC-03) and `extension points: Duplicate suspected` (UC-02).

## Figure 9.2 – Activity Diagram 1 (end-to-end ticket lifecycle)

**draw.io file:** `diagrams/02_activity_ticket_lifecycle.drawio`

### Mermaid source

```mermaid
flowchart TB
  classDef bar fill:#000,stroke:#000,color:#fff
  subgraph L1["Requester"]
    R0((start)) --> R1[Submit ticket]
    R2[Correct data]
    R3{Problem fixed?}
    R4[Reopen with reason]
    R5[Rate service]
    RE((end))
  end
  subgraph L2["CampusCare System"]
    S1{Fields valid?}
    S2["Create ticket (Submitted)"]
    F1[" fork "]:::bar
    S3[Notify Supervisor and Requester]
    S4[Start response SLA timer]
    S5[Write audit record]
    J1[" join "]:::bar
    S6[Link and close as Duplicate]
    S7[Close as Rejected]
    S8[["Run quotation process (Activity Diagram 2)"]]
    S9{Conflict?}
    S10[Record override and justification]
    F2[" fork "]:::bar
    S11[Set status Scheduled]
    S12[Notify Assignee and Requester]
    S13[Write audit record]
    J2[" join "]:::bar
    S14["Set Completed - Awaiting Confirmation and notify"]
    S15[Close ticket]
    SE((end))
  end
  subgraph L3["Facilities Supervisor"]
    U1["Review ticket (Under Review)"]
    U2{Triage outcome}
    U3[Set priority and route]
    U4{Route?}
    U5[Assign Internal Technician]
    U6[Propose visit window]
    U7{Override permitted?}
    U8[Confirm visit]
  end
  subgraph L4["Assignee"]
    A1{Accept assignment?}
    A2["Perform work (In Progress)"]
    A3[Upload completion evidence]
  end
  R1 --> S1
  S1 -- "[fields invalid]" --> R2 --> R1
  S1 -- "[fields valid]" --> S2 --> F1
  F1 --> S3 & S4 & S5
  S3 & S4 & S5 --> J1
  J1 --> U1 --> U2
  U2 -- "[duplicate]" --> S6 --> SE
  U2 -- "[invalid]" --> S7 --> SE
  U2 -- "[valid]" --> U3 --> U4
  U4 -- "[route = External]" --> S8 --> A1
  U4 -- "[route = Internal]" --> U5 --> A1
  A1 -- "[declined]" --> U1
  A1 -- "[accepted]" --> U6 --> S9
  S9 -- "[no conflict]" --> U8
  S9 -- "[conflict]" --> U7
  U7 -- "[permitted and justified]" --> S10 --> U8
  U7 -- "[not permitted]" --> U6
  U8 --> F2
  F2 --> S11 & S12 & S13
  S11 & S12 & S13 --> J2
  J2 --> A2 --> A3 --> S14 --> R3
  R3 -- "[confirmed or 5 working days elapsed]" --> S15 --> R5 --> RE
  R3 -- "[not fixed]" --> R4 --> U1
```

### draw.io steps
1. **Swimlanes:** insert *UML → Pool* (vertical) with four lanes, left to right: `Requester`, `CampusCare System`, `Facilities Supervisor`, `Assignee`.
2. **Nodes:** initial node (filled circle) in Requester; actions as rounded rectangles using the exact labels of the Mermaid source; decisions as diamonds; final nodes (bull’s-eye) where the flow ends (after Duplicate / Rejected and after Rate service).
3. **Fork/join bars:** two thick black bars (*UML → Fork/Join*, rotate horizontally). Fork 1 after `Create ticket (Submitted)` → `Notify Supervisor and Requester` ‖ `Start response SLA timer` ‖ `Write audit record` → Join 1. Fork 2 after `Confirm visit` → `Set status Scheduled` ‖ `Notify Assignee and Requester` ‖ `Write audit record` → Join 2.
4. **Guards:** label every outgoing edge of a decision with a bracketed guard exactly as in the Mermaid source (`[fields valid]`, `[route = External]`, `[conflict]`, `[confirmed or 5 working days elapsed]`, …).
5. **Call-behavior action:** `Run quotation process (Activity Diagram 2)` – add the small rake (trident) icon in its bottom-right corner.
6. **Loops:** insert merge diamonds where the flows `[fields invalid]`, `[declined]`, `[not permitted]`, and `[not fixed]` re-enter the main flow.

## Figure 9.3 – Activity Diagram 2 (contractor quotation)

**draw.io file:** `diagrams/03_activity_quotation.drawio`

### Mermaid source

```mermaid
flowchart TB
  classDef bar fill:#000,stroke:#000,color:#fff
  subgraph P["Facilities Supervisor"]
    P0((start)) --> P1["Select 1-3 contractors, scope, deadline"]
    P2{Evaluate quotations}
  end
  subgraph Y["CampusCare System"]
    Y1["Create RFQs; set Waiting for Quotation; pause SLA clock; notify"]
    Y2[Mark RFQ Expired]
    Y3{Any quotation received?}
    Y4["Validate and store quotation; notify Supervisor"]
    Y5{Amount above threshold?}
    F1[" fork "]:::bar
    Y6[Record decision and approver]
    Y7[Mark other quotations Not Selected]
    Y8["Create contractor assignment; set Assigned; resume clock"]
    Y9[Notify contractor and Requester]
    J1[" join "]:::bar
    Y10[Return ticket to Under Review]
    YE((end))
  end
  subgraph C["External Contractor"]
    C1{Respond to RFQ?}
    C2[Submit quotation]
    C3[Revise quotation]
    C4{Accept assignment?}
    CE(("end: ready for scheduling"))
  end
  subgraph M["Facilities Manager"]
    M1{Co-approve?}
  end
  P1 --> Y1 --> C1
  C1 -- "[decline]" --> Y2 --> Y3
  Y3 -- "[none received]" --> P1
  Y3 -- "[received]" --> P2
  C1 -- "[quote]" --> C2 --> Y4 --> P2
  P2 -- "[revision needed]" --> C3 --> Y4
  P2 -- "[reject all]" --> Y10 --> YE
  P2 -- "[approve one]" --> Y5
  Y5 -- "[amount <= threshold]" --> F1
  Y5 -- "[amount > threshold]" --> M1
  M1 -- "[rejected]" --> Y10
  M1 -- "[co-approved]" --> F1
  F1 --> Y6 & Y7 & Y8 & Y9
  Y6 & Y7 & Y8 & Y9 --> J1
  J1 --> C4
  C4 -- "[accept]" --> CE
  C4 -- "[decline]" --> Y10
```

### draw.io steps
1. **Swimlanes:** vertical pool with lanes `Facilities Supervisor`, `CampusCare System`, `External Contractor`, `Facilities Manager`.
2. Draw the actions and decisions of the Mermaid source in their lanes; guards `[decline]` / `[quote]`, `[none received]` / `[received]`, `[revision needed]` / `[reject all]` / `[approve one]`, `[amount <= threshold]` / `[amount > threshold]`, `[co-approved]` / `[rejected]`, `[accept]` / `[decline]`.
3. **Approval/rejection loop:** `[revision needed]` → `Revise quotation` → back to `Validate and store quotation`; `[none received]` → back to `Select 1-3 contractors`.
4. **Fork/join:** after approval, a fork into `Record decision and approver` ‖ `Mark other quotations Not Selected` ‖ `Create contractor assignment; set Assigned; resume clock` ‖ `Notify contractor and Requester`, then a join before `Accept assignment?`.
5. Two final nodes: after `Return ticket to Under Review` and after `[accept]` (label: “ready for scheduling – UC-03”).

## Figure 9.4 – Sequence Diagram: Schedule Campus Maintenance

**draw.io file:** `diagrams/04_sequence_schedule.drawio`

### Mermaid source

```mermaid
sequenceDiagram
  autonumber
  actor FS as Facilities Supervisor
  participant V as :SchedulingView
  participant C as :SchedulingController
  participant T as :Ticket
  participant R as :SpaceRuleEngine
  participant A as :AcademicScheduleAdapter
  participant U as University Timetabling System
  participant P as :TicketEventPublisher
  participant L as :AuditLogObserver
  participant E as :EmailNotificationObserver
  FS->>+V: openSchedule(ticketId)
  V->>+C: loadSchedulingContext(ticketId)
  C->>+T: getLocation()
  T-->>-C: location, spaceType
  C->>+R: getRules(spaceType)
  R-->>-C: spaceRules
  C-->>-V: schedulingContext
  V-->>FS: display rules and window form
  loop window not confirmed
    FS->>V: enterWindow(start, end)
    V->>+C: checkConflicts(ticketId, window)
    C->>+A: getEvents(locationId, window + buffer)
    alt cache older than 24 h
      A->>+U: fetchEvents(room, range) read-only
      U-->>-A: academicEvents
      A-->>C: academicEvents + staleWarning
    else cache fresh
      A-->>C: cachedAcademicEvents
    end
    deactivate A
    C->>+R: evaluate(window, events, spaceType)
    R-->>-C: ConflictReport
    alt no conflict
      C-->>V: noConflict
    else conflict
      C->>+R: suggestWindows(window, events)
      R-->>-C: up to 3 windows
      C-->>V: conflicts + suggested windows
      opt Supervisor overrides and policy permits
        FS->>V: override(justification)
        V->>C: validateOverride(justification)
        C->>+R: isOverridePermitted(conflict, priority)
        R-->>-C: true
        C-->>V: overrideAccepted
      end
    end
    deactivate C
  end
  FS->>V: confirmVisit()
  V->>+C: confirmVisit(ticketId, window, overrideFlag)
  C->>+T: confirmVisit(schedule)
  T->>+P: publish(TicketScheduled)
  par audit
    P->>L: update(event)
  and notify Assignee
    P->>E: update(event) for Assignee
  and notify Requester
    P->>E: update(event) for Requester
  end
  P-->>-T: published
  T-->>-C: status = Scheduled
  C-->>-V: confirmation
  V-->>-FS: visit confirmed
```

### draw.io steps
1. Use *UML → Lifeline* shapes; order left → right: `Facilities Supervisor` (actor lifeline), `:SchedulingView «boundary»`, `:SchedulingController «control»`, `:Ticket «entity»`, `:SpaceRuleEngine «control»`, `:AcademicScheduleAdapter «boundary»`, `University Timetabling System`, `:TicketEventPublisher «control»`, `:AuditLogObserver`, `:EmailNotificationObserver`. (draw.io also offers boundary/control/entity icons under *UML*.)
2. Synchronous calls: solid line + filled arrowhead; returns: dashed line + open arrowhead. Add an **activation bar** (thin rectangle) on each lifeline for the duration of each call.
3. Combined fragments (*UML → Frame*, label in the top-left pentagon): `loop [window not confirmed]` around steps 9–26; inside it `alt [cache older than 24 h] / [cache fresh]` (dashed separator), `alt [no conflict] / [conflict]`, and a nested `opt [Supervisor overrides and policy permits]`; finally `par` with three operands (audit ‖ notify Assignee ‖ notify Requester).
4. Copy message names verbatim from the Mermaid source (numbering is optional).

## Figure 9.5 – Sequence Diagram: Request & Approve Contractor Quotation

**draw.io file:** `diagrams/05_sequence_quotation.drawio`

### Mermaid source

```mermaid
sequenceDiagram
  autonumber
  actor FS as Facilities Supervisor
  participant V as :QuotationView
  participant C as :QuotationController
  participant T as :Ticket
  participant Q as :Quotation
  actor EC as External Contractor
  actor FM as Facilities Manager
  participant P as :TicketEventPublisher
  participant L as :AuditLogObserver
  participant E as :EmailNotificationObserver
  FS->>+V: requestQuotation(ticketId)
  V->>+C: listApprovedContractors(category)
  C-->>-V: contractors
  FS->>V: sendRFQ(contractors, scope, deadline)
  V->>+C: sendRFQ(ticketId, contractors, scope, deadline)
  loop for each selected contractor
    C->>C: createRFQ(contractor, scope, deadline)
    C->>P: publish(RFQCreated)
    P->>E: update(event) for External Contractor
  end
  C->>+T: sendRFQ()
  T-->>-C: status = Waiting for Quotation
  C-->>-V: RFQs sent
  EC->>V: submitQuotation(rfqId, amount, scope, duration, validity)
  V->>+C: submitQuotation(...)
  C->>+Q: create(...)
  Q-->>-C: quotationId
  C->>P: publish(QuotationSubmitted)
  C-->>-V: quotation received
  opt revision requested
    FS->>V: requestRevision(quotationId, comment)
    V->>C: requestRevision(quotationId, comment)
    C->>P: publish(RevisionRequested)
    EC->>V: submitQuotation(revised)
    V->>C: submitQuotation(revised)
  end
  FS->>V: approveQuotation(quotationId)
  V->>+C: approveQuotation(quotationId)
  alt amount above threshold
    C->>P: publish(CoApprovalRequested)
    P->>E: update(event) for Facilities Manager
    FM->>V: coApprove(quotationId)
    V->>C: coApprove(quotationId)
  else amount within threshold
    Note over C: approval proceeds directly
  end
  C->>+Q: approve(approver)
  Q-->>-C: approved
  C->>+T: approveQuotation()
  T->>+P: publish(QuotationApproved)
  par notify contractor
    P->>E: update(event) for External Contractor
  and notify Requester
    P->>E: update(event) for Requester
  and audit
    P->>L: update(event)
  end
  P-->>-T: published
  T-->>-C: status = Assigned
  C-->>-V: contractor assignment created
  V-->>-FS: quotation approved
```

### draw.io steps
1. Lifelines left → right: `Facilities Supervisor`, `:QuotationView «boundary»`, `:QuotationController «control»`, `:Ticket «entity»`, `:Quotation «entity»`, `External Contractor`, `Facilities Manager`, `:TicketEventPublisher «control»`, `:AuditLogObserver`, `:EmailNotificationObserver`.
2. Fragments: `loop [for each selected contractor]`, `opt [revision requested]`, `alt [amount > threshold] / [else]`, `par` (notify contractor ‖ notify Requester ‖ audit).
3. Self-call `createRFQ(...)` on `:QuotationController` is drawn as a looped arrow with a nested activation bar.

## Figure 9.6 – Ticket State Machine

**draw.io file:** `diagrams/06_state_ticket.drawio`

### Mermaid source

```mermaid
stateDiagram-v2
  state "Submitted" as Submitted
  state "Under Review" as UnderReview
  state "Waiting for Quotation" as WFQ
  state "Assigned" as Assigned
  state "Scheduled" as Scheduled
  state "In Progress" as InProgress
  state "Completed - Awaiting Confirmation" as CAC
  state "Reopened" as Reopened
  state "Closed" as Closed
  [*] --> Submitted : T1 submit [mandatory fields valid] / generateReference(), startResponseTimer()
  Submitted --> UnderReview : T2 openForTriage [role = Facilities Supervisor] / logTransition()
  UnderReview : T3 recordTriage [priority and route set] / stopResponseTimer(), startResolutionTimer()
  UnderReview : T4 requestClarification [information missing] / notifyRequester()
  UnderReview --> Closed : T5 linkAsDuplicate [primary ticket open] / closureReason = Duplicate, subscribeRequester()
  UnderReview --> Closed : T6 reject [reason provided] / closureReason = Rejected, notifyRequester()
  UnderReview --> Assigned : T7 assignTechnician [route = Internal and technician qualified] / createAssignment(), notifyAssignee()
  UnderReview --> WFQ : T8 sendRFQ [route = External and 1 to 3 contractors] / createRFQs(), pauseResolutionTimer()
  WFQ : T9 submitQuotation [RFQ open] / storeQuotation(), notifySupervisor()
  WFQ : T10 requestRevision [RFQ open] / notifyContractor()
  WFQ : T11 rfqDeadlinePassed [no RFQ open] / alertSupervisor()
  WFQ --> Assigned : T12 approveQuotation [amount within threshold or manager co-approved] / createContractorAssignment(), resumeResolutionTimer()
  WFQ --> UnderReview : T13 rejectAllQuotations [reasons recorded] / resumeResolutionTimer(), notifySupervisor()
  Assigned : T14 acceptAssignment [actor = Assignee] / recordResponse()
  Assigned --> UnderReview : T15 declineAssignment [reason provided] / closeAssignment(), notifySupervisor()
  Assigned --> UnderReview : T16 releaseAssignment [work not started and reason provided] / closeAssignment(), notifySupervisor()
  Assigned --> Scheduled : T17 confirmVisit [assignment accepted and (no conflict or override permitted)] / saveSchedule(), notifyParties()
  Scheduled --> Scheduled : T18 reschedule [no conflict or override permitted] / updateSchedule(), notifyParties()
  Scheduled --> InProgress : T19 startWork [actor = assigned Assignee] / recordStartTime(), notifyRequester()
  InProgress --> CAC : T20 completeWork [evidence photos at least 1] / stopResolutionTimer(), notifyRequester()
  CAC --> Closed : T21 confirmCompletion [actor = Requester] / closureReason = Confirmed, enableRating()
  CAC --> Closed : T22 after(5 working days) [no Requester response] / closureReason = Auto-Confirmed
  CAC --> Reopened : T23 reopen [reason provided] / logReason(), notifySupervisor()
  Reopened --> UnderReview : T24 openForTriage [role = Facilities Supervisor] / logTransition()
  Closed --> [*] : T25 after(5 years) [retention elapsed] / anonymize()
```

### draw.io steps
1. Nine *UML → State* rounded rectangles: `Submitted`, `Under Review`, `Waiting for Quotation`, `Assigned`, `Scheduled`, `In Progress`, `Completed - Awaiting Confirmation`, `Reopened`, `Closed`; plus an initial pseudostate (filled circle) and a final state (bull’s-eye).
2. Give `Under Review`, `Waiting for Quotation`, and `Assigned` a second compartment listing their **internal transitions** (T3, T4 / T9, T10, T11 / T14) – these do not exit the state.
3. Draw transitions T1 – T25 from Table 9.1 with solid arrows; label each exactly `event [guard] / action` as in Table 9.1 (use `;` between actions as in the table; the Mermaid source uses `,` only because Mermaid treats `;` as a line break). `T18 reschedule` is a self-transition arrow on `Scheduled`.
4. Add a note attached to the diagram frame: “In all active states: slaCheck [elapsed ≥ 80% of target] / alertSupervisor()”.
5. Layout tip: main path top-to-bottom (Submitted → … → Closed), Waiting for Quotation to the right of Under Review, Reopened at the left returning to Under Review.

## Figure 11.1 – State pattern structure

**draw.io file:** `diagrams/07_pattern_state.drawio`

### Mermaid source

```mermaid
classDiagram
  direction LR
  class Ticket {
    -state: TicketState
    -status: TicketStatus
    +openForTriage()
    +assignTechnician(t)
    +sendRFQ(contractors)
    +approveQuotation(q)
    +confirmVisit(s)
    +startWork()
    +completeWork(evidence)
    +confirmCompletion()
    +reopen(reason)
    ~setState(s: TicketState)
  }
  class TicketState {
    <<interface>>
    +openForTriage(t: Ticket)
    +assignTechnician(t: Ticket, tech)
    +sendRFQ(t: Ticket, contractors)
    +approveQuotation(t: Ticket, q)
    +confirmVisit(t: Ticket, s)
    +startWork(t: Ticket)
    +completeWork(t: Ticket, e)
    +confirmCompletion(t: Ticket)
    +reopen(t: Ticket, reason)
    +linkAsDuplicate(t: Ticket, p)
    +reject(t: Ticket, reason)
  }
  Ticket o--> "1" TicketState : state
  TicketState <|.. SubmittedState
  TicketState <|.. UnderReviewState
  TicketState <|.. WaitingForQuotationState
  TicketState <|.. AssignedState
  TicketState <|.. ScheduledState
  TicketState <|.. InProgressState
  TicketState <|.. CompletedAwaitingConfirmationState
  TicketState <|.. ReopenedState
  TicketState <|.. ClosedState
```

### draw.io steps
1. *UML → Class* boxes: `Ticket` (attributes `-state: TicketState`, operations as shown), interface `«interface» TicketState`, and the nine concrete state classes (names only).
2. `Ticket` → `TicketState`: aggregation (hollow diamond at Ticket) labelled `state`, multiplicity 1.
3. Realization arrows (dashed line, hollow triangle) from each concrete state to `TicketState`.

## Figure 11.2 – Strategy pattern structure

**draw.io file:** `diagrams/08_pattern_strategy.drawio`

### Mermaid source

```mermaid
classDiagram
  direction LR
  class SchedulingController {
    +checkConflicts(ticketId, window)
  }
  class SpaceRuleEngine {
    -strategies: Map~SpaceType, SpaceRuleStrategy~
    +evaluate(window, events, spaceType) ConflictReport
    +suggestWindows(window, events, spaceType) List~Window~
  }
  class SpaceRuleStrategy {
    <<interface>>
    +evaluate(window, events) ConflictReport
    +suggestWindows(window, events) List~Window~
    +isOverridePermitted(conflict, priority) boolean
  }
  SchedulingController --> SpaceRuleEngine : uses
  SpaceRuleEngine o--> "5" SpaceRuleStrategy : strategies
  SpaceRuleStrategy <|.. ClassroomRuleStrategy
  SpaceRuleStrategy <|.. LaboratoryRuleStrategy
  SpaceRuleStrategy <|.. OfficeRuleStrategy
  SpaceRuleStrategy <|.. DormitoryRuleStrategy
  SpaceRuleStrategy <|.. SharedAreaRuleStrategy
  SpaceRuleStrategy ..> SpaceRule : reads parameters
```

### draw.io steps
1. Classes `SchedulingController`, `SpaceRuleEngine` (context), `«interface» SpaceRuleStrategy`, five concrete strategies, and `SpaceRule`.
2. `SchedulingController` → `SpaceRuleEngine`: association `uses`; `SpaceRuleEngine` ◇→ `SpaceRuleStrategy`: aggregation `strategies`; realization arrows from the five strategies; dashed dependency from `SpaceRuleStrategy` to `SpaceRule` labelled `reads parameters`.

## Figure 11.3 – Observer pattern structure

**draw.io file:** `diagrams/09_pattern_observer.drawio`

### Mermaid source

```mermaid
classDiagram
  direction LR
  class Ticket {
    +confirmVisit(s)
  }
  class TicketEventPublisher {
    -observers: List~TicketEventObserver~
    +attach(o: TicketEventObserver)
    +detach(o: TicketEventObserver)
    +publish(e: TicketEvent)
  }
  class TicketEventObserver {
    <<interface>>
    +update(e: TicketEvent)
  }
  class TicketEvent {
    +type
    +ticketId
    +actorId
    +occurredAt
  }
  Ticket --> TicketEventPublisher : publishes
  TicketEventPublisher o--> "*" TicketEventObserver : observers
  TicketEventObserver <|.. InAppNotificationObserver
  TicketEventObserver <|.. EmailNotificationObserver
  TicketEventObserver <|.. SlaMonitorObserver
  TicketEventObserver <|.. AuditLogObserver
  EmailNotificationObserver --> EmailGatewayAdapter : sends via
  TicketEventPublisher ..> TicketEvent
```

### draw.io steps
1. Classes `Ticket`, `TicketEventPublisher` (subject), `«interface» TicketEventObserver`, `TicketEvent`, and the four concrete observers `InAppNotificationObserver`, `EmailNotificationObserver`, `SlaMonitorObserver`, `AuditLogObserver`, plus `EmailGatewayAdapter`.
2. `Ticket` → `TicketEventPublisher` association `publishes`; publisher ◇→ observer interface multiplicity `*`; realization arrows from the four observers; `EmailNotificationObserver` → `EmailGatewayAdapter` association `sends via`.

## Figure 12.1 – 4-tier architecture

**draw.io file:** `diagrams/10_architecture.drawio`

### Mermaid source

```mermaid
flowchart TB
  subgraph T1["Tier 1 - Presentation (client)"]
    SPA["Responsive web SPA<br/>Requester, Supervisor, Assignee, Manager, Admin views"]
  end
  subgraph T2["Tier 2 - Application (modular monolith)"]
    API["REST API + RoleGuard"]
    M1["M1 Auth & RBAC"]
    M2["M2 Ticket Management"]
    M3["M3 Campus Space & Rule Engine"]
    M5["M5 Maintenance Scheduling"]
    M6["M6 Quotation & Contractor"]
    M7["M7 SLA & Notification Engine"]
    M8["M8 Reporting"]
  end
  subgraph T3["Tier 3 - Integration"]
    M4["M4 Read-Only Academic Adapter"]
    EGA["Email Gateway Adapter"]
  end
  subgraph T4["Tier 4 - Data"]
    DB[("Relational database<br/>append-only audit table")]
    OBJ[("Object storage<br/>photos and evidence")]
    RR[("Read replica")]
  end
  UTS["«external» University Timetabling System"]
  MAIL["«external» University Email Service"]
  SPA -- "HTTPS / JSON" --> API
  API --> M1 & M2 & M5 & M6 & M8
  M5 --> M3 & M4 & M2
  M6 --> M2
  M2 -- events --> M7
  M7 --> EGA
  M4 -- "GET only, every 15 min" --> UTS
  EGA -- SMTP --> MAIL
  M1 & M2 & M3 & M5 & M6 & M7 --> DB
  M4 --> DB
  M2 --> OBJ
  M8 --> RR
  DB -. replication .-> RR
```

### draw.io steps
1. Four horizontal containers (rounded rectangles, light fill) stacked top → bottom: `Tier 1 – Presentation`, `Tier 2 – Application (modular monolith)`, `Tier 3 – Integration`, `Tier 4 – Data`.
2. Inside Tier 2 draw `REST API + RoleGuard` on top and the modules M1, M2, M3, M5, M6, M7, M8 as *UML → Component* boxes. In Tier 3: `M4 Read-Only Academic Adapter` and `Email Gateway Adapter`. In Tier 4: cylinders `Relational database (append-only audit table)`, `Object storage`, `Read replica`.
3. External systems to the right as components stereotyped `«external»`: `University Timetabling System`, `University Email Service`.
4. Arrows as in the Mermaid source; label `HTTPS / JSON`, `events`, `GET only, every 15 min`, `SMTP`, `replication`.

## Figure A.1 – Logical ERD

**draw.io file:** `diagrams/11_erd.drawio`

### Mermaid source

```mermaid
erDiagram
  ROLE ||--o{ USER : "assigned to"
  USER ||--o{ TICKET : "submits"
  SPACE_TYPE ||--o{ LOCATION : "classifies"
  SPACE_TYPE ||--o{ SPACE_RULE : "constrained by"
  LOCATION ||--o{ TICKET : "affected by"
  LOCATION ||--o{ ACADEMIC_EVENT : "occupied by"
  CATEGORY ||--o{ TICKET : "categorizes"
  TICKET ||--o{ TICKET_ATTACHMENT : "has"
  TICKET ||--o{ TICKET_LINK : "primary of"
  TICKET ||--o{ ASSIGNMENT : "has"
  ASSIGNMENT ||--o{ WORK_NOTE : "records"
  USER |o--o{ ASSIGNMENT : "technician"
  CONTRACTOR |o--o{ ASSIGNMENT : "contractor"
  TICKET ||--o{ QUOTATION_REQUEST : "has"
  CONTRACTOR ||--o{ QUOTATION_REQUEST : "receives"
  QUOTATION_REQUEST ||--o| QUOTATION : "answered by"
  TICKET ||--o{ SCHEDULE : "has"
  TICKET ||--o{ AUDIT_LOG : "logged in"
  TICKET ||--o| RATING : "rated by"
  USER ||--o{ NOTIFICATION : "receives"
  SLA_TARGET ||--o{ TICKET : "applies to"
  USER { int user_id PK
    string name
    string email
    string university_id
    int role_id FK
    string status }
  ROLE { int role_id PK
    string role_name }
  CONTRACTOR { int contractor_id PK
    string company_name
    string categories
    string approval_status }
  SPACE_TYPE { int space_type_id PK
    string name }
  SPACE_RULE { int rule_id PK
    int space_type_id FK
    string rule_type
    string parameters
    string overridable_by }
  LOCATION { int location_id PK
    int space_type_id FK
    string building
    string floor
    string room_or_area
    string contact }
  CATEGORY { int category_id PK
    string name }
  TICKET { int ticket_id PK
    string reference UK
    int requester_id FK
    int location_id FK
    int category_id FK
    string priority FK
    string status "9 states"
    string closure_reason
    datetime created_at }
  TICKET_ATTACHMENT { int attachment_id PK
    int ticket_id FK
    string kind "REPORT or EVIDENCE"
    string file_ref }
  TICKET_LINK { int link_id PK
    int primary_ticket_id FK
    int duplicate_ticket_id FK }
  ASSIGNMENT { int assignment_id PK
    int ticket_id FK
    int technician_id FK "nullable"
    int contractor_id FK "nullable"
    string response
    datetime response_at }
  WORK_NOTE { int note_id PK
    int assignment_id FK
    int author_id FK
    string text
    datetime created_at }
  QUOTATION_REQUEST { int rfq_id PK
    int ticket_id FK
    int contractor_id FK
    string scope
    datetime deadline
    string status }
  QUOTATION { int quotation_id PK
    int rfq_id FK
    decimal amount
    string currency
    string duration
    date valid_until
    string decision
    int decided_by FK
    int co_approved_by FK "nullable" }
  SCHEDULE { int schedule_id PK
    int ticket_id FK
    datetime start_at
    datetime end_at
    boolean conflict_flag
    string override_reason
    int confirmed_by FK }
  ACADEMIC_EVENT { int event_id PK
    int location_id FK
    string event_type "CLASS, EXAM, BOOKING"
    datetime start_at
    datetime end_at
    string source_ref
    datetime synced_at }
  AUDIT_LOG { int audit_id PK
    int ticket_id FK
    int actor_id FK
    string action
    string old_value
    string new_value
    datetime at }
  RATING { int rating_id PK
    int ticket_id FK
    int score "1-5"
    string comment }
  NOTIFICATION { int notification_id PK
    int user_id FK
    int ticket_id FK
    string channel
    datetime sent_at
    datetime read_at }
  SLA_TARGET { string priority PK
    string response_target
    string resolution_target }
```

### draw.io steps
1. Use *Entity Relation → Table* shapes (or *Arrange → Insert → Advanced → From Text → SQL*) for the 20 entities with the attributes listed in the Mermaid source; mark `PK` and `FK`.
2. Connect with crow’s-foot edges (*Entity Relation* connectors): `1` (mandatory one) and `0..*` (zero or many) exactly as in the relationship lines of the Mermaid source.
3. Add a note: “Assignment: exactly one of technician_id / contractor_id (CHECK). AuditLog: no UPDATE/DELETE.”
