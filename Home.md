Here’s a structured protocol you can use to **classify the impact of issues (High/Medium/Low)** on a **platform hosting multiple controls**, where issues may arise from **data quality, control logic, or user experience (UX)**.

---

### 🔹 **Key Categories for Classification**
You’ll want to evaluate the impact based on these **core dimensions**:

1. **Business Impact**
2. **Control Function Impact**
3. **Data Quality & Integrity**
4. **User Experience (UX) / Accessibility**
5. **Regulatory / Compliance Risk**
6. **Frequency / Scope of Issue**
7. **Mitigation Availability**

---

### 🔹 **Impact Classification Criteria**

| **Category** | **High Impact** | **Medium Impact** | **Low Impact** |
|--------------|------------------|--------------------|----------------|
| **1. Business Impact** | Affects critical decision-making, revenue, or risk management functions; executive visibility | Impacts important but non-critical processes or business lines | Affects convenience features or internal workflows |
| **2. Control Function Impact** | Control is completely bypassed or non-functional; risk exposure is unmitigated | Control logic is partially working or producing inconsistent outputs | Cosmetic or minor deviations that don't affect core control behavior |
| **3. Data Quality & Integrity** | Corrupt, missing, or materially incorrect data used in control | Incomplete or stale data that causes degraded control performance | Minor display issues or small inconsistencies without downstream effects |
| **4. User Experience (UX)** | Users unable to perform key actions (e.g., triage, approve, investigate) | Slower workflow, confusing UI, or non-blocking errors | Cosmetic issues, typos, or non-disruptive usability concerns |
| **5. Regulatory / Compliance Risk** | Breach of compliance obligations or risk of audit finding | Possible delay in meeting compliance timelines | No material compliance implication |
| **6. Frequency / Scope** | Occurs frequently or across multiple controls / users / tenants | Limited to specific control types or edge cases | Rare, one-off, or reported by single user |
| **7. Mitigation Availability** | No workaround or automated mitigation possible | Manual workaround exists but is inefficient | Easy workaround available or issue is self-correcting |

> ✅ **Rule of Thumb**: If **2 or more categories** fall into the **High** column, classify the issue as **High** impact. If most are Medium or mixed, classify as **Medium**. Use **Low** only when all impacts are minor or isolated.

---

### 🔹 **Examples for Context**

| **Issue** | **Classification** | **Reasoning** |
|-----------|--------------------|----------------|
| Control not triggering for a critical trade approval process | High | Control function & compliance risk |
| Control working, but data is delayed by 4 hours | Medium | Data integrity is impacted, but control is functional |
| A UI label shows the wrong date format | Low | Cosmetic UX issue with no business or functional impact |
| Users can't acknowledge a control on mobile | Medium | UX impairment, workaround may exist on desktop |
| Control outputs incorrect result due to logic bug | High | Core logic failure impacting business decisions |

---

### 🔹 **SLA Recommendations for Triaging**

| **Impact Level** | **Initial Triage SLA** | **Fix or Mitigation SLA** | **Notes** |
|------------------|------------------------|----------------------------|------------|
| **High** | Within **1 business hour** | Mitigate/fix within **24–48 hours** | Requires cross-functional coordination |
| **Medium** | Within **1 business day** | Fix within **5–7 business days** | Communicate interim workaround if possible |
| **Low** | Within **2 business days** | Fix within **next planned sprint or cycle** | May be bundled with UX or tech debt backlog |

---

### 🔹 **Recommendations**
1. **Create a central triage dashboard** that logs issues by category and impact level.
2. **Auto-tag control metadata** (e.g., control type, business function) to assist in impact classification.
3. **Use labels** like `#DataIssue`, `#LogicBug`, `#UX`, `#ComplianceRisk` for filtering and alerts.
4. **Have predefined escalation paths** for High-impact issues, including notification to control owners, product owners, and compliance.
5. Incorporate **monthly retrospectives** to refine categorization accuracy and review misclassifications.

---

Would you like a table format or PDF doc that teams can reference during triage? I can also help you create a JIRA ticket template for logging these.