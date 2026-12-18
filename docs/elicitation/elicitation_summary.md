# CampusCare – Elicitation Summary (SRDD Section 4)

CSC455 – Software Engineering, Fall 2026 · Neemtallah Chidiac (202301977), Rayan Abi Frem (202400044)

Requirements were elicited between **2 and 8 November 2026**. Following the course instructor's guidance, the interview and questionnaire responses are **simulated, representative responses** of USEK students, faculty, and staff (SRDD Section 4.1). All figures below are the ones reported in SRDD Section 4; values marked *(remainder)* are the difference to 100% of a reported total.

## 1. Techniques and participants

| Technique | Participants / material | Purpose |
|---|---|---|
| Semi-structured interviews | Facilities Department maintenance coordinator (4 Nov, 40 min); senior maintenance technician (5 Nov, 25 min); two faculty members, one a computer-lab instructor (6 Nov, 20 min each). | Current workflow, space-specific constraints, contractor approval, pain points. |
| Online questionnaire | Google Forms, 2–8 Nov 2026; 142 valid responses. | Quantify reporting channels, status visibility, disruption frequency, feature value. |
| Document and data-format analysis | Fall 2026 final-examination schedule, course timetable view of the student portal, room-booking request form, 60 anonymized maintenance messages provided by the Facilities Department. | Identify AcademicEvent fields (room, start, end, event type) and duplicate-report frequency. |
| Brainstorming | Two team sessions using role mapping and "what can go wrong" analysis. | Space-type rules, ticket states, override policy, exception flows. |

## 2. Questions asked

### Facilities interview (I1–I8)

| # | Question |
|---|---|
| I1 | How are problems reported today, and how do you track them? |
| I2 | What information is usually missing from a report? |
| I3 | How do you decide what to handle first? |
| I4 | Which spaces have special access rules, and what are they? |
| I5 | How do you avoid disturbing classes and exams? How often does a conflict still happen? |
| I6 | When do you call a contractor, and how are quotations approved? Is there an amount limit? |
| I7 | How do you know a repair succeeded and the requester is satisfied? |
| I8 | Which indicators would help you manage workload and budget? |

### Questionnaire (Q1–Q8)

| # | Question |
|---|---|
| Q1 | Role (Student / Faculty Member / Administrative Staff; housing resident). |
| Q2 | Number of problems noticed last semester. |
| Q3 | Channel used for the last report (WhatsApp, e-mail, phone, in person, did not report). |
| Q4 | Were you informed of progress? (Always / Sometimes / Never) |
| Q5 | Has maintenance disturbed a class, lab, or exam you attended? (Never / Once / Several times) |
| Q6 | Usefulness (1–5): photo upload, room list, status notifications, confirming the fix, rating. |
| Q7 | Device you would use (Phone / Laptop / Both). |
| Q8 | Open: most frustrating part of reporting a problem today. |

## 3. Questionnaire results

### Q1 – Respondent profile (n = 142)

| Role | Respondents |
|---|---|
| Students | 104 (of whom 27 live in university housing) |
| Faculty members | 21 |
| Administrative staff | 17 |
| **Total** | **142** |

### Q3 – Channel used for the last report (n = 142)

| Channel | Share |
|---|---|
| WhatsApp | 38% |
| In person | 22% |
| Did not report | 22% |
| E-mail or phone | 18% *(remainder)* |

WhatsApp and in-person reports together account for 60% (85/142) of respondents.

### Q4 – Informed of progress (n = 111 respondents who reported)

| Answer | Share |
|---|---|
| Never | 46% |
| Sometimes | 37% |
| Always | 17% *(remainder)* |

### Q5 – Maintenance disturbed a class, lab, or exam ("Once" or "Several times")

| Group | Count | Share |
|---|---|---|
| Faculty members | 13 / 21 | 62% |
| Students | 44 / 104 | 42% |

### Q6 – Usefulness of features (mean score, 1–5)

| Feature | Mean |
|---|---|
| Status notifications | 4.7 |
| Photo upload | 4.5 |
| Confirming the fix | 4.2 |

### Q7 – Device for reporting

| Device | Share |
|---|---|
| Phone | 56% |
| Both | 33% |
| Laptop | 11% *(remainder)* |

89% chose Phone or Both.

### Q8 – Representative open answer

> "You send a WhatsApp and never know if anyone read it." (Student)

## 4. Interview and document-analysis highlights

| Source | Observation |
|---|---|
| Coordinator, I1 | "When a projector fails, I get five messages about the same room." |
| Coordinator, I2 | "On simple jobs, half the time goes to finding where the problem actually is." |
| Coordinator, I4 | Lab work needs safety-authorized staff; residences have quiet hours and require resident notice. |
| Coordinator, I6 | Quotations above about USD 1,000 require the Facilities Manager. |
| Coordinator, I8 | Work is tracked in a shared spreadsheet with no overdue view. |
| Technician, I7 | "We close the job when we leave; we rarely hear if it broke again." |
| Lab instructor | "They came to fix the AC in the middle of a practical exam." |
| Message sample | 14 of 60 sampled maintenance messages (23%) were duplicates. |

## 5. Findings traced to requirements (SRDD Table 4.1)

| # | Finding | Evidence | Requirements |
|---|---|---|---|
| F1 | Reporting is fragmented; no single record exists. | 60% (85/142) last reported via WhatsApp (38%) or in person (22%); 22% did not report at all (Q3). | FR-02, FR-04, FR-30 |
| F2 | Requesters rarely know the status of their report. | Of 111 who reported, 46% were never informed and 37% only sometimes (Q4); status notifications rated 4.7/5 (Q6). | FR-22, FR-26 |
| F3 | Vague locations waste technician time. | Coordinator, I2. | FR-05 |
| F4 | Photos help judge severity before a visit. | Photo upload rated 4.5/5 (Q6). | FR-03 |
| F5 | Maintenance has disturbed classes and exams. | 62% of faculty (13/21) and 42% of students (44/104) answered "Once" or "Several times" (Q5). | FR-17 – FR-20 |
| F6 | Labs and residences impose access constraints. | Coordinator, I4. | FR-06, FR-11, Table 1.1 |
| F7 | The same fault is reported many times. | 14 of 60 sampled messages (23%) were duplicates; Coordinator, I1. | FR-07, FR-09 |
| F8 | External work needs a quotation; large amounts need management sign-off. | Coordinator, I6 (about USD 1,000). | FR-12 – FR-15 |
| F9 | Completion is never verified with the requester. | Technician, I7; confirming the fix rated 4.2/5 (Q6). | FR-24, FR-25 |
| F10 | Most requesters would report from a phone. | 89% chose Phone (56%) or Both (33%) (Q7). | NFR-04, NFR-05 |
| F11 | Management lacks workload, overdue, and cost indicators. | Coordinator, I8. | FR-23, FR-27 |
