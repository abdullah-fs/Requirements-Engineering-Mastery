# Day 15 – Final Project and Revision

## 1. Introduction

Day 15 is the final stage of the Requirements Engineering course.

In this day, we will apply the concepts learned throughout the course to a real-world software project.

### Final Project

**Project Name:** MERN Stack E-commerce Website

**Business Scenario:**

A local clothing shop currently operates through a physical store. Customers must visit the shop or call the owner to place orders. The owner manages products and orders manually.

The business wants to develop an e-commerce website to establish an online presence and manage its operations digitally.

### Technology Stack

- Frontend: React.js
- Backend: Node.js and Express.js
- Database: MongoDB
- Authentication: JWT
- Communication: REST APIs
- Payment: Payment Gateway

---

## 2. Project Overview

The Project Overview provides a general introduction to the proposed software system.

### Project Purpose

The purpose is to develop an online shopping platform that allows customers to browse products, place orders, and track their purchases.

### Project Objectives

- Establish an online presence.
- Allow customers to browse clothing products.
- Display product details and prices.
- Allow customers to place orders online.
- Provide order tracking.
- Allow the owner to manage products and orders.
- Improve business efficiency.

---

## 3. Problem Statement

A problem statement explains the existing problems that the proposed system will solve.

### Existing Problems

1. Customers must physically visit the shop or call to place orders.
2. Product information is not available online.
3. Orders are recorded manually.
4. Manual recordkeeping can cause mistakes.
5. The business has limited online reach.

### Proposed Solution

Develop an e-commerce website that allows customers to browse products, place orders, and track their purchases online.

The shop owner will manage products and orders through an admin dashboard.

---

## 4. Stakeholder Analysis

Stakeholders are individuals or organizations that are interested in or affected by a software project.

| Stakeholder | Role | Expectations |
|---|---|---|
| Customer | Purchases products | Easy shopping experience |
| Shop Owner | Owns the business | Increase sales |
| Manager | Manages daily operations | Manage products and orders |
| Developer | Develops the system | Clear requirements |
| Payment Gateway | Processes payments | Secure payment requests |

### Stakeholder vs Actor

- Stakeholder: Anyone interested in or affected by the system.
- Actor: An external user or system that interacts with the software.

A developer is normally a stakeholder, not an actor, because the developer does not interact with the running system as part of its normal business workflow.

---

## 5. Requirements Gathering

Requirements gathering is the process of collecting information from stakeholders to understand their needs.

### Common Elicitation Techniques

1. Interviews
2. Questionnaires
3. Observation
4. Brainstorming
5. Workshops
6. Document Analysis

### Example Client Interview Questions

**Business Questions**

- What products does your shop sell?
- Who will manage the website?
- What business problems should the system solve?

**Customer Questions**

- Should customers create accounts?
- Should customers be able to search products?
- Can customers track their orders?

**Payment Questions**

- Which payment methods should be supported?
- Should Cash on Delivery be available?

**Admin Questions**

- Who can add new products?
- Who can update product prices?
- Who can manage customer orders?

---

## 6. Requirements Classification

After gathering requirements, classify them into different categories.

### Business Requirements

Describe the overall business goals.

Examples:

- The system shall establish an online presence for the clothing shop.
- The system shall improve the order management process.

### Functional Requirements

Describe what the system must do.

Examples:

- FR-01: The system shall allow customers to register.
- FR-02: The system shall allow customers to log in.
- FR-03: The system shall display available products.
- FR-04: The system shall allow customers to add products to the cart.
- FR-05: The system shall allow customers to place orders.
- FR-06: The system shall allow customers to track orders.
- FR-07: The system shall allow managers to add products.
- FR-08: The system shall allow managers to update product information.
- FR-09: The system shall allow managers to manage customer orders.
- FR-10: The system shall allow administrators to manage user accounts.

### Non-Functional Requirements

Describe the quality and performance expectations.

Examples:

- NFR-01: The system shall display search results within 2 seconds under the defined normal operating load.
- NFR-02: The system shall use secure communication for sensitive data.
- NFR-03: The system shall maintain 99.9% monthly availability.
- NFR-04: The system shall support 5,000 concurrent users within defined response-time limits.
- NFR-05: The system shall provide clear and consistent navigation.

---

## 7. Feasibility Analysis

Feasibility analysis determines whether a project is practical and achievable.

### Types of Feasibility

**1. Technical Feasibility**

Can we develop the system using available technology and skills?

Example: React, Node.js, Express.js, and MongoDB can support the proposed website.

**2. Economic Feasibility**

Is the project financially worthwhile?

Example: Compare development, hosting, maintenance, and payment gateway costs with expected business benefits.

**3. Operational Feasibility**

Will the system work within the business environment?

Example: The shop owner and manager must be able to use the admin dashboard.

**4. Schedule Feasibility**

