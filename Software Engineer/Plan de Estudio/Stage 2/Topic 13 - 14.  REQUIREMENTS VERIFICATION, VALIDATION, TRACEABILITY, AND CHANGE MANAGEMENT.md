## 1. Requirements Verification and Validation

Requirements Verification and Validation (V&V) are activities used to evaluate the quality and correctness of documented requirements before and during software development.

Although the terms are closely related, they address different questions:

- **Verification:** Are the requirements specified correctly?
- **Validation:** Are these the correct requirements for the system that stakeholders actually need?

### 1.1. Requirements Verification

Requirements verification examines individual requirements and the requirements specification as a whole to determine whether they satisfy established quality criteria.

The objective is to ensure that requirements are properly documented and suitable for subsequent engineering activities.

Important verification criteria include:

|Criterion|What is examined?|
|---|---|
|Correctness|Whether statements accurately express their intended meaning.|
|Completeness|Whether sufficient information is provided to understand each requirement and whether the specification covers the required system behavior.|
|Consistency|Whether requirements contradict one another.|
|Unambiguity|Whether each requirement has a single, understandable interpretation.|
|Feasibility|Whether requirements can be implemented within available technical and organizational constraints.|
|Verifiability|Whether objective evidence can demonstrate that each requirement has been satisfied.|
|Traceability|Whether requirements can be associated with their sources and related engineering artifacts.|

For example, consider the following requirement:

> The system shall process enrollment requests quickly.

This requirement is poorly specified because _quickly_ has no measurable meaning.

A verified formulation would be:

> The system shall process 95% of valid enrollment requests within two seconds under the specified normal operating workload.

The second formulation establishes a measurable condition that can be examined and tested.

### 1.2. Requirements Validation

Requirements validation determines whether the documented requirements represent the actual needs, expectations, and intended objectives of stakeholders.

A specification can be technically consistent, complete, and unambiguous while still describing the wrong system.

For example, a university might request an enrollment application that allows students to select courses. The requirements document could describe this functionality perfectly, yet fail to include the university's mandatory academic prerequisite rules.

The specification would be technically well-written but incomplete in relation to the institution's actual needs.

Sommerville (2016), §4.5, pp. 129–130, identifies five principal validation checks:

|Validation check|Purpose|
|---|---|
|Validity checks|Confirm that requirements reflect actual stakeholder needs.|
|Consistency checks|Detect conflicting requirements.|
|Completeness checks|Identify missing functionality or constraints.|
|Realism checks|Determine whether requirements are achievable within available technology, budget, and schedule.|
|Verifiability checks|Confirm that requirements can be objectively evaluated.|

Notice that some checks overlap with requirements verification. This is normal: the two activities are complementary, and their classifications can vary between engineering standards and methodologies.

### 1.3. Verification and Validation Techniques

Three particularly important techniques are identified by Sommerville.

**Requirements reviews**

A group of stakeholders, developers, and other relevant specialists systematically examines the specification to identify ambiguities, omissions, inconsistencies, and incorrect statements.

**Prototyping**

An executable model or preliminary interface is developed so stakeholders can examine proposed functionality and provide feedback before the complete system is implemented.

**Test-case generation**

Test cases are derived from requirements to establish whether their expected behavior can actually be verified. Difficulties in designing meaningful tests frequently reveal incomplete or ambiguous requirements.

These techniques can be combined within the same project.

### 1.4. V&V Process

```mermaid
flowchart TD
    A["Documented Requirements"]
    B["Requirements Verification"]
    C["Requirements Validation"]
    D{"Requirements Approved?"}
    E["Approved Requirements Baseline"]
    F["Identify and Correct Problems"]

    A --> B --> C --> D
    D -->|"Yes"| E
    D -->|"No"| F
    F --> B
```

Requirements verification and validation are not necessarily isolated phases. They can be repeated as requirements evolve and new information becomes available.

**Source:** Sommerville (2016), Chapter 4, §4.5, pp. 129–130; ISO/IEC/IEEE 29148:2018, §§3.1.25–3.1.26.

## 2. Requirements Traceability

### 2.1. Definition

