## 1. Business Process Modeling

Business Process Modeling is the activity of representing how an organization performs its operations to achieve specific objectives. It describes the activities involved, the order in which they occur, the participants responsible for them, and the decisions or conditions that influence their execution.

A **business process** is a coordinated set of activities that transforms inputs into outputs to achieve an organizational objective.

For example, university enrollment is a business process involving students, academic administrators, enrollment systems, and institutional policies.

In Software Engineering, business process modeling is particularly useful during requirements analysis because it reveals how people and existing systems interact within the environment where the proposed software will operate.

Its main purposes are to:

- Understand and document existing organizational procedures.
- Identify responsibilities and interactions between participants.
- Discover inefficiencies, duplicated activities, and operational bottlenecks.
- Identify activities that can be automated through software.
- Establish system boundaries and derive functional requirements.

**Source:** Sommerville (2016), *Software Engineering*, Chapter 5, §5.1, pp. 143–144.

## 2. Workflows

A workflow represents the ordered progression of activities required to complete a particular process or task.

It describes how work moves between activities, participants, and systems, including the conditions that determine what happens next.

A workflow commonly establishes:

| Element | Purpose |
|---|---|
| Activities | Define the tasks performed. |
| Sequence | Establishes the order of execution. |
| Participants | Identifies who or what performs each activity. |
| Decisions | Determine alternative execution paths. |
| Inputs and outputs | Identify information consumed or produced. |
| Conditions | Establish when an activity or transition is permitted. |

A business process describes the broader organizational objective, while a workflow emphasizes the coordination and progression of the work required to achieve it.

For example, *student enrollment* is a business process. The sequence of checking prerequisites, verifying available places, registering a student, and issuing confirmation constitutes part of its workflow.

### 2.1. As-Is and To-Be Process Models

Business process modeling frequently distinguishes between two representations:

**As-Is model:** Describes how an organization currently performs a process, including existing procedures, participants, systems, and limitations.

**To-Be model:** Describes the proposed or improved process after introducing organizational or technological changes.

This distinction is particularly useful in software projects because it allows engineers to compare existing operations with the processes that the proposed system is expected to support.

```mermaid
flowchart TD
    A["Current Business Process<br/>AS-IS"] --> B["Analyze Problems<br/>and Requirements"]
    B --> C["Proposed Business Process<br/>TO-BE"]
    C --> D["Identify Software<br/>Requirements"]
```

For example, a university may initially manage enrollment through paper forms and manual academic verification. The To-Be model could introduce an online enrollment system with automated prerequisite and capacity checks.

**Source:** Sommerville (2016), Chapter 5, §5.1; OMG BPMN specification, §7.4.

## 3. Business Process Model and Notation (BPMN)

### 3.1. Definition

**Business Process Model and Notation (BPMN)** is a standardized graphical notation developed by the Object Management Group (OMG) for representing business processes.

Its purpose is to provide a common modeling language that can be understood by business stakeholders, requirements engineers, software architects, and technical developers.

BPMN establishes standardized symbols and rules for representing activities, events, decisions, responsibilities, and communication between participants.

Unlike an informal flowchart, BPMN provides defined semantics for its elements, allowing diagrams to represent both simple organizational processes and complex interactions involving multiple participants and systems.

### 3.2. Fundamental BPMN Elements

BPMN organizes its principal notation into several categories. The most important for introductory modeling are Flow Objects, Connecting Objects, Swimlanes, and Data Objects.

#### A. Flow Objects

Flow Objects define the behavior of a business process. BPMN identifies three principal types.

**Events**

Events represent something that happens during a process and influences its execution.

| Event | Representation | Purpose |
|---|---|---|
| Start Event | Single-bordered circle | Indicates where the process begins. |
| Intermediate Event | Double-bordered circle | Represents an event occurring during execution. |
| End Event | Thick-bordered circle | Indicates where a process or execution path ends. |

Events can be triggered by different conditions, including messages, timers, errors, and other occurrences.

**Activities**

Activities represent work performed during a business process.

| Activity | Purpose |
|---|---|
| Task | Represents an individual unit of work that is not decomposed further in the current model. |
| Subprocess | Represents a group of activities that can be modeled in greater detail. |

Activities can be performed by people, software applications, or external services.

**Gateways**

Gateways control the divergence and convergence of process flows. They determine which execution paths are followed and how multiple paths are coordinated.

| Gateway | Symbol | Behavior |
|---|---|---|
| Exclusive (XOR) | Diamond with X | Selects exactly one outgoing path based on a condition. |
| Parallel (AND) | Diamond with + | Activates multiple paths simultaneously or synchronizes incoming paths. |
| Inclusive (OR) | Diamond with circle | Activates one or more outgoing paths according to their conditions. |

For example, a university enrollment process may use an exclusive gateway to determine whether a student satisfies the required prerequisites.

#### B. Connecting Objects

Connecting Objects establish relationships between BPMN elements.

| Element | Representation | Purpose |
|---|---|---|
| Sequence Flow | Solid arrow | Defines the execution order of activities within a process. |
| Message Flow | Dashed arrow with open circle | Represents communication between different participants. |
| Association | Dotted line | Connects additional information or artifacts to process elements. |

