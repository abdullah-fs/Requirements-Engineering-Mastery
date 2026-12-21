# Day 14 – Real-World Case Study: MERN Stack E-commerce System

## 1. Project Overview

### 1.1 Introduction

A Project Overview provides a general introduction to a software project. It explains what the system will do, why it is needed, who will use it, and what business problems it will solve.

For this case study, we will develop an E-commerce Website for a local clothing shop using the MERN Stack.

### 1.2 Project Purpose

The main purpose of this project is to establish an online presence for a clothing shop, allowing customers to browse available products, view product details and prices, and place orders online without physically visiting the shop.

### 1.3 Project Objectives

The main objectives are:

1. Establish an online presence for the clothing shop.
2. Allow customers to browse available products.
3. Display product descriptions, images, and prices.
4. Allow customers to place orders online.
5. Allow customers to track their orders.
6. Allow the shop owner to manage products and orders.
7. Improve customer convenience.
8. Help the business expand its customer reach.

### 1.4 Business Benefits

**Increased Online Visibility:**

The shop will become accessible online, allowing more potential customers to discover its products.

**Customer Convenience:**

Customers can browse products and place orders from home without physically visiting the shop.

**Improved Order Management:**

The owner can manage customer orders through a centralized system instead of relying entirely on phone calls and manual records.

**Business Growth Opportunities:**

The online platform can help the business reach new customers and increase sales opportunities.

### 1.5 Project Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend Development |
| Node.js | Backend Runtime |
| Express.js | Backend Framework |
| MongoDB | Database |
| JWT | Authentication |
| REST APIs | Frontend and Backend Communication |
| Payment Gateway | Online Payment Processing |

---

## 2. Problem Statement and Project Scope

### 2.1 Problem Statement

A Problem Statement describes the existing problems that create the need for a new software system.

**Existing Business Problems:**

1. The shop does not have an online presence.
2. Customers must physically visit the shop to explore products.
3. Orders are received through phone calls.
4. The owner manually records customer orders.
5. Managing multiple customer orders is time-consuming.
6. Tracking previous orders is difficult.
7. The business has limited opportunities to reach online customers.

**Professional Problem Statement:**

The clothing shop currently operates through a traditional physical store without an online platform. Customers must visit the shop to explore products and place orders. The owner also manages products and orders manually, making business operations less convenient and limiting the shop's potential online reach.

### 2.2 Project Scope

Project Scope defines the boundaries of a software project. It explains which features and functionalities are included and which are excluded from the project.

### 2.3 In-Scope Requirements

The following features will be included in the initial project:

- Customer Registration and Login
- Product Browsing
- Product Details
- Shopping Cart
- Order Placement
- Order Tracking
- Admin Dashboard
- Product Management
- Order Management
- Sales Reports

### 2.4 Out-of-Scope Requirements

The following features will not be included in the initial project:

- Android Mobile Application
- iOS Mobile Application
- Multi-vendor Marketplace
- AI Product Recommendations
- Advanced Inventory Management
- Multi-branch Business Management

### 2.5 Importance of Scope Management

- Defines project boundaries.
- Controls development costs.
- Helps manage project deadlines.
- Clarifies client expectations.
- Prevents unnecessary additional work.
- Reduces conflicts between clients and developers.

### 2.6 Scope Creep

Scope Creep occurs when new features or requirements are continuously added beyond the originally agreed project scope without proper evaluation, approval, or adjustment of time and budget.

**Example:**

A client agrees to pay $200 for an E-commerce Website.

During development, the client requests:

1. An additional dashboard.
2. Payment Gateway Integration.
3. An Android Application.
4. An Email Notification System.

If these features are added without proper approval or changes to the agreement, the project experiences Scope Creep.

### 2.7 How to Prevent Scope Creep

1. Clearly define the project scope.
2. Prepare an SRS document.
3. Obtain client approval.
4. Use a formal Change Request process.
5. Perform Impact Analysis.
6. Discuss additional costs and deadlines.