Requirements traceability is the ability to establish and maintain documented relationships between requirements and the other elements of a software project.

These relationships can connect requirements to their original sources, stakeholder needs, higher-level requirements, architectural decisions, implementation components, and verification procedures.

Its primary purpose is to ensure that every implemented system capability has a justified origin and that every approved requirement is addressed throughout development.

Traceability is particularly important when dealing with large systems, multiple development teams, complex dependencies, and frequent changes.

### 2.2. Forward and Backward Traceability

Two principal directions are distinguished.

**Forward traceability** follows a requirement toward the design, implementation, and tests responsible for satisfying it.

Its purpose is to establish that all approved requirements have been addressed.

**Backward traceability** follows an implementation component or lower-level requirement toward its originating requirement or stakeholder need.

Its purpose is to establish that implemented functionality is justified and that unnecessary features have not been introduced.

|Direction|Main question|
|---|---|
|Forward|Has this requirement been designed, implemented, and tested?|
|Backward|Why does this component or functionality exist? Which requirement justifies it?|

Bidirectional traceability combines both directions and helps identify two important problems:

- **Unimplemented requirements:** Approved requirements that have no corresponding design, implementation, or verification artifact.
- **Orphan artifacts:** Design elements, code components, or tests that cannot be associated with an approved requirement or justified engineering decision.

NASA's Software Engineering Handbook, SWE-052, emphasizes maintaining bidirectional traceability between requirements, design, implementation, and verification artifacts according to the applicable project classification.

### 2.3. Requirements Traceability Matrix (RTM)

A Requirements Traceability Matrix is a structured artifact used to record relationships between requirements and other project elements.

A simplified example:

|Requirement ID|Source|Design component|Implementation|Test case|
|---|---|---|---|---|
|UEMS-FR-001|Student registration need|Authentication module|AuthService|TC-001|
|UEMS-FR-002|Course consultation need|Course module|CourseService|TC-002|
|UEMS-FR-003|Academic prerequisite rules|Enrollment module|EnrollmentService|TC-003|
|UEMS-NFR-001|Performance requirement|Application architecture|Performance configuration|TC-004|

The matrix can be extended with additional columns for priority, verification status, parent requirements, change requests, and other relevant metadata.

It should be maintained throughout the software lifecycle rather than created only at the end of development.

### 2.4. Traceability Structure

```mermaid
flowchart TD
    A["Business Objectives"]
    B["Stakeholder Requirements"]
    C["System Requirements"]
    D["Software Requirements"]
    E["Software Architecture and Design"]
    F["Source Code"]
    G["Verification and Test Cases"]

    A <--> B
    B <--> C
    C <--> D
    D <--> E
    E <--> F
    D <--> G
```

The relationships are bidirectional: requirements can be traced toward their implementation, while design and implementation artifacts can be traced back to their justification.

**Source:** Sommerville (2016), Chapter 4, §4.6.1, pp. 132–133; ISO/IEC/IEEE 29148:2018, §§3.1.23–3.1.24; NASA Software Engineering Handbook, SWE-052.

## 3. Requirements Change Management

### 3.1. Why Requirements Change

Requirements are not necessarily stable throughout the software lifecycle.

As stakeholders gain experience with the system, their understanding of the problem may change. Organizations also evolve, technologies become outdated, new regulations are introduced, and operational conditions may require additional functionality.

Sommerville (2016), §4.6, pp. 130–132, identifies several reasons for requirements evolution:

- Changes in business priorities and organizational procedures.
- New or modified stakeholder expectations.
- Technological and environmental changes.
- New legal or regulatory obligations.
- Errors, omissions, or misunderstandings discovered in previously documented requirements.

Requirements changes are therefore a normal part of software development. The engineering challenge is to manage them without compromising system consistency, project objectives, or product quality.

### 3.2. Requirements Baseline

A requirements baseline is an approved and controlled version of the requirements specification that serves as the reference for subsequent development and change management.

After a baseline is established, modifications must be recorded and evaluated through the project's change management process.

A baseline does not mean that requirements can never change. It means that changes must be controlled rather than introduced informally.

