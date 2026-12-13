# Day 01 – Introduction to Requirements Engineering

## 1. What is Requirements Engineering?

Requirements Engineering (RE) is a systematic process of identifying, gathering, analyzing, documenting, validating, and managing the requirements of a software system.

Its main purpose is to understand what the client and users actually need before starting software development.

### Real-Life Example

Imagine someone wants to build a house.

Before construction, an architect asks:
- How many rooms do you need?
- How many floors do you want?
- Do you need a garage?
- What is your budget?

The architect collects and understands these requirements before preparing the design.

Software development works in a similar way. Before writing code, a software engineer must understand the client's requirements.

### Software Example

A restaurant owner wants an online food ordering website.

Before development, the software engineer needs to understand:
- Can customers create accounts?
- Can customers browse food items?
- Can customers place orders?
- Can customers pay online?
- Can the restaurant owner manage food items?

This process is part of Requirements Engineering.

---

## 2. What is a Software Requirement?

A software requirement is a documented statement describing a feature, behavior, capability, or constraint that a software system must satisfy.

Requirements explain what a software system should do or what conditions it must meet.

### Examples

For an Online Food Ordering System:

- REQ-01: The system shall allow customers to create accounts.
- REQ-02: The system shall display available food items and prices.
- REQ-03: The system shall allow customers to place orders.
- REQ-04: The system shall allow restaurant owners to manage food items.
- REQ-05: The system shall allow customers to track their orders.

### Feature vs Requirement

A feature is a general functionality or capability.

A requirement describes that functionality in more specific terms.

Example:

**Feature:** User Authentication

**Requirements:**
- The system shall allow users to register.
- The system shall allow users to log in.
- The system shall validate user credentials.
- The system shall restrict unauthorized access to protected pages.

---

## 3. Why is Requirements Engineering Important?

Requirements Engineering is important because it helps software teams understand the project before development.

### Main Benefits

1. Clear Project Understanding

   Developers understand what the client actually wants.

2. Better Planning

   Developers can plan the database, APIs, frontend, backend, and development timeline.

3. Reduced Misunderstandings

   Clear requirements reduce confusion between clients and developers.

4. Time and Cost Savings

   Identifying problems early can reduce expensive changes during later development.

5. Better Software Quality

   The final software is more likely to satisfy user needs.

6. Improved Communication

   Requirements provide a common understanding between clients, developers, testers, and other stakeholders.

---

## 4. What is SDLC?

SDLC stands for Software Development Life Cycle.

It is a structured process used to plan, design, develop, test, deploy, and maintain software.

### Main SDLC Phases

1. Planning
   - Identify the project idea.
   - Understand the business problem.
   - Estimate resources, time, and cost.

2. Requirements Analysis
   - Gather requirements.
   - Understand user needs.
   - Analyze and document requirements.

3. System Design
   - Design system architecture.
   - Plan database structure.
   - Design user interfaces and workflows.

4. Implementation
   - Developers write the code.
   - Frontend and backend functionality are developed.

5. Testing
   - Test the software.
   - Identify and fix bugs.
   - Verify that requirements are satisfied.

6. Deployment
   - Make the software available to users.

7. Maintenance
   - Fix issues.
   - Improve functionality.
   - Manage future changes.

### Connection Between Requirements Engineering and SDLC

Requirements Engineering has a major role during Requirements Analysis and Specification.

However, it does not stop there. Requirements may need to be reviewed and updated throughout the software lifecycle.

---

## 5. Main Activities of Requirements Engineering

Requirements Engineering includes five important activities.

### 5.1 Requirements Elicitation

Elicitation means collecting requirements and information from clients, users, and other stakeholders.

Common techniques include:

- Interviews
- Questionnaires
- Observation
- Brainstorming
- Workshops

Example:

A client wants a University Management System.

The software engineer asks:

- Who will use the system?
- What problems should the system solve?
- Can students create accounts?
- Can students view their academic results?
- Who will manage student records?

These are elicitation questions.

### 5.2 Requirements Analysis

Analysis means understanding, examining, and evaluating the collected requirements.

It helps identify:
- Missing requirements
- Conflicting requirements
- Unclear requirements
- Technical limitations
- Project feasibility

Example:

A client requests that students should be able to update their own academic results.

The software engineer must analyze whether this is appropriate and discuss who should have permission to update results.

### 5.3 Requirements Specification

Specification means documenting requirements in a clear and structured format.

Example:

REQ-01: The system shall allow students to create personal accounts.

REQ-02: The system shall allow students to view their academic results.

REQ-03: The system shall allow authorized teachers to update student results.

### 5.4 Requirements Validation

Validation means checking whether the documented requirements correctly represent the client's and users' actual needs.

Questions to consider:

- Are the requirements correct?
- Are any requirements missing?
- Are the requirements clear?
- Are they realistic?
- Do they meet user expectations?

Example:

The software engineer reviews the requirements with the university administration before development begins.

### 5.5 Requirements Management

Requirements Management means tracking, reviewing, and controlling requirements throughout the project.

Requirements may change because of:
- New business needs
- Client feedback
- New features
- Technical limitations
- Changes in project scope

Example:

Initially, the university requests a student result management system.

Later, the client also requests online fee payments.

The developer must analyze the change, discuss its impact, get approval, and update the requirements documentation.

---

## 6. Requirements Engineering in Freelancing

Requirements Engineering is especially important when working with clients on platforms such as Fiverr.

A professional freelancer should not immediately start coding after receiving a project request.

### Recommended Workflow

1. Understand the client's problem.
2. Identify the expected users.
3. Ask relevant questions.
4. Gather requirements.
5. Analyze technical feasibility.
6. Define project scope.
7. Estimate time and cost.
8. Document requirements.
9. Get client approval.
10. Start development.

### Example

A client requests a custom MERN Stack website.

Before development, clarify:

- How many pages are required?
- Does the website need authentication?
- Is an admin dashboard required?
- Which database should be used?
- Are payment integrations required?
- Does the client need a responsive design?

This helps avoid misunderstandings and unnecessary development work.

---

# 7. Practical Case Study 01 – University Library Management System

## Project Overview

A university wants to develop an Online Library Management System.

Currently, the library manages books and borrowing records manually.

The university wants a digital system where students can search for books and librarians can manage book records.

### Problem Statement

The university currently manages book records and borrowing activities manually.

This process can make it difficult to search for books, maintain records, and track borrowing and return dates.

The university wants an online system to manage these activities efficiently.

### Stakeholders

1. Students
   - Search for books.
   - View book availability.
   - Borrow books.

2. Librarians
   - Add new books.
   - Update book information.
   - Manage borrowing records.

3. University Administration
   - Monitor library activities.
   - Review library reports.

4. System Administrator
   - Manage system settings.
   - Maintain technical operations.

### Sample Elicitation Questions

- Can students create personal accounts?
- Can students search for available books?
- Can librarians add and update books?
- Should students borrow physical books?
- Should the system track borrowing and return dates?
- Should students receive return-date notifications?

### Sample Software Requirements

**REQ-01: Student Registration**

The system shall allow students to create personal accounts.

**REQ-02: Student Authentication**

The system shall allow students to log in using their registered email and password.

**REQ-03: Book Search**

The system shall allow students to search for books by title, author, or category.

**REQ-04: Book Management**

The system shall allow librarians to add, update, and remove book records.

**REQ-05: Book Availability**

The system shall display the availability status of books.

**REQ-06: Borrowing Records**

The system shall maintain records of borrowed books.

**REQ-07: Return Date Tracking**

The system shall track the due dates of borrowed books and display them to students.

### Important Learning Point

Asking whether students can create accounts is an elicitation question.

Writing that the system shall allow students to create accounts is a software requirement.

These are two different things.

---

# 8. Practical Case Study 02 – Online Student Management System

## Project Overview

A university currently manages student information, academic results, and fee records manually.

The university wants a digital management system to manage these activities efficiently.

### Problem Statement

Manual management of student records can make it difficult to maintain information, manage academic results, and track fee records.

The university wants a centralized digital system to improve these processes.

### Stakeholders

| Stakeholder | Responsibility |
|---|---|
| University Management | Project decisions and policies |
| Students | View academic and fee information |
| Teachers | Manage academic results |
| Administrative Staff | Manage student and fee records |
| System Administrator | Manage technical operations |

### Requirements Elicitation Questions

1. Who will use the system?
2. What problems should the system solve?
3. Should students be able to create personal accounts?
4. What access permissions should each user role have?
5. Should students be able to view their fee details?
6. Should students be able to view academic results?
7. Who will be responsible for updating student results?
8. Should administrative staff be able to update student records?
9. Which users can access confidential student information?

### Sample Functional Requirements

**REQ-01: Student Registration**

The system shall allow students to create personal accounts.

**REQ-02: Student Login**

The system shall allow students to log in using their registered email and password.

**REQ-03: Academic Results**

The system shall allow students to view their academic results.

**REQ-04: Result Management**

The system shall allow authorized teachers to create and update student results.

**REQ-05: Student Record Management**

The system shall allow authorized administrators to create, update, and delete student records.

**REQ-06: Fee Information**

The system shall allow students to view their fee details.

**REQ-07: Role-Based Access Control**

The system shall restrict access to system features according to user roles and permissions.

**REQ-08: Confidential Information**

The system shall restrict access to confidential student information to authorized users.

### Sample Non-Functional Requirements

**NFR-01: Security**

The system shall store passwords securely using an appropriate password-hashing mechanism.

**NFR-02: Performance**

The system should respond to normal user requests within an acceptable response time.

**NFR-03: Usability**

The system should provide a simple and user-friendly interface.

**NFR-04: Availability**

The system should be available to authorized users whenever university services are operating.

### Important Access Control Example

Students should be able to view their own academic results, but they should not be allowed to update them.

Authorized teachers should have permission to update student results.

This is an example of Role-Based Access Control (RBAC).

---

# 9. Requirements Writing Best Practices

Good requirements should be:

1. Clear – Easy to understand.
2. Specific – Describe exactly what the system should do.
3. Complete – Include necessary information.
4. Consistent – Should not conflict with other requirements.
5. Feasible – Technically and practically achievable.
6. Testable – Possible to verify through testing.

### Poor vs Good Requirement

Poor:

"The system should be fast."

Good:

"The system should display the search results within two seconds under the agreed normal operating conditions."

Poor:

"The admin can manage everything."

Good:

"The system shall allow authorized administrators to add, update, and delete student records."

---

# 10. Day 01 Key Takeaways

After completing Day 01, I understand:

- The meaning and purpose of Requirements Engineering.
- What software requirements are.
- The importance of requirements in software development.
- The major phases of SDLC.
- The five main activities of Requirements Engineering.
- The difference between elicitation questions and software requirements.
- How to identify project stakeholders.
- How to convert client needs into requirement statements.
- Why requirements are important in freelancing and client communication.
- How permissions and roles affect software requirements.

---

# 11. Day 01 Practical Assignment

## Scenario

A university wants to develop an Online Student Management System.

Complete the following tasks:

### Task 01 – Problem Understanding

Write a short problem statement explaining why the university needs this system.

### Task 02 – Stakeholder Identification

Identify at least five stakeholders and explain their responsibilities.

### Task 03 – Requirements Elicitation

Write at least ten questions that you would ask the university before starting development.

### Task 04 – Functional Requirements

Write at least eight functional requirements.

### Task 05 – Non-Functional Requirements

Write at least four non-functional requirements.

### Task 06 – Requirement Analysis

Consider this request:

"Students should be able to update their own academic results."

Explain whether this permission should be given to students. Identify the appropriate stakeholder and explain why.

### Task 07 – Requirement Validation

Write three questions you would ask the client to validate the requirements before development.

---

## Conclusion

Requirements Engineering is one of the most important foundations of software development.

A successful software project does not start with writing code. It starts with understanding the problem, identifying stakeholders, gathering requirements, analyzing needs, and documenting the expected system behavior.

**Remember: First understand the problem, then define the requirements, and finally build the solution.**
