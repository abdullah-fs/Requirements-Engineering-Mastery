# Day 02 – Types of Software Requirements

## Overview

Software requirements describe what a software system must do, how well it must perform, and what users and businesses expect from it.

Understanding different types of requirements is an important part of Requirements Engineering because it helps developers understand business goals, user needs, system functionality, and quality expectations.

In this chapter, we cover five major types of software requirements:

1. Functional Requirements
2. Non-Functional Requirements
3. Business Requirements
4. User Requirements
5. System Requirements

---

## 1. Functional Requirements

### Definition

Functional Requirements describe the specific functions, features, and operations that a software system must perform.

They explain **what the system should do**.

### Examples

Consider an E-commerce Website:

- FR-01: The system shall allow customers to create accounts.
- FR-02: The system shall allow registered customers to log in.
- FR-03: The system shall display available products.
- FR-04: The system shall allow customers to add products to their shopping cart.
- FR-05: The system shall allow customers to place orders.
- FR-06: The system shall allow administrators to manage products.
- FR-07: The system shall allow customers to view their order history.

### University Management System Example

- FR-01: The system shall allow students to create personal accounts.
- FR-02: The system shall allow students to log in using their credentials.
- FR-03: The system shall allow students to view their academic results.
- FR-04: The system shall allow students to view their fee details.
- FR-05: The system shall allow teachers to update students' academic results.
- FR-06: The system shall allow administrators to add new student records.

### Key Points

- Describe system functionality.
- Explain specific system actions.
- Can be written using the "The system shall..." format.
- Should be clear, specific, and testable.

---

## 2. Non-Functional Requirements

### Definition

Non-Functional Requirements describe the quality attributes, performance expectations, and constraints of a software system.

They explain **how well the system should work**.

### Examples

Consider an E-commerce Website:

- NFR-01: The website shall load within 2 seconds under normal operating conditions.
- NFR-02: The system shall store user passwords securely using an appropriate password-hashing mechanism.
- NFR-03: The website shall support mobile, tablet, and desktop devices.
- NFR-04: The system shall maintain 99.9% availability during the agreed service period.
- NFR-05: The system shall support 1,000 concurrent users under the defined load conditions.

### Common Categories

| Category | Description |
|---|---|
| Performance | Defines system response time and speed. |
| Security | Protects system data and resources. |
| Usability | Makes the system easy to use. |
| Availability | Defines when the system should be accessible. |
| Scalability | Describes the ability to handle increasing workloads. |
| Reliability | Defines the ability to operate consistently. |

### Good vs Bad Non-Functional Requirements

Bad:

"The website should be fast."

Good:

"The website shall display search results within 2 seconds under normal operating conditions."

Non-Functional Requirements should be measurable whenever possible.

---

## 3. Business Requirements

### Definition

Business Requirements describe the high-level goals, objectives, and problems that an organization wants to achieve or solve through a software system.

They explain **why the business needs the software**.

### Real-World Example

Imagine a restaurant that manages customer orders manually.

The restaurant wants to develop an online ordering system to improve its business operations.

Its Business Requirements might include:

- BR-01: The restaurant wants to increase online sales.
- BR-02: The restaurant wants to reach customers beyond its physical location.
- BR-03: The restaurant wants to reduce manual order management.
- BR-04: The restaurant wants to improve customer experience.

### University Management System Example

A university currently manages approximately 5,000 student records manually.

It wants to develop an online Student Management System.

Business Requirements:

- BR-01: The university wants to digitize student record management processes.
- BR-02: The university wants to improve students' access to academic information through an online platform.
- BR-03: The university wants to improve the efficiency of managing records for its 5,000 students.

### Key Points

- Focus on business goals.
- Explain why the organization needs the software.
- Usually written at a high level.
- Help define project objectives and scope.

---

## 4. User Requirements

### Definition

User Requirements describe the needs and expectations of users who will interact with a software system.

They explain **what users need from the system**.

User Requirements are generally written in simple language so that clients, stakeholders, and end users can understand them.

### University Management System Example

