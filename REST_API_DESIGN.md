# REST_API_DESIGN.md

# Week 1 Project: Imara Financial Services REST API Design Blueprint

---

# 1. Executive Summary

An API design blueprint refers to a high-level architectural plan describing how an API should operate. This document presents the REST API design blueprint for Imara Financial Services, we will discuss the first most operational slice of the platform i.e. merchant onboarding, financing request processing, and loan disbursement tracking. 

---

# 2. Business and Domain Analysis

Imara Financial Services, an East African merchant credit and remittance platform serving small merchants, field agents, and lending partners.

## 2.1. Who or what are the actors or users most critical for the initial segment of the platform?

The most important system actors/users in the first slice of the platform are:

The most important system actors/users in the first slice of the platform are the merchants (small business owners who need funding), the merchants' field agents (those who assist along with everything involving the process of onboarding the merchants), the financial institutions that act as lending partners (including banks who receive requests for financing from the merchants), and the internal staff who process the requests for financing that are incomplete.


---

## 2.2. Core Workflows

### 2.2.1. Merchant Onboarding:

Registration conducted by a field agent → merchant's profile is created and submitted to the internal team for analysis & acceptance.

### 2.2.3. Financing Workflow:

Merchant submits financing request → Request reviewed by lending partner → Status updated (approved/rejected/pending) → Approved funds disbursed


### 2.2.3. Disbursement tracking:

Disbursement made → Merchant informed via notification → Transaction recorded

---

## 2.3. What kinds of data are needed and what kinds are optional?

### Required Information:

* merchant legal name
* national ID
* phone number
* business type
* requested financing amount
* lending partner ID

### Optional Information:

* merchant address
* secondary contact number
* business description

---

## 2.4. What are the typical constraints in the real world that should be considered from the outset with regards to the design of the API?

* To prevent duplicate identity, there should be only one merchant ID.
* Payloads should remain lightweight because field agents may operate in low-connectivity areas.”
* Financial transactions need to be traceable, and auditable.
* Once they have been approved, they should no longer be edited.


---

# 3. Resource specifications 

## 3.1. Merchants

### Purpose

Representing small businesses registered on the platform.

| Field         | Data Type | Description                |
| ------------- | --------- | -------------------------- |
| merchant_id   | UUID      | Unique merchant identifier |
| legal_name    | String    | Registered business name   |
| national_id   | String    | National ID of merchant    |
| phone_number  | String    | Merchant phone number      |
| business_type | Enum      | Type of business           |
| address       | String    | Merchant address           |
| created_at    | Timestamp | Date and time created      |

### Key Relationships

* One merchant can create many financing requests
* One merchant may be onboarded by one field agent.

### Key Rules

* National ID must be unique.
* Phone numbers must follow an international format.
* Merchant cannot be deleted if active financing exists.

---

## 3.2. Field Agents

### Purpose

Representing platform representatives assisting merchants.

| Field        | Data Type | Description                   |
| ------------ | --------- | ----------------------------- |
| agent_id     | UUID      | Unique field agent identifier |
| full_name    | String    | Agent full name               |
| region       | String    | Assigned operational region   |
| phone_number | String    | Agent phone number            |

### Key Relationships

* One field agent can onboard many merchants

### Key Rules

* Only active agents can register merchants.
* Agents are restricted to assigned operational regions.
* Agents cannot approve financing requests.

---

## 3.3. Financing Requests

### Purpose

Representing the financial requests submitted by merchants

| Field                   | Data Type | Description                         |
| ----------------------- | --------- | ----------------------------------- |
| request_id              | UUID      | Unique financing request identifier |
| merchant_id             | UUID      | Linked merchant identifier          |
| partner_id              | UUID      | Linked lending partner identifier   |
| requested_amount        | Decimal   | Requested financing amount          |
| currency                | String    | Currency type                       |
| repayment_period_months | Integer   | Repayment period                    |
| status                  | Enum      | Financing request status            |
| submitted_at            | Timestamp | Date and time submitted             |

### Status Enum Values

* pending
* under_review
* approved
* rejected
* disbursed

### Key Relationships

* One merchant can have only one active financing request.

### Key Rules

* Requested amount must be greater than 0.
* Requested financing amount must not exceed platform maximum.
* Only approved requests may move to disbursed.

---

## 3.4. Lending Partners

### Purpose

Represents institutions funding merchant loans.

| Field            | Data Type | Description                       |
| ---------------- | --------- | --------------------------------- |
| partner_id       | UUID      | Unique lending partner identifier |
| institution_name | String    | Name of institution               |
| contact_email    | String    | Official contact email            |
| active_status    | Enum      | Partner activity status           |

