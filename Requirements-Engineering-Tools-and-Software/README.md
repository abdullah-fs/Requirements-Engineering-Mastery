# Day 16 – Requirements Engineering Tools and Software

## 1. Introduction

Requirements Engineering tools help Business Analysts, Software Engineers, Project Managers, and Developers manage software requirements throughout the Software Development Life Cycle (SDLC).

These tools help us:

- Collect requirements from clients.
- Organize stakeholder information.
- Create software diagrams.
- Design wireframes and prototypes.
- Write SRS documents.
- Manage User Stories and Product Backlogs.
- Track project progress.
- Validate requirements.
- Maintain documentation and version history.

There is no single tool that performs every Requirements Engineering activity. Different tools are used for different purposes.

---

# 2. Requirements Gathering Tools

These tools help collect information from clients, stakeholders, and users.

## 2.1 Google Forms

**Website:** https://forms.google.com

**Purpose:** Create questionnaires and surveys.

### Uses in Requirements Engineering

- Collect customer feedback.
- Ask stakeholders about their needs.
- Gather information about existing business problems.
- Conduct surveys before developing a system.
- Collect feature suggestions.

### Practical Example

Suppose a clothing shop wants an e-commerce website.

You can create a questionnaire asking customers:

1. Do you prefer online shopping?
2. Which payment method do you prefer?
3. Would you like order tracking?
4. Do you want product filters?
5. Which features are most important to you?

The collected responses help us understand customer expectations.

---

## 2.2 Google Docs

**Website:** https://docs.google.com

**Purpose:** Create and collaborate on documents.

### Uses

- Write meeting notes.
- Document client interviews.
- Prepare requirement lists.
- Create project proposals.
- Draft SRS documents.
- Share documents with clients for feedback.

### Practical Example

During a client meeting, you can document:

- Client business problems.
- Required features.
- User roles.
- Payment methods.
- Project limitations.

You can later convert these findings into formal requirements.

---

## 2.3 Microsoft Word

**Website:** https://www.microsoft.com/microsoft-365/word

**Purpose:** Create professional documents.

### Uses

- Prepare formal SRS documents.
- Write project proposals.
- Document business requirements.
- Create requirement specifications.
- Prepare client approval documents.

**Practical Example:** Prepare a professional SRS document for a MERN Stack E-commerce Website.

---

# 3. Diagramming and Modeling Tools

These tools help represent software requirements visually.

## 3.1 Draw.io (diagrams.net)

**Website:** https://app.diagrams.net/

**Purpose:** Create technical diagrams and flowcharts.

### Uses

- Use Case Diagrams
- Activity Diagrams
- Data Flow Diagrams (DFD)
- Flowcharts
- UML Diagrams
- Entity Relationship Diagrams (ERD)
- System Architecture Diagrams
- User Flows

### Practical Example

For an e-commerce system, create:

1. Use Case Diagram showing Customer, Manager, and Admin.
2. Activity Diagram showing the order placement process.
3. DFD showing how order information moves through the system.
4. User Flow showing customer navigation.

**Why learn it?**

It is a useful starting point for students and developers who need to create software documentation and technical diagrams.

---

## 3.2 Lucidchart

**Website:** https://www.lucidchart.com/

**Purpose:** Online diagramming and visual collaboration.

### Uses

- UML diagrams.
- Process diagrams.
- Flowcharts.
- Data Flow Diagrams.
- Organizational charts.
- System workflows.

### Practical Example

Create a visual workflow showing how a customer registers, selects a product, places an order, and receives confirmation.

---

## 3.3 PlantUML

**Website:** https://plantuml.com/

**Purpose:** Generate diagrams using text-based descriptions.

Instead of manually drawing every shape, you write simple code and PlantUML generates the diagram.

### Uses

- Use Case Diagrams
- Activity Diagrams
- Sequence Diagrams
- Class Diagrams
- Component Diagrams
- State Diagrams
- Deployment Diagrams

### Example

```plantuml
@startuml
actor Customer

rectangle "E-commerce System" {
  Customer --> (Register)
  Customer --> (Login)
  Customer --> (View Products)
  Customer --> (Place Order)
  Customer --> (Track Order)
}
@enduml
```

This code describes a simple Use Case Diagram.

**Why learn it?**

It is useful when you want to maintain diagrams as text files in GitHub alongside your project documentation.

---

## 3.4 Mermaid

**Website:** https://mermaid.js.org/

**Purpose:** Create diagrams using a simple text-based syntax.

### Uses

- Flowcharts
- Sequence Diagrams
- Class Diagrams
- State Diagrams
- Entity Relationship Diagrams
- Gantt Charts
- User workflows

### Example

```mermaid
flowchart TD
    A[Open Website] --> B[View Products]
    B --> C[Select Product]
    C --> D[Add to Cart]
    D --> E[Checkout]
    E --> F[Place Order]
    F --> G[Order Confirmation]
```

**Why learn it?**

Mermaid diagrams can be stored directly inside Markdown files and displayed in supported GitHub documentation.

---

## 3.5 Visual Paradigm

**Website:** https://www.visual-paradigm.com/

**Purpose:** Professional visual modeling and software design.

### Uses

- UML Modeling
- Business Process Modeling (BPMN)
- Data Flow Diagrams
- Entity Relationship Diagrams
- System Architecture
- Software Documentation

### Practical Example

Create a complete collection of UML diagrams for an e-commerce application.

**Note:** Some features and editions require a paid license.

---

# 4. Wireframing and Prototyping Tools

These tools help us visualize the user interface before developers start coding.

## 4.1 Figma

**Website:** https://www.figma.com/

**Purpose:** UI/UX design, wireframing, and prototyping.

### Uses

- Design website layouts.
- Create login and registration screens.
- Design admin dashboards.
- Create interactive prototypes.
- Share designs with clients.
- Collect design feedback.

### Practical Example

Before developing an e-commerce website, create these screens:

1. Home Page
2. Product Listing Page
3. Product Details Page
4. Shopping Cart
5. Checkout Page
6. Admin Dashboard

The client can review the design before development begins.

---

## 4.2 Balsamiq

**Website:** https://balsamiq.com/

**Purpose:** Create low-fidelity wireframes.

### Uses

- Sketch website layouts.
- Design basic application screens.
- Show the placement of buttons and forms.
- Create early interface prototypes.
- Discuss UI requirements with clients.

### Practical Example

Create a rough layout of the e-commerce login page containing:

- Email input
- Password input
- Login button
- Forgot Password link
- Register link

The purpose is to communicate structure, not final visual design.

---

## 4.3 Miro

**Website:** https://miro.com/

**Purpose:** Online whiteboarding and team collaboration.

### Uses

- Brainstorming.
- Stakeholder workshops.
- Mind mapping.
- User Journey Mapping.
- User Flow creation.
- Requirements discussion.
- Wireframing and prototyping.

### Practical Example

During a client workshop, use Miro to collect ideas about the e-commerce website and group them into categories:

- Customer Features
- Admin Features
- Payment Features
- Security Requirements

---

# 5. Requirements Management and Project Management Tools

These tools help organize requirements, tasks, priorities, and project progress.

## 5.1 Jira

**Website:** https://www.atlassian.com/software/jira

**Purpose:** Agile project management and issue tracking.

### Uses

- Create Epics.
- Create User Stories.
- Manage Product Backlogs.
- Prioritize requirements.
- Assign tasks to developers.
- Track development progress.
- Manage bugs.
- Organize Sprint activities.

### Practical Example

For an e-commerce project, create an Epic:

**Epic: Shopping Cart**

User Stories:

- As a customer, I want to add products to my cart.
- As a customer, I want to remove products from my cart.
- As a customer, I want to update product quantities.
- As a customer, I want to view the total price.

You can assign these stories to developers and track their progress.

---

## 5.2 Trello

**Website:** https://trello.com/

**Purpose:** Visual task and project management.

### Uses

- Organize project tasks.
- Track requirements.
- Assign responsibilities.
- Monitor progress.
- Manage simple project workflows.

### Practical Example

Create a board with four columns:

| To Do | In Progress | Review | Done |
|---|---|---|---|
| Login Feature | Product Page | SRS Review | Stakeholder Analysis |
| Shopping Cart | Admin Dashboard | Diagram Review | Project Overview |

Move tasks between columns as their status changes.