An important distinction: sequence flows represent the progression of a process, whereas message flows represent communication between participants. A BPMN sequence flow cannot cross a pool boundary.

#### C. Swimlanes: Pools and Lanes

Swimlanes organize process activities according to the participants or responsibilities involved.

**Pool:** Represents a participant in a collaboration, such as an organization, external system, or independent entity.

**Lane:** Divides a pool into organizational roles, departments, or responsibilities.

For example, a university enrollment process could contain a University pool divided into an Enrollment Office lane and an Enrollment System lane.

#### D. Data Objects

Data Objects represent information consumed or produced during process execution.

For example, an enrollment request may be represented as an input to a validation activity, while an enrollment confirmation represents an output.

BPMN also defines Data Stores, which represent information that persists beyond individual activities, such as a student database.

**Source:** OMG, BPMN 2.0.2, §7.3, pp. 25–27, Table 7.1, and §8.

## 4. BPMN Applied to a University Enrollment Process

Consider the previously studied University Enrollment Management System.

The university wants to formalize its enrollment process, which involves students, academic administrators, and the enrollment application.

The process can be represented through the following activities:

1. The student selects a course and submits an enrollment request.
2. The system receives the request and verifies the student's academic status.
3. The system checks whether mandatory prerequisites have been satisfied.
4. An exclusive gateway determines whether the student is eligible.
5. If eligible, the system checks the course capacity.
6. Another gateway determines whether available places exist.
7. If all conditions are satisfied, enrollment is recorded and confirmation is issued.
8. Otherwise, the student receives an explanation that enrollment cannot proceed.

### 4.1. BPMN Process Representation

The following Mermaid diagram approximates BPMN's pools, activities, gateways, sequence flows, and message flows. Its process logic is the important part; Mermaid's shapes are not a substitute for a fully conformant BPMN drawing.

```mermaid
flowchart LR
    subgraph STUDENT["Pool: Student"]
        direction TB
        S((Start))
        A[Select course]
        B[Submit enrollment request]
        R((Receive response))
        Z(((End)))
        S --> A --> B
        R --> Z
    end

    subgraph UNIVERSITY["Pool: University"]
        direction TB

        subgraph SYS["Lane: Enrollment System"]
            direction TB
            C((Request received))
            D[Validate student status and prerequisites]
            E{"Eligible?"}
            F[Check course capacity]
            G{"Place available?"}
            H[Record enrollment]
            I[Prepare rejection]
            J[Prepare unavailable notice]
            K[Send confirmation]
            L[Send rejection notice]
            M[Send unavailable notice]
            N(((End: Enrolled)))
            O(((End: Not enrolled)))

            C --> D --> E
            E -->|Yes| F --> G
            E -->|No| I --> L --> O
            G -->|Yes| H --> K --> N
            G -->|No| J --> M --> O
        end
    end

    B -.->|Enrollment request| C
    K -.->|Confirmation| R
    L -.->|Rejection| R
    M -.->|Unavailable| R
```

*Modeling note: Solid arrows represent sequence flows within the process; dashed arrows represent messages between participants. Subgraphs approximate BPMN pools and lanes.*

### 4.2. Interpretation

The diagram makes several aspects of the process explicit.

**Responsibilities:** The student initiates the process, while the university's enrollment system performs the validations and records the result.

**Decision logic:** Two exclusive decisions determine whether the student satisfies academic conditions and whether the course has available capacity.

**Alternative execution paths:** The process has distinct outcomes for successful enrollment, unmet prerequisites, and unavailable course places.

**Communication:** The enrollment system communicates its result to the student through confirmation or rejection messages.

This model provides an overview of the organizational procedure and helps identify which activities should be automated through the proposed software system.

## 5. Business Process Modeling and Software Requirements

Business process models are particularly valuable during requirements engineering because they connect organizational procedures with the proposed software functionality.

| Process modeling element | Requirements engineering contribution |
|---|---|
| Activities | Identifies potential system functions and human tasks. |
| Participants and lanes | Identifies actors, responsibilities, and access requirements. |
| Gateways | Reveals business rules and conditional system behavior. |
| Events | Identifies triggers, notifications, and exceptional conditions. |
| Data objects | Reveals information inputs, outputs, and data requirements. |
| Message flows | Identifies communication and integration requirements. |

For example, the gateway `Eligible?` leads to a functional requirement:

> The system shall verify that the student's academic record satisfies all mandatory prerequisites before accepting an enrollment request.

The process model therefore helps translate organizational behavior into formal software requirements.

It is also important to distinguish a business process model from a software architecture diagram: the former describes organizational work and its flow, while the latter describes the internal technical organization of a software system.

## 6. BPMN Modeling Tools

BPMN diagrams are normally created with dedicated modeling software that supports the standardized notation.

Two useful tools are:

- **Camunda Modeler:** Supports BPMN diagram creation and provides modeling capabilities for executable process definitions. [Official documentation](https://docs.camunda.io/docs/components/modeler/bpmn/bpmn-primer/).
- **Bizagi Modeler:** Provides graphical business process modeling using BPMN notation. [Official website](https://www.bizagi.com/platform/modeler).

Mermaid remains useful for the conceptual diagrams in your Obsidian notes, but when producing formal BPMN specifications, use a BPMN-compliant modeling tool.

---