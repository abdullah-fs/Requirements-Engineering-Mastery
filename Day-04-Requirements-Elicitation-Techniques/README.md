# Day 04 – Requirements Elicitation Techniques

## Introduction

Requirements Elicitation is the process of collecting and discovering software requirements from clients, users, and other stakeholders.

The main goal of requirements elicitation is to understand:
- What the client needs.
- Why the software is required.
- Who will use the software.
- What problems users currently face.
- What features and improvements are expected.

Requirements Elicitation is an important activity in Requirements Engineering because unclear or incomplete requirements can cause problems during software development.

### Main Requirements Elicitation Techniques

1. Interviews
2. Questionnaires
3. Observation
4. Brainstorming
5. Workshops
6. Document Analysis
7. Focus Groups
8. Prototyping

---

## 1. Requirements Elicitation

Requirements Elicitation is the process of gathering information from stakeholders to identify their needs, expectations, problems, and requirements.

### Example

A university wants to develop a Student Management System because it currently manages approximately 5,000 student records manually.

A Requirements Engineer gathers information by asking:

- Why does the university need this software?
- Who will use the software?
- What problems exist in the current system?
- What features do students need?
- What features do teachers and accountants need?
- What is the expected budget and timeline?

### Information Collected During Elicitation

- Business Requirements
- User Requirements
- Functional Requirements
- Non-Functional Requirements
- Business Rules
- Constraints
- User Expectations

### Elicitation vs Analysis

| Requirements Elicitation | Requirements Analysis |
|---|---|
| Collects requirements | Examines collected requirements |
| Understands stakeholder needs | Identifies conflicts and missing details |
| Gathers information | Organizes and prioritizes information |
| Focuses on discovering requirements | Focuses on evaluating requirements |

---

## 2. Interviews

An interview is a requirements elicitation technique in which a Requirements Engineer directly asks questions from clients or stakeholders to understand their needs and expectations.

### Types of Interviews

**1. Structured Interview**

The interviewer prepares fixed questions before the meeting and follows them in a specific order.

Example:
- How many students are currently enrolled?
- Do students need online result access?
- Do teachers need attendance management?

**2. Unstructured Interview**

The interviewer does not follow a fixed list of questions. The discussion happens naturally.

Example:

The Requirements Engineer starts by asking about university management problems and follows the conversation to discover more information.

**3. Semi-Structured Interview**

The interviewer prepares important questions but can ask additional questions during the discussion.

This approach combines structured and unstructured interviews.

### Types of Interview Questions

**Open-Ended Questions**

Allow stakeholders to explain their opinions and problems in detail.

Example: What problems do you face while managing student records?

**Closed-Ended Questions**

Require limited answers, such as Yes/No.

Example: Do you want students to view results online?

**Follow-Up Questions**

Help the interviewer understand an answer more deeply.

Example: You mentioned that searching records is difficult. Why does this happen?

### Interview Process

1. Preparation – Prepare questions and understand the project.
2. Introduction – Introduce yourself and explain the interview purpose.
3. Questioning – Ask relevant questions.
4. Listening – Carefully listen to stakeholder responses.
5. Recording – Document important information.
6. Confirmation – Summarize and confirm the gathered information.

### Advantages

- Provides detailed information.
- Allows immediate follow-up questions.
- Helps build communication with stakeholders.
- Helps identify unclear requirements.

### Disadvantages

- Can be time-consuming.
- Scheduling multiple interviews can be difficult.
- Some stakeholders may not clearly explain their needs.
- Interviewer bias may affect the answers.

---

## 3. Questionnaires

A questionnaire is a set of written questions distributed to stakeholders to collect information, opinions, and feedback.

Questionnaires are useful when information is needed from a large number of users.

### Example

A university has approximately 5,000 students. Interviewing every student would take a lot of time.

Instead, the university can distribute an online questionnaire using Google Forms.

Example questions:

1. Do you want to check your examination results online?
2. Do you want to view your fee details online?
3. What other features would you like in the student portal?
4. What problems do you face with the current university system?
5. How important is a digital management system for you?

### Types of Questionnaire Questions

**1. Closed-Ended Questions**

Provide limited answers.

Example: Do you want online attendance access?

Answers: Yes / No.

**2. Open-Ended Questions**

Allow users to provide detailed answers.

Example: What improvements would you suggest for the university management system?

**3. Rating Scale Questions**

Allow users to rate something using a numerical scale.

Example:

How important is an online student portal?

1 = Not Important  
2 = Slightly Important  
3 = Neutral  
4 = Important  
5 = Very Important

**4. Multiple-Choice Questions**

Allow users to select from available options.

Example:

Which feature do you use most?

- Online Results
- Fee Details
- Attendance
- Notifications

### Advantages

- Collects information from many users.
- Saves time and cost.
- Makes responses easier to compare.
- Useful for remote stakeholders.

### Disadvantages

- Users may not complete questionnaires.
- Answers may be incomplete.
- Follow-up questions are difficult.
- Poorly written questions can produce misleading information.

---

## 4. Observation

Observation is a requirements elicitation technique in which a Requirements Engineer watches users perform their actual tasks to understand existing workflows and identify problems.

### Example

A Requirements Engineer observes a university accountant managing fee records.

The accountant:

1. Searches for a student's record.
2. Checks previous fee payments.
3. Receives the current fee payment.
4. Updates the fee record.
5. Prepares a payment receipt.

During observation, the Requirements Engineer identifies that searching records takes time and manual updates can cause mistakes.

### Types of Observation

**1. Passive Observation**

The Requirements Engineer observes users without interfering with their work.

**2. Active Observation**

The Requirements Engineer observes the process and asks questions to understand specific activities.

**3. Participant Observation**

The Requirements Engineer participates in the actual process to understand the workflow more deeply.

### What to Observe

- How users perform their tasks.
- How information is collected.
- How records are stored and updated.
- How users search for information.
- Where delays and mistakes occur.
- How problems are resolved.

### Advantages

- Provides information about actual working processes.
- Helps identify hidden problems.
- Shows how users interact with existing systems.
- Can reveal requirements that users forget to mention in interviews.

### Disadvantages

- Can be time-consuming.
- Users may change their behavior when observed.
- Some activities may be difficult to observe.
- Privacy and confidentiality must be considered.

---

## 5. Brainstorming

Brainstorming is a group technique in which stakeholders share ideas to discover possible software features, solutions, and improvements.

The main purpose is to generate as many relevant ideas as possible before evaluating them.

### Example

A university organizes a brainstorming session for its Student Management System.

Different stakeholders suggest ideas:

**Students**
- Online examination results.
- Online fee details.
- Attendance tracking.
- Student profile management.

**Teachers**
- Attendance management.
- Result updates.
- Student performance reports.

**Accountants**
- Fee payment records.
- Previous fee history.
- Payment receipts.

**University Admin**
- Student management.
- Teacher management.
- Reports and dashboards.

### Brainstorming Rules

1. Encourage everyone to share ideas.
2. Do not criticize ideas during the initial idea-generation stage.
3. Generate as many relevant ideas as possible.
4. Record all important suggestions.
5. Analyze and prioritize ideas afterward.

### Advantages

- Generates creative ideas.
- Encourages stakeholder participation.
- Provides different perspectives.
- Helps discover new features.

### Disadvantages

- Some participants may dominate the discussion.
- Irrelevant ideas may be generated.
- Conflicts can occur.
- Evaluating many ideas can take time.

---

## 6. Workshops

A workshop is a planned group meeting in which different stakeholders collaborate to discuss, clarify, and agree on software requirements.

Unlike an individual interview, a workshop brings multiple stakeholders together.

### Example

A university organizes a workshop involving:

- University Management
- Students
- Teachers
- Accountants
- Requirements Engineers
- Developers

During the workshop, participants discuss the requirements of the Student Management System.

### Workshop Process

1. Preparation – Define the purpose and prepare an agenda.
2. Participant Selection – Invite relevant stakeholders.
3. Discussion – Discuss problems and requirements.
4. Conflict Resolution – Identify and resolve conflicting requirements.
5. Documentation – Record agreed requirements.
6. Confirmation – Ask stakeholders to confirm the decisions.

### Handling Conflicting Requirements

Example:

- Student wants results to be updated quickly.
- Teacher wants to verify marks before publishing results.
- Admin wants authority to manage result records.

Possible solution:

- Teachers enter and verify examination results.
- Students can view published results.
- Students can submit correction requests.
- Authorized administrators can make exceptional corrections with proper approval and audit records.

### Advantages

- Encourages collaboration.
- Helps identify conflicts early.
- Provides multiple perspectives.
- Helps stakeholders reach agreements.

### Disadvantages

- Scheduling meetings can be difficult.
- Some participants may dominate.
- Conflicts can delay decisions.
- Workshops require preparation and time.

---

## 7. Document Analysis

Document Analysis is a requirements elicitation technique in which existing documents are reviewed to understand business processes, rules, information, and current system operations.

### Example

A university provides these documents:

1. Student Registration Forms
2. Fee Record Sheets
3. Attendance Sheets
4. Examination Results
5. Teacher Records

The Requirements Engineer studies these documents and identifies possible software requirements.

### Examples of Derived Requirements

**Student Registration Form**

- The system shall allow students to enter their personal information.
- The system shall maintain students' academic information.

**Fee Record Sheet**

- The system shall maintain previous fee records.
- The system shall display current fee details.
- The system shall maintain payment history.

**Attendance Sheet**

- The system shall maintain attendance records for previous semesters.
- The system shall allow students to view current semester attendance.
- The system shall allow authorized teachers to update attendance.

### Document Analysis Process

1. Collect existing documents.
2. Review the documents carefully.
3. Identify important information and business rules.
4. Find missing, duplicate, or incorrect information.
5. Derive possible software requirements.
6. Confirm derived requirements with stakeholders.

### Advantages

- Helps understand existing business processes.
- Provides useful information about current data.
- Helps identify business rules.
- Reduces the need to ask repeated questions.

### Disadvantages

- Documents may be outdated.
- Some documents may be incomplete.
- Information may be incorrect.
- Important requirements may not exist in written documents.

---

## 8. Focus Groups

A Focus Group is a requirements elicitation technique in which a selected group of users discusses a specific topic, problem, or feature to provide opinions and feedback.

Focus Groups are particularly useful for understanding user experiences and expectations.

### Example

A Requirements Engineer selects eight university students for a Focus Group discussion.

The discussion focuses on problems students face when checking examination results and fee details.

Questions may include:

1. What problems do you face when visiting the administration office for fee details?
2. What features would make fee management easier?
3. What difficulties do you face when checking examination results?
4. Would you prefer checking results through an online portal?
5. What additional features would you like in the student portal?

### Focus Group Process

1. Define the discussion objective.
2. Select relevant participants.
3. Prepare discussion questions.
4. Conduct the group discussion.
5. Record participant feedback.
6. Analyze common needs and different opinions.

### Advantages

- Provides different user perspectives.
- Helps identify common problems.
- Encourages discussion and feedback.
- Helps discover new feature ideas.

### Disadvantages

- Some participants may dominate.
- Participants may influence each other's opinions.
- Some users may hesitate to share honest feedback.
- Organizing a group can be difficult.

---

## 9. Prototyping

Prototyping is a requirements elicitation technique in which an initial model or sample of the proposed software is created to collect feedback and clarify requirements.

A prototype helps clients understand how the proposed software may look and work before full development begins.

### Example

A university wants a Student Dashboard.

The Requirements Engineer creates a simple design using Figma.

The prototype may include:

- Student Profile
- Fee Details
- Examination Results
- Attendance
- Notifications

The client reviews the prototype and suggests improvements:

- Display fee details on the dashboard.
- Show attendance percentage.
- Add an option to download examination results.

The Requirements Engineer analyzes the feedback before finalizing the design and requirements.

### Types of Prototypes

**1. Low-Fidelity Prototype**

A simple and basic representation of the software.

Examples:
- Paper sketches.
- Basic wireframes.
- Simple screen layouts.

**2. High-Fidelity Prototype**

A detailed and realistic representation of the software.

Examples:
- Detailed Figma designs.
- Interactive screen prototypes.
- Realistic buttons, colors, and navigation.

**3. Throwaway Prototype**

A temporary prototype created to understand requirements. It is discarded after the requirements are clarified.

**4. Evolutionary Prototype**

An initial prototype that is continuously improved based on feedback until it evolves toward the final system.

### Prototyping Process

1. Understand initial requirements.
2. Create an initial prototype.
3. Present it to the client.
4. Collect feedback.
5. Analyze suggested changes.
6. Improve the prototype.
7. Obtain client confirmation.

### Advantages

- Helps clients visualize the software.
- Reduces misunderstandings.
- Provides early feedback.
- Helps identify missing requirements.

### Disadvantages

- Creating prototypes requires additional time.
- Clients may mistake the prototype for the final product.
- Frequent changes can increase project costs.
- A visual prototype does not guarantee that backend functionality exists.

### Connection with MERN Stack

- Figma can be used for initial UI prototypes.
- React and Tailwind CSS can create interactive frontend prototypes.
- Node.js, Express.js, and MongoDB can be used during actual backend development.

---

## 10. Elicitation Challenges

Requirements Elicitation can be difficult because stakeholders may have unclear expectations, conflicting opinions, changing needs, or unrealistic demands.

### Common Elicitation Challenges

**1. Unclear Requirements**

The client does not clearly understand or explain what they need.

Example:

A university says it needs a modern management system but cannot explain the required features.

Solution:
- Ask follow-up questions.
- Use examples.
- Create prototypes.
- Confirm requirements with stakeholders.

**2. Changing Requirements**

The client requests new features or changes during development.

Example:

Initially, the university only wants fee management. Later, it requests online fee payments.

Solution:
- Record change requests.
- Analyze their impact.
- Evaluate cost and timeline.
- Obtain approval before implementation.

**3. Communication Gap**

The client and development team misunderstand each other.

Example:

The client expects a simple dashboard, but the developer creates a complicated interface.

Solution:
- Use simple language.
- Confirm understanding.
- Prepare visual examples.
- Maintain regular communication.

**4. Conflicting Requirements**

Different stakeholders have different or conflicting expectations.

Example:

Students want immediate result updates, but teachers require verification before publishing results.

Solution:
- Discuss the conflict.
- Understand each stakeholder's needs.
- Negotiate a suitable solution.
- Document the final decision.

**5. Missing Requirements**

Important requirements are not identified during initial discussions.

Example:

The university requests fee management but forgets to discuss payment receipts.

Solution:
- Use checklists.
- Review existing documents.
- Conduct stakeholder interviews.
- Validate the collected requirements.

**6. Limited Stakeholder Availability**

Important stakeholders are unavailable for meetings.

Example:

University management is busy and cannot participate in requirements discussions.

Solution:
- Schedule meetings in advance.
- Use questionnaires.
- Arrange online discussions.
- Collect feedback through authorized representatives.

**7. Unrealistic Expectations**

The client expects too many features within a limited budget and timeline.

Example:

The client wants a complete University Management System within one month and a budget of $500.

Solution:
- Perform feasibility analysis.
- Prioritize essential requirements.
- Define project scope.
- Discuss realistic budget and timeline.
- Divide development into phases.

---

## 11. Practical Learning – University Management System

During Day 04, a practical requirements gathering exercise was completed using a University Management System scenario.

The Requirements Engineer interviewed a University Management client to understand the project.

### Information Collected

| Area | Gathered Information |
|---|---|
| Business Problem | Approximately 5,000 student records are managed manually. |
| Stakeholders | Students, Teachers, Accountants, University Admin |
| Timeline | Approximately 3 months |
| Budget | Approximately $5,000 |
| Existing Process | Excel sheets and paper records |
| Maintenance | Monthly maintenance and additional charges for major changes |
| Existing Data | Student records are available in Excel and paper documents |
| Data Updates | University can provide weekly updates |

### Stakeholder Requirements

**Students**
- Create and manage student profiles.
- View fee details.
- View examination results.
- Check attendance.

**Teachers**
- Update examination results.
- Mark student attendance.
- View student records.

**Accountants**
- Manage student fee records.
- Update payment information.
- Maintain payment history.

**University Admin**
- Manage students and teachers.
- Manage university records.
- Monitor overall system activities.

### Practical Elicitation Activities

The following activities were practiced:

- Interviewing university management.
- Preparing student questionnaires.
- Observing the accountant's fee management process.
- Brainstorming possible software features.
- Resolving conflicting stakeholder requirements in workshops.
- Deriving requirements from existing university documents.
- Gathering student feedback through Focus Groups.
- Creating a Figma prototype and collecting client feedback.
- Handling unrealistic expectations and changing requirements.

---

## 12. Key Differences Between Elicitation Techniques

| Technique | Main Purpose |
|---|---|
| Interview | Collect detailed information directly from stakeholders. |
| Questionnaire | Collect information from many users through written questions. |
| Observation | Understand actual user activities and workflows. |
| Brainstorming | Generate ideas and possible solutions. |
| Workshop | Collaboratively discuss and agree on requirements. |
| Document Analysis | Extract information from existing documents. |
| Focus Group | Gather opinions and feedback from selected users. |
| Prototyping | Visualize proposed software and collect early feedback. |

---

## 13. Key Learnings

After completing Day 04, I learned:

- Requirements Elicitation is about discovering stakeholder needs.
- Interviews help collect detailed information.
- Questionnaires are useful for collecting information from large groups.
- Observation helps identify actual workflow problems.
- Brainstorming generates ideas from different stakeholders.
- Workshops help resolve conflicts and reach agreements.
- Document Analysis helps derive requirements from existing records.
- Focus Groups provide user opinions and feedback.
- Prototyping helps clients visualize proposed software.
- Elicitation Challenges must be handled through communication, analysis, prioritization, and documentation.

### Important Reminder

A Requirements Engineer should not immediately promise every feature requested by the client.

Requirements must be collected, analyzed, prioritized, documented, validated, and approved before development begins.

---

## Conclusion

Requirements Elicitation is one of the most important activities in Requirements Engineering.

It helps software developers understand what clients and users actually need before starting implementation.

Using the right elicitation techniques improves communication, reduces misunderstandings, identifies missing requirements, and helps deliver software that meets stakeholder expectations.

**Day 04 Completed – Requirements Elicitation Techniques.**
