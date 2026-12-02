# Project Status Report and Lessons Learned
## RCHN Patient Intake and Scheduling System Replacement

**Consultant:** Arianna McGhee
**Role:** Associate Consultant, Executive Perspective, NovaTech Consulting
**Client:** Regional Care Health Network (RCHN)
**Reporting Period:** Sprint 7 of 10 (Project Week 21 of 32)
**Report Date:** December 2, 2026

---

## Executive Summary

At the close of Sprint 7 (Project Week 21 of 32), the RCHN Patient Intake and Scheduling System Replacement holds an overall Red status driven by an escalated clinical operational risk, even though the final go-live date remains achievable. Integration testing for the insurance eligibility interface is nine days behind schedule because vendor documentation arrived without sample payloads, requiring two weeks of unplanned vendor support that pushed cumulative spend to $1,062,000 against a $998,000 plan ($64,000 or 6.4% over baseline, leaving $418,000 across the final three sprints). Meanwhile, Risk R-04 (clinic staff training availability during flu season) escalated from medium to high because the planned training window now overlaps peak patient volume across RCHN's six clinics, alongside the early roll-off of a business analyst. The team has prepared a recovery sequence that protects the launch date by deferring a pending provider mobile schedule view change request while keeping two funded scope additions—SMS appointment reminders and Spanish language intake screens—on track. To keep the engagement moving forward, Project Sponsor Marcus Webb and Chief Medical Officer Dr. Angela Torres need to approve the feature deferral and an adjusted clinic training schedule at Thursday's executive steering committee meeting.

---

## Status Reporting Fundamentals

When a status report is incomplete or overly optimistic, leadership makes decisions based on an inaccurate picture of project health, which can lead to missed opportunities to adjust resources or scope before a minor setback becomes a major failure. Hiding or delaying bad news shrinks the window of time executives have to respond, leaving them with fewer practical options once a deadline is already at risk. By the time a hidden issue finally surfaces, the team may be forced into expensive rush fixes or delayed launches that could have been avoided. Raising concerns early shows professional responsibility because it prioritizes project success and transparency over short-term comfort. Ultimately, honest reporting gives stakeholders the clear facts they need to support the team and keep the engagement on track.

---

## Project Health: RAG Status

| Dimension | Rating | Basis for Rating |
|---|---|---|
| Schedule | Amber | Integration testing on the insurance eligibility interface is nine days behind plan and two of three Sprint 7 commitments were delivered, but a proposed recovery sequence defers one pending feature to keep the go-live date intact pending steering committee approval. |
| Budget | Amber | Actual spend is $1,062,000 against a planned spend of $998,000 ($64,000 or 6.4% over plan) due to two weeks of unplanned vendor integration support; $418,000 remains out of the $1,480,000 budget for three sprints, requiring tight vendor hour controls. |
| Scope | Green | Two change requests—SMS appointment reminders and Spanish language intake screens—were formally approved and funded, while the single pending change request (provider mobile schedule view) is isolated as the deferral candidate for schedule recovery. |
| Risk | Red | Risk R-04 (clinic staff training during flu season) escalated from medium to high due to overlap with peak patient volume, compounded by missing vendor sample payloads and a business analyst rolling off two weeks early, requiring immediate leadership action. |

**Budget variance:** $64,000 over planned position at end of Sprint 7 (6.4 percent).

---

## Status Narrative

### Accomplishments This Period
- Completed two of three planned Sprint 7 commitments for the patient intake and scheduling modernization workstream.
- Advanced integration work on the insurance eligibility interface while identifying a nine-day testing delay early enough to build a timeline recovery option.
- Processed and integrated two approved scope change requests—SMS appointment reminders and Spanish language intake screens—into the project baseline.

### Planned for Next Period
- Complete the delayed insurance eligibility interface integration testing and validate sample payloads with the vendor during Sprint 8.
- Execute the proposed schedule recovery sequence by deferring the pending provider mobile schedule view change request to keep the go-live date intact.
- Reassign remaining business analyst tasks and adjust the clinic staff training plan to minimize disruption during peak flu season volume.

### Decisions or Approvals Required
- **Approve Schedule Recovery Sequence & Feature Deferral:** Marcus Webb (Project Sponsor) needs to approve deferring the pending provider mobile schedule view change request to protect the go-live date by Thursday's executive steering committee meeting.
- **Approve Flu-Season Clinic Training Adjustment:** Dr. Angela Torres (Chief Medical Officer) and Marcus Webb need to approve a revised staff training schedule for Risk R-04 that avoids peak patient volume windows by Thursday's executive steering committee meeting.

---

## Lessons Learned Register

### Entry 1
- **Category:** What Did Not Work
- **Project Phase:** Execution
- **What Happened:** Vendor interface documentation for the insurance eligibility module arrived without sample payloads, causing a nine-day delay in Sprint 7 integration testing and requiring two weeks of unplanned vendor integration support that pushed actual spend $64,000 (6.4%) over the planned $998,000 baseline.
- **Recommendation for Future Projects:** Require external vendors to deliver validated sample payloads and API test data as a formal milestone deliverable before integration testing is scheduled, and cap or pre-approve hourly vendor support blocks in the statement of work.

### Entry 2
- **Category:** Risk or Issue Insight
- **Project Phase:** Planning
- **What Happened:** Risk R-04 escalated from medium to high during Sprint 7 because the planned clinic staff training window overlapped peak seasonal flu volume across RCHN's six clinics, creating an operational conflict where pulling staff off the floor would disrupt patient care.
- **Recommendation for Future Projects:** Cross-check all end-user training and cutover schedules against the client's seasonal operational calendar during initial project planning, and build flexible, off-peak or staggered training blocks before locking in rollout dates.

### Entry 3
- **Category:** What Worked Well
- **Project Phase:** Monitoring and Control
- **What Happened:** Using a formal change request process allowed the team to integrate two funded scope additions—SMS appointment reminders and Spanish language intake screens—without uncontrolled scope creep, while keeping a third pending request (provider mobile schedule view) isolated so it can be cleanly deferred to protect the go-live date.
- **Recommendation for Future Projects:** Maintain a strict change control log that separates funded, approved requests from pending items so pending features can serve as immediate schedule recovery levers throughout execution.

---

## Recommendation to RCHN Leadership

RCHN leadership should approve two immediate actions at Thursday's executive steering committee meeting: first, formally defer the pending provider mobile schedule view change request to a post-launch phase so the team can execute its Sprint 8 recovery sequence and protect the go-live date; second, authorize a staggered, off-peak clinic staff training schedule across all six clinics so clinical operations are not disrupted during peak flu season. This recommendation directly applies **Lessons Learned Entry 2 (Risk or Issue Insight — Planning)**, which demonstrated that scheduling end-user training without accounting for seasonal clinical demand turned Risk R-04 into a high-severity operational threat, as well as **Lessons Learned Entry 3 (What Worked Well — Monitoring and Control)**, which showed how isolating pending change requests preserves a clean lever to recover schedule slippage without sacrificing core launch commitments.

---

*NovaTech Consulting | IT 3310 IT Project Management | Governors State University | Fall 2026*
