## 1. User Stories

### 1.1. Definition

A user story is a brief, user-oriented description of a desired system capability, expressed from the perspective of someone who expects to obtain value from using it.

User stories are commonly used in Agile development to organize functionality into manageable increments. They emphasize the user's objective rather than specifying the technical implementation.

A widely used writing template, popularized by Mike Cohn, is:

> As a [user role], I want [capability], so that [benefit].

Each part has a specific purpose:

|Component|Meaning|
|---|---|
|User role|Identifies who needs the functionality.|
|Capability|Describes what the user wants to accomplish.|
|Benefit|Explains the value or purpose of the functionality.|

**Example — University Enrollment System:**

> As a student, I want to enroll in available courses so that I can complete my academic registration for the semester.

This statement identifies the user, the expected functionality, and its purpose without prescribing how developers must implement it.

### 1.2. Characteristics of Effective User Stories

The INVEST principles provide commonly used criteria for evaluating user stories:

|Principle|Meaning|
|---|---|
|Independent|Should minimize unnecessary dependencies on other stories.|
|Negotiable|Describes an outcome rather than imposing a fixed implementation.|
|Valuable|Provides identifiable value to the user or business.|
|Estimable|Contains sufficient information for the development team to estimate its effort.|
|Small|Can be implemented within a manageable development increment.|
|Testable|Allows objective conditions to be established for determining whether it is satisfied.|

A user story is not intended to replace the complete requirements specification. It is a concise representation that supports communication, refinement, and incremental development.

The Agile Alliance also emphasizes that user stories are not equivalent to use cases and do not necessarily have a one-to-one relationship with them.

**Source:** Sommerville (2016), Chapter 4, §4.3.2, pp. 118–120; Agile Alliance, _User Stories_; IREB (2026), CPRE Foundation Level Syllabus, §3.3, p. 24.

## 2. Use Cases

### 2.1. Definition

A use case describes an interaction between an external actor and a system to achieve a particular objective.

Actors can represent human users, external software systems, or other entities that interact with the system.

Unlike user stories, which provide a brief description of user value, use cases document the interaction in greater detail, including the normal sequence of events and alternative or exceptional situations.

A use case generally identifies:

- **Actor:** Entity initiating or participating in the interaction.
- **Goal:** Result the actor intends to achieve.
- **Preconditions:** Conditions that must be satisfied before execution.
- **Main success scenario:** Normal sequence of interactions.
- **Alternative flows:** Valid variations in the interaction.
- **Exception flows:** Conditions preventing successful completion.
- **Postconditions:** State of the system after execution.

### 2.2. Use Case Diagram

A UML use case diagram represents the functional relationships between actors and the system's use cases.

Consider the university enrollment system:

```mermaid
flowchart LR
    Student["Student"]
    Admin["Academic Administrator"]

    subgraph UEMS["University Enrollment System"]
        UC1(["Enroll in Course"])
        UC2(["View Available Courses"])
        UC3(["View Enrollment Status"])
        UC4(["Manage Course Offerings"])
        UC5(["Generate Enrollment Reports"])
    end

    Student --- UC1
    Student --- UC2
    Student --- UC3

    Admin --- UC4
    Admin --- UC5
```

_Conceptual UML use case representation. Actors are shown as labeled nodes and use cases as ovals._

The diagram provides an overview of system functionality and actor interactions. It does not describe the complete sequence of events; that information belongs in the textual specification of each use case.

### 2.3. Textual Use Case Specification

Use cases are commonly documented using structured templates.

The following example demonstrates how the enrollment operation can be specified.

**Use Case: UC-ENR-01 — Enroll in Course**

|Attribute|Specification|
|---|---|
|Primary actor|Student|
|Objective|Complete enrollment in a selected course.|
|Preconditions|The student is authenticated, the enrollment period is open, and the course is available.|
|Trigger|The student submits an enrollment request.|
|Postconditions|A successful enrollment is recorded and the available capacity is updated.|

**Main Success Scenario**

