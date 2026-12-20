# Day 10 – Software Requirements Specification (SRS)

## 1. Introduction to SRS

### What is SRS?

SRS stands for **Software Requirements Specification**.

It is a formal document that describes all the requirements of a software system. It explains what the system should do, how it should behave, and what constraints or quality expectations it must satisfy.

SRS acts as a blueprint for software development.

### Why is SRS Important?

1. **Clear Communication:** Helps clients, developers, testers, and project managers understand the requirements.
2. **Development Guidance:** Provides developers with a clear direction.
3. **Testing Support:** Helps testers prepare test cases.
4. **Scope Control:** Defines what is included and excluded from the project.
5. **Documentation:** Provides a reference for future maintenance and updates.
6. **Risk Reduction:** Reduces misunderstandings and development errors.

### Who Uses an SRS Document?

- Client: Reviews and approves requirements.
- Business Analyst: Collects and documents requirements.
- Developer: Uses requirements during development.
- Tester: Verifies whether requirements are fulfilled.
- Project Manager: Uses requirements for planning and project management.

### SRS vs User Stories

| SRS | User Stories |
|---|---|
| Formal requirements document. | Short description of user needs. |
| Covers the complete system. | Focuses on individual user needs. |
| Contains detailed requirements. | Uses simple user-focused language. |
| Used by different project stakeholders. | Commonly used in Agile development. |

### Characteristics of a Good SRS

A good SRS should have the following characteristics:

1. **Correct:** Requirements should accurately represent client needs.
2. **Complete:** All necessary requirements should be included.
3. **Unambiguous:** Every requirement should have one clear meaning.
4. **Consistent:** Requirements should not contradict each other.
5. **Verifiable:** Requirements should be testable.
6. **Modifiable:** Requirements should be easy to update.
7. **Traceable:** Every requirement should be identifiable and trackable.
8. **Feasible:** Requirements should be technically and practically achievable.

Example of an ambiguous requirement:

"The website should load very fast."

Improved requirement:

"The system shall display product search results within 2 seconds under specified test conditions."

---

## 2. SRS Document Structure

An SRS document contains several sections that organize software requirements.

### 2.1 Introduction

This section provides basic information about the project.

It includes:

- **Purpose:** Explains why the SRS document is being created.
- **Scope:** Defines what the system will and will not include.
- **Definitions:** Explains important technical terms and abbreviations.
- **References:** Lists related documents and standards.

Example:

Project: Online Shopping System.

Purpose: To develop an online platform where customers can view products and place orders.

Scope: Customers can browse products, add products to their cart, and place orders online.

### 2.2 Overall Description

This section provides a general overview of the software.

It includes:

- Product Perspective: How the system relates to other systems.
- Product Functions: Main features of the software.
- User Classes: Different types of users.
- Operating Environment: Hardware, software, and platforms.
- Constraints: Limitations imposed on the system.
- Assumptions and Dependencies: Conditions assumed to be true and external services on which the system depends.

Example:

An Online Shopping System has three main users:

1. Customer
2. Shop Manager
3. Administrator

### 2.3 Functional Requirements

Functional Requirements (FRs) describe what the system shall do.

Examples:

- User Registration
- User Login
- Product Search
- Add to Cart
- Place Order
- Order Tracking

Example:

FR-01: The system shall allow registered customers to log in using their email address and password.

### 2.4 Non-Functional Requirements

Non-Functional Requirements (NFRs) describe the quality, performance, security, and other operational expectations of the system.

Examples:

- Performance
- Security
- Usability
- Reliability
- Availability
- Scalability

Example:

NFR-01: The system shall display product search results within 2 seconds.

### 2.5 External Interface Requirements

These requirements describe how the software communicates with external systems, services, or hardware.

Types:

1. **User Interface:** How users interact with the application.
2. **Software Interface:** How the system communicates with other software.
3. **Hardware Interface:** How the system interacts with hardware devices.
4. **Communication Interface:** How data is exchanged through communication protocols.

Example:

An Online Shopping System may integrate with:

