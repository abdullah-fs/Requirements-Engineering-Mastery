# Day 12 – Requirements Management and Change Management

## 1. Introduction to Requirements Management

Requirements Management is the process of identifying, documenting, organizing, tracking, and controlling software requirements throughout the software development lifecycle.

In simple words:

**Managing software requirements from project start to completion is called Requirements Management.**

### Why is Requirements Management Important?

- Keeps project requirements organized.
- Helps developers understand client expectations.
- Tracks requirement changes.
- Prevents misunderstandings.
- Controls project scope.
- Helps manage project time and cost.
- Maintains requirement history.

### Example

A client wants an E-commerce website with:

- User Registration
- User Login
- Product Listing
- Shopping Cart
- Checkout

During development, the client requests additional features:

- Wishlist System
- Coupon Discount System
- Customer Reviews

The developer must document these changes, evaluate their impact, discuss additional cost and time, and obtain client approval.

This is part of Requirements Management.

### Main Activities of Requirements Management

1. Requirements Documentation
2. Requirements Tracking
3. Requirements Change Control
4. Requirements Prioritization
5. Requirements Version Control

---

## 2. Requirements Change Management

Requirements Change Management is the process of handling changes to existing requirements or adding new requirements during a software project.

In simple words:

**Managing new client demands and changes in existing requirements is called Requirements Change Management.**

### Why Do Requirements Change?

Requirements may change because:

- The client requests new features.
- Business needs change.
- Users identify problems in the existing system.
- Security requirements are updated.
- Technology or market conditions change.

### Example – Fiverr Client

You are developing an E-commerce website.

Original requirements:

- Registration
- Login
- Product Listing
- Shopping Cart
- Checkout

During development, the client requests a Wishlist feature.

Before implementing it, you should:

1. Understand the new requirement.
2. Document the change.
3. Analyze its impact on time and cost.
4. Discuss the impact with the client.
5. Obtain approval.
6. Implement the approved change.
7. Update project documentation.

### Benefits of Change Management

- Controls project scope.
- Prevents unexpected costs.
- Helps manage deadlines.
- Improves communication.
- Reduces development confusion.
- Keeps project documentation updated.

---

## 3. Change Request Process

### What is a Change Request?

A Change Request (CR) is a formal request submitted by a client or stakeholder to modify an existing requirement, add a new feature, or remove an existing feature.

### Example

A client requests:

"I want to add a Coupon Discount System to my existing E-commerce website."

This request is called a Change Request.

### Steps of the Change Request Process

#### Step 1: Change Request Submission

The client or stakeholder submits a request for a new feature or modification.

#### Step 2: Change Request Documentation

The Business Analyst documents the requested change and its purpose.

#### Step 3: Impact Analysis

The team evaluates the effects of the proposed change on:

- Project timeline
- Development cost
- Technical architecture
- Resources
- Testing

#### Step 4: Review and Approval

The change request is reviewed by authorized stakeholders.

The request may be:

- Approved
- Rejected
- Deferred for later consideration

#### Step 5: Implementation

Developers implement the approved changes.

#### Step 6: Testing and Documentation

The new feature is tested, and the requirements documentation is updated.

### Change Request Example

| Field | Details |
|---|---|
| Change Request ID | CR-001 |
| Project | E-commerce Website |
| Requested By | Client |
| Change | Add Coupon System |
| Reason | Provide discounts to customers |
| Priority | Medium |
| Status | Pending Approval |

---

## 4. Impact Analysis

Impact Analysis is the process of evaluating how a proposed change will affect an existing software project.

In simple words:

**If we change something in a software system, what effects will that change have on the project?**

### Types of Impact Analysis

#### 1. Time Impact

Checks how much additional time is required.

Example:

A Wishlist feature requires 2 additional development days.

#### 2. Cost Impact

Checks whether the proposed change requires additional budget.

Example:

The Coupon System requires an additional $30.

#### 3. Technical Impact

Checks whether existing code, architecture, database, or APIs need modifications.

Example:

A Wishlist feature requires a new database collection and backend APIs.

#### 4. Resource Impact

Checks whether additional developers, tools, or technical resources are required.

Example:

A project requires an additional backend developer.

#### 5. Testing Impact

Checks whether existing features need additional testing because of the proposed change.

Example:

After implementing a Coupon System, the checkout and payment processes must be tested again.

### Practical Impact Analysis Example

A client requests a Coupon Discount System for an E-commerce website.

