# Day 06 – Requirements Analysis

## Overview

Requirements Analysis is an important phase of Requirements Engineering. It involves examining, organizing, classifying, prioritizing, and evaluating the requirements collected from stakeholders.

The main purpose is to make sure that requirements are clear, complete, realistic, consistent, and achievable before software development begins.

## 1. Introduction to Requirements Analysis

### What is Requirements Analysis?

Requirements Analysis is the process of studying gathered requirements to understand what the system needs to do and whether those requirements are technically and practically achievable.

During this phase, a Requirements Engineer checks:

- Whether requirements are clear and understandable.
- Whether any requirements are missing.
- Whether requirements conflict with each other.
- Whether requirements are technically possible.
- Whether the project can be completed within the available budget and time.
- Which requirements are most important.

### Requirements Elicitation vs Requirements Analysis

| Requirements Elicitation | Requirements Analysis |
|---|---|
| Collects requirements from stakeholders. | Examines collected requirements. |
| Uses interviews, questionnaires, and observation. | Uses classification, prioritization, and feasibility analysis. |
| Focuses on understanding stakeholder needs. | Focuses on evaluating and refining those needs. |

**Example: Clothing E-commerce Website**

During elicitation, the client says:

"I want an online clothing store."

During analysis, the developer identifies:

- Customers should view products.
- Customers should add products to a cart.
- Customers should place orders.
- Admin should manage products.
- The website should work on mobile devices.

### Main Activities of Requirements Analysis

1. Requirement Classification
2. Requirement Prioritization
3. Feasibility Analysis
4. Conflict Resolution
5. Dependency Analysis
6. Requirement Refinement
7. Requirement Evaluation

---

## 2. Requirement Classification

Requirement Classification means organizing requirements into different categories according to their purpose and behavior.

### Types of Requirements

#### 2.1 Business Requirements

Business Requirements explain why an organization needs a software system.

They describe the main business goals and objectives.

**Examples:**

- Reduce manual paperwork.
- Increase online sales.
- Improve customer satisfaction.
- Reduce operational costs.

#### 2.2 User Requirements

User Requirements describe what users need from the system.

They are generally written from the user's perspective.

**Examples:**

- Students can view their examination results.
- Customers can place online orders.
- Teachers can manage attendance.

#### 2.3 Functional Requirements

Functional Requirements describe what the software system must do.

They define specific system features and operations.

**Examples:**

- Users can register and log in.
- Admin can add, update, and delete products.
- Students can view their results.
- Customers can add products to their cart.

#### 2.4 Non-Functional Requirements

Non-Functional Requirements describe how well the system should perform.

They define quality attributes and system constraints.

**Examples:**

- The website should load within 3 seconds under specified conditions.
- The system should support 5,000 registered students.
- User passwords must be securely stored.
- The website should work on mobile devices.

Common Non-Functional Requirement categories:

- Performance
- Security
- Scalability
- Reliability
- Usability
- Availability
- Maintainability

#### 2.5 System Requirements

System Requirements describe detailed technical specifications, rules, and constraints that the system must follow.

**Examples:**

- Every student must have a unique registration ID.
- Only authorized teachers can update attendance.
- Students can view only their own results.
- The system must use a centralized database.

**Important:** System Requirements can overlap with Functional and Non-Functional Requirements. These categories describe different perspectives, not always mutually exclusive groups.

### Comparison Table

| Requirement Type | Main Question |
|---|---|
| Business | Why does the organization need the system? |
| User | What does the user need? |
| Functional | What should the system do? |
| Non-Functional | How well should the system work? |
| System | What detailed rules and specifications must the system follow? |

---

## 3. Requirement Prioritization

### What is Requirement Prioritization?

Requirement Prioritization is the process of ranking requirements according to their importance and business value.

It helps development teams decide which features should be implemented first.

### Why is Prioritization Important?

- Helps control project scope.
- Makes better use of limited resources.
- Helps manage budget and deadlines.
- Identifies essential features.
- Prevents unnecessary features from delaying development.
- Helps manage client expectations.

### MoSCoW Prioritization Technique

MoSCoW is a popular technique used to prioritize software requirements.

It has four categories:

#### 1. Must Have

These are essential requirements. The project cannot deliver its main purpose without them.

**Examples:**

- User login.
- Product listing.
- Add to cart.
- Order placement.
- Student result viewing.

#### 2. Should Have

These requirements are important but are not absolutely necessary for the first release.

**Examples:**

- Order history.
- Product reviews.
- Discount coupons.

#### 3. Could Have

These are optional features that can improve the user experience.

**Examples:**

- Dark mode.
- AI product recommendations.
- Advanced animations.
- Wishlist.

#### 4. Won't Have (For Now)

These features are excluded from the current release but may be considered in the future.

**Examples:**

- Mobile applications when only a website is planned.
- Multi-vendor marketplace functionality.
- Advanced AI analytics.

### Factors Affecting Prioritization

- Business value
- User importance
- Budget
- Development time
- Technical dependencies
- Security and legal requirements

**Important:** Security and essential data protection should never be treated as optional simply to reduce development cost.

### Practical Example: Student Management System

| Requirement | Priority |
|---|---|
| Student Login | Must Have |
| Result Viewing | Must Have |
| Attendance Management | Must Have |
| Fee Management | Must Have |
| Admin Dashboard | Must Have |
| Dark Mode | Could Have |
| AI Chatbot | Could Have |
| Advanced Analytics | Could Have |

Priorities depend on the project's actual goals. A reporting feature, for example, may become Must Have if it is essential to university operations.

---

## 4. Feasibility Analysis

### What is Feasibility Analysis?

Feasibility Analysis determines whether a proposed software project is practically possible with the available resources, technology, budget, and time.

It helps organizations decide whether they should proceed with a project.

### Five Types of Feasibility

#### 4.1 Technical Feasibility

Technical Feasibility checks whether the required technology, tools, infrastructure, and technical skills are available to build the system.

**Questions:**

- Can we build this system with the available technology?
- Does the development team have the required skills?
- Can the system handle the expected number of users?
- Is the required infrastructure available?

**Example:**

A university wants a Student Management System for 5,000 students using the MERN Stack.

The team must evaluate:

- MongoDB database performance.
- Node.js server capacity.
- API performance.
- Security.
- Concurrent users.
- Scalability.

MERN can support such a system, but proper architecture, hosting, optimization, and load testing are necessary.

#### 4.2 Economic Feasibility

Economic Feasibility checks whether the project is financially affordable.

It compares expected costs with available budget and potential benefits.

**Questions:**

- Is the budget sufficient?
- What will development cost?
- What are the hosting and maintenance costs?
- Is the project financially beneficial?

**Example:**

A client has a $500 budget but wants a large Student Management System with many features.

The developer must estimate whether the budget is sufficient for development, hosting, testing, and maintenance.

#### 4.3 Operational Feasibility

Operational Feasibility checks whether the organization and its users can successfully use the new system in their daily activities.

**Questions:**

- Can employees use the system?
- Is staff training required?
- Will the system improve existing workflows?
- Will users accept the new system?

**Example:**

University staff have very little experience with computer systems.

The software should have a simple interface, and staff may require training.

#### 4.4 Schedule Feasibility

Schedule Feasibility checks whether the project can be completed within the available deadline.

**Questions:**

- Is the deadline realistic?
- How many developers are available?
- How much development and testing time is required?
- Are there external dependencies?

**Example:**

A client wants a complete Student Management System with login, results, attendance, fee management, and reports in only seven days.

This deadline may be unrealistic because the project requires development, integration, testing, and deployment.

#### 4.5 Legal Feasibility

Legal Feasibility checks whether the proposed system follows applicable laws, regulations, contracts, and licensing requirements.

**Questions:**

- Is user data handled according to applicable privacy requirements?
- Are third-party software licenses valid?
- Are payment integrations legally compliant?
- Are data access and storage practices appropriate?

**Example:**

A Student Management System stores students' personal information and academic records.

The university must ensure that this information is handled securely and according to applicable data-protection requirements.

### Feasibility Summary

| Type | Main Question |
|---|---|
| Technical | Can we build it? |
| Economic | Can we afford it? |
| Operational | Can people use it? |
| Schedule | Can we finish it on time? |
| Legal | Is it legally acceptable? |

---

## 5. Requirement Conflicts and Resolution

### What is a Requirement Conflict?

A Requirement Conflict occurs when two or more stakeholders have different or contradictory requirements that cannot easily be satisfied together.

### Example: Clothing E-commerce Website

Different stakeholders have different expectations:

| Stakeholder | Requirement |
|---|---|
| Owner | Wants online payment. |
| Manager | Wants Cash on Delivery (COD). |
| Developer | Can initially implement only one payment method because of limited budget and time. |

These requirements create a conflict involving priorities and limited resources.

### Common Types of Requirement Conflicts

#### 5.1 Business Conflict

Occurs when stakeholders have different business goals.

**Example:**

- Owner wants to reduce development costs.
- Manager wants more advanced features.

#### 5.2 Functional Conflict

Occurs when two system requirements contradict each other.

**Example:**

- Students should be able to edit their examination results.
- University policy allows only authorized teachers to edit results.

#### 5.3 Priority Conflict

Occurs when stakeholders consider different features more important.

**Example:**

- Principal wants result management first.
- Accountant wants fee management first.

#### 5.4 Resource Conflict

Occurs when requirements exceed available resources.

**Example:**

- Client wants 20 features.
- Available budget is only $500.

### Steps to Resolve Requirement Conflicts

1. Identify the conflicting requirements.
2. Understand the needs of each stakeholder.
3. Discuss possible solutions.
4. Evaluate the impact on budget, time, security, and business goals.
5. Negotiate and agree on a practical solution.
6. Document the final decision.

### Example Solution

For the online payment conflict:

- Discuss the importance of both payment methods.
- Evaluate integration costs and development time.
- Consider implementing COD in the first release and online payment in the second release.
- If resources allow, implement both methods.
- Get stakeholder approval before finalizing the decision.

**Important:** A Requirements Engineer should not blindly support one stakeholder. The goal is to find a practical solution that satisfies the important needs of all stakeholders.

---

## 6. Requirement Dependencies

### What is Requirement Dependency?

A Requirement Dependency occurs when one requirement depends on another requirement for its implementation or successful operation.

In simple words, one feature needs another feature to work properly.

### Example: Student Management System

Requirements:

- Student Login
- Student Result Viewing
- Teacher Login
- Teacher Result Upload
- Result Publication

The dependency flow can be described as:

1. Teacher logs into the system.
2. Teacher uploads student results.
3. Authorized person publishes the results.
4. Student logs into the system.
5. Student views the published result.

### Types of Requirement Dependencies

#### 6.1 Functional Dependency

One feature depends on another feature.

**Example:**

Order Placement depends on product selection, cart, and checkout functionality.

#### 6.2 Technical Dependency

A feature depends on a technical component, service, or infrastructure.

**Example:**

Online Payment depends on payment gateway integration and a working internet connection.

#### 6.3 Business Dependency

A requirement depends on a business decision or organizational condition.

**Example:**

A university may require online fee payment only after approving a payment service provider.

### Why Are Dependencies Important?

- Help determine development order.
- Prevent incomplete implementation.
- Help identify project risks.
- Improve project planning.
- Help identify critical requirements.

---

## 7. Requirement Refinement

### What is Requirement Refinement?

Requirement Refinement is the process of improving gathered requirements by making them clearer, more specific, detailed, and measurable.

Clients often describe their needs using general statements. Requirements Engineers refine those statements so developers and testers can understand them correctly.

### Why is Requirement Refinement Important?

- Removes ambiguity.
- Provides clear development instructions.
- Reduces misunderstandings.
- Makes testing easier.
- Helps prevent future conflicts.
- Improves communication between clients and developers.

### Steps of Requirement Refinement

1. Identify ambiguous or unclear requirements.
2. Ask the client questions.
3. Add missing details.
4. Define measurable criteria where possible.
5. Review and confirm the refined requirement with the client.

### Examples

#### Example 1: Website Performance

Original Requirement:

"The website should be fast."

Refined Requirement:

"The website's main pages should load within 3 seconds under specified normal network conditions."

#### Example 2: Product Management

Original Requirement:

"Admin should manage products."

Refined Requirement:

"Authorized administrators can create, view, update, and delete products through the admin dashboard."

#### Example 3: Website Security

Original Requirement:

"The website should be secure."

Refined Requirement:

"User passwords must be securely hashed, protected routes must require authentication, and role-based authorization must restrict administrative operations."

#### Example 4: Easy Ordering

Original Requirement:

"Customers should easily place orders."

Refined Requirement:

"Customers can select products, add them to the cart, enter delivery details, choose a payment method, and confirm their orders through a clear checkout process."

### Ambiguous Words

Avoid using unclear words without defining them.

Examples:

- Fast
- Easy
- User-friendly
- Secure
- Modern
- Reliable
- Affordable

These words should be explained using specific and testable criteria.

---

## 8. Requirement Analysis Techniques

Requirements Engineers use different techniques to understand, evaluate, and improve requirements.

### 8.1 Gap Analysis

Gap Analysis identifies the differences between an existing system and a desired system.

It helps determine what improvements are needed.

**Example: University Student Management System**

Existing System:

- Student records are managed using Excel files.
- Data is updated manually.
- Students cannot directly access their results online.
- No centralized online database is available.

Desired System:

- Student records are managed through an online website.
- Data is stored in a centralized database.
- Students can log in and view their results.
- Authorized teachers can update academic records.

**Gap Analysis Table**

| Existing System | Desired System |
|---|---|
| Excel-based records | Online management system |
| Manual data updates | Dashboard-based updates |
| No direct student access | Student login and result viewing |
| Separate files | Centralized database |

### 8.2 SWOT Analysis

SWOT Analysis helps evaluate the internal and external factors affecting a project.

SWOT stands for:

- Strengths
- Weaknesses
- Opportunities
- Threats

**Example: E-commerce Website**

| Category | Example |
|---|---|
| Strengths | Existing customer base and product inventory |
| Weaknesses | Limited technical experience |
| Opportunities | Reaching more online customers |
| Threats | Competition and security risks |

### 8.3 Impact Analysis

Impact Analysis evaluates how a new requirement or change affects other requirements, project components, cost, and schedule.

**Example:**

The client wants to add online payment after development has started.

Possible impacts:

- Payment gateway integration is required.
- Backend APIs need changes.
- Checkout functionality needs modification.
- Security testing is required.
- Development time and cost may increase.

### 8.4 Prototyping

Prototyping means creating an initial visual or functional model of a software system to collect feedback before full development.

**Example:**

Before developing a university dashboard, the developer creates a simple design showing:

- Login page.
- Student dashboard.
- Result page.
- Attendance page.
- Admin dashboard.

The client reviews the prototype and suggests changes.

**Benefits:**

- Helps clients understand the proposed system.
- Identifies missing requirements.
- Improves communication.
- Reduces misunderstandings.
- Provides early feedback.

Tools:

- Figma
- Draw.io
- Balsamiq

---

## 9. Practical Case Study: University Student Management System

### Project Overview

A university wants to develop a Student Management System using the MERN Stack.

The university currently manages many activities manually and wants to move its operations online.

### Project Requirements

- 5,000 students.
- Student login.
- Online result viewing.
- Teacher attendance management.
- Fee management.
- Admin dashboard.
- Reports generation.

### Requirement Prioritization

| Requirement | Priority |
|---|---|
| Student Login | Must Have |
| Result Viewing | Must Have |
| Attendance Management | Must Have |
| Fee Management | Must Have |
| Support for 5,000 Students | Must Have |
| Admin Dashboard | Must Have |
| Reports Generation | Depends on business needs |

### Feasibility Analysis

**Economic Feasibility:**

The project may require a significant budget because of multiple features, development, hosting, and maintenance.

**Schedule Feasibility:**

The project may require considerable development and testing time because of its complexity.

**Technical Feasibility:**

The MERN Stack can support the project, but the team must evaluate database performance, server capacity, security, scalability, and concurrent users.

**Operational Feasibility:**

University staff may need training because they have limited experience with computer systems.

**Legal Feasibility:**

Student personal information and academic records must be handled according to applicable privacy and data-protection requirements.

### Important Technical Considerations

Having 5,000 registered students does not necessarily mean 5,000 students will use the system simultaneously.

The development team should consider:

- Expected concurrent users.
- Database optimization.
- Server resources.
- API performance.
- Authentication and authorization.
- Backup and recovery.
- Load testing.

### Suggested MERN Stack Technologies

| Technology | Purpose |
|---|---|
| MongoDB | Database |
| Express.js | Backend framework |
| React.js | Frontend development |
| Node.js | Backend runtime |
| JWT | Authentication |
| bcrypt | Password hashing |
| Postman | API testing |

---

## 10. Day 06 Key Learnings

During this day, I learned:

1. Requirements Analysis is used to examine and evaluate collected requirements.
2. Requirements can be classified into Business, User, Functional, Non-Functional, and System Requirements.
3. MoSCoW helps prioritize requirements.
4. Feasibility Analysis evaluates whether a project is practically possible.
5. Requirement conflicts occur when stakeholders have different or contradictory expectations.
6. Requirement dependencies help determine the correct implementation order.
7. Requirement Refinement makes requirements clear, specific, and measurable.
8. Gap Analysis compares an existing system with a desired system.
9. SWOT Analysis evaluates project strengths, weaknesses, opportunities, and threats.
10. Impact Analysis evaluates the effects of requirement changes.
11. Prototyping helps collect early feedback from clients.

## Conclusion

Requirements Analysis helps transform gathered information into clear, organized, prioritized, and realistic software requirements.

It reduces misunderstandings between clients and developers and provides a strong foundation for software design and development.

A good Requirements Engineer does not simply collect what the client says. They analyze the client's actual needs, evaluate limitations, identify conflicts, and propose practical solutions before development begins.