- Payment Gateway for online payments.
- Email Service for order confirmation.
- SMS Service for order notifications.

### 2.6 System Constraints

System Constraints define technical or operational limitations that must be followed during development or operation.

Examples:

- The system shall be developed using the MERN Stack.
- The website shall support modern web browsers.
- Online payments shall be processed through an approved payment gateway.

### 2.7 Assumptions and Dependencies

**Assumptions**

Assumptions are conditions considered true during project planning.

Examples:

- Customers have access to the internet.
- Customers have valid email addresses.
- Shop managers have basic computer knowledge.

**Dependencies**

Dependencies are external services, systems, or conditions required for certain system functions.

Examples:

- Online payments depend on a payment gateway.
- Email notifications depend on an email service.
- SMS notifications depend on an SMS provider.

Difference:

| Assumptions | Dependencies |
|---|---|
| Conditions assumed to be true. | External services or conditions required by the system. |
| Example: Customers have internet access. | Example: Payments depend on a payment gateway. |

---

## 3. Writing Functional Requirements

Functional Requirements describe specific system behaviors and actions.

### 3.1 Requirement Writing Format

A common format is:

"The system shall allow [Actor] to [Action] using [Input] so that [Expected Result]."

Example:

FR-01: The system shall allow registered students to log in using their university email and password.

Components:

- Actor: Registered Student
- Action: Login
- Input: University Email and Password
- Expected Result: Access to the student account

### 3.2 Use of Shall

In formal SRS documentation, the word **shall** is commonly used to express mandatory requirements.

Example:

Incorrect:
"The system should allow students to view results."

Better:
"The system shall allow students to view their semester results."

### 3.3 Requirement IDs

Every requirement should have a unique identifier.

Examples:

- FR-01: Functional Requirement 01
- FR-02: Functional Requirement 02
- NFR-01: Non-Functional Requirement 01
- NFR-02: Non-Functional Requirement 02

Benefits:

- Easy identification.
- Better tracking.
- Easier testing.
- Improved traceability.
- Better communication between team members.

### 3.4 Atomicity

Atomicity means each requirement should describe one specific functionality.

Incorrect:

"The system shall allow customers to log in, search products, and place orders."

Better:

- FR-01: The system shall allow customers to log in.
- FR-02: The system shall allow customers to search products.
- FR-03: The system shall allow customers to place orders.

### 3.5 Avoid Vague Words

Avoid unclear words such as:

- Fast
- Quickly
- Easy
- Many
- User-friendly
- Secure (without defining the expected security measures)

Incorrect:

"The system shall support many users."

Better:

"The system shall support 5,000 concurrent users under the specified workload conditions."

### 3.6 Requirement Verification

Requirement Verification means checking whether a requirement has been correctly implemented and fulfilled.

Example:

Requirement:

"The system shall allow students to download result PDFs."

Verification:

The tester logs in as a student, opens the result section, and downloads the result PDF to confirm that the functionality works correctly.

---

## 4. Writing Non-Functional Requirements

NFRs describe how well the system should perform and what quality expectations it must satisfy.

### 4.1 Types of NFRs

#### 1. Performance

Defines the response time, speed, and processing performance of the system.

Example:

NFR-01: The system shall display product search results within 2 seconds after a customer submits a search query.

#### 2. Security

Defines how the system protects user information and prevents unauthorized access.

Example:

NFR-02: The system shall store customer passwords using a secure password-hashing algorithm.

#### 3. Usability

Defines how easy and understandable the system is for users.

Example:

NFR-03: A new customer shall be able to complete the registration process within 3 minutes without assistance.

#### 4. Reliability

Defines the ability of a system to operate correctly and recover from failures.

Example:

NFR-04: The system shall recover from a server failure within 30 seconds.

#### 5. Availability

Defines how much time the system remains accessible to users.

Example:

NFR-05: The system shall maintain 99.9% monthly availability.

#### 6. Scalability

Defines the ability of a system to handle increasing workloads and users.

Example:

NFR-06: The system shall support 5,000 concurrent users without exceeding the defined response-time limits.

### 4.2 FR vs NFR