### 3.3. Change Request

A change request is a formally recorded proposal to modify an existing requirement, introduce a new requirement, or remove an approved requirement.

A change request typically contains:

|Field|Description|
|---|---|
|Change ID|Unique identification of the proposed modification.|
|Requester|Person or organization proposing the change.|
|Date|Date on which the request was submitted.|
|Description|Explanation of the requested modification.|
|Justification|Reason or business need supporting the request.|
|Affected requirements|Requirements that may be modified or influenced.|
|Impact analysis|Estimated technical, economic, and scheduling consequences.|
|Decision|Approved, rejected, or deferred.|
|Status|Current state of the change request.|

### 3.4. Change Management Process

Sommerville describes three principal stages of requirements change management.

**1. Problem Analysis and Change Specification**

The proposed change is examined to determine whether it represents a legitimate problem or justified new requirement.

The request is clarified when necessary, and its intended result is documented.

**2. Change Analysis and Costing**

The development team evaluates the impact of the proposed modification.

This involves examining affected requirements, dependencies, architecture, interfaces, implementation components, test cases, documentation, development effort, and project schedule.

Traceability is particularly important because it helps identify the elements affected by the change.

**3. Change Implementation**

Once approved, the modification is introduced into the requirements baseline and the affected engineering artifacts are updated.

The modified system must undergo the appropriate verification and validation activities to ensure that the change has been implemented correctly and has not introduced additional defects.

### 3.5. Change Management Diagram

```mermaid
flowchart TD
    A["Change Request Submitted"]
    B["Problem Analysis and Specification"]
    C["Impact Analysis and Cost Estimation"]
    D{"Change Approved?"}
    E["Reject or Defer Request"]
    F["Update Requirements Baseline"]
    G["Modify Design and Implementation"]
    H["Update Tests and Documentation"]
    I["Verify and Validate Changes"]
    J["Updated System and Traceability Records"]

    A --> B --> C --> D
    D -->|"No"| E
    D -->|"Yes"| F
    F --> G --> H --> I --> J
```

### 3.6. Change Control Board (CCB)

In projects requiring formal change control, a Change Control Board (CCB) is responsible for reviewing and deciding on proposed modifications.

Its members may represent project management, engineering, quality assurance, customers, and other stakeholders.

The board evaluates whether the benefits of a proposed change justify its cost, risk, and potential impact on the project.

Not every organization requires a formal CCB. Smaller or Agile projects may use a Product Owner, project manager, or another designated authority to evaluate and prioritize changes.

The essential requirement is that modifications remain controlled, justified, and properly documented.

**Source:** Sommerville (2016), Chapter 4, §§4.6–4.6.2, pp. 130–134; NASA Software Engineering Handbook, SWE-053, _Manage Requirements Changes_.

## 4. Relationship Between V&V, Traceability, and Change Management

These three activities form an interconnected requirements management mechanism.

Verification and validation establish whether requirements are correctly documented and represent the intended system.

Traceability maintains the relationships between requirements and the technical elements responsible for satisfying them.

Change management uses those relationships to evaluate the consequences of modifications and control their implementation.

Consider a university that decides to introduce a new requirement allowing students to withdraw from enrolled courses.

The proposed modification affects more than one requirement. It may influence academic rules, enrollment records, course capacity, administrative reports, database relationships, and existing test cases.

Without traceability, identifying every affected component becomes significantly more difficult.

With an updated traceability matrix, the development team can identify the affected artifacts, evaluate the consequences, approve the change, and revise the appropriate project documentation.

```mermaid
flowchart TD
    A["Requirements Documentation"]
    B["Verification and Validation"]
    C["Approved Requirements Baseline"]
    D["Requirements Traceability"]
    E["Change Request"]
    F["Impact Analysis"]
    G["Change Approval"]
    H["Implementation and Documentation Updates"]
    I["Re-verification and Re-validation"]

    A --> B --> C --> D
    D --> E --> F --> G
    G --> H --> I
    I --> C
```

**Source:** Sommerville (2016), Chapter 4, §§4.5–4.6, pp. 129–134; NASA SWE-052 and SWE-053.