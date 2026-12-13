---
tags:
  - structural
  - behavioral
  - interactional
---
## 1. Introduction

UML provides different diagram types because a software system has multiple dimensions that cannot be adequately represented through a single model.

Its internal structure, interactions, execution flow, object states, components, and deployment environment require different representations.

The Object Management Group (OMG), in the UML 2.5.1 specification, defines **14 diagram types**, organized into two principal categories:

- **Structural diagrams:** Represent the static organization of a system, including its elements, properties, and relationships.
- **Behavioral diagrams:** Represent the dynamic behavior of a system, including activities, interactions, and state transitions.

Interaction diagrams form a specialized subgroup within behavioral diagrams.

The distinction is important because each diagram addresses a different engineering question. Choosing the appropriate diagram depends on what aspect of the system needs to be analyzed or communicated.

## 2. Official Classification of UML Diagrams

```mermaid
flowchart TD
    A["UML DIAGRAMS"]

    A --> B["STRUCTURAL DIAGRAMS"]
    A --> C["BEHAVIORAL DIAGRAMS"]

    B --> B1["Class Diagram"]
    B --> B2["Object Diagram"]
    B --> B3["Package Diagram"]
    B --> B4["Component Diagram"]
    B --> B5["Composite Structure Diagram"]
    B --> B6["Deployment Diagram"]
    B --> B7["Profile Diagram"]

    C --> C1["Use Case Diagram"]
    C --> C2["Activity Diagram"]
    C --> C3["State Machine Diagram"]
    C --> D["INTERACTION DIAGRAMS"]

    D --> D1["Sequence Diagram"]
    D --> D2["Communication Diagram"]
    D --> D3["Interaction Overview Diagram"]
    D --> D4["Timing Diagram"]
```

## 3. Structural UML Diagrams

Structural diagrams describe how a system is organized. They focus on its components, classes, objects, interfaces, and relationships.

| Diagram | Purpose |
|---|---|
| **Class Diagram** | Represents classes, attributes, operations, and relationships. |
| **Object Diagram** | Represents specific object instances and their relationships at a particular moment. |
| **Package Diagram** | Organizes model elements into logical packages and describes dependencies. |
| **Component Diagram** | Represents software components, interfaces, and dependencies. |
| **Composite Structure Diagram** | Describes the internal organization of a classifier or component, including parts, ports, and connectors. |
| **Deployment Diagram** | Represents computational nodes, execution environments, and the physical deployment of software artifacts. |
| **Profile Diagram** | Defines extensions to UML through stereotypes, tagged values, and constraints. |

### 3.1. Understanding the Main Structural Diagrams

#### Class Diagram

**Primary purpose:** Represent the static logical structure of a system through classes, their attributes, operations, and relationships.

The class diagram is one of the most important diagrams in object-oriented software engineering.

For example, a university enrollment system contains `Student`, `CourseOffering`, and `Enrollment` classes.

```mermaid
classDiagram
    class Student {
        -studentId: String
        -fullName: String
        -email: String
        +requestEnrollment(): Boolean
    }

    class CourseOffering {
        -offeringId: String
        -capacity: Integer
        +hasAvailableCapacity(): Boolean
    }

    class Enrollment {
        -enrollmentId: String
        -enrollmentDate: Date
        -status: String
        +confirm(): void
        +cancel(): void
    }

    Student "1" --> "0..*" Enrollment : submits
    CourseOffering "1" --> "0..*" Enrollment : receives
```

The diagram establishes that one student can have multiple enrollment records and that each enrollment refers to one specific course offering.

It does not describe the sequence in which an enrollment operation occurs. That information belongs in behavioral and interaction diagrams.

**When to use it:** Domain modeling, object-oriented analysis, logical design, and documentation of structural relationships.
#### Object Diagram

**Primary purpose:** Represent specific instances of classifiers and the links between them at a particular moment.

While a class diagram describes general types and their possible relationships, an object diagram shows concrete instances of those types.

Consider the distinction:

- `Student` is a class.
- `student01 : Student` is a particular object.
- `Enrollment` is a class.
- `enrollment15 : Enrollment` is a particular enrollment record.

An object diagram can display the actual values assigned to an object's attributes and the links that exist between individual instances.

**Example:**

```mermaid
flowchart LR
    S["student01 : Student<br/>studentId = 1001<br/>name = Alice"]

    E["enrollment15 : Enrollment<br/>status = Confirmed<br/>grade = 8.5"]

    C["offering03 : CourseOffering<br/>course = SE101<br/>capacity = 40"]

    S --- E
    E --- C
```

The diagram represents a particular configuration: Alice has a confirmed enrollment in the specified course offering.

Object diagrams are useful for illustrating concrete configurations, understanding complex relationships, and examining example instances of a structural model.

**When to use it:** Illustrating concrete instances, checking structural configurations, and representing a particular arrangement of objects.

#### Package Diagram

**Primary purpose:** Organize model elements into logical groups and describe dependencies between those groups.

A package provides a namespace and organizational container for related model elements.

For example, UEMS might be divided into packages according to its principal responsibilities:

```mermaid
flowchart TD
    A["University Enrollment System"]

    A --> B["User Management"]
    A --> C["Academic Management"]
    A --> D["Enrollment Management"]
    A --> E["Reporting"]

    D -.-> C
    D -.-> B
    E -.-> D
```

The diagram communicates that Enrollment Management depends on Academic Management and User Management, while Reporting depends on Enrollment Management.

A dependency indicates that changes in one package may affect elements that rely on it.

A package is a logical organization mechanism. It does not necessarily correspond to a physical folder, executable module, or independently deployable software component.

**When to use it:** Organizing large models, establishing architectural layers, and documenting dependencies between logical modules.

#### Component Diagram

**Primary purpose:** Represent the modular organization of software through components, interfaces, and dependencies.

A component represents a modular and replaceable part of a system that encapsulates its implementation and exposes defined interfaces.

Component diagrams operate at a higher level of abstraction than class diagrams.

A class diagram describes individual software types and their relationships. A component diagram describes larger functional units and how they cooperate.

Two important concepts are:

- **Provided interfaces:** Services or operations that a component offers to other components.
- **Required interfaces:** Services or operations that a component needs from other components.

**Example:**

```mermaid
flowchart TD
    UI["Presentation Component"]
    AUTH["Authentication Component"]
    ENR["Enrollment Component"]
    ACAD["Academic Management Component"]
    DB["Database Component"]

    UI --> AUTH
    UI --> ENR
    ENR --> ACAD
    ENR --> DB
    AUTH --> DB
    ACAD --> DB
```

This represents the modular organization of UEMS and the dependencies between its major components.

The Mermaid diagram is a simplified dependency representation rather than a complete UML component diagram.

**When to use it:** Architectural decomposition, definition of module boundaries, interface specification, and analysis of software dependencies.

#### Composite Structure Diagram

**Primary purpose:** Describe the internal organization of a classifier or component, including its constituent parts, ports, connectors, and collaborations.

A composite structure diagram provides a more detailed internal perspective than a component diagram.

For example, an `EnrollmentService` component may contain internal parts responsible for prerequisite validation, capacity verification, and enrollment persistence.

Its principal elements include:

| Element | Meaning |
|---|---|
| Structured classifier | The element whose internal organization is represented. |
| Part | An internal component or property belonging to the structure. |
| Port | An interaction point through which the structure communicates. |
| Connector | Connects parts and ports to establish communication pathways. |
| Collaboration | Describes how participating elements work together. |

**When to use it:** Detailed internal architectural analysis, complex components, and systems where internal collaboration needs explicit documentation.
#### Deployment Diagram

**Primary purpose:** Represent the physical or execution infrastructure on which software artifacts are deployed.

A deployment diagram describes the relationship between software artifacts and the computational resources responsible for executing them.

Its principal elements include:

| Element | Meaning |
|---|---|
| Node | A computational resource or execution environment. |
| Device | A physical computational resource. |
| Execution environment | A software environment in which artifacts execute. |
| Artifact | A physical software deliverable, such as an executable or library. |
| Communication path | Represents communication between nodes. |

**Example — UEMS deployment:**

```mermaid
flowchart TD
    USER["Student / Administrator"]
    WEB["Web Browser"]
    SERVER["Application Server"]
    RUNTIME["Application Runtime"]
    DB["Database Server"]
    DATABASE["UEMS Database"]

    USER --> WEB
    WEB -->|"HTTPS"| SERVER
    SERVER --> RUNTIME
    RUNTIME -->|"SQL connection"| DB
    DB --> DATABASE
```

This is a conceptual deployment representation. A formal UML deployment diagram uses node, device, execution-environment, and artifact notation.

The deployment diagram differs from a component diagram because it describes where software executes rather than how software functionality is divided into modules.

**When to use it:** Infrastructure design, deployment planning, distributed systems, and documentation of execution environments.

#### Profile Diagram

**Primary purpose:** Define specialized UML extensions for particular domains, technologies, or modeling requirements.

A UML profile allows the modeling language to be customized without replacing its fundamental metamodel.

Profiles introduce:

- **Stereotypes:** Extend existing UML metaclasses with specialized meaning.
- **Tagged values:** Associate additional information with stereotyped elements.
- **Constraints:** Specify conditions that must hold for the extended modeling elements.

Example:

```text
«entity»
Student

«repository»
StudentRepository

«service»
EnrollmentService
```

These stereotypes establish additional modeling conventions for the organization. They do not automatically create new UML metaclasses.

Profile diagrams are used when standard UML notation needs to be adapted to a particular technological or organizational context.

**When to use it:** Domain-specific modeling, specialized UML extensions, and organizational modeling conventions.

### 3.2. Summary of Structural Diagrams

| Diagram | Central question |
|---|---|
| Class | Which classes exist and how are they related? |
| Object | Which specific instances and links exist? |
| Package | How is the model organized into logical groups? |
| Component | Which major software modules exist and how do they connect? |
| Composite Structure | How is a component internally organized? |
| Deployment | Where and on what infrastructure does the software execute? |
| Profile | How can UML be specialized for a particular domain? |

## 4. Behavioral UML Diagrams

Behavioral diagrams describe how a system executes and reacts to different conditions.

### 4.1. Use Case Diagram

**Primary purpose:** Represent the functional services offered by a system from the perspective of its external actors.

A use case diagram describes interactions between a system and external entities called actors. Actors may represent human users, other software systems, or external devices.

Its principal elements are:

| Element | Purpose |
|---|---|
| Actor | External entity interacting with the system. |
| Use case | Service or goal supported by the system. |
| System boundary | Defines the scope of the modeled system. |
| Association | Connects actors with use cases. |
| Include | Represents mandatory reuse of another use case's behavior. |
| Extend | Represents conditional or optional extension of another use case. |
| Generalization | Represents specialization between actors or use cases. |

**Example — UEMS:**

```mermaid
flowchart LR
    S["Student"]
    A["Academic Administrator"]

    subgraph UEMS["University Enrollment System"]
        UC1(["Enroll in Course"])
        UC2(["View Available Courses"])
        UC3(["View Enrollment Status"])
        UC4(["Manage Course Offerings"])
        UC5(["Generate Reports"])
    end

    S --- UC1
    S --- UC2
    S --- UC3

    A --- UC4
    A --- UC5
```

The diagram describes which external actors interact with which system functions. It does not describe the internal implementation or chronological sequence of operations.

**When to use it:** Defining system scope, identifying actors, and documenting functional requirements.

#### Activity Diagram

**Primary purpose:** Represent workflows, sequences of actions, decisions, and concurrent execution within a system or process.

Its principal elements include:

| Element | Purpose |
|---|---|
| Initial node | Beginning of an activity. |
| Action | Executable unit of work. |
| Control flow | Establishes execution order. |
| Decision node | Selects a path according to a condition. |
| Merge node | Combines alternative paths. |
| Fork node | Divides execution into concurrent flows. |
| Join node | Synchronizes concurrent flows. |
| Final node | Terminates an activity or flow. |

**Example — Enrollment workflow:**

```mermaid
flowchart TD
    A([Start]) --> B["Select Course"]
    B --> C["Submit Enrollment Request"]
    C --> D["Validate Student Eligibility"]

    D --> E{"Prerequisites satisfied?"}

    E -->|No| F["Reject Enrollment"]
    E -->|Yes| G["Check Course Capacity"]

    G --> H{"Available places?"}

    H -->|No| F
    H -->|Yes| I["Register Enrollment"]

    I --> J["Generate Confirmation"]
    F --> K["Display Reason"]
    J --> L([End])
    K --> L
```

Activity diagrams can also represent concurrent operations.

```mermaid
flowchart TD
    A["Enrollment Confirmed"]
    B["Send Student Notification"]
    C["Record Audit Event"]
    D["Update Academic Summary"]
    E["Continue After All Operations"]

    A --> F{{"Fork"}}
    F --> B
    F --> C
    F --> D

    B --> G{{"Join"}}
    C --> G
    D --> G

    G --> E
```

**When to use it:** Workflows, algorithms, business procedures, conditional behavior, and parallel execution.

#### State Machine Diagram

**Primary purpose:** Describe the lifecycle of an object or system element through its states and the events that cause transitions between them.

Its principal elements include:

| Element | Purpose |
|---|---|
| State | Condition or situation of an object. |
| Initial pseudostate | Starting point of the state machine. |
| Transition | Movement from one state to another. |
| Trigger | Event initiating a transition. |
| Guard condition | Boolean condition required for a transition. |
| Effect | Behavior executed during a transition. |
| Final state | Termination of the state machine's behavior. |

**Example — Enrollment lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: Submit request
    Submitted --> Confirmed: Validation successful
    Submitted --> Rejected: Validation failed
    Confirmed --> Cancelled: Authorized cancellation
    Rejected --> [*]
    Cancelled --> [*]
```

The diagram defines the possible states of an enrollment record and the events that cause transitions.

**When to use it:** Modeling the lifecycle of orders, payments, enrollment records, accounts, tickets, and other entities with event-dependent behavior.

### 4.2. Summary of Behavioral Diagrams

| Diagram | Central question |
|---|---|
| Use Case | What services does the system provide to its actors? |
| Activity | Which actions are executed, and in what order? |
| State Machine | What states can an object occupy, and what events cause transitions? |

## 5. Interaction UML Diagrams

Interaction diagrams are a specialized category of behavioral diagrams. They describe how actors, objects, and other participants communicate during system execution.

### 5.1. Sequence Diagram

**Primary purpose:** Represent the chronological order of messages exchanged between actors, objects, or system components.

Its principal elements include lifelines, messages, activations, return messages, and combined fragments.

**Example — Course enrollment:**

```mermaid
sequenceDiagram
    actor Student
    participant UI as Enrollment Interface
    participant Service as Enrollment Service
    participant Academic as Academic Service
    participant Course as Course Offering
    participant DB as Database

    Student->>UI: Request enrollment
    UI->>Service: enroll(studentId, offeringId)

    Service->>Academic: checkPrerequisites()
    Academic-->>Service: Prerequisites satisfied

    Service->>Course: reservePlace()
    Course-->>Service: Place reserved

    Service->>DB: saveEnrollment()
    DB-->>Service: Record saved

    Service-->>UI: Enrollment confirmed
    UI-->>Student: Display confirmation
```

The vertical direction represents time, while horizontal arrows represent messages exchanged between participants.

**When to use it:** Detailed interaction scenarios, API communication, service calls, and message ordering.

### 5.2. Communication Diagram

**Primary purpose:** Represent interactions between participants while emphasizing their structural relationships and communication links.

Unlike sequence diagrams, communication diagrams emphasize how participants are connected. Messages are numbered to indicate their logical order.

**Example:**

```mermaid
flowchart TD
    S["student : Student"]
    UI["interface : EnrollmentUI"]
    ES["service : EnrollmentService"]
    AS["academic : AcademicService"]
    DB["database : EnrollmentDB"]

    S -->|"1: requestEnrollment()"| UI
    UI -->|"1.1: enroll()"| ES
    ES -->|"1.2: validatePrerequisites()"| AS
    ES -->|"1.3: saveEnrollment()"| DB
```

This Mermaid representation is conceptual. A formal UML communication diagram uses object or lifeline notation, links, and numbered messages.

**When to use it:** Examining collaboration, communication relationships, and dependencies between participating objects.

### 5.3. Interaction Overview Diagram

**Primary purpose:** Represent the high-level control flow connecting multiple interactions.

An interaction overview diagram combines concepts from activity diagrams and interaction modeling. It organizes interaction scenarios into a larger process.

For example, university registration could involve authentication, prerequisite validation, payment verification, and enrollment confirmation.

**Simplified example:**

```mermaid
flowchart TD
    A([Start])
    B["Authentication Interaction"]
    C{"Authentication successful?"}
    D["Enrollment Validation Interaction"]
    E["Payment Interaction"]
    F["Enrollment Confirmation Interaction"]
    G([End])
    H["Terminate Process"]

    A --> B --> C
    C -->|Yes| D --> E --> F --> G
    C -->|No| H
```

This is a conceptual flow representation rather than complete formal UML interaction-overview notation.

**When to use it:** Coordinating multiple interaction scenarios and presenting complex processes at a high level.

### 5.4. Timing Diagram

**Primary purpose:** Represent changes in states or values in relation to an explicit time axis.

Timing diagrams are particularly relevant when precise temporal behavior is essential.

For example, an authentication system may generate a verification code that remains valid for 120 seconds. The system must reject the code once its validity period expires.

```mermaid
flowchart LR
    A["Code Generated<br/>t = 0"]
    B["Code Valid<br/>0–120 seconds"]
    C["Expiration<br/>t = 120 s"]
    D["Code Invalid"]

    A --> B --> C --> D
```

This is a conceptual timeline rather than formal UML timing notation. A genuine UML timing diagram represents states or values along an explicit time axis.

**When to use it:** Analyzing time-dependent behavior, durations, deadlines, synchronization, and temporal constraints.

### 5.5. Summary of Interaction Diagrams

| Diagram | Primary emphasis | Appropriate question |
|---|---|---|
| Sequence | Chronological messages | In which order do participants communicate? |
| Communication | Collaboration and connectivity | Which participants communicate and how? |
| Interaction Overview | Interaction control flow | How are multiple interactions organized? |
| Timing | Temporal behavior | When do states change, and how long do they remain valid? |

## 6. Selecting the Appropriate UML Diagram

The selection of a diagram should begin with the engineering question being investigated.

| Engineering activity    | Recommended diagrams                    | Purpose                                                       |
| ----------------------- | --------------------------------------- | ------------------------------------------------------------- |
| Requirements analysis   | Use Case, Activity                      | Identify system functionality and workflows.                  |
| Domain modeling         | Class                                   | Represent domain concepts and relationships.                  |
| Object-oriented design  | Class, Sequence, State Machine          | Define structure, interactions, and behavior.                 |
| Software architecture   | Package, Component, Composite Structure | Organize modules and establish their interfaces.              |
| Implementation analysis | Class, Sequence, Activity               | Support detailed design and behavior specification.           |
| Infrastructure design   | Deployment                              | Describe execution environments and deployment relationships. |

### 6.1. Diagram Selection Decision Model

```mermaid
flowchart TD
    A{"What aspect of the system<br/>must be modeled?"}

    A -->|"Structure"| B{"What structural information?"}
    A -->|"Behavior"| C{"What behavioral information?"}

    B -->|"Classes and relationships"| D["Class Diagram"]
    B -->|"Object instances"| E["Object Diagram"]
    B -->|"Logical organization"| F["Package Diagram"]
    B -->|"Software modules"| G["Component Diagram"]
    B -->|"Internal component structure"| H["Composite Structure Diagram"]
    B -->|"Execution infrastructure"| I["Deployment Diagram"]
    B -->|"UML extensions"| J["Profile Diagram"]

    C -->|"Actors and functionality"| K["Use Case Diagram"]
    C -->|"Workflows"| L["Activity Diagram"]
    C -->|"States and transitions"| M["State Machine Diagram"]
    C -->|"Interactions"| N{"Interaction perspective?"}

    N -->|"Chronological messages"| O["Sequence Diagram"]
    N -->|"Participant relationships"| P["Communication Diagram"]
    N -->|"Multiple interactions"| Q["Interaction Overview Diagram"]
    N -->|"Temporal constraints"| R["Timing Diagram"]
```

### 6.2. Important Distinctions

Several diagram pairs are frequently confused:

**Class vs. Object:** Class diagrams describe general types; object diagrams represent specific instances.

**Component vs. Deployment:** Component diagrams describe software organization; deployment diagrams describe execution infrastructure.

**Activity vs. State Machine:** Activity diagrams describe processes; state machine diagrams describe state-dependent behavior.

**Use Case vs. Sequence:** Use case diagrams describe system goals; sequence diagrams describe interaction execution.

**Sequence vs. Communication:** Sequence diagrams emphasize message order; communication diagrams emphasize participant relationships.

**UML Activity vs. BPMN:** UML activity diagrams describe behavior and workflows, while BPMN specializes in business process modeling and collaboration.

## 7. Applying UML Selection to UEMS

For the University Enrollment Management System, the following selection provides a reasonable modeling strategy:

| Modeling objective | Diagram |
|---|---|
| Identify student and administrator functionality. | Use Case |
| Represent the enrollment workflow. | Activity |
| Define students, courses, and enrollment structures. | Class |
| Illustrate specific enrollment records. | Object |
| Model interactions between services during enrollment. | Sequence |
| Represent the lifecycle of enrollment records. | State Machine |
| Organize software modules. | Package |
| Describe software components and interfaces. | Component |
| Represent the internal structure of the enrollment service. | Composite Structure |
| Document application and database deployment. | Deployment |

Not every project requires all fourteen diagram types. The selection depends on system complexity, documentation requirements, development objectives, and the information that needs to be communicated.

A good UML model is not necessarily the most extensive one. Its value comes from representing relevant information accurately and consistently.

