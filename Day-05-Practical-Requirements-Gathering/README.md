# Day 05 – Practical Requirements Gathering

## 1. Introduction

Practical Requirements Gathering is the process of collecting detailed information from clients and stakeholders to understand what they need from a software system.

It involves asking questions, understanding business problems, identifying features, discussing technical requirements, defining project scope, and confirming requirements before development begins.

The main goal is to understand the client's actual needs and convert them into clear and organized software requirements.

### Why is Requirements Gathering Important?

- Helps developers understand client expectations.
- Reduces misunderstandings.
- Identifies missing requirements.
- Defines project scope.
- Helps estimate budget and timeline.
- Prevents unnecessary development work.
- Improves communication between clients and developers.

---

## 2. Understanding Client Problems

Before discussing features or technologies, a Requirements Engineer must understand the client's actual business problem.

Clients often describe the solution they want instead of explaining the problem they are facing.

### Example

A client says:

"I want a website for my clothing business."

This statement does not explain the complete requirements.

A Requirements Engineer should investigate:

- Why does the client need a website?
- What problems does the business currently face?
- How does the business operate?
- Who will use the website?
- What improvements does the client expect?

### Problem vs Solution

| Business Problem | Possible Software Solution |
|---|---|
| Customers cannot view products online. | Product catalog website |
| Orders are managed manually. | Order management system |
| Student records are difficult to manage. | Student Management System |
| Customer information is difficult to track. | CRM system |
| Products and stock are difficult to manage. | Inventory Management System |

**Important:** Always understand the problem before suggesting a technical solution.

---

## 3. Asking the Right Questions

Asking appropriate questions is one of the most important skills in Requirements Engineering.

Questions help developers understand business processes, user needs, features, technical requirements, and project limitations.

### 3.1 Project-Related Questions

These questions help understand the project.

- What is the main purpose of this project?
- What problem are you trying to solve?
- Who will use this software?
- How many pages or modules do you need?
- Do you have any reference websites?
- Do you already have an existing website?

### 3.2 Feature-Related Questions

These questions identify the required functionality.

- What features would you like to include?
- Do you need user registration and login?
- Do you need an admin dashboard?
- Do you need search and filtering?
- Do you need order tracking?
- Do you need notifications?

### 3.3 Technical Questions

These questions identify technical requirements.

- Do you need a backend and database?
- Do you already have an existing database?
- Do you need third-party API integration?
- Do you have any preferred technology?
- Do you already have a domain name?
- Do you have a hosting account?

### 3.4 Business-Related Questions

These questions help understand business operations.

- How does your current business process work?
- What problems are you currently facing?
- How many customers or orders do you receive daily?
- How many employees will use the system?
- Do you expect business growth in the future?

### 3.5 Budget and Timeline Questions

- What is your estimated budget?
- Do you have a fixed budget?
- When do you need the project completed?
- Do you have a specific launch date?
- Do you need ongoing maintenance?

### 3.6 Payment and Integration Questions

For an e-commerce project:

- Which payment methods do you want to accept?
- Do you need cash on delivery?
- Do you need online payment integration?
- Do you have an existing payment gateway account?
- Do you need a delivery service integration?

---

## 4. Requirement Gathering Process

Requirement Gathering follows a systematic process.

### Step 1: Understand the Problem

Identify the actual problem the client wants to solve.

Example:

A clothing business sells products through a physical shop and WhatsApp. The owner wants to reach more customers through an online platform.

### Step 2: Identify Stakeholders

Identify everyone who interacts with, manages, or is affected by the system.

Example:

- Customers
- Business Owner
- Manager
- Employees
- Developer

### Step 3: Ask Questions

Ask questions to understand the business, users, features, and technical needs.

### Step 4: Gather Requirements

Collect information from client responses and stakeholder discussions.

Example:

- Customers can browse products.
- Customers can place orders.
- Managers can manage inventory.
- Owners can view business reports.

### Step 5: Analyze Requirements

Organize and classify the collected requirements.

Examples:

- Functional Requirements
- Non-Functional Requirements
- Business Requirements
- Technical Requirements

### Step 6: Document Requirements

Prepare a requirements document containing:

- Project Overview
- Problem Statement
- Stakeholder Analysis
- Functional Requirements
- Non-Functional Requirements
- Project Scope
- Technical Requirements
- Budget and Timeline

### Step 7: Confirm Requirements

Present the collected requirements to the client and obtain approval before starting development.

---

## 5. Understanding Project Scope

Project Scope defines what is included and excluded from a software project.

It establishes clear boundaries between the client and development team.

### 5.1 In-Scope

Features and services included in the current project.

Example: Clothing E-commerce Website

- Customer registration and login
- Product listing
- Product details
- Shopping cart
- Order placement
- Admin dashboard
- Order management

### 5.2 Out-of-Scope

Features that are not included in the current project agreement.

Examples:

- Android mobile application
- iOS mobile application
- AI-based recommendations
- Multi-vendor marketplace
- Advanced analytics system

These features may be considered for future development.

### 5.3 Scope Creep

Scope Creep occurs when additional requirements are continuously added without properly managing their impact on project scope, budget, or timeline.

Example:

Initially, the client requests a simple e-commerce website.

During development, the client requests:

- Mobile application
- AI recommendations
- Live customer support
- Multiple vendor accounts

These changes may increase development time and cost.

### 5.4 Managing Scope Changes

1. Understand the new request.
2. Check whether it is included in the existing scope.
3. Analyze its impact on cost and timeline.
4. Discuss the changes with the client.
5. Obtain approval.
6. Update the project documentation.

---

## 6. Identifying Functional and Non-Functional Requirements

### 6.1 Functional Requirements (FR)

Functional Requirements describe what a software system must do.

Examples:

1. Customers can register accounts.
2. Customers can log in.
3. Customers can browse products.
4. Customers can search for products.
5. Customers can add products to their shopping cart.
6. Customers can place orders.
7. Admins can add new products.
8. Admins can update product information.
9. Admins can manage customer orders.

### 6.2 Non-Functional Requirements (NFR)

Non-Functional Requirements describe how well the system should perform.

| Category | Example |
|---|---|
| Performance | Main pages should load within 3 seconds under defined test conditions. |
| Security | Passwords must be stored using secure password hashing. |
| Usability | The website should be easy to navigate. |
| Availability | The website should remain available according to the agreed service target. |
| Scalability | The system should support increasing numbers of users. |
| Reliability | Orders should be processed and stored correctly. |
| Compatibility | The website should work on supported browsers and devices. |

### 6.3 Functional vs Non-Functional Requirements

| Functional Requirement | Non-Functional Requirement |
|---|---|
| Customer can log in. | Login must be secure. |
| Customer can place orders. | Order processing must be reliable. |
| Admin can manage products. | Admin dashboard should load quickly. |
| Customer can search products. | Search results should appear within the agreed response time. |

### 6.4 Writing Measurable Requirements

Avoid vague requirements.

Weak: The website should be fast.

Better: Main website pages should load within 3 seconds under specified network and performance test conditions.

Weak: The system should be secure.

Better: User passwords must be stored using an approved password-hashing algorithm.

Measurable requirements make testing and validation easier.

---

## 7. Gathering Technical Requirements

Technical Requirements describe the technical environment and infrastructure needed to develop and operate the software.

### 7.1 Frontend Requirements

The frontend is the part of the application users interact with.

Examples:

- React.js
- Next.js
- HTML
- CSS
- JavaScript
- Tailwind CSS

### 7.2 Backend Requirements

The backend handles business logic, authentication, APIs, and server-side operations.

Examples:

- Node.js
- Express.js
- REST APIs
- Authentication
- Authorization

### 7.3 Database Requirements

The database stores and manages application data.

Examples:

- MongoDB
- MySQL
- PostgreSQL

For a clothing e-commerce website, the database may contain:

- Customer information
- Product information
- Categories
- Orders
- Payment records
- Inventory information

### 7.4 Third-Party Integrations

Third-party integrations connect an application with external services.

Examples:

- Payment gateways
- Email services
- SMS services
- Google Maps
- Shipping and delivery APIs

### 7.5 Hosting and Deployment

Hosting makes the application accessible through the internet.

Examples:

- Vercel
- Render
- AWS
- DigitalOcean

Other requirements may include:

- Domain name
- SSL certificate
- Hosting account
- Environment variables
- Backup services

### 7.6 Existing Technical Infrastructure

Before development, ask whether the client already has:

- A domain name
- A hosting account
- An existing database
- An existing website
- A payment gateway account
- Existing APIs or software integrations

**Important:** Clients do not always know which technologies they need. Developers should recommend suitable technologies based on project requirements.

---

## 8. Budget and Timeline Discussion

Budget and timeline are important project constraints.

### 8.1 Understanding Budget

Budget represents the amount of money the client is willing to spend.

Questions:

- What is your estimated budget?
- Do you have a fixed budget?
- Does your budget include hosting and domain costs?
- Are third-party service charges included?
- Is there flexibility in your budget?

### 8.2 Understanding Timeline

Timeline defines when the project should be completed.

Questions:

- When do you need the project completed?
- Do you have a fixed launch date?
- Is there an important business deadline?
- Are you comfortable with milestone-based delivery?

### 8.3 Project Estimation

Consider the following factors when estimating project duration:

- Number of pages
- Number of features
- Frontend complexity
- Backend development
- Database design
- Third-party integrations
- Testing
- Bug fixing
- Deployment

Example estimation:

| Development Task | Estimated Duration |
|---|---:|
| Frontend | 5 days |
| Backend and APIs | 5 days |
| Database | 2 days |
| Payment Integration | 3 days |
| Testing | 3 days |
| Deployment | 2 days |
| Total | 20 days |

This is an illustrative estimate. Actual duration depends on complexity, dependencies, and available resources.

### 8.4 Milestone-Based Delivery

Large projects can be divided into smaller milestones.

Example:

1. Milestone 1: UI Design and Frontend
2. Milestone 2: Backend and Database
3. Milestone 3: Payment Integration
4. Milestone 4: Testing and Deployment

Milestones help clients track progress and developers manage work.

---

## 9. Handling Client Expectations

Client expectations must be realistic and aligned with project requirements, budget, and timeline.

### 9.1 Unrealistic Expectations

Example:

A client wants:

- Complete e-commerce website
- Payment integration
- Delivery tracking
- Admin dashboard
- Mobile application

But the client has a very limited budget and wants everything within five days.

The developer should explain the project's complexity and suggest a realistic delivery plan.

### 9.2 Setting Realistic Expectations

- Explain project complexity.
- Provide realistic delivery estimates.
- Discuss budget limitations.
- Define clear deliverables.
- Identify technical limitations.
- Avoid making unrealistic promises.

### 9.3 MoSCoW Prioritization

MoSCoW is a technique used to prioritize software requirements.

| Priority | Meaning | Example |
|---|---|---|
| Must Have | Essential features | Product listing and order placement |
| Should Have | Important features | Order history |
| Could Have | Optional features | Product recommendations |
| Won't Have (for now) | Not included in current release | Mobile application |

This technique helps manage project priorities.

### 9.4 Avoid False Promises

Developers should avoid promising:

- 100% bug-free software.
- Unlimited revisions.
- Unlimited additional features without extra cost.
- Guaranteed business sales.
- Delivery without understanding requirements.

Instead, define deliverables, limitations, and responsibilities clearly.

---

## 10. Requirement Confirmation

Requirement Confirmation means reviewing collected requirements with the client and ensuring that both parties have the same understanding.

### 10.1 Why Confirmation Is Important

- Prevents misunderstandings.
- Identifies missing requirements.
- Confirms project scope.
- Establishes clear expectations.
- Reduces future conflicts.
- Provides a basis for development and testing.

### 10.2 Requirement Summary Example

**Project:** Clothing E-commerce Website

**Project Overview:**

An online shopping platform for a clothing business.

**Stakeholders:**

- Customers
- Manager
- Business Owner
- Developer

**Functional Requirements:**

- Customer registration and login.
- Browse and search products.
- View product details.
- Add products to cart.
- Place orders.
- Make online payments.
- View order history.
- Admin manages products and orders.

**Non-Functional Requirements:**

- Secure authentication.
- Responsive design.
- Fast loading.
- Reliable order processing.
- Support for expected user traffic.

**Project Scope:**

- Home page
- About page
- Products page
- Shopping cart
- Contact page
- Customer functionality
- Admin dashboard
- Backend and database
- Payment integration

**Timeline:** 4 weeks

**Budget:** $1,500

### 10.3 Confirmation Questions

- Does this summary match your expectations?
- Have I missed any important features?
- Would you like to make any changes?
- Can we finalize these requirements?

### 10.4 Client Approval

Approval can be documented through:

- Email confirmation
- Signed SRS document
- Approved project proposal
- Fiverr custom offer acceptance

Written approval helps establish an agreed project baseline.

---

## 11. Practical Client Interview

A client interview is a structured conversation used to understand project requirements.

### 11.1 Interview Structure

| Step | Purpose |
|---|---|
| Introduction | Understand the project purpose |
| Problem Understanding | Identify business problems |
| Stakeholder Identification | Identify system users |
| Feature Gathering | Collect required functionality |
| Technical Discussion | Understand technical needs |
| Scope Definition | Define included and excluded features |
| Budget Discussion | Understand available budget |
| Timeline Discussion | Understand delivery expectations |
| Requirement Confirmation | Review and confirm requirements |

### 11.2 Important Interview Skills

**Active Listening:** Carefully listen to the client and understand their responses.

**Open-Ended Questions:** Ask questions that encourage detailed answers.

**Follow-Up Questions:** Ask additional questions when information is unclear.

**Note Taking:** Record important information during discussions.

**Summarization:** Repeat important requirements in your own words.

**Professional Communication:** Communicate clearly, politely, and respectfully.

---

## 12. Practical Case Study: Clothing E-commerce Website

### Project Overview

A client owns a clothing business and currently sells products through a physical shop and WhatsApp.

The client wants an e-commerce website to reach more customers and make online shopping easier.

### Business Problems

- Limited online presence.
- Customers cannot easily browse products.
- Orders are handled manually.
- Product and inventory management is difficult.
- Business reach is limited to existing customers.

### Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Customers | Browse and purchase products |
| Manager | Manage products, inventory, and orders |
| Business Owner | Monitor business performance |
| Developer | Develop and maintain the application |

### Possible Functional Requirements

1. Customers can register and log in.
2. Customers can browse clothing products.
3. Customers can search and filter products.
4. Customers can view product details.
5. Customers can add products to their cart.
6. Customers can place orders.
7. Customers can select available payment methods.
8. Customers can view order status.
9. Managers can add, update, and delete products.
10. Managers can manage inventory.
11. Managers can manage customer orders.
12. Owners can view business reports.

### Possible Non-Functional Requirements

- Responsive interface.
- Secure authentication.
- Fast page loading.
- Reliable order processing.
- Database backup.
- Support for expected customer traffic.

### Possible Technical Requirements

**Frontend:** React.js and Tailwind CSS

**Backend:** Node.js and Express.js

**Database:** MongoDB

**Authentication:** JWT-based authentication with secure password hashing.

**API:** REST APIs

**Payment:** Suitable payment gateway selected according to the client's region and business needs.

**Hosting:** Suitable frontend and backend hosting services.

### Important Clarifications

Before finalizing requirements, confirm:

- Which clothing categories will be available?
- Will products have different sizes and colors?
- Will customers pay online or use cash on delivery?
- How will delivery charges be calculated?
- Who will update product stock?
- Does the business need discount codes?
- Does the client need delivery company integration?
- What is the expected number of daily orders?

These questions help discover requirements that might otherwise be missed.

---

## 13. Common Requirements Gathering Mistakes

| Mistake | Better Approach |
|---|---|
| Assuming client needs | Ask questions |
| Starting development too early | Confirm requirements first |
| Ignoring stakeholders | Identify all relevant stakeholders |
| Ignoring non-functional requirements | Discuss performance, security, and usability |
| Accepting unlimited changes | Define scope and change process |
| Making unrealistic promises | Provide realistic estimates |
| Not documenting requirements | Maintain written documentation |
| Skipping client approval | Obtain written confirmation |

---

## 14. Requirements Gathering in MERN Stack Development

Requirements Gathering helps MERN developers understand what they need to build before writing code.

### React.js

Identify:

- Required pages
- UI components
- Forms
- Navigation
- User dashboards
- Responsive design requirements

### Node.js and Express.js

Identify:

- Backend functionality
- REST API endpoints
- Authentication
- Authorization
- Business logic
- Validation

### MongoDB

Identify:

- Required collections
- Data relationships
- User information
- Product information
- Order information
- Database security and backup requirements

**Important:** Requirements describe what the system needs to do. MERN technologies describe one possible way to implement those requirements.

---

## 15. Fiverr Client Communication Examples

Professional communication is important when gathering requirements from Fiverr clients.

### Asking About Project Purpose

"Could you please explain the main purpose of this website and what problem you are trying to solve?"

### Asking About Features

"What features would you like to include in the website?"

### Asking About Existing Systems

"Do you currently have an existing website or system, or would you like to build everything from scratch?"

### Asking About Online Payments

"Which payment methods would you like to accept on your website?"

### Asking About Timeline

"When would you like the project to be completed?"

### Asking About Budget

"What is your estimated budget for this project?"

### Confirming Requirements

"Thank you for sharing your requirements. I will review the details and prepare a project proposal with the estimated timeline and cost."

### Requesting Final Approval

"Please review the requirements summary and let me know if anything is missing or needs to be changed. Once you approve it, we can proceed with the development."

---

## 16. Day 05 Key Takeaways

After completing this chapter, you should be able to:

- Understand actual client business problems.
- Ask relevant questions.
- Identify project stakeholders.
- Gather functional and non-functional requirements.
- Understand technical requirements.
- Define project scope.
- Identify scope creep.
- Discuss budget and timeline.
- Manage client expectations.
- Prioritize requirements using MoSCoW.
- Confirm requirements with clients.
- Conduct professional client interviews.
- Communicate with Fiverr clients professionally.

---

## 17. Day 05 Conclusion

Requirements Gathering is one of the most important activities in software development.

A successful developer does not immediately start coding after receiving a project. First, the developer understands the client's business, identifies problems, gathers requirements, defines scope, discusses technical needs, estimates budget and timeline, and confirms everything with the client.

Clear requirements lead to better planning, fewer misunderstandings, and more successful software projects.

**Next Chapter:** Day 06 – Requirements Analysis

**Suggested Commit Message:**

`Complete Day 05 - Practical Requirements Gathering`
