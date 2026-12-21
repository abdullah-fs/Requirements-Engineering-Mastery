# Day 13 – Requirements Traceability and Scope Management

## 1. Introduction to Requirements Traceability

Requirements Traceability is the process of tracking software requirements throughout the software development lifecycle.

It connects requirements with development tasks, implementation, and test cases.

### Example

Requirement: The customer should be able to reset their password.

We track:
1. Where the requirement is documented.
2. Whether the developer has implemented it.
3. Whether a test case has been created.
4. Whether the feature has passed testing.

### Importance of Requirements Traceability

- Ensures all requirements are implemented.
- Ensures all requirements are tested.
- Helps identify missing requirements.
- Helps manage requirement changes.
- Improves software quality.
- Maintains communication between stakeholders.

---

## 2. Requirements Traceability Matrix (RTM)

A Requirements Traceability Matrix (RTM) is a document or table that maps software requirements to their related development activities and test cases.

It helps determine whether each requirement has been implemented and tested.

### Example – E-commerce Website

| Requirement ID | Requirement Description | Test Case ID | Testing Status |
|---|---|---|---|
| FR-01 | Customer Registration | TC-01 | Passed |
| FR-02 | Customer Login | TC-02 | Passed |
| FR-03 | View Products | TC-03 | Pending |
| FR-04 | Add to Cart | TC-04 | Pending |
| FR-05 | Place Order | TC-05 | Not Tested |

### Important RTM Columns

1. Requirement ID
2. Requirement Description
3. Requirement Source
4. Development Status
5. Test Case ID
6. Testing Status

### Benefits of RTM

- Identifies missing requirements.
- Tracks development progress.
- Checks testing coverage.
- Helps manage project changes.
- Provides project progress information.

---

## 3. Types of Requirements Traceability

There are three main types of requirements traceability.

### 3.1 Forward Traceability

Forward Traceability tracks requirements from their original documentation to development and testing.

**Flow:**

Requirement → Development → Test Case → Testing Result

Example:

FR-01: Customer Registration

We check whether the registration requirement has been implemented and tested.

**Purpose:** To ensure that every requirement is implemented and tested.

### 3.2 Backward Traceability

Backward Traceability tracks development activities or test cases back to their original requirements.

Example:

TC-05: Customer Password Reset

We check which original requirement is related to this test case.

**Purpose:** To ensure that every implemented feature and test case has a valid requirement.

### 3.3 Bidirectional Traceability

Bidirectional Traceability combines Forward and Backward Traceability.

It tracks requirements towards implementation and testing, and also tracks implementation and testing back to the original requirements.

**Purpose:**
- Ensures complete requirement coverage.
- Identifies missing requirements.
- Prevents unnecessary functionality.
- Improves project control.

---

## 4. Requirements Scope Management

Project Scope defines what is included and excluded from a software project.

It establishes the boundaries of the project and clarifies what the developer is expected to deliver.

### Example – E-commerce Website

Suppose a client hires a developer to build an e-commerce website.

### In-Scope Requirements

These features are included in the agreed project.

- Customer Registration and Login
- Product Listing
- Shopping Cart
- Order Placement
- Admin Dashboard
- Payment Gateway Integration

### Out-of-Scope Requirements

These features are not included in the original project agreement.

- Android Mobile Application
- Multi-vendor System
- AI Product Recommendations
- Advanced Inventory Management

### Importance of Scope Management

- Defines project boundaries.
- Manages client expectations.
- Controls project budget and deadlines.
- Prevents unnecessary work.
- Reduces conflicts between clients and developers.

---

## 5. Scope Creep

Scope Creep occurs when new features or requirements are continuously added to a project beyond its originally agreed scope without proper evaluation, approval, or adjustment of time and budget.

### Example

A client agrees to pay $100 for a five-page website.

During development, the client requests:

1. An additional dashboard.
2. Payment Gateway Integration.
3. An Android Mobile Application.
4. Email Notification System.

If these features are continuously added without proper approval or changes to the agreement, the project experiences Scope Creep.

### Problems Caused by Scope Creep

- Project deadlines increase.
- Development costs increase.
- Developer workload increases.
- Software quality may decrease.
- Conflicts may develop between clients and developers.

### How to Prevent Scope Creep

1. Clearly define the project scope.
2. Create an SRS document.
3. Obtain client approval before development.
4. Use a formal Change Request process.
5. Perform Impact Analysis.
6. Discuss additional costs and deadlines with the client.

**Important:** Adding new requirements is not always a problem. The problem occurs when changes are introduced without proper evaluation and approval.

---

## 6. Practical Case Study – E-commerce Website

Suppose we are developing an E-commerce Website using the MERN Stack.

### Project Requirements

| Requirement ID | Requirement Description |
|---|---|
| FR-01 | Customer Registration |
| FR-02 | Customer Login |
| FR-03 | View Products |
| FR-04 | Add to Cart |
| FR-05 | Place Order |
| FR-06 | Track Order |

### Sample Requirements Traceability Matrix

| Requirement ID | Test Case ID | Testing Status |
|---|---|---|
| FR-01 | TC-01 | Passed |
| FR-02 | TC-02 | Passed |
| FR-03 | TC-03 | Pending |
| FR-04 | TC-04 | Pending |
| FR-05 | TC-05 | Not Tested |
| FR-06 | TC-06 | Not Tested |

### Project Scope

**In-Scope:**
- Customer Authentication
- Product Management
- Shopping Cart
- Order Management
- Order Tracking

**Out-of-Scope:**
- Android Application
- Multi-vendor Functionality
- AI Recommendations
- Advanced Inventory Management

---

## 7. Practical Exercises

The following practical activities will help develop real-world Requirements Engineering skills.

1. Create a complete Requirements Traceability Matrix.
2. Map functional requirements to test cases.
3. Practice Forward and Backward Traceability.
4. Create In-Scope and Out-of-Scope lists.
5. Identify Scope Creep scenarios.
6. Prepare a Change Request for additional client requirements.

### Recommended Tools

- Draw.io: https://app.diagrams.net/
- Jira: https://www.atlassian.com/software/jira
- GitHub: https://github.com/

---

## 8. Key Takeaways

- Requirements Traceability tracks requirements throughout the development lifecycle.
- RTM connects requirements with development and testing.
- Forward Traceability moves from requirements to testing.
- Backward Traceability moves from testing or implementation to original requirements.
- Bidirectional Traceability supports both directions.
- Scope Management defines project boundaries.
- In-Scope features are included in the agreement.
- Out-of-Scope features are excluded from the agreement.
- Scope Creep occurs when uncontrolled changes expand the project beyond its agreed scope.

## Conclusion

Requirements Traceability and Scope Management are important skills for Software Engineers and Freelance Developers.

They help ensure that all agreed requirements are implemented and tested while protecting project deadlines, budgets, and client expectations.