| Functional Requirements | Non-Functional Requirements |
|---|---|
| Describe what the system does. | Describe how well the system operates. |
| Focus on functionality. | Focus on quality and performance. |
| Example: Customer can search products. | Example: Search results appear within 2 seconds. |
| Example: Customer can log in. | Example: Passwords are securely hashed. |

Important:

FR defines system functionality, while NFR defines quality expectations and operational characteristics.

### 4.3 Writing Measurable NFRs

Avoid vague statements and use measurable conditions.

Incorrect:

"The website should be very fast."

Improved:

"The system shall display product search results within 4 seconds after a customer submits a search query."

Incorrect:

"The system shall be available all the time."

Improved:

"The system shall maintain 99.9% monthly availability."

A good NFR should be clear, measurable, and verifiable.

---

## 5. SRS Documentation Standards

Documentation standards provide guidelines for writing, organizing, and maintaining professional requirements documents.

### 5.1 IEEE 830

IEEE 830 was a standard that provided guidelines for preparing Software Requirements Specification documents.

It introduced a structured approach to SRS documentation.

Common sections included:

- Introduction
- Overall Description
- Specific Requirements
- External Interface Requirements
- System Constraints

Important:

IEEE 830 is a historical standard and has been superseded.

### 5.2 ISO/IEC/IEEE 29148

ISO/IEC/IEEE 29148 is an international standard that provides guidance for Requirements Engineering and requirements documentation.

Its purpose includes:

- Defining requirements properly.
- Improving requirements quality.
- Standardizing requirements documentation.
- Supporting requirements lifecycle processes.
- Making requirements clear and verifiable.

### 5.3 Good Documentation Practices

When preparing an SRS:

1. Assign a unique ID to every requirement.
2. Use consistent requirement wording.
3. Use "shall" for mandatory requirements.
4. Keep each requirement specific.
5. Avoid vague words.
6. Make requirements measurable and testable.
7. Avoid conflicting requirements.
8. Organize requirements into proper sections.
9. Document assumptions and dependencies.
10. Review the document before client approval.

---

# 6. Practical Case Study – Online Shopping System

## 6.1 Project Overview

**Project Name:** Online Shopping System

**Technology:** MERN Stack

- MongoDB
- Express.js
- React.js
- Node.js

### Problem Statement

A traditional clothing shop sells products only through its physical store. Customers must visit the shop to view products and purchase items.

The shop owner wants to establish an online presence so customers can browse products, add products to their shopping carts, and place orders through a website.

### Proposed Solution

Develop an Online Shopping System using the MERN Stack.

The system will allow customers to browse products, manage shopping carts, place orders, and track their orders.

Shop managers will manage products and customer orders, while administrators will manage users and monitor system activities.

## 6.2 Project Stakeholders

| Stakeholder | Responsibilities |
|---|---|
| Customer | View products, add to cart, place orders, track orders. |
| Shop Manager | Manage products, update prices, view customer orders. |
| Administrator | Manage customer accounts, manage system settings, monitor activities. |
| Project Owner | Define business goals and approve the system. |
| Developer | Design and develop the application. |
| Tester | Test system functionality and quality. |

## 6.3 Functional Requirements

Functional Requirements describe the features and operations of the Online Shopping System.

### Customer Requirements

**FR-01: Product Viewing**

The system shall allow customers to view available products.

**FR-02: Add to Cart**

The system shall allow customers to add products to their shopping cart.

**FR-03: Place Order**

The system shall allow customers to place orders online.

**FR-10: Order Tracking**

The system shall allow customers to track the status of their orders.

### Shop Manager Requirements

**FR-04: Product Management**

The system shall allow shop managers to manage product information.

**FR-05: Price Management**

The system shall allow shop managers to update product prices.

**FR-06: Order Management**

The system shall allow shop managers to view customer orders.

### Administrator Requirements

**FR-07: User Management**

The system shall allow administrators to manage customer accounts.

**FR-08: System Management**

The system shall allow administrators to manage system settings.

**FR-09: Activity Monitoring**

The system shall allow administrators to monitor system activities.

