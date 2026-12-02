# AI Tools in Project Management — RCHN Project Evaluation

**Course:** IT 3310 · IT Project Management  


**Deliverable:** Artifact 12 · AI Tools Evaluation  


**Context:** NovaTech Consulting — RCHN Project (Development Team Role)  


**Date:** December 2, 2026  

---

## 1. AI Tools Fundamentals

### Scheduling & Planning vs. Decision Support
A scheduling and planning tool helps structure timelines, tasks, and resource allocation so the project team can organize and visualize upcoming work. By contrast, a decision support tool acts more like a collaborative sounding board that helps compare options, organize evidence, and model scenarios to inform human judgment. For the RCHN project right now, **Decision Support** (or **Communication & Reporting**, depending on the workflow) is most valuable because it helps the team weigh technical and workflow trade-offs clearly while keeping final calls with people.

---

## 2. AI Tool Evaluation Matrix

### Step 1 · Use Case Definition
Drafting a weekly stakeholder status summary from non-PHI project schedules, risk registers, and team meeting notes, reviewed by the Project Manager before stakeholder distribution. It would not receive any patient information (PHI/ePHI), clinical records, patient identifiers, or unredacted staff/HR records.

### Step 2 · Evidence Plan
For each tool, I will check official vendor product documentation, pricing and licensing pages, security and trust center portals, privacy/data-retention policies, and hands-on testing with sample non-PHI project notes. If I cannot confirm a capability or policy, I will lower the relevant criteria score to reflect that gap and mark the privacy and security threshold as **Unresolved** so the tool cannot be recommended until verified.

### Step 3 · Evaluation Summary

| Tool | Category | Accuracy (25%) | Integration (20%) | Cost / Value (20%) | Ethics / Privacy (20%) | Ease of Adoption (15%) | Weighted Total | Threshold | Eligibility |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Microsoft 365 Copilot** | Communication & Reporting | 4 | 4 | 3 | 4 | 4 | **3.80 / 5.00** | **MET** | Can be recommended |
| **Notion AI** | Communication & Reporting | 3 | 4 | 3 | 3 | 4 | **3.35 / 5.00** | **UNRESOLVED** | Cannot be recommended |
| **Claude Team** | Communication & Reporting | 4 | 2 | 3 | 3 | 3 | **3.05 / 5.00** | **UNRESOLVED** | Cannot be recommended |

### Detailed Tool Evidence & Open Questions

#### 1. Microsoft 365 Copilot
* **Category:** Communication & Reporting
* **Weighted Score:** 3.80 / 5.00 (`Accuracy: 4`, `Integration: 4`, `Cost / Value: 3`, `Ethics / Privacy: 4`, `Ease of Adoption: 4`)
* **Privacy & Security Threshold:** Met (for scoped non-PHI project workflows)
* **Evidence:** Microsoft documentation confirms data stays inside the Microsoft 365 tenant boundary, respects existing permissions, does not train foundation models on customer data, and provides citations in Word, Teams, and Planner.
* **Open Questions:** Unverified on RCHN's actual status templates, exact add-on license ROI for a small team, and pending confirmation from RCHN IT/compliance on tenant settings.

#### 2. Notion AI
* **Category:** Communication & Reporting
* **Weighted Score:** 3.35 / 5.00 (`Accuracy: 3`, `Integration: 4`, `Cost / Value: 3`, `Ethics / Privacy: 3`, `Ease of Adoption: 4`)
* **Privacy & Security Threshold:** Unresolved
* **Evidence:** Verified from Notion AI security & privacy practices that Notion AI works directly inside workspace docs, project trackers, and meeting notes, respects existing workspace permissions, and does not use customer data to train models by default. However, Free, Plus, and Business plans retain AI data with model providers for up to 30 days, while zero data retention and HIPAA BAA eligibility require an Enterprise plan.
* **Open Questions:** Unverified whether RCHN uses Notion as its system of record, which plan tier would be licensed, and whether RCHN IT/compliance approves the data-retention terms.

#### 3. Claude Team
* **Category:** Communication & Reporting
* **Weighted Score:** 3.05 / 5.00 (`Accuracy: 4`, `Integration: 2`, `Cost / Value: 3`, `Ethics / Privacy: 3`, `Ease of Adoption: 3`)
* **Privacy & Security Threshold:** Unresolved
* **Evidence:** Verified from Anthropic's commercial privacy documentation that Claude Team provides shared workspace projects, centralized billing/admin controls, and does not train generative models on team workspace data by default. It performs strongly when synthesizing technical risk details and status updates, but lacks native integration with RCHN's existing Microsoft/PM files without manual uploads or copy-pasting, and HIPAA BAA coverage is unavailable on Claude Team (Enterprise-only).
* **Open Questions:** Unverified on RCHN sample status templates, whether manual copy-pasting creates accidental data-exposure risk, and whether RCHN compliance approves a non-BAA Team tier for non-PHI project work.

---

## 3. Ethics and Data Privacy Assessment

### Part 1 · HIPAA and Privacy
Using Microsoft 365 Copilot on non-PHI project schedules, risk logs, and meeting notes keeps patient data out of the tool, though internal project notes can still be sensitive. Microsoft's policies state that data stays inside the company's tenant, follows existing file permissions, and is not used to train AI models, while any future use with patient data would require a HIPAA review and a signed BAA. Because RCHN IT and compliance still need to check our tenant settings, add-on value, and templates, those checks remain required before full rollout.

### Part 2 · Bias and Transparency
Even without patient data, an AI tool can make up details, miss key risks, or make project progress look better or worse than it really is based on the notes it reads. Before relying on it, the team should test it on sample RCHN notes, check every detail against our real schedules and risk logs, and save a record of what was changed. Having the Project Manager review and approve every summary ensures a real person is responsible for what goes out to stakeholders.

---

## 4. Tool Recommendation

* **Recommended Tool:** Microsoft 365 Copilot

### Use Case and Data Boundaries
This covers drafting weekly status updates from non-PHI project schedules, risk logs, and meeting notes for the Project Manager to review before sharing. The tool may only use non-PHI project files and notes, and it must never receive patient records, patient names or IDs, or private staff records. Because Microsoft's tenant rules cover this non-PHI work, the team can use it for first drafts as long as the Project Manager checks and approves every update first.

### Rationale, Limits, and Conditions
Microsoft 365 Copilot scored highest (**3.80 / 5.00**) over Notion AI (**3.35**) and Claude Team (**3.05**) and is the only tool with a **Met** threshold because it works inside Word and Teams and keeps data inside the tenant. Its main limits are that we have not tested it on RCHN's exact templates yet, we still need to confirm whether the add-on license is worth the cost for a small team, and AI drafts can still include errors. Before full use, RCHN IT must confirm tenant settings, the Project Manager must test sample updates, and human review must stay required for every draft.