---

## 3. Stakeholder Analysis

### 3.1 Introduction

Stakeholder Analysis is the process of identifying stakeholders and understanding their interests, expectations, responsibilities, and influence on a project.

A stakeholder can be an individual, group, or organization that affects or is affected by a software project.

### 3.2 Project Stakeholders

| Stakeholder | Expectations | Responsibilities |
|---|---|---|
| Customer | Easy online shopping | Browse products and place orders |
| Shop Owner | Business growth | Monitor sales and manage business |
| Manager | Efficient management | Manage products and orders |
| Developer | Clear requirements | Develop and maintain the system |
| Payment Gateway | Secure transactions | Process online payments |

### 3.3 Primary Stakeholders

Primary stakeholders directly use the system or are directly affected by its operation.

Examples:

- Customers
- Shop Owner
- Manager

### 3.4 Secondary Stakeholders

Secondary stakeholders support the system or are indirectly affected by it.

Examples:

- External Payment Provider
- Hosting Provider
- Email Service Provider

The classification may vary depending on the project context.

### 3.5 Stakeholder vs Actor

**Stakeholder:**

A person or organization interested in or affected by the project.

**Actor:**

An external user or system that directly interacts with the software system.

Examples:

| Person/System | Stakeholder | Actor |
|---|---|---|
| Customer | Yes | Yes |
| Shop Owner | Yes | Yes |
| Manager | Yes | Yes |
| Developer | Yes | Usually No |
| Payment Gateway | Yes | Yes |

### 3.6 Stakeholder Requirements

Each stakeholder has different expectations.

**Customer:**
- Register an account.
- Browse products.
- Place orders.
- Track order status.

**Shop Owner:**
- Manage business operations.
- Monitor sales.
- View customer orders.
- Manage products.

**Manager:**
- Add products.
- Update product prices.
- Update product information.
- Manage orders.

**Developer:**
- Receive clear requirements.
- Understand system functionality.
- Access technical specifications.

---

## 4. Requirements Gathering

### 4.1 Introduction

Requirements Gathering is the process of collecting information from clients and stakeholders to understand their needs and expectations.

It helps developers understand what the software should do.

### 4.2 Client Interview Questions

A Requirements Engineer should ask questions before starting development.

**Business Questions:**

1. What products do you sell?
2. Who are your target customers?
3. Do you currently have a physical store?
4. How do you currently manage customer orders?
5. What problems do you face in your existing business?

**Customer Questions:**

1. Should customers create accounts?
2. Can customers browse products without logging in?
3. Should customers track their orders?
4. Should customers be able to cancel orders?

**Payment Questions:**

1. Which payment methods do you want?
2. Do you need Cash on Delivery?
3. Do you need online payment integration?
4. Which payment gateway do you prefer?

**Admin Questions:**

1. Who will manage products?
2. Who will manage customer orders?
3. Should managers update product prices?
4. Do you need daily, weekly, and monthly sales reports?

### 4.3 Types of Requirements

#### Business Requirements

Business Requirements describe the overall business goals and objectives.

Examples:

- Increase online sales.
- Expand customer reach.
- Reduce manual order management.
- Improve business efficiency.

#### Functional Requirements

Functional Requirements describe what the system must do.

Examples:

- The system shall allow customers to register an account.
- The system shall allow customers to browse products.
- The system shall allow customers to add products to the cart.
- The system shall allow customers to place orders.
- The system shall allow managers to update product prices.

#### Non-Functional Requirements

Non-Functional Requirements describe how well the system should operate.

Examples:

- Product pages shall load within 2 seconds under specified conditions.
- Customer passwords shall be securely hashed.
- The system shall support 5,000 concurrent users under defined workload conditions.
- The system shall provide 99.9% monthly availability.

#### User Requirements

User Requirements describe what users need from the system in simple language.

Example:

As a customer, I want to track my order so that I can know its delivery status.

#### System Requirements

System Requirements describe detailed technical and operational requirements.

Examples:

