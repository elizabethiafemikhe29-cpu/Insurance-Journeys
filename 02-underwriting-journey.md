# Underwriting Journey

## Overview

This document describes the end-to-end underwriting process for a digital insurance platform — from the point a buyer submits a proposal to the point a policy decision is made and communicated.

---

## Roles Involved

| Role | Responsibility |
|------|---------------|
| Buyer | Submits proposal and supporting documents |
| System | Validates data, applies underwriting rules |
| Underwriter | Reviews referrals and makes decisions |
| Admin | Manages exceptions and escalations |

---

## Journey Stages

### Stage 1 — Proposal Submission
The buyer completes a proposal form on the platform. The system captures risk data.

### Stage 2 — Automated Risk Assessment
The system checks the proposal against pre-defined underwriting rules (e.g. age limits, sum insured thresholds, exclusions).

### Stage 3 — Decision Gateway
- **Straight-Through Processing (STP):** Low-risk proposals are automatically accepted.
- **Referral:** Medium-risk proposals are flagged for human review.
- **Decline:** High-risk proposals are automatically rejected.

### Stage 4 — Manual Underwriting (Referral Cases)
The underwriter reviews the referred case, may request additional documents, and makes a final decision.

### Stage 5 — Policy Decision Communication
The buyer is notified of the outcome — acceptance (with premium), counter-offer, or decline — via email/SMS.

---

## Process Flow Diagram

```mermaid
flowchart TD
    A([Buyer Submits Proposal]) --> B[System Validates Data]
    B --> C{Data Complete?}
    C -- No --> D[Prompt Buyer to Complete Form]
    D --> A
    C -- Yes --> E[Automated Risk Assessment]
    E --> F{Risk Decision}
    F -- Low Risk --> G[Auto-Accept: Generate Quote]
    F -- Medium Risk --> H[Flag for Manual Review]
    F -- High Risk --> I[Auto-Decline]
    H --> J[Underwriter Reviews Case]
    J --> K{Underwriter Decision}
    K -- Accept --> L[Generate Quote with Terms]
    K -- Counter-Offer --> M[Revised Terms Sent to Buyer]
    K -- Decline --> N[Decline Letter Issued]
    G --> O[Buyer Notified: Accepted]
    L --> O
    M --> P[Buyer Reviews Counter-Offer]
    P --> Q{Buyer Accepts?}
    Q -- Yes --> O
    Q -- No --> R([Journey Ends: No Policy])
    N --> S([Journey Ends: Declined])
    I --> S
    O --> T([Proceed to Policy Issuance])
```

---

## Underwriting Rules (Sample YAML)

```yaml
underwriting_rules:
  motor_third_party:
    age_of_vehicle_max_years: 15
    driver_age_min: 18
    driver_age_max: 70
    automatic_accept_threshold: low_risk
    referral_threshold: medium_risk
    automatic_decline_threshold: high_risk

  risk_scoring:
    low_risk:
      score_range: 0–39
      action: straight_through_processing
    medium_risk:
      score_range: 40–69
      action: refer_to_underwriter
    high_risk:
      score_range: 70–100
      action: automatic_decline
```

---

## Decision Data Contract (Sample JSON)

```json
{
  "underwriting_decision": {
    "proposal_id": "UW-2024-00123",
    "product": "Motor Third Party",
    "risk_score": 28,
    "decision": "accepted",
    "premium": 15000.00,
    "currency": "NGN",
    "decision_date": "2024-11-01",
    "decided_by": "system",
    "terms": {
      "cover_start": "2024-11-02",
      "cover_end": "2025-11-01",
      "exclusions": ["Commercial use", "Racing"]
    }
  }
}
```

---

## Notes and Edge Cases

- If a buyer abandons a referral case, it should auto-expire after **14 days**
- All manual underwriting decisions must be logged with a reason code
- Counter-offers must include an expiry date (recommended: **7 days**)

Step 5: Preview the File with the Mermaid Diagram
Why: You must confirm the diagram renders before pushing to GitHub, so you're not submitting broken documentation.

With the file open in VS Code, press Ctrl+Shift+V (Windows) — this opens the Markdown Preview
Or click the preview icon (split-screen icon) at the top right of VS Code
Scroll to the Process Flow Diagram section — you should see a proper flowchart rendered
If it shows the raw code instead of a diagram, confirm the Mermaid extension is installed (Step 1)


🔑 The golden rule: The diagram renders in the PREVIEW panel only — never in the raw editor. That is normal and correct.


PHASE 3 — Push to GitHub via VS Code
Step 6: Initialise Git in Your Folder (First Time Only)
Why: Git is the tracking system that records your changes. GitHub is the online home for that tracked work. You do this once per project.

In VS Code, open the Terminal: View → Terminal (or press Ctrl+`)
Type these commands one at a time, pressing Enter after each:

bashgit init
git add .
git commit -m "Add underwriting journey"