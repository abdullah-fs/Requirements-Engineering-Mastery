# Day 11 – Requirements Validation

## 1. Introduction to Requirements Validation

Requirements Validation is the process of checking whether documented software requirements represent the actual needs and expectations of clients and users.

In simple words:

**Are we building the right system?**

### Why is Requirements Validation Important?

- Identifies missing requirements.
- Detects unclear and incorrect requirements.
- Confirms client expectations.
- Reduces development mistakes.
- Prevents unnecessary rework.
- Improves software quality.
- Ensures that the system solves the actual problem.

### Example

A client wants an online shopping website where customers can purchase products and track their orders.

During validation, the Business Analyst discovers that the SRS document does not mention order tracking.

This is a missing requirement that must be discussed with the client and added to the SRS if approved.

---

## 2. Verification vs Validation

Verification and Validation are two important software quality activities.

### Verification

Verification checks whether requirements and development artifacts are correctly written and follow the specified standards.

**Main Question: Are we building the system right?**

Examples:
- Is the requirement clearly written?
- Is the requirement testable?
- Does the requirement follow documentation standards?
- Is the SRS document consistent?

### Validation

Validation checks whether the documented requirements represent the actual needs of the client and users.

**Main Question: Are we building the right system?**

Examples:
- Does the system solve the client's problem?
- Are all important features included?
- Does the client agree with the requirements?
- Do the requirements match user expectations?

### Difference Between Verification and Validation

| Verification | Validation |
|---|---|
| Checks correctness of requirements and artifacts. | Checks whether requirements meet actual needs. |
| Are we building the system right? | Are we building the right system? |
| Checks clarity and consistency. | Checks client expectations. |
| Reviews specifications and documents. | Confirms requirements with stakeholders. |

---

## 3. Characteristics of Validated Requirements

Good requirements should have the following characteristics:

### 1. Correct

Requirements must represent the actual needs of the client.

Example:

The client requests online order tracking, and the requirement document includes this feature.

### 2. Complete

All necessary requirements should be included.

Example:

If the client requests Cash on Delivery (COD), the SRS should include this payment option.

### 3. Consistent

Requirements should not conflict with each other.

Example:

- FR-01: Customers can cancel orders.
- FR-02: Customers cannot cancel orders.

These requirements contradict each other.

### 4. Feasible

Requirements should be technically and financially possible within available resources.

Example:

The client requests support for 1 million concurrent users, but the available infrastructure supports only 5,000 users.

This creates a feasibility issue.

### 5. Verifiable

Requirements should be testable through inspection, testing, or other verification methods.

Bad Requirement:

The website should load quickly.

Good Requirement:

The website shall load within 2 seconds under normal operating conditions.

### 6. Unambiguous

Requirements should have only one clear interpretation.

Bad Requirement:

The system shall allow users to manage their accounts.

Better Requirement:

The system shall allow registered users to update their profile information and change their passwords.

---

## 4. Requirements Validation Techniques

Different techniques are used to validate software requirements.

### 1. Requirements Review

The Business Analyst, developers, testers, and stakeholders review the requirements document to identify errors and missing information.

Example:

The team reviews the e-commerce SRS and discovers that the refund process is missing.

### 2. Walkthrough

A Business Analyst explains requirements step by step to stakeholders.

Example:

The BA explains the complete customer checkout process to the client.

### 3. Inspection

Inspection is a formal examination of requirements using defined rules and checklists.

Example:

The team checks whether all functional requirements have unique IDs and measurable acceptance conditions.

### 4. Prototyping

A prototype is an early sample or model of the software interface or functionality.

It helps clients understand how the final system may look and work.

Example:

The developer creates a Figma prototype of an online shopping website and asks the client for feedback.

### 5. Stakeholder Confirmation

Requirements are shared with relevant stakeholders to confirm that they represent actual business and user needs.

Example:

The client reviews the final SRS and confirms that all requested features are included.

---

## 5. Requirements Validation Process

Requirements Validation generally follows these steps:

### Step 1: Review Requirements

Carefully examine the SRS document.

### Step 2: Identify Errors

Identify:
- Missing requirements.
- Unclear requirements.
- Conflicting requirements.
- Incorrect requirements.

### Step 3: Check Feasibility

Confirm that requirements are technically, financially, and operationally possible.

### Step 4: Validate with Stakeholders

Discuss requirements with clients and users to confirm their expectations.

### Step 5: Make Corrections

Update requirements according to stakeholder feedback and agreed changes.

### Step 6: Final Approval

Present the updated requirements document to the client for approval.

---

## 6. Requirements Validation Checklist

Before starting development, use this checklist:

- [ ] Are all requirements complete?
- [ ] Are requirements clear and unambiguous?
- [ ] Are requirements consistent?
- [ ] Are requirements technically feasible?
- [ ] Are requirements testable?
- [ ] Do requirements match client expectations?
- [ ] Are all important stakeholders involved?
- [ ] Has the client reviewed the SRS?
- [ ] Has the client approved the requirements?

---

## 7. Practical Case Study – Online Shopping System

### Project Overview

A client wants an online shopping website where customers can browse products, add products to their cart, place orders, and track deliveries.

### Validation Scenario 1: Missing Requirement

Client requests Cash on Delivery, but COD is missing from the SRS.

**Solution:** Discuss the missing requirement with the client, document it, and validate the updated requirement.

### Validation Scenario 2: Vague Requirement

Requirement:

"The system shall allow users to manage their accounts."

Problem:

The word "manage" is vague and does not explain the exact actions.

Improved Requirement:

"The system shall allow registered users to update their profile information and change their passwords."

### Validation Scenario 3: Conflicting Requirements

- FR-01: Customers can cancel orders.
- FR-02: Customers cannot cancel orders.

Problem:

Both requirements contradict each other.

**Solution:** Discuss the cancellation policy with the client and update the requirements accordingly.

### Validation Scenario 4: Feasibility Issue

Client requests support for 1 million concurrent users, but the available infrastructure supports only 5,000 users.

**Solution:** Evaluate infrastructure requirements, estimate costs, and discuss realistic alternatives with the client.

---

## 8. Important Terms

| Term | Meaning |
|---|---|
| Validation | Checking whether requirements meet actual needs. |
| Verification | Checking correctness of requirements and artifacts. |
| Feasibility | Whether something is practically possible. |
| Vague | Unclear or not specific. |
| Ambiguous | Having multiple possible meanings. |
| Consistency | Requirements do not contradict each other. |
| Completeness | All necessary requirements are included. |
| Prototype | An early sample or model of a system. |
| Stakeholder | A person or group interested in or affected by the system. |
| Approval | Formal acceptance of requirements by the client. |

---

## 9. Key Takeaways

- Validation ensures that we are building the right system.
- Verification checks whether we are building the system correctly.
- Requirements must be correct, complete, consistent, feasible, verifiable, and unambiguous.
- Reviews, walkthroughs, inspections, and prototyping help validate requirements.
- Client approval is an important part of requirements validation.
- Missing or incorrect requirements should be addressed before development.

**Day 11 Completed – Requirements Validation**