- The backend shall use Node.js and Express.js.
- The database shall use MongoDB.
- The system shall communicate with the payment gateway through secure APIs.

---

## 5. Requirements Analysis and Prioritization

### 5.1 Introduction

Requirements Analysis is the process of examining, organizing, evaluating, and prioritizing collected requirements.

Its purpose is to ensure that requirements are clear, complete, feasible, consistent, and valuable.

### 5.2 Requirement Classification

Collected requirements should be organized into categories:

- Business Requirements
- Functional Requirements
- Non-Functional Requirements
- User Requirements
- System Requirements

### 5.3 Feasibility Analysis

Feasibility Analysis determines whether a proposed requirement or project can realistically be implemented.

There are five important types:

**1. Technical Feasibility**

Checks whether the available technology and technical resources can support the requirement.

Example: Can we implement online payments using the selected payment gateway?

**2. Economic Feasibility**

Checks whether the project is financially practical.

Example: Does the client have enough budget for payment integration?

**3. Operational Feasibility**

Checks whether the proposed system can work effectively in the business environment.

Example: Can the shop manager use the Admin Dashboard?

**4. Schedule Feasibility**

Checks whether the project can be completed within the agreed deadline.

Example: Can the developer complete the requested features within 30 days?

**5. Legal Feasibility**

Checks whether the system follows applicable laws, regulations, and legal requirements.

Example: Does the system handle customer information according to applicable privacy requirements?

### 5.4 Requirements Prioritization

Requirements Prioritization determines which features should be implemented first.

### 5.5 MoSCoW Method

MoSCoW is a prioritization technique with four categories.

| Category | Meaning | Example |
|---|---|---|
| Must Have | Essential requirements | Customer Registration |
| Should Have | Important requirements | Order Tracking |
| Could Have | Optional requirements | Wishlist |
| Won't Have | Not included in current release | AI Recommendations |

**Must Have:** The project cannot successfully meet its main objectives without these requirements.

**Should Have:** Important features that can be implemented after essential features.

**Could Have:** Useful features that can be added if time and budget allow.

**Won't Have:** Features intentionally excluded from the current release.

---

## 6. Requirements Modeling

### 6.1 Introduction

Requirements Modeling represents software requirements through diagrams and visual models.

It helps stakeholders understand system behavior, workflows, interactions, and data movement.

### 6.2 Use Case Diagram

A Use Case Diagram is a UML behavioral diagram that shows how actors interact with a software system.

**Main Components:**

- Actor
- Use Case
- System Boundary
- Association
- Include Relationship
- Extend Relationship

**Actors in Our Project:**

- Customer
- Shop Owner
- Manager
- Payment Gateway

**Use Cases:**

- Register
- Login
- Browse Products
- View Product Details
- Add to Cart
- Place Order
- Track Order
- Manage Products
- Manage Orders
- View Sales Reports
- Process Payment

### 6.3 Activity Diagram

An Activity Diagram is a UML behavioral diagram that represents the workflow of a process.

**Main Symbols:**

| Symbol | Purpose |
|---|---|
| Initial Node | Starting point |
| Action Node | Represents an activity |
| Decision Node | Represents a condition |
| Merge Node | Combines alternative paths |
| Fork Node | Divides workflow into parallel paths |
| Join Node | Synchronizes parallel paths |
| Final Node | Ending point |
| Arrow | Shows workflow direction |

**Example – Customer Checkout:**

Start → Browse Products → Select Product → Add to Cart → Checkout → Confirm Order → Payment → Order Confirmation → End.

### 6.4 Data Flow Diagram (DFD)

A Data Flow Diagram represents how data moves through a system.

**Main Components:**

1. External Entity
2. Process
3. Data Store
4. Data Flow

**Example:**

Customer → Place Order → Order Processing → Order Database.

Payment Gateway → Payment Processing → Payment Records.

**DFD Levels:**

- Level 0: Context Diagram representing the entire system as one process.
- Level 1: Breaks the system into major processes and data stores.
- Level 2: Provides more detailed decomposition of individual processes.