| Area | Impact |
|---|---|
| Time | 3 additional days |
| Cost | $30 additional |
| Technical | Backend discount logic and APIs |
| Database | Coupon collection |
| Testing | Checkout and payment testing |

After impact analysis, the developer discusses the updated cost and timeline with the client.

---

## 5. Requirements Version Control

Version Control is the process of maintaining different versions of requirements documents and tracking changes over time.

It helps teams understand what changed, when it changed, and why it changed.

### Example

An E-commerce website has the following SRS versions:

| Version | Changes |
|---|---|
| V1.0 | Registration, Login, Product Listing |
| V1.1 | Shopping Cart added |
| V1.2 | Coupon System added |
| V1.3 | Wishlist added |

### Important Version Control Concepts

#### 1. Version History

A record of previous document versions and their changes.

#### 2. Change Log

A short description of changes made to a document.

#### 3. Version Number

A unique number used to identify a particular version of a document.

Examples:

- V1.0
- V1.1
- V1.2
- V2.0

#### 4. Backup

Maintaining copies of previous versions to prevent information loss.

### Git and GitHub for Requirements Version Control

Git and GitHub can help software teams maintain requirement documentation.

Example Git commands:

```bash
git add .
git commit -m "Add coupon system requirements"
git push
```

These commands help maintain a history of documentation changes in a Git repository.

Note: Version numbering is a project convention. A team should define when to use minor or major version updates.

---

## 6. Practical Case Study – E-commerce Website

### Project Overview

A client wants an E-commerce website where customers can:

- Register and log in.
- Browse products.
- Add products to their shopping cart.
- Place orders.
- Track deliveries.

### New Change Requests

During development, the client requests three additional features:

1. Wishlist System
2. Coupon Discount System
3. Customer Reviews

### Step 1: Document Change Requests

Create a separate Change Request for each requested feature.

### Step 2: Perform Impact Analysis

| Feature | Estimated Time | Technical Work |
|---|---|---|
| Wishlist | 2 days | Database and APIs |
| Coupon System | 3 days | Discount logic and APIs |
| Customer Reviews | 2 days | Review database and APIs |

These estimates are illustrative and depend on project complexity.

### Step 3: Discuss with the Client

Explain:

- Additional development time.
- Additional cost.
- Technical changes.
- Testing requirements.

### Step 4: Obtain Client Approval

Only approved changes should move forward.

### Step 5: Implement Changes

Develop and test the approved features.

### Step 6: Update Documentation

Update the SRS document and maintain version history.

---

## 7. Change Request Document Template

A Change Request document can contain the following information:

| Field | Description |
|---|---|
| CR ID | Unique change request number |
| Project Name | Name of the software project |
| Requested By | Client or stakeholder |
| Request Date | Date of request |
| Change Description | Details of the requested change |
| Reason | Why the change is needed |
| Priority | High, Medium, or Low |
| Time Impact | Additional development time |
| Cost Impact | Additional project cost |
| Technical Impact | Required technical modifications |
| Approval Status | Pending, Approved, or Rejected |

### Example

**CR ID:** CR-002

**Project:** E-commerce Website

**Requested By:** Client

**Change Description:** Add Wishlist System.

**Reason:** Customers want to save products for future purchases.

**Priority:** Medium

**Time Impact:** 2 additional days.

**Cost Impact:** $20 additional.

**Technical Impact:** New database collection and backend APIs.

**Approval Status:** Pending Approval.

---

## 8. Important Terms

| Term | Meaning |
|---|---|
| Requirements Management | Organizing and controlling software requirements. |
| Change Management | Handling changes in project requirements. |
| Change Request | Formal request to modify requirements. |
| Impact Analysis | Evaluating the effects of a proposed change. |
| Scope Control | Managing what is included in a project. |
| Version Control | Maintaining different versions of documents or code. |
| Version History | Record of previous versions and changes. |
| Change Log | Description of changes made. |
| Client Approval | Acceptance of a proposed change by the client. |

---

## 9. Key Takeaways

- Requirements Management organizes and controls requirements throughout the project.
- Change Management handles new and modified requirements.
- A Change Request formally documents a proposed change.
- Impact Analysis evaluates time, cost, technical, resource, and testing effects.
- Client approval should be obtained before implementing additional scope.
- Version Control maintains the history of requirement changes.
- Git and GitHub help manage requirement documentation.

**Day 12 Completed – Requirements Management and Change Management**