---

## 5.3 Notion

**Website:** https://www.notion.com/

**Purpose:** Documentation, knowledge management, and project organization.

### Uses

- Maintain project documentation.
- Store meeting notes.
- Create requirement databases.
- Manage task lists.
- Organize project information.
- Maintain a project knowledge base.

### Practical Example

Create a Notion workspace containing:

- Project Overview
- Stakeholder List
- Functional Requirements
- Non-Functional Requirements
- Meeting Notes
- Change Requests
- Project Tasks

---

# 6. Requirements Testing and Validation Tools

These tools help check whether the implemented system behaves according to its requirements.

## 6.1 Postman

**Website:** https://www.postman.com/

**Purpose:** API development and testing.

### Uses

- Send HTTP requests.
- Test REST APIs.
- Check API responses.
- Test authentication.
- Verify backend functionality.
- Create API collections.
- Mock APIs before implementation.

### Practical Example

Suppose the requirement says:

"The system shall allow customers to register using their email and password."

You can test the registration API:

```http
POST /api/auth/register
```

Example request body:

```json
{
  "name": "Abdullah",
  "email": "user@example.com",
  "password": "example-password"
}
```

Then verify:

- Does the API return the expected response?
- Does it reject invalid input?
- Does it prevent duplicate email registration?
- Does it store the user correctly?

**Important:** Postman tests API behavior. It does not independently prove that the original requirement represents the client's actual need.

---

## 6.2 Browser Developer Tools

**Website:** https://developer.chrome.com/docs/devtools/

**Purpose:** Inspect and debug web applications.

### Uses

- Inspect website elements.
- Monitor network requests.
- Check API responses.
- Identify frontend errors.
- Inspect application performance.
- Check responsive layouts.

### Practical Example

If a requirement says that product search results must appear within 2 seconds under a defined test condition, Developer Tools can help inspect network timing.

---

# 7. Version Control and Documentation Management

These tools help maintain requirement documents and track changes over time.

## 7.1 Git

**Website:** https://git-scm.com/

**Purpose:** Version control system.

### Uses

- Track changes in documentation.
- Maintain different versions of SRS files.
- Restore previous versions.
- Compare document changes.
- Collaborate with other developers.

### Practical Example

Suppose the client changes the payment requirements.

You can create a Git commit:

```bash
git add .
git commit -m "Update payment requirements"
```

This preserves the change in the project's history.

---

## 7.2 GitHub

**Website:** https://github.com/

**Purpose:** Host repositories and collaborate on software projects.

### Uses

- Store SRS documents.
- Maintain project README files.
- Store Mermaid and PlantUML diagrams.
- Track issues and feature requests.
- Manage project tasks.
- Review changes through Pull Requests.
- Maintain project documentation history.

### Practical Example

Create a repository:

`mern-ecommerce-requirements`

Suggested structure:

```text
mern-ecommerce-requirements/
│
├── README.md
│
├── 01-Project-Overview/
│   └── README.md
│
├── 02-Stakeholder-Analysis/
│   └── README.md
│
├── 03-Requirements/
│   └── README.md
│
├── 04-Use-Case-Diagram/
│   └── use-case.puml
│
├── 05-Activity-Diagram/
│   └── activity.puml
│
├── 06-DFD/
│   └── dfd.md
│
├── 07-User-Stories/
│   └── README.md
│
├── 08-SRS/
│   └── SRS.md
│
└── 09-RTM/
    └── RTM.md
```

---

# 8. Standards and Learning Resources

## 8.1 ISO/IEC/IEEE 29148

**Website:** https://www.iso.org/

**Purpose:** International standard related to Requirements Engineering and requirements documentation.

### Uses

- Understand requirements engineering processes.
- Learn requirements documentation practices.
- Improve requirements quality.
- Understand requirements specifications.

**Note:** The full standard may require purchase.

## 8.2 Agile Manifesto

**Website:** https://agilemanifesto.org/

**Purpose:** Understand Agile values and principles.

### Uses

- Understand Agile development.
- Improve collaboration with clients.
- Support iterative development.
- Understand how requirements can evolve during a project.

## 8.3 Atlassian Agile Coach

**Website:** https://www.atlassian.com/agile

**Purpose:** Learn Agile concepts and practices.

### Topics

- Scrum
- Kanban
- User Stories
- Product Backlog
- Sprint Planning
- Agile Requirements

---

# 9. Complete Tool Comparison

| Tool | Main Purpose | RE Activity |
|---|---|---|
| Google Forms | Surveys | Requirements Gathering |
| Google Docs | Documentation | Requirements Documentation |
| Microsoft Word | Formal documents | SRS |
| Draw.io | Diagramming | Requirements Modeling |
| Lucidchart | Diagramming | Requirements Modeling |
| PlantUML | Text-based diagrams | UML Modeling |
| Mermaid | Text-based diagrams | Flowcharts and Modeling |
| Visual Paradigm | Professional modeling | UML and BPMN |
| Figma | UI/UX design | Prototyping |
| Balsamiq | Wireframing | Requirements Visualization |
| Miro | Collaboration | Elicitation and Brainstorming |
| Jira | Agile management | Requirements Management |
| Trello | Task management | Project Tracking |
| Notion | Documentation | Requirements Organization |
| Postman | API testing | Technical Validation |
| Chrome DevTools | Debugging | Implementation Testing |
| Git | Version control | Change Tracking |
| GitHub | Collaboration | Documentation and Traceability |

---

# 10. Recommended Toolset for a MERN Stack Freelancer

You do not need to learn every tool at once.

For your first real client projects, start with this practical combination:

| Task | Recommended Tool |
|---|---|
| Client questionnaires | Google Forms |
| Client meeting notes | Google Docs |
| Requirement documentation | Google Docs / Markdown |
| Use Case and Activity Diagrams | Draw.io |
| DFD and User Flows | Draw.io |
| Wireframes and prototypes | Figma |
| User Stories and task management | Jira |
| Simple project tracking | Trello |
| API testing | Postman |
| Requirement version control | Git and GitHub |

### My Suggested Starting Set

Start by learning these six tools:

1. Draw.io
2. Figma
3. Jira
4. Google Docs
5. Postman
6. Git and GitHub

These will cover many of the common requirements, documentation, modeling, and testing tasks in small and medium-sized MERN projects.

---

# 11. Practical Workflow: Using Tools in a Real Project

Suppose a client wants a MERN Stack E-commerce Website.

A possible workflow is:

| Step | Activity | Tool |
|---|---|---|
| 1 | Collect client information | Google Forms |
| 2 | Conduct client interviews | Google Docs |
| 3 | Identify stakeholders | Google Docs / Miro |
| 4 | Analyze requirements | Google Docs |
| 5 | Create Use Case Diagram | Draw.io |
| 6 | Create Activity Diagram | Draw.io |
| 7 | Create DFD | Draw.io |
| 8 | Design website wireframes | Figma |
| 9 | Write User Stories | Jira |
| 10 | Manage development tasks | Jira / Trello |
| 11 | Write SRS | Google Docs / Markdown |
| 12 | Test backend APIs | Postman |
| 13 | Maintain document versions | Git and GitHub |
| 14 | Track requirements and test cases | GitHub / Google Sheets |

This is an example workflow. The exact tools and order can vary depending on the project and team.

---

# 12. Important Notes

1. Requirements Engineering is a process, not a software tool.
2. Tools help us perform RE activities, but they cannot replace proper communication with clients.
3. A diagramming tool cannot decide whether a requirement is correct.
4. Jira can organize requirements, but a Business Analyst must still analyze and prioritize them.
5. Postman can test APIs, but it cannot confirm that the client actually needs a particular feature.
6. Figma prototypes help stakeholders understand and review the proposed interface before development.
7. Git and GitHub help preserve requirement-document history and support traceability.
8. Always check the current pricing and plan limitations before choosing a tool. Some tools provide free plans, while advanced features may require payment.

---

# 13. Final Conclusion

Requirements Engineering tools make software development more organized, collaborative, and understandable.

A professional developer should know not only how to write code but also how to understand client requirements, document business needs, create diagrams, communicate ideas, manage changes, and test the final implementation.

Learning these tools will help you work more professionally on real-world MERN Stack projects and freelance client requirements.

**End of Day 16 – Requirements Engineering Tools and Software**