### 6.5 User Flow

A User Flow represents the steps a user follows to complete a specific task in a software application.

**Example – Customer Purchase Flow:**

Website → Browse Products → Select Product → Add to Cart → Checkout → Place Order → Confirmation.

### 6.6 User Journey

A User Journey describes the complete experience of a user while interacting with a product or service.

It may include:

- User Actions
- Expectations
- Emotions
- Problems
- Pain Points
- Opportunities for Improvement

### 6.7 Difference Between Modeling Techniques

| Model | Main Focus |
|---|---|
| Use Case Diagram | Actor-System Interaction |
| Activity Diagram | Workflow |
| DFD | Data Movement |
| User Flow | User Navigation |
| User Journey | Complete User Experience |

---

## 7. User Stories and Acceptance Criteria

### 7.1 Introduction to User Stories

A User Story describes a feature from the perspective of a user.

**Standard Format:**

As a [user], I want [functionality], so that [benefit].

**Example:**

As a customer, I want to add products to my shopping cart so that I can purchase multiple products together.

### 7.2 User Story Examples

**Customer Registration:**

As a customer, I want to create an account so that I can access personalized shopping features.

**Product Browsing:**

As a customer, I want to browse available products so that I can find products I want to purchase.

**Order Tracking:**

As a customer, I want to track my order so that I can know its delivery status.

**Product Management:**

As a manager, I want to update product prices so that customers can see accurate prices.

### 7.3 INVEST Criteria

INVEST represents six characteristics of a good User Story.

| Letter | Meaning | Explanation |
|---|---|---|
| I | Independent | Can be developed separately |
| N | Negotiable | Details can be discussed |
| V | Valuable | Provides value to users |
| E | Estimable | Development effort can be estimated |
| S | Small | Small enough to complete |
| T | Testable | Can be tested |

### 7.4 Acceptance Criteria

Acceptance Criteria define the specific conditions that a feature must satisfy to be considered complete and accepted.

Example:

User Story:

As a customer, I want to log in so that I can access my account.

Acceptance Criteria:

1. The customer must enter a valid email address.
2. The customer must enter a valid password.
3. The system must authenticate valid credentials.
4. The system must display an error for invalid credentials.
5. The customer must be redirected to the appropriate page after successful login.

### 7.5 Given-When-Then Format

Given-When-Then is a structured format used to describe expected system behavior.

- Given: Initial context or condition.
- When: Action performed by the user.
- Then: Expected system result.

**Example:**

Given the customer has a registered account,

When the customer enters valid login credentials,

Then the system should authenticate the customer and redirect them to the account page.

### 7.6 Epics and Product Backlog

**Epic:**

An Epic is a large feature that can be divided into smaller User Stories.

Example:

Epic: Customer Account Management.

Related User Stories:

- Customer Registration
- Customer Login
- Password Reset
- Update Profile

**Product Backlog:**

A Product Backlog is an organized and prioritized list of features, improvements, and tasks required for product development.

It is generally managed by the Product Owner in Scrum.

---

## 8. Software Requirements Specification (SRS)

### 8.1 Introduction

A Software Requirements Specification (SRS) is a formal document that describes the functional and non-functional requirements of a software system.

It acts as a reference for clients, developers, testers, and project managers.

### 8.2 Importance of SRS

- Provides clear project documentation.
- Improves communication.
- Guides software development.
- Supports software testing.
- Controls project scope.
- Reduces misunderstandings.
- Provides a reference for future changes.

### 8.3 Main SRS Sections

**1. Introduction**

Contains:

- Purpose
- Project Scope
- Definitions
- References

**2. Overall Description**

Contains:

- Product Perspective
- Product Functions
- User Classes
- Operating Environment
- Constraints
- Assumptions
- Dependencies

**3. Functional Requirements**

Describes what the system must do.

**4. Non-Functional Requirements**

Describes system quality attributes such as performance, security, reliability, usability, and availability.