Can the project be completed within the required timeline?

Example: Estimate the time required for frontend, backend, testing, and deployment.

**5. Legal Feasibility**

Does the system comply with applicable laws and regulations?

Example: Handle customer information and payment data according to applicable requirements.

---

## 8. Project Scope Management

Project scope defines what is included and excluded from the project.

### In-Scope Features

- Customer registration and login
- Product browsing
- Product details
- Shopping cart
- Online order placement
- Order tracking
- Admin dashboard
- Product management
- Order management
- Basic sales reports

### Out-of-Scope Features

- Android and iOS applications
- Multi-vendor marketplace
- AI-based product recommendations
- Multi-branch management
- Advanced inventory management

### Scope Creep

Scope creep occurs when additional features are added without proper evaluation, approval, or adjustment to the project scope, budget, and timeline.

### How to Prevent Scope Creep

1. Define project scope clearly.
2. Document requirements in the SRS.
3. Obtain client approval.
4. Use formal Change Requests.
5. Perform Impact Analysis.
6. Discuss additional cost and time with the client.

---

## 9. Requirements Modeling

Requirements modeling represents requirements visually to make the system easier to understand.

### Use Case Diagram

A Use Case Diagram shows how external actors interact with the system.

**Actors:**
- Customer
- Manager
- Administrator
- Payment Gateway

**Customer Use Cases:**
- Register
- Login
- View Products
- Add to Cart
- Place Order
- Track Order

**Manager Use Cases:**
- Add Product
- Update Product
- Manage Orders

**Administrator Use Cases:**
- Manage Users
- Monitor System

### Activity Diagram

An Activity Diagram represents the workflow of a process.

**Example: Customer Order Workflow**

1. Customer opens the website.
2. Customer selects a product.
3. Customer adds the product to the cart.
4. Customer proceeds to checkout.
5. System validates the order details.
6. Customer selects a payment method.
7. System processes the order.
8. System confirms the order.
9. Process ends.

### Data Flow Diagram (DFD)

A DFD represents how data moves through the system.

**Main Components:**

- External Entity
- Process
- Data Store
- Data Flow

**Example:**

Customer → Place Order → Order Database

### DFD Levels

- Level 0: Context Diagram
- Level 1: Main processes and data stores
- Level 2: Detailed process decomposition

### User Flow

A User Flow shows the steps a user follows to complete a task.

Example:

Home Page → Product Listing → Product Details → Cart → Checkout → Order Confirmation

### User Journey

A User Journey describes the complete user experience, including:

- User actions
- Expectations
- Emotions
- Pain points

---

## 10. User Stories and Acceptance Criteria

### User Story

A User Story describes a feature from the user's perspective.

**Standard Format:**

As a [user], I want [functionality], so that [benefit].

**Examples:**

- As a customer, I want to browse products so that I can find clothing items.
- As a customer, I want to add products to my cart so that I can purchase multiple items.
- As a manager, I want to update product prices so that customers see accurate prices.

### INVEST Criteria

A good User Story should be:

- Independent
- Negotiable
- Valuable
- Estimable
- Small
- Testable

### Acceptance Criteria

Acceptance Criteria define the conditions that must be satisfied for a feature to be accepted.

**Example: Add to Cart**

- The customer must be able to add an available product to the cart.
- The system must display the selected product in the cart.
- The system must update the cart total correctly.
- The system must not allow unavailable products to be ordered.

### Given-When-Then

A structured format for writing acceptance scenarios.

**Example:**

- Given: A customer is viewing an available product.
- When: The customer clicks the Add to Cart button.
- Then: The product shall be added to the shopping cart.

### Epic

An Epic is a large feature that can be divided into smaller User Stories.

Example:

**Epic: Shopping Cart**

- Add product to cart.
- Remove product from cart.
- Update product quantity.
- View cart total.

### Product Backlog

A Product Backlog is an organized and prioritized list of features, improvements, and tasks required for a product.

---

## 11. Software Requirements Specification (SRS)

An SRS is a formal document that describes the complete software requirements.

### Main Sections

1. Introduction
2. Project Purpose
3. Project Scope
4. Overall Description
5. Functional Requirements
6. Non-Functional Requirements
7. External Interface Requirements
8. System Constraints
9. Assumptions and Dependencies

### Characteristics of a Good SRS

- Correct
- Complete
- Unambiguous
- Consistent
- Verifiable
- Feasible
- Modifiable
- Traceable

### Requirement Writing Rules

1. Use unique requirement IDs.
2. Use "shall" for mandatory requirements.
3. Write one clear requirement at a time.
4. Avoid vague words such as fast, easy, and quickly.
5. Make requirements measurable and testable.
6. Avoid conflicting requirements.

### Documentation Standards

- IEEE 830 is a historical SRS standard and has been superseded.
- ISO/IEC/IEEE 29148 provides modern guidance for requirements engineering and requirements documentation.

---

## 12. Requirements Validation

Requirements Validation checks whether documented requirements represent the actual needs of stakeholders.

**Main Question:**

Are we building the right system?

### Verification vs Validation

| Verification | Validation |
|---|---|
| Are we building the system right? | Are we building the right system? |
| Checks specification quality | Checks actual stakeholder needs |
| Checks clarity and consistency | Checks whether requirements solve the right problem |

### Validation Techniques

- Requirements Review
- Walkthrough
- Inspection
- Prototyping
- Stakeholder Confirmation

### Validation Checklist

- Are all important requirements included?
- Are requirements clear?
- Are requirements consistent?
- Are requirements feasible?
- Can requirements be tested?
- Do requirements match client expectations?
- Has the client reviewed and approved them?

---

## 13. Requirements Management and Change Management

Requirements Management involves documenting, organizing, tracking, and controlling requirements throughout the project lifecycle.

### Change Request

A Change Request is a formal request to add, modify, or remove a requirement.

**Example:**

The client requests a coupon system after approving the original SRS.

### Change Request Process

1. Change Request Submission
2. Documentation
3. Impact Analysis
4. Review and Approval
5. Implementation
6. Testing
7. Documentation Update

### Impact Analysis

Evaluate the effect of a proposed change on:

- Time
- Cost
- Technical implementation
- Resources
- Testing

### Version Control

Version Control maintains different versions of project documentation.

Example:

- V1.0: Initial SRS
- V1.1: Shopping Cart requirements added
- V1.2: Coupon System requirements added
- V1.3: Wishlist requirements added

Git and GitHub can help maintain documentation history.

---

## 14. Requirements Traceability

Requirements Traceability tracks each requirement throughout the development lifecycle.

### Requirements Traceability Matrix (RTM)

An RTM connects requirements with development tasks and test cases.

**Example:**

| Requirement ID | Requirement | Test Case | Status |
|---|---|---|---|
| FR-01 | Customer Registration | TC-01 | Pending |
| FR-02 | Customer Login | TC-02 | Pending |
| FR-03 | View Products | TC-03 | Pending |
| FR-04 | Add to Cart | TC-04 | Pending |
| FR-05 | Place Order | TC-05 | Pending |

### Types of Traceability

**Forward Traceability**

Tracks a requirement toward its implementation and test cases.

Requirement → Development Task → Test Case

**Backward Traceability**

Tracks an implementation or test case back to its original requirement.

Test Case → Requirement

**Bidirectional Traceability**

Maintains both forward and backward traceability.

---

## 15. Final Project Deliverables

The following documents and models should be prepared before presenting the final project.

| No. | Deliverable | Description |
|---|---|---|
| 1 | Project Overview | General introduction |
| 2 | Problem Statement | Existing business problems |
| 3 | Stakeholder Analysis | Stakeholders and their roles |
| 4 | Requirements Document | Collected requirements |
| 5 | Feasibility Analysis | Project feasibility |
| 6 | Project Scope | In-scope and out-of-scope features |
| 7 | Use Case Diagram | Actors and system interactions |
| 8 | Activity Diagram | Process workflows |
| 9 | DFD | Data movement |
| 10 | User Stories | User needs and benefits |
| 11 | Acceptance Criteria | Feature acceptance conditions |
| 12 | Complete SRS | Formal requirements document |
| 13 | Validation Checklist | Requirements quality review |
| 14 | RTM | Requirements and test-case mapping |

---

## 16. Final Revision – Important Concepts

| Concept | Meaning |
|---|---|
| Requirements Engineering | Process of identifying, analyzing, documenting, and managing requirements |
| Functional Requirements | What the system does |
| Non-Functional Requirements | How well the system performs |
| Stakeholder | Person or organization affected by the project |
| Elicitation | Collecting requirements |
| Requirements Analysis | Examining and prioritizing requirements |
| Use Case Diagram | Shows actors and system interactions |
| Activity Diagram | Shows workflow |
| DFD | Shows data movement |
| User Story | Describes a user's need |
| Acceptance Criteria | Conditions for accepting a feature |
| SRS | Formal requirements document |
| Validation | Checks whether requirements meet actual needs |
| Change Request | Formal request to change requirements |
| Scope Creep | Uncontrolled expansion of project scope |
| RTM | Connects requirements with implementation and testing |

---

## 17. Conclusion

Requirements Engineering is an important part of software development.

A developer should not immediately start coding after receiving a project idea. First, they should understand the business problem, identify stakeholders, gather requirements, analyze them, define the project scope, document requirements, and obtain client approval.

These activities reduce misunderstandings, prevent unnecessary changes, and help deliver software that meets client expectations.

**Course Completed: Requirements Engineering – 15 Days**

**Next Step:** Apply these concepts to a real MERN Stack E-commerce Project.