A Student Management System may have different types of users.

#### Student Requirements

- UR-01: Students should be able to create personal accounts.
- UR-02: Students should be able to view their academic results.
- UR-03: Students should be able to view their fee details.

#### Teacher Requirements

- UR-04: Teachers should be able to update students' academic results.
- UR-05: Teachers should be able to view the list of students assigned to their classes.

#### Administrator Requirements

- UR-06: Administrators should be able to add new student records.
- UR-07: Administrators should be able to manage existing student records.

### Key Points

- Focus on user needs.
- Written from the user's perspective.
- Usually expressed in simple language.
- Help identify the system features required by different users.

---

## 5. System Requirements

### Definition

System Requirements provide detailed specifications of the software system's required functionality, behavior, interfaces, and constraints.

They explain **what the system must do in detail and under what conditions**.

System Requirements can include both functional and non-functional specifications.

### Example: Student Fee Management

User Requirement:

"Students should be able to view their fee details online."

Detailed System Requirements:

- SR-01: The system shall require students to authenticate before accessing their fee details.
- SR-02: The system shall retrieve fee records using the authenticated student's unique ID.
- SR-03: The system shall prevent students from accessing other students' fee records.
- SR-04: The system shall display total fees, paid amounts, and remaining balances.
- SR-05: The system shall prevent students from modifying their fee records.
- SR-06: Only authorized administrative staff shall be allowed to update student fee records.

### Important Concepts

**Authentication:** Verifying the identity of a user.

Example: A student logs in using an email and password.

**Authorization:** Determining what an authenticated user is allowed to access or perform.

Example: Students can view their own fee details but cannot update them.

**Unique Identifier:** A unique value used to identify a particular record.

Example: Every student has a unique Student ID.

**Data Privacy:** Protecting information from unauthorized access.

Example: One student cannot view another student's private fee information.

### Key Points

- Provide detailed system specifications.
- Define specific system behavior and conditions.
- Can include functional and non-functional requirements.
- Help developers and testers understand what the system must satisfy.

---

## 6. Comparison of All Five Requirement Types

| Requirement Type | Main Question | Main Focus |
|---|---|---|
| Business | Why is the software needed? | Business goals |
| User | What does the user need? | User expectations |
| Functional | What should the system do? | System functionality |
| Non-Functional | How well should the system work? | Quality attributes |
| System | What exactly must the system satisfy? | Detailed system specifications |

### Example: University Results Management

**Business Requirement:**

The university wants to improve students' access to academic information.

**User Requirement:**

Students should be able to view their academic results online.

**Functional Requirement:**

The system shall allow students to view their academic results after logging in.

**Non-Functional Requirement:**

The system shall display academic results within 2 seconds under normal operating conditions.

**System Requirements:**

- The system shall authenticate students before allowing access to academic results.
- The system shall retrieve results associated with the authenticated student's ID.
- The system shall prevent students from accessing other students' results.

### Important Clarification

Functional Requirements and System Requirements are not completely separate categories.

Functional Requirements describe the functions of a system, while System Requirements provide a broader and more detailed specification that can include both functional and non-functional requirements.

---

## 7. How Business Requirements Connect to Functional Requirements

Business Requirements describe organizational goals. Functional Requirements describe the system features needed to support those goals.

Example:

| Business Requirement | Related Functional Requirement |
|---|---|
| Increase online sales. | The system shall allow customers to place orders online. |
| Reduce manual order management. | The system shall allow administrators to manage orders digitally. |
| Improve customer experience. | The system shall allow customers to search and filter products. |
| Reduce time spent managing fee records. | The system shall allow authorized staff to search and update student fee records. |

One Business Requirement may lead to multiple Functional Requirements.

---

## 8. MERN Stack Connection

Requirements Engineering is important before starting MERN Stack development.

Consider an E-commerce Website.

### Business Goal

The business wants to increase online sales.

### User Requirement

Customers want to browse products and purchase them online.

### Functional Requirements

- Customers can register and log in.
- Customers can browse products.
- Customers can add products to their cart.
- Customers can place orders.
- Administrators can manage products.

### Non-Functional Requirements

- Pages should load within defined performance limits.
- User passwords must be stored securely.
- The website must support mobile and desktop devices.

### Possible MERN Implementation

| Technology | Responsibility |
|---|---|
| React.js | User interface and frontend functionality. |
| Node.js | Backend JavaScript runtime. |
| Express.js | API development and request handling. |
| MongoDB | Storing users, products, carts, and orders. |

Important: Requirements define what the system needs to achieve. MERN technologies define one possible way to implement that system.

---

## 9. Practical Case Study: University Management System

### Problem Statement

A university currently manages approximately 5,000 student records manually, including registration, fee details, and academic results.

This process requires significant administrative effort and can lead to delays and record-management errors.

The university wants to develop an online Student Management System to manage these activities efficiently.

### Business Requirements

- BR-01: The university wants to digitize student record management processes.
- BR-02: The university wants to improve students' access to academic information through an online platform.
- BR-03: The university wants to improve the efficiency of managing records for its 5,000 students.

### User Requirements

Student:

- UR-01: Students should be able to view their fee details.
- UR-02: Students should be able to view their academic results.

Teacher:

- UR-03: Teachers should be able to update students' academic results.
- UR-04: Teachers should be able to view their assigned students.

Administrator:

- UR-05: Administrators should be able to add new student records.
- UR-06: Administrators should be able to manage existing student records.

### Functional Requirements

- FR-01: The system shall allow students to create personal accounts.
- FR-02: The system shall allow registered students to log in.
- FR-03: The system shall allow students to view their academic results.
- FR-04: The system shall allow students to view their fee details.
- FR-05: The system shall allow teachers to update students' academic results.
- FR-06: The system shall allow administrators to add and manage student records.

### Non-Functional Requirements

- NFR-01: The system shall display student information within 2 seconds under normal operating conditions.
- NFR-02: The system shall store user passwords securely.
- NFR-03: The system shall support desktop, tablet, and mobile devices.
- NFR-04: The system shall prevent unauthorized access to student records.

### System Requirements

- SR-01: The system shall authenticate users before allowing access to protected features.
- SR-02: The system shall identify each student using a unique Student ID.
- SR-03: The system shall allow students to view only their own fee records.
- SR-04: The system shall prevent students from modifying their fee records.
- SR-05: Only authorized administrative staff shall be allowed to update fee records.

---

## 10. Best Practices for Writing Requirements

1. Use clear and simple language.
2. Avoid ambiguous words such as "easy," "fast," and "user-friendly" without measurable criteria.
3. Write one main requirement per statement whenever possible.
4. Use unique identifiers such as FR-01, NFR-01, BR-01, UR-01, and SR-01.
5. Requirements should be testable and verifiable.
6. Avoid unnecessary technical implementation details in business and user requirements.
7. Define user roles and their permissions clearly.
8. Make sure requirements support the actual business goals.
9. Identify security and data privacy requirements.
10. Review requirements with stakeholders before development.

---

## 11. Key Takeaways

- Business Requirements explain why the organization needs software.
- User Requirements explain what users expect from the software.
- Functional Requirements define what the system must do.
- Non-Functional Requirements define quality attributes and constraints.
- System Requirements provide detailed specifications of the system.
- Requirements should be clear, specific, consistent, and testable.
- A single business goal can lead to multiple user and functional requirements.
- Proper requirements analysis helps reduce misunderstandings during software development.

---

## 12. Day 02 Learning Outcomes

After completing this chapter, I can:

- [x] Explain Functional Requirements.
- [x] Identify Non-Functional Requirements.
- [x] Understand Business Requirements.
- [x] Identify User Requirements for different stakeholders.
- [x] Write detailed System Requirements.
- [x] Differentiate between all five requirement types.
- [x] Convert business goals into software requirements.
- [x] Understand the connection between Requirements Engineering and MERN Stack development.
- [x] Identify authentication, authorization, and data privacy requirements.

---

**Next Chapter:** Day 03 – Stakeholder Analysis
