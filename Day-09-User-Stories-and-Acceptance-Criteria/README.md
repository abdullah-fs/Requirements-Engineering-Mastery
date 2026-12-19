# Day 09 - User Stories and Acceptance Criteria

## Overview

This day focuses on writing user stories, defining acceptance criteria, understanding INVEST principles, and organizing software requirements into a Product Backlog.

These techniques help developers understand what users need and what conditions must be satisfied before a feature can be accepted.

## 1. Introduction to User Stories

### What is a User Story?

A User Story is a short description of a software feature written from the user's perspective.

It explains:
- Who is the user?
- What does the user want?
- Why does the user want it?

### Standard User Story Format

**As a** [type of user],

**I want** [some functionality],

**So that** [some benefit or goal].

### Example: Online Shopping System

As a customer, I want to search for products so that I can quickly find the products I need.

Explanation:
- As a customer: User role.
- I want to search for products: Required functionality.
- So that I can quickly find the products I need: User benefit.

### More Examples

**Customer Registration**

As a customer, I want to create an account so that I can access shopping features.

**Order Tracking**

As a customer, I want to track my order so that I can check its delivery status.

**Student Results**

As a student, I want to view my semester results online so that I can check my academic performance.

### Why Are User Stories Important?

1. They help understand user needs.
2. They improve communication between clients and developers.
3. They provide clear development goals.
4. They help organize software features.
5. They support software testing.

### User Story vs Use Case

| User Story | Use Case |
|---|---|
| Describes user needs and benefits. | Describes interactions between users and the system. |
| Short and simple. | More detailed. |
| Written from the user's perspective. | Describes system behavior and interaction steps. |

Example User Story:

As a customer, I want to download my order invoice so that I can keep a purchase record.

Example Use Case:
1. Customer logs in.
2. Opens order history.
3. Selects an order.
4. Clicks Download Invoice.
5. System generates and downloads the invoice.

## 2. INVEST Criteria

INVEST is a set of six principles used to evaluate and write good-quality User Stories.

### I - Independent

A User Story should ideally be independent of other stories.

This makes it easier to develop, test, and prioritize separately.

Example:
- Customer can view products.
- Customer can search products.

These features can generally be developed independently.

### N - Negotiable

A User Story should not be a fixed technical contract.

Its details can be discussed and modified between the client and development team.

Example:

User Story:

As a customer, I want to receive order notifications so that I can stay updated.

Possible implementation options:
- Email notifications.
- SMS notifications.
- In-app notifications.

The client and developer can discuss which option is suitable.

### V - Valuable

A User Story should provide value to the user or business.

Example:

As a customer, I want to reset my password so that I can regain access to my account.

This feature provides value because customers can recover access to their accounts.

### E - Estimable

A User Story should contain enough information for developers to estimate its development effort.

Example:

Not Estimable:

As a customer, I want a complete online shopping experience.

Estimable:

As a customer, I want to upload a profile picture.

The second story is more specific and easier to estimate.

### S - Small

A User Story should be small and focused enough to be completed within a manageable development cycle, usually one sprint.

Example:

Large Story:

As a customer, I want to manage my shopping account.

Smaller Stories:
1. Customer can update profile information.
2. Customer can change password.
3. Customer can upload a profile picture.

### T - Testable

A User Story should have clear conditions that can be tested.

Example:

Not Testable:

The website should be beautiful.

Testable:

The system should display an error message when a user enters an incorrect password.

### INVEST Summary

| Principle | Meaning |
|---|---|
| Independent | Stories should ideally be independent. |
| Negotiable | Details can be discussed and modified. |
| Valuable | Provides value to users or business. |
| Estimable | Development effort can be estimated. |
| Small | Focused and manageable story. |
| Testable | Can be verified through testing. |

## 3. Acceptance Criteria

### What are Acceptance Criteria?

Acceptance Criteria are specific conditions that a software feature must satisfy to be considered complete and acceptable.

In simple words:

- User Story explains what the user wants.
- Acceptance Criteria explain when the feature will be considered successful.

### Example: Customer Login

User Story:

As a customer, I want to log in using my email and password so that I can access my account.

Acceptance Criteria:

1. The customer must be able to log in using a registered email and correct password.
2. The system must display an error message for incorrect credentials.
3. The system must display validation messages when required fields are empty.
4. After successful login, the customer must be redirected to the dashboard.

### Example: Student Results

User Story:

As a student, I want to view my semester results online so that I can check my academic performance.

Acceptance Criteria:

1. Students must log in before viewing results.
2. Students must be able to select a semester.
3. The system must display the selected semester's result.
4. Students must not be able to view another student's private result.

### Why Are Acceptance Criteria Important?

1. They clarify feature requirements.
2. They help developers understand expected behavior.
3. They help testers create test cases.
4. They reduce misunderstandings between clients and developers.
5. They provide a clear definition of feature acceptance.

## 4. Given-When-Then Format

Given-When-Then is a structured format used to write Acceptance Criteria and describe expected system behavior.

It is commonly used in Behavior-Driven Development (BDD).

It has three parts:

### Given - Initial Condition

Describes the starting situation or context.

### When - Action

Describes the action performed by the user or system.

### Then - Expected Result

Describes the expected outcome after the action.

### Example: Customer Login

**Given:** The customer has a registered account.

**When:** The customer enters a correct email and password.

**Then:** The system logs in the customer and redirects them to the dashboard.

### Example: Incorrect Password

**Given:** The customer is on the login page.

**When:** The customer enters an incorrect password.

**Then:** The system rejects the login and displays an error message.

### Example: Add to Cart

**Given:** The customer is viewing a product.

**When:** The customer clicks the Add to Cart button.

**Then:** The product is added to the shopping cart.

### Benefits of Given-When-Then

1. Makes Acceptance Criteria structured and clear.
2. Helps developers understand expected behavior.
3. Helps testers create test scenarios.
4. Improves communication between stakeholders.

## 5. Epics and Product Backlog

### What is an Epic?

An Epic is a large feature or requirement that can be divided into multiple smaller User Stories.

Example:

Epic: Customer Account Management

Related User Stories:
1. Customer can register an account.
2. Customer can log in.
3. Customer can update profile information.
4. Customer can change password.
5. Customer can reset password.

### What is a Product Backlog?

A Product Backlog is an organized and prioritized list of work required for a software product.

It may contain:
- Epics.
- User Stories.
- Bug fixes.
- Improvements.
- Technical tasks.

The Product Owner is responsible for managing and prioritizing the Product Backlog.

### Product Backlog Example

| ID | User Story | Priority |
|---|---|---|
| US-01 | Customer Registration | High |
| US-02 | Customer Login | High |
| US-03 | Product Search | Medium |
| US-04 | Dark Mode | Low |
| US-05 | Order Tracking | High |

### Epic vs User Story vs Product Backlog

| Term | Meaning |
|---|---|
| Epic | A large feature divided into smaller stories. |
| User Story | A small user-focused requirement. |
| Product Backlog | An organized list of product work. |

## 6. Prioritizing User Stories

### What is Prioritization?

Prioritization means deciding which requirements should be developed first based on business value, user needs, risks, and available resources.

Not all features can be developed at the same time.

### MoSCoW Prioritization Technique

MoSCoW is a technique used to classify requirements into four priority levels.

**1. Must Have**

Essential features required for the product to work.

Example:
- Customer Login.
- Product Listing.
- Online Payment for a shopping system that requires online checkout.

**2. Should Have**

Important features that provide significant value but are not immediately essential.

Example:
- Order Tracking.
- Email Notifications.

**3. Could Have**

Optional features that improve the user experience.

Example:
- Dark Mode.
- Product Animations.

**4. Won't Have (For Now)**

Features that are intentionally excluded from the current development scope but may be considered in the future.

Example:
- AI-based Product Recommendations.

### MoSCoW Summary

| Priority | Meaning | Example |
|---|---|---|
| Must Have | Essential | Customer Login |
| Should Have | Important | Order Tracking |
| Could Have | Optional | Dark Mode |
| Won't Have | Not included for now | AI Recommendations |

### Business Value Based Prioritization

Requirements can also be prioritized based on:

1. Business importance.
2. User needs.
3. Security requirements.
4. Number of users who benefit.
5. Development cost and available resources.

**Important:** Priority depends on project goals and client requirements. A feature that is optional in one project may be essential in another.

## 7. Practical Case Study - Online Shopping System

### Project Overview

We are developing an Online Shopping System where customers can browse products, purchase items, make payments, and track orders.

### Epic 1: Customer Account Management

User Stories:

**US-01: Customer Registration**

As a customer, I want to create an account so that I can access shopping features.

Acceptance Criteria:
- Customer can register using name, email, and password.
- Email must be unique.
- Required fields must be validated.
- Successful registration must create a customer account.

**US-02: Customer Login**

As a customer, I want to log in so that I can access my account.

Acceptance Criteria:
- Customer can log in using valid credentials.
- Incorrect credentials must show an error.
- Successful login must redirect the customer to the dashboard.

### Epic 2: Product Management

**US-03: Product Search**

As a customer, I want to search for products so that I can find items quickly.

Acceptance Criteria:
- Customer can enter a product name.
- The system must display matching products.
- The system must show a suitable message when no products are found.

**US-04: Add to Cart**

As a customer, I want to add products to my cart so that I can purchase them later.

Acceptance Criteria:
- Customer can add an available product to the cart.
- Cart quantity must be updated.
- Cart total must reflect the selected products.

### Epic 3: Order Management

**US-05: Place Order**

As a customer, I want to place an order so that I can purchase selected products.

Acceptance Criteria:
- Customer must have products in the cart.
- Customer must provide delivery information.
- System must calculate the order total.
- System must create an order after successful checkout.

**US-06: Order Tracking**

As a customer, I want to track my order so that I can check its delivery status.

Acceptance Criteria:
- Customer can view their orders.
- System must display the current order status.
- Customer must only access their own order information.

## 8. Learning Outcomes

After completing Day 09, I can:

- Explain User Stories and their purpose.
- Write User Stories using the standard format.
- Apply the INVEST criteria.
- Define Acceptance Criteria.
- Write Given-When-Then scenarios.
- Understand Epics and Product Backlogs.
- Prioritize requirements using MoSCoW.
- Convert client requirements into development-ready tasks.

## 9. Tools for Practical Work

- Jira: Product Backlog and User Story management.
- Draw.io: Visual requirement modeling.
- Notion: Requirement documentation.

## Conclusion

User Stories help developers understand software requirements from the user's perspective.

Acceptance Criteria define the conditions that must be satisfied for a feature to be accepted.

INVEST helps improve User Story quality, while Epics and Product Backlogs help organize larger software projects.

Prioritization techniques such as MoSCoW help teams decide what to develop first.

These skills are useful in real-world software development, Agile projects, and freelance client communication.