Note: Broad requirements such as product management and activity monitoring should be decomposed into more specific requirements during detailed analysis.

## 6.4 Non-Functional Requirements

### Performance

**NFR-01:**

The system shall display product search results within 2 seconds after a customer submits a search query.

### Security

**NFR-02:**

The system shall process customer payments through a secure payment gateway using encrypted communication.

### Availability

**NFR-03:**

The system shall maintain 99.9% monthly availability.

### Scalability

**NFR-04:**

The system shall support 5,000 concurrent users without exceeding the defined response-time limits.

### Usability

**NFR-05:**

The system shall provide clearly labeled navigation menus to help customers find products and complete purchases.

### Reliability

**NFR-06:**

The system shall preserve confirmed order records during server failures and recovery.

## 6.5 External Interface Requirements

The Online Shopping System will communicate with external services.

| ID | External Service | Purpose |
|---|---|---|
| EXT-01 | Payment Gateway | Process online payments. |
| EXT-02 | Email Service | Send order confirmation emails. |
| EXT-03 | SMS Service | Send order status notifications. |

Examples:

- The system shall integrate with a payment gateway to process customer payments.
- The system shall integrate with an email service to send order confirmation emails.
- The system shall integrate with an SMS service to send order status notifications.

## 6.6 System Constraints

1. The system shall be developed using MongoDB, Express.js, React.js, and Node.js.
2. The website shall support modern web browsers.
3. Online payments shall be processed through an approved payment gateway.
4. The system shall require an active internet connection for online operations.

## 6.7 Assumptions

1. Customers have access to the internet.
2. Customers have valid email addresses.
3. Shop managers have basic computer knowledge.
4. The shop owner will provide accurate product information.
5. The payment gateway will be available for integration.

## 6.8 Dependencies

1. Online payments depend on a third-party payment gateway.
2. Email notifications depend on an email service provider.
3. SMS notifications depend on an SMS service provider.
4. Product images depend on an available image storage solution.

## 6.9 SRS Review and Validation Checklist

Before submitting an SRS document to the client, review the following:

- [ ] Are all important requirements included?
- [ ] Are the requirements clear and unambiguous?
- [ ] Does every requirement have a unique ID?
- [ ] Are the requirements testable?
- [ ] Are there any conflicting requirements?
- [ ] Are functional and non-functional requirements separated?
- [ ] Are external interfaces documented?
- [ ] Are assumptions and dependencies identified?
- [ ] Does the document match the client's actual needs?
- [ ] Has the client reviewed and approved the requirements?

### Handling New Requirements

If the client requests a new feature that is missing from the SRS, the requirements document should be updated through the appropriate change-management process.

Example:

New client request: Customers should be able to track their orders.

New requirement:

FR-10: The system shall allow customers to track the status of their orders.

The updated SRS should be reviewed and approved by the relevant stakeholders.

---

# 7. Key Takeaways

1. SRS stands for Software Requirements Specification.
2. SRS acts as a blueprint for software development.
3. Functional Requirements describe what the system does.
4. Non-Functional Requirements describe quality and operational expectations.
5. Every requirement should have a unique ID.
6. Atomicity means one specific requirement per statement.
7. Avoid vague words such as fast, easy, and many.
8. Requirements should be measurable and verifiable.
9. IEEE 830 is a historical standard.
10. ISO/IEC/IEEE 29148 provides modern requirements engineering guidance.
11. Assumptions and dependencies should be documented.
12. SRS should be reviewed and updated when approved requirements change.

# 8. Day 10 Completion

**Topics Covered:**

- Introduction to SRS
- SRS Document Structure
- Writing Functional Requirements
- Writing Non-Functional Requirements
- SRS Documentation Standards
- Practical SRS Case Study

**Practical Project:** Online Shopping System SRS

**Technology:** MERN Stack

**Next Day:** Day 11 – Requirements Validation

In Day 11, we will learn how to validate requirements, identify errors, conduct requirement reviews, use prototypes, and confirm that documented requirements meet client expectations.

---

*End of Day 10 – Software Requirements Specification.*