1. The student accesses the available course catalog.
2. The system displays courses available for enrollment.
3. The student selects a course.
4. The system verifies the student's academic prerequisites.
5. The system verifies available course capacity.
6. The system registers the enrollment.
7. The system displays an enrollment confirmation.

**Alternative and Exception Flows**

|Condition|System response|
|---|---|
|A prerequisite is not satisfied.|The system rejects the request and identifies the unmet prerequisite.|
|The course has reached its capacity.|The system rejects the enrollment and informs the student that no places are available.|
|The student is already enrolled.|The system prevents duplicate enrollment.|

This specification establishes both the normal behavior and relevant exceptional conditions, making it useful for subsequent implementation and test design.

## 3. Acceptance Criteria

### 3.1. Definition

Acceptance criteria are explicit conditions that a requirement, user story, or functionality must satisfy to be considered acceptable.

They establish the observable results expected from the system and provide a basis for evaluating whether the implemented functionality meets stakeholder expectations.

Unlike a user story, which identifies the desired capability and its value, acceptance criteria define the conditions under which that capability is considered successfully implemented.

Good acceptance criteria should be:

- Specific and unambiguous.
- Objectively verifiable.
- Relevant to the stated requirement.
- Consistent with established business rules.
- Sufficient to cover important normal and exceptional conditions.

Acceptance criteria may be written as structured statements, checklists, or scenarios using the Given–When–Then format.

### 3.2. Given–When–Then Format

Given–When–Then is a structured way of expressing scenarios, commonly associated with Behavior-Driven Development (BDD) and Gherkin.

Its three elements are:

| Element | Purpose                                           |
| ------- | ------------------------------------------------- |
| Given   | Establishes the initial context or preconditions. |
| When    | Describes the action or event being evaluated.    |
| Then    | Defines the expected observable result.           |

**Example — Successful Enrollment**

```
Scenario: Student successfully enrolls in a course

Given the student is authenticated
And the enrollment period is open
And the student satisfies all course prerequisites
And the course has available capacity

When the student submits an enrollment request

Then the system shall register the student
And update the available course capacity
And display an enrollment confirmation
```

**Example — Unmet Prerequisites**

```
Scenario: Enrollment rejected due to unmet prerequisites

Given the student is authenticated
And the student has not completed a mandatory prerequisite

When the student submits an enrollment request

Then the system shall reject the request
And identify the unmet prerequisite
And leave the student's enrollment unchanged
```

These scenarios establish conditions that can be reviewed manually or connected to automated tests through tools such as Cucumber.

The Given–When–Then structure describes preconditions, an action, and an observable outcome. It should specify intended behavior rather than internal implementation details.

**Source:** Cucumber, _Gherkin Reference_, sections "Examples" and "Steps"; Agile Alliance, _User Stories_.

## 4. Differences and Relationships

Although these three artifacts are related, they serve different purposes.

|Aspect|User Story|Use Case|Acceptance Criteria|
|---|---|---|---|
|Main purpose|Describe a user need and its value.|Describe interactions between actors and the system.|Define conditions for successful acceptance.|
|Level of detail|Brief.|More detailed.|Specific and verifiable.|
|Main perspective|User.|Actor-system interaction.|Expected system behavior.|
|Typical format|Narrative template.|Structured description and UML models.|Statements, scenarios, or checklists.|
|Primary use|Agile backlog and feature refinement.|Functional analysis and interaction specification.|Verification and acceptance testing.|

These artifacts complement one another rather than representing alternative ways of documenting exactly the same information.

Their relationship can be illustrated through the enrollment example:

```mermaid
flowchart TD
    A["User Story<br/>Student wants to enroll"]
    B["Use Case<br/>Enroll in Course"]
    C["Main Success Scenario"]
    D["Alternative and Exception Flows"]
    E["Acceptance Criteria"]
    F["Verification / Acceptance Tests"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F
```

A user story establishes the objective, the use case elaborates the interaction, and the acceptance criteria establish the conditions against which the resulting functionality can be evaluated.

There is no mandatory one-to-one relationship between these artifacts. A user story can be supported by several scenarios, while a use case can cover multiple related user goals or interaction variations.