### Key Relationships

* One lending partner can review many financing requests.

### Key Rules

* Only active lending partners can review requests.
* A lending partner can only review financing requests assigned to them.

---

# 4. Endpoint Map

| Resource           | Action                | Method | URI                                      |
| ------------------ | --------------------- | ------ | ---------------------------------------- |
| Merchants          | Create merchant       | POST   | `/api/v1/merchants`                      |
| Merchants          | Get merchant          | GET    | `/api/v1/merchants/{id}`                 |
| Merchants          | Update merchant       | PATCH  | `/api/v1/merchants/{id}`                 |
| Financing Requests | Create request        | POST   | `/api/v1/financing-requests`             |
| Financing Requests | List requests         | GET    | `/api/v1/financing-requests`             |
| Financing Requests | Update request status | PATCH  | `/api/v1/financing-requests/{id}/status` |
| Disbursements      | Create disbursement   | POST   | `/api/v1/disbursements`                  |

---

## 4.1. Request Example — POST `/api/v1/merchants`

### Request Example

```json
{
  "legal_name": "Bright Market Ltd",
  "national_id": "1199080034567890",
  "phone_number": "+250788123456",
  "business_type": "retail"
}
```

### Success Response — 201 Created

```json
{
  "merchant_id": "mrt_10234",
  "message": "Merchant created successfully"
}
```

### Error Response — 409 Conflict

```json
{
  "error": "duplicate_merchant",
  "message": "A merchant with this national ID already exists"
}
```

---

## 4.2. Request Example — PATCH `/api/v1/financing-requests/{id}/status`

### Request Example

```json
{
  "status": "approved"
}
```

### Success Response — 200 OK

```json
{
  "request_id": "fr_2034",
  "status": "approved"
}
```

### Error Response — 400 Bad Request

```json
{
  "error": "invalid_status_transition",
  "message": "Rejected requests cannot be approved"
}
```

---

# 5. Validation and Error Strategy

| Validation Rule               | Rule                                                                                   | Failure Response              |
| ----------------------------- | -------------------------------------------------------------------------------------- | ----------------------------- |
| Duplicate Merchant Prevention | National ID must be unique                                                             | HTTP 409 Conflict             |
| Financing Amount Limits       | Requested financing amount must be greater than 0 and must not exceed platform maximum | HTTP 422 Unprocessable Entity |
| Invalid Status Transition     | Only approved requests may move to disbursed                                           | HTTP 400 Bad Request          |

---

## Example Error Responses

### Duplicate Merchant Prevention

```json
{
  "error": "duplicate_national_id",
  "message": "Merchant already exists"
}
```

### Financing Amount Limits

```json
{
  "error": "invalid_financing_amount",
  "message": "Requested amount exceeds financing limit"
}
```

### Invalid Status Transition

```json
{
  "error": "invalid_status_transition",
  "message": "Rejected requests cannot be disbursed"
}
```

---

## Recommended HTTP Status Codes

| Status Code | Meaning                     |
| ----------- | --------------------------- |
| 200         | Successful retrieval/update |
| 201         | Resource created            |
| 400         | Invalid request             |
| 401         | Authentication required     |
| 404         | Resource not found          |
| 409         | Duplicate/conflict          |
| 422         | Business rule violation     |
| 500         | Internal server error       |

---

# 6. Trade-off Rationale

| Decision                                                                                                       | Benefit                                                                                                | Cost                                                                          |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Disbursements are modeled as a separate resource instead of being directly included within financing requests. | Clearer audit tracking, easier financial reconciliation, and support for future transaction expansion. | Introduces additional endpoint complexity and requires more relational logic. |

### Why the Trade-off is Reasonable

This decision is reasonable because financial systems require strong transaction traceability. Separating disbursements from financing requests improves maintainability, scalability, and auditing over time.

---

# 7. AI Use Appendix

I used Microsoft Copilot to brainstorm a structure for the REST resources, to deliberate on various kinds of endpoint names, to review ideas on structuring markdown, and to discuss ideas on validation strategy.

The ideas that are retained are: Financing Requests and Disbursements are separated, using PATCH for status changes, and Structured presentation of error responses.

The following ideas were rejected: overly complex authentication flows as this is outside the scope of the assignment; and simplified partner relationships to ensure that the first system slice will be manageable.

Short Reflection:
The final API design is my own opinion, based on the initial design of the Imara Financial Services platform that I think is most practical for the boundaries of resources, validation rules and operational constraints.