**5. External Interface Requirements**

Includes:

- User Interfaces
- Software Interfaces
- Hardware Interfaces
- Communication Interfaces

**6. System Constraints**

Describes technical and operational limitations.

**7. Assumptions and Dependencies**

Documents conditions and external services required for the system.

### 8.4 Requirement Identification

Every requirement should have a unique identifier.

Examples:

- FR-01: Customer Registration
- FR-02: Customer Login
- FR-03: Product Browsing
- NFR-01: Performance
- NFR-02: Security

### 8.5 Writing Good Requirements

A good requirement should be:

- Clear
- Complete
- Correct
- Consistent
- Feasible
- Verifiable
- Unambiguous
- Traceable

Use the word **shall** for mandatory system requirements.

Avoid vague terms such as:

- Fast
- Easy
- Quickly
- Many
- User-friendly
- Secure (without defining the expected security behavior)

**Vague Requirement:**

The website shall load quickly.

**Improved Requirement:**

The system shall display product search results within 2 seconds under the specified workload conditions.

### 8.6 SRS Standards

**IEEE 830:**

An older standard that provided guidance for preparing SRS documents. It has been superseded.

**ISO/IEC/IEEE 29148:**

An international standard that provides guidance for requirements engineering and requirements documentation.

---

## 9. Requirements Validation and Traceability

### 9.1 Requirements Validation

Requirements Validation checks whether documented requirements represent the actual needs and expectations of stakeholders.

Simple Question:

Are we building the right system?

### 9.2 Verification vs Validation

**Verification:**

Checks whether requirements are documented correctly and satisfy quality standards.

Question: Are we building the system right?

**Validation:**

Checks whether requirements represent the actual needs of clients and users.

Question: Are we building the right system?

### 9.3 Validation Techniques

**Requirements Review:**

Stakeholders review documented requirements to identify errors and missing information.

**Walkthrough:**

The analyst explains requirements to stakeholders and collects feedback.

**Inspection:**

A structured examination of requirements to identify defects and inconsistencies.

**Prototyping:**

A preliminary model of the software is created to help stakeholders understand and evaluate expected functionality.

**Stakeholder Confirmation:**

Stakeholders confirm that documented requirements represent their actual needs.

### 9.4 Requirements Validation Checklist

- Are all important requirements included?
- Are requirements clear and unambiguous?
- Are requirements consistent?
- Are requirements technically feasible?
- Are requirements testable?
- Do requirements match client expectations?
- Have relevant stakeholders reviewed the document?
- Has the client approved the requirements?

### 9.5 Requirements Traceability

Requirements Traceability is the process of tracking requirements throughout the software development lifecycle.

It connects requirements with design, implementation, and testing activities.

### 9.6 Requirements Traceability Matrix (RTM)

An RTM maps requirements to their corresponding development and testing activities.

**Example:**

| Requirement ID | Requirement | Test Case ID | Testing Status |
|---|---|---|---|
| FR-01 | Customer Registration | TC-01 | Passed |
| FR-02 | Customer Login | TC-02 | Passed |
| FR-03 | View Products | TC-03 | Pending |
| FR-04 | Add to Cart | TC-04 | Pending |
| FR-05 | Place Order | TC-05 | Not Tested |

### 9.7 Types of Traceability

**Forward Traceability:**

Tracks requirements towards implementation and testing.

Requirement → Development → Test Case.

**Backward Traceability:**

Tracks implementation or test cases back to their original requirements.

Test Case → Original Requirement.

**Bidirectional Traceability:**

Supports both forward and backward tracking.

### 9.8 Benefits of RTM

- Ensures requirement coverage.
- Identifies missing requirements.
- Tracks development progress.
- Helps verify testing coverage.
- Supports change management.
- Improves project quality.

---

## 10. Complete Case Study Summary

### Project Name

MERN Stack E-commerce Website for a Clothing Shop.

### Business Problem

The clothing shop currently relies on physical visits, phone calls, and manual order records. This makes product discovery and order management less convenient.

### Proposed Solution

Develop an online E-commerce Website that allows customers to browse products, place orders, and track their purchases while enabling the shop owner to manage products and orders.

### Main Stakeholders

- Customer
- Shop Owner
- Manager
- Developer
- Payment Gateway

### Main Functional Requirements

- Customer Registration
- Customer Login
- Product Browsing
- Product Details
- Shopping Cart
- Order Placement
- Order Tracking
- Product Management
- Order Management
- Sales Reports

### Main Non-Functional Requirements

- Performance
- Security
- Usability
- Reliability
- Availability
- Scalability

### Project Technology Stack

- React.js
- Node.js
- Express.js
- MongoDB
- JWT
- REST APIs

---

## 11. Practical Exercises – Pending

The following practical exercises will be completed separately.

### Exercise 1: Project Documentation

- Write a complete Project Overview.
- Prepare a Problem Statement.
- Define Project Objectives.
- Identify Business Benefits.

### Exercise 2: Stakeholder Analysis

- Identify all stakeholders.
- Define stakeholder expectations.
- Create a Stakeholder Analysis Table.
- Identify Primary and Secondary Stakeholders.

### Exercise 3: Requirements Gathering

- Prepare client interview questions.
- Collect Business Requirements.
- Identify Functional Requirements.
- Identify Non-Functional Requirements.

### Exercise 4: Requirements Analysis

- Classify collected requirements.
- Perform Feasibility Analysis.
- Prioritize requirements using MoSCoW.

### Exercise 5: Requirements Modeling

Create the following diagrams using Draw.io:

- Use Case Diagram
- Customer Registration Activity Diagram
- Customer Checkout Activity Diagram
- Order Processing DFD
- Customer Purchase User Flow

### Exercise 6: User Stories

- Write Customer User Stories.
- Write Admin User Stories.
- Prepare Acceptance Criteria.
- Create Given-When-Then scenarios.

### Exercise 7: SRS Documentation

Prepare a complete SRS document for the E-commerce System.

### Exercise 8: Requirements Validation

- Review documented requirements.
- Identify missing and ambiguous requirements.
- Validate requirements with stakeholders.
- Prepare a validation checklist.

### Exercise 9: Requirements Traceability

- Create a complete RTM.
- Map requirements to test cases.
- Practice Forward Traceability.
- Practice Backward Traceability.

---

## 12. Recommended Tools

| Tool | Purpose |
|---|---|
| Draw.io | UML and Process Diagrams |
| Jira | Project and Backlog Management |
| Notion | Requirements Documentation |
| Figma | UI Prototyping |
| GitHub | Documentation Version Control |

Useful Links:

- Draw.io: https://app.diagrams.net/
- Jira: https://www.atlassian.com/software/jira
- Notion: https://www.notion.so/
- Figma: https://www.figma.com/
- GitHub: https://github.com/

---

## 13. Key Takeaways

1. Project Overview explains the purpose and objectives of a project.
2. Problem Statements identify existing business problems.
3. Project Scope defines what is included and excluded.
4. Stakeholder Analysis identifies people and organizations involved in a project.
5. Requirements Gathering collects client and user needs.
6. Requirements Analysis evaluates and prioritizes requirements.
7. Feasibility Analysis checks whether a project or requirement is practical.
8. Requirements Modeling represents requirements through diagrams.
9. User Stories describe features from the user's perspective.
10. Acceptance Criteria define conditions for feature completion.
11. SRS provides formal software requirements documentation.
12. Requirements Validation ensures that the system meets actual stakeholder needs.
13. RTM tracks requirements throughout development and testing.

## Conclusion

This case study demonstrates how Requirements Engineering concepts can be applied to a real-world MERN Stack E-commerce project.

A professional Software Engineer should understand not only how to develop software but also how to gather client requirements, analyze business problems, define project scope, document specifications, validate requirements, and manage changes.

These skills are essential for successful software development and freelance client projects.
