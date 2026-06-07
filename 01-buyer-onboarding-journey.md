# Journey 01: Buyer Onboarding and Account Journey

## Overview

This document describes the end-to-end journey a new buyer takes 
when registering and setting up an account on the digital insurance 
platform — from first landing on the platform to having a fully 
verified, active account ready to purchase insurance.

---

## Roles Involved

| Role | Responsibility |
|------|---------------|
| Buyer | Completes registration and verification steps |
| System | Validates data, sends notifications, creates account |
| Admin | Handles escalations and manual verifications |

---

## Journey Stages

### Stage 1 — Platform Discovery
The buyer lands on the platform for the first time, either via 
a direct link, referral, or marketing channel.

### Stage 2 — Registration
The buyer provides basic personal details to create an account — 
full name, email address, phone number, and password.

### Stage 3 — Email Verification
The system sends a verification email. The buyer must click the 
link to confirm their email address before proceeding.

### Stage 4 — Profile Completion
The buyer completes their profile — date of birth, address, 
and identification details (e.g. NIN, BVN, or passport number 
depending on jurisdiction).

### Stage 5 — Identity Verification (KYC)
The platform runs a KYC (Know Your Customer) check on the 
buyer's submitted details. This may be automated or manual 
depending on the platform's compliance setup.

### Stage 6 — Account Activation
Once KYC passes, the buyer's account is fully activated and 
they can proceed to browse and purchase insurance products.

---

## Process Flow Diagram

```mermaid
flowchart TD
    A([Buyer Lands on Platform]) --> B[Clicks Register]
    B --> C[Fills Registration Form\nName, Email, Phone, Password]
    C --> D[System Validates Form Data]
    D --> E{Data Valid?}
    E -- No --> F[Show Validation Errors]
    F --> C
    E -- Yes --> G[System Creates Account]
    G --> H[Verification Email Sent]
    H --> I{Buyer Verifies Email?}
    I -- No --> J[Resend Verification Email]
    J --> I
    I -- Yes --> K[Buyer Completes Profile\nDOB, Address, ID Details]
    K --> L[System Runs KYC Check]
    L --> M{KYC Result}
    M -- Pass --> N[Account Fully Activated]
    M -- Fail --> O[Manual Review by Admin]
    M -- Pending --> P[Buyer Notified:\nVerification in Progress]
    O --> Q{Admin Decision}
    Q -- Approve --> N
    Q -- Reject --> R[Account Rejected\nBuyer Notified]
    P --> L
    N --> S([Buyer Can Now Purchase Insurance])
    R --> T([Journey Ends: Account Not Created])
```

---

## Key Business Rules

- Email verification link must expire after **24 hours**
- Buyers who do not verify email within 24 hours must 
request a new link
- KYC checks must comply with the platform's regulatory 
requirements
- A maximum of **3 resend attempts** for verification 
email before the account is temporarily locked
- Admin must action manual KYC reviews within **48 hours**

---

## Onboarding Data Contract (Sample JSON)

```json
{
  "buyer_account": {
    "account_id": "BUY-2024-00456",
    "full_name": "Amara Okonkwo",
    "email": "amara.okonkwo@email.com",
    "phone": "+2348012345678",
    "date_of_birth": "1990-05-14",
    "address": {
      "street": "12 Victoria Island Road",
      "city": "Lagos",
      "state": "Lagos",
      "country": "Nigeria"
    },
    "kyc_status": "verified",
    "account_status": "active",
    "registration_date": "2024-11-01",
    "verification_date": "2024-11-01"
  }
}
```

---

## Notification Rules (Sample YAML)

```yaml
notifications:
  registration_confirmation:
    trigger: account_created
    channel: email
    timing: immediate

  email_verification:
    trigger: registration_complete
    channel: email
    timing: immediate
    expiry_hours: 24

  kyc_pending:
    trigger: kyc_submitted
    channel: email_and_sms
    timing: immediate

  kyc_approved:
    trigger: kyc_passed
    channel: email_and_sms
    timing: immediate

  kyc_rejected:
    trigger: kyc_failed
    channel: email
    timing: immediate
```

---

## Edge Cases and Exceptions

| Scenario | How It Is Handled |
|----------|------------------|
| Buyer uses duplicate email | System rejects and prompts login instead |
| Buyer abandons registration halfway | Account saved as draft for 7 days |
| KYC check times out | Buyer notified, retry triggered after 1 hour |
| Buyer under 18 years old | Registration blocked with appropriate message |
| Phone number already registered | System flags and prompts buyer to contact support |