# Day 07 – Use Case Modeling

## 1. Introduction to Use Case Modeling

Use Case Modeling is a Requirements Engineering technique used to describe how users and external systems interact with a software system.

It helps developers and stakeholders understand the functionalities provided by a system.

### Why is Use Case Modeling Important?

- Defines system functionalities.
- Identifies system users and external systems.
- Helps understand user interactions.
- Defines system scope.
- Improves communication between clients and developers.
- Helps developers and testers understand requirements.

---

## 2. Main Components of Use Case Modeling

There are four main components:

### 2.1 Actor

An Actor is a person, role, or external system that interacts with the software.

Examples:

- Student
- Teacher
- Admin
- Customer
- Payment Gateway

**Important:** An Actor is always outside the system boundary.

### 2.2 Use Case

A Use Case represents a specific functionality or action provided by the system.

Examples:

- Login
- Register Account
- View Results
- Update Attendance
- Place Order
- Manage Products

Use Case names should start with action words.

Examples:

- View Products
- Update Profile
- Generate Reports

### 2.3 System Boundary

A System Boundary defines the scope of a software system.

It is represented by a rectangle.

- Actors are placed outside the rectangle.
- Use Cases are placed inside the rectangle.

### 2.4 Relationship

Relationships show how Actors and Use Cases are connected.

The main relationships are:

1. Association
2. Include
3. Extend
4. Generalization (an additional UML relationship)

---

## 3. Use Case Diagram

A Use Case Diagram is a visual representation of the interactions between Actors and a software system.

It shows:

- Actors
- Use Cases
- System Boundary
- Relationships

### UML Symbols

| Symbol | Meaning |
|---|---|
| Stick Figure | Actor |
| Oval | Use Case |
| Rectangle | System Boundary |
| Solid Line | Association |
| Dashed Arrow with `<<include>>` | Include Relationship |
| Dashed Arrow with `<<extend>>` | Extend Relationship |

### Example: Student Management System

Actors:

- Student
- Teacher
- Admin

Use Cases:

- Login
- View Results
- View Attendance
- Update Attendance
- Upload Results
- Manage Students
- Manage Teachers

### Different Roles and Permissions

**Student:**
- Login
- View Own Results
- View Own Attendance

**Teacher:**
- Login
- View Assigned Students
- Update Attendance
- Upload Results

**Admin:**
- Login
- Manage Students
- Manage Teachers
- Manage Records

A single Login Use Case can be shared by Student, Teacher, and Admin.

The system can identify the user's role after authentication and provide appropriate permissions.

---

## 4. Use Case Relationships

### 4.1 Association

Association represents a direct connection between an Actor and a Use Case.

Example:

- Student — Login
- Student — View Results
- Teacher — Update Attendance
- Admin — Manage Students

It is represented by a solid line.

### 4.2 Include Relationship

Include represents mandatory and reusable behavior.

It means one Use Case always includes another Use Case as part of its execution.

Example:

When a customer places an order, the system must calculate the order total.

Therefore:

`Place Order --<<include>>--> Calculate Total`

Other examples:

- Register Account includes Validate Information.
- Place Order includes Check Stock.

**Important:** The dashed arrow points from the main Use Case towards the included Use Case.

### 4.3 Extend Relationship

Extend represents optional or conditional behavior.

It adds additional functionality to a base Use Case when a particular condition is satisfied.

Example:

A customer can optionally apply a discount coupon while placing an order.

Therefore:

`Apply Coupon --<<extend>>--> Place Order`

Other examples:

- OTP Verification extends Login when two-factor authentication is enabled.
- Apply Discount extends Checkout when a discount is available.

**Important:** The dashed arrow points from the extending Use Case towards the base Use Case.

### Include vs Extend

| Include | Extend |
|---|---|
| Mandatory behavior | Optional or conditional behavior |
| Reusable functionality | Additional functionality |
| Main Use Case requires it | Base Use Case can work independently |
| Arrow points to included Use Case | Arrow points to base Use Case |

### 4.4 Generalization

Generalization represents inheritance between Actors or Use Cases.

A specialized Actor or Use Case inherits behavior from a general one.

Example:

- User is a general Actor.
- Student and Teacher are specialized Actors.
- Both can inherit common behavior such as Login.

It is represented by a solid line with a hollow triangle pointing towards the parent element.

Generalization is useful when multiple Actors share common behavior.

---

## 5. Authentication vs Authorization

Authentication and Authorization are different concepts.

### Authentication

Authentication verifies the identity of a user.

It answers:

**Who are you?**

Example:

A student enters an email and password to log in.

### Authorization

Authorization determines what an authenticated user is allowed to do.

It answers:

**What are you allowed to do?**

Example:

- Student can view personal results.
- Teacher can update attendance.
- Admin can manage student records.

### MERN Stack Example

In a MERN application:

- React handles the login interface.
- Express and Node.js handle authentication and authorization logic.
- MongoDB stores user information and roles.

The backend must enforce permissions. Hiding buttons in React is not sufficient security.

---

## 6. Use Case Description

A Use Case Description explains a specific Use Case in written form.

A Use Case Diagram provides a visual overview, while a Use Case Description explains the detailed behavior.

### Main Elements

| Element | Explanation |
|---|---|
| Use Case Name | Name of the functionality |
| Actor | User or external system |
| Precondition | Condition that must be satisfied before execution |
| Main Flow | Normal sequence of steps |
| Alternative Flow | Different path when something unexpected or optional happens |
| Postcondition | Result after execution |

### Example: Student Login

**Use Case:** Student Login

**Actor:** Student

**Precondition:**
- Student account must already be registered.
- Student must have valid login credentials.

**Main Flow:**

1. Student opens the login page.
2. Student enters email and password.
3. System verifies the credentials.
4. System redirects the student to the dashboard.

**Alternative Flow:**

- If the email or password is incorrect, the system displays an error message.
- Student can enter the credentials again.

**Postcondition:**

Student successfully logs in and can access the dashboard.

### Why Use Case Description is Important

- Provides detailed functionality.
- Helps developers understand system behavior.
- Helps testers prepare test cases.
- Defines normal and alternative scenarios.
- Reduces misunderstandings.

---

## 7. Use Case Diagram vs Use Case Description

| Use Case Diagram | Use Case Description |
|---|---|
| Visual representation | Written explanation |
| Shows Actors and Use Cases | Explains detailed steps |
| Provides system overview | Provides functional details |
| Easy to understand visually | Useful for implementation and testing |

Both are important in professional software development.

Clients can use diagrams to understand system functionality, while developers and testers can use descriptions to understand detailed behavior.

However, both documents can be useful to all stakeholders.

---

## 8. Common Mistakes in Use Case Modeling

### Mistake 1: Confusing Actors and Use Cases

Incorrect:
- Login is an Actor.

Correct:
- Student is an Actor.
- Login is a Use Case.

### Mistake 2: Creating a Use Case for Every Small Action

Incorrect:
- Enter Email
- Enter Password
- Click Login

Correct:
- Login

These small actions are steps inside the Login Use Case Description.

### Mistake 3: Forgetting the System Boundary

Actors should be outside the system boundary, and Use Cases should be inside it.

### Mistake 4: Creating Separate Login Use Cases Without a Reason

If Student, Teacher, and Admin use the same authentication process, a common Login Use Case is sufficient.

Different roles can have different permissions after login.

### Mistake 5: Incorrectly Using Include and Extend

- Include = Mandatory behavior.
- Extend = Optional or conditional behavior.

### Mistake 6: Using Unclear Names

Incorrect:
- Product
- Student
- Result

Correct:
- Browse Products
- Manage Students
- View Results

Use action-oriented names.

---

# 9. Practical Case Study: Online Shopping System

## Project Overview

An Online Shopping System allows customers to browse products, add products to their cart, place orders, make payments, and track their orders.

Administrators can manage products and orders.

The system also interacts with an external Payment Gateway.

## 9.1 Actors

There are three main Actors:

1. Customer
2. Admin
3. Payment Gateway

### Customer

Customer interacts with the system to purchase products.

### Admin

Admin manages products and customer orders.

### Payment Gateway

Payment Gateway is an external system that processes online payments.

It is outside the Online Shopping System boundary.

## 9.2 Use Cases

The main Use Cases are:

1. Register Account
2. Login
3. Browse Products
4. Search Products
5. Add to Cart
6. Place Order
7. Calculate Total
8. Apply Coupon
9. Make Payment
10. Track Orders
11. Manage Products
12. Manage Orders

## 9.3 Actor and Use Case Relationships

### Customer

- Register Account
- Login
- Browse Products
- Search Products
- Add to Cart
- Place Order
- Make Payment
- Track Orders

### Admin

- Login
- Manage Products
- Manage Orders

### Payment Gateway

- Make Payment

The Payment Gateway communicates with the shopping system during payment processing.

## 9.4 Include Relationship

When a customer places an order, the system must calculate the total amount.

`Place Order --<<include>>--> Calculate Total`

## 9.5 Extend Relationship

Applying a coupon is optional.

`Apply Coupon --<<extend>>--> Place Order`

The customer can place an order without applying a coupon.

## 9.6 System Boundary

The rectangle is named:

`Online Shopping System`

Inside the rectangle:

- Register Account
- Login
- Browse Products
- Search Products
- Add to Cart
- Place Order
- Calculate Total
- Apply Coupon
- Make Payment
- Track Orders
- Manage Products
- Manage Orders

Outside the rectangle:

- Customer
- Admin
- Payment Gateway

---

## 10. Important Rules to Remember

1. Actors must be outside the system boundary.
2. Use Cases must be inside the system boundary.
3. An Actor can interact with multiple Use Cases.
4. Multiple Actors can interact with the same Use Case.
5. Association uses a solid line.
6. Include represents mandatory behavior.
7. Extend represents optional or conditional behavior.
8. Include and Extend use dashed arrows.
9. The arrow direction matters.
10. Use Case names should describe actions.
11. Use Case Descriptions explain detailed system behavior.
12. Authentication and Authorization are different concepts.

---

## 11. Tools for Creating Use Case Diagrams

### Draw.io (diagrams.net)

A free diagramming tool for creating UML diagrams.

Website: https://app.diagrams.net/

### Lucidchart

A diagramming tool for UML and other software diagrams.

Website: https://www.lucidchart.com/

### StarUML

A modeling tool for creating UML diagrams.

Website: https://staruml.io/

---

## 12. Day 07 Learning Outcomes

After completing this day, I can:

- Explain Use Case Modeling.
- Identify Actors and Use Cases.
- Understand System Boundaries.
- Create Use Case Diagrams.
- Understand Association, Include, Extend, and Generalization.
- Write Use Case Descriptions.
- Differentiate Authentication and Authorization.
- Identify common Use Case Modeling mistakes.
- Analyze an Online Shopping System.
- Connect requirements modeling with MERN Stack development.

---

## Conclusion

Use Case Modeling helps convert software requirements into a clear representation of system functionality.

It improves communication between clients, developers, and testers.

Before starting development, a developer should understand what the system must do and how different Actors interact with it.

**Day 07 Completed – Use Case Modeling.**
