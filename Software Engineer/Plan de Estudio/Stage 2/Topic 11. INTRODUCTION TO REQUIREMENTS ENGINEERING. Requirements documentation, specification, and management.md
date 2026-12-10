## 1. Requirements Engineering

Requirements Engineering (RE) is the discipline concerned with discovering, analyzing, documenting, validating, and managing the requirements of a software system.

Its purpose is to establish an accurate and agreed description of what must be developed, including the system's expected functionality, quality attributes, operational conditions, and constraints.

Requirements Engineering connects stakeholder expectations with the technical activities performed by software engineers. Its output provides the foundation for software design, implementation, verification, and acceptance.

Four fundamental activities define the discipline:

|Activity|Principal responsibility|
|---|---|
|Requirements elicitation|Discover stakeholder needs and system expectations.|
|Requirements analysis|Examine feasibility, dependencies, conflicts, and priorities.|
|Requirements specification|Document requirements in a structured and precise manner.|
|Requirements validation|Confirm that documented requirements accurately represent stakeholder needs.|

**Requirements management** operates across these activities, controlling modifications, maintaining traceability, and preserving the consistency of approved requirements.

The principal focus of this expanded lesson is requirements specification: the transformation of collected and analyzed information into formal engineering documentation.

**Source:** Sommerville (2016), _Software Engineering_, Chapter 4, §§4.2–4.5, pp. 111–129.

## 2. Requirements Specification and Documentation

### 2.1. Definition

Requirements specification is the process of formally documenting user and system requirements in an organized information artifact.

The resulting document must communicate the required system behavior and the conditions under which the system must operate.

According to Sommerville (§4.4, pp. 120–121), requirements specification is the process of writing user and system requirements into a requirements document. Ideally, these requirements should be clear, unambiguous, understandable, complete, and consistent.

Documentation is essential because requirements must be interpreted by different participants throughout the software lifecycle.

|Participant|Use of requirements documentation|
|---|---|
|Customers and stakeholders|Confirm that the documented system corresponds to their expectations.|
|Project managers|Establish project scope, estimate costs, and organize development.|
|Software architects and developers|Determine what the system must implement.|
|Test engineers|Derive test cases and verification procedures.|
|Maintenance engineers|Understand system behavior and the impact of future modifications.|

The requirements document therefore serves as a shared technical reference between the people requesting the software and those responsible for producing it.

**Source:** Sommerville (2016), §4.4.4, pp. 126–128, Figure 4.16.

### 2.2. User Requirements and System Requirements

Requirements documentation normally distinguishes between two levels of specification.

**User Requirements**

These describe system services and operational constraints from the perspective of customers and end-users.

They should use terminology understandable to stakeholders who do not possess detailed software engineering knowledge.

Their primary purpose is to express what users expect from the system without prescribing unnecessary implementation details.

**System Requirements**

These provide a more detailed technical specification of the system's functions, interfaces, operating conditions, and constraints.

They establish the level of detail required by developers and test engineers and can become part of contractual agreements between customers and software providers.

|Aspect|User requirements|System requirements|
|---|---|---|
|Abstraction|High-level|Detailed|
|Audience|Customers and users|Developers, architects, and testers|
|Language|Natural language and intuitive diagrams|Structured natural language, models, and technical specifications|
|Main purpose|Describe expected services and constraints|Establish precisely what must be implemented and verified|
|Technical detail|Limited|More extensive|

**Example — University Enrollment System**

User requirement:

> Students must be able to enroll in courses through the university's online platform.

System requirement:

> The enrollment system shall verify that a student's academic record satisfies all prerequisite conditions associated with the selected course before accepting the enrollment request.

The first describes the expected service. The second establishes a specific behavior that can be verified through testing.

**Source:** Sommerville (2016), Chapter 4, §4.1, pp. 105–107, and §4.4, pp. 120–121.

## 3. Requirements Engineering Documentation Hierarchy

In projects involving complex systems, requirements are frequently organized into multiple related specifications.

ISO/IEC/IEEE 29148:2018, Clause 7, identifies four principal requirements information items:

|Document|Abbreviation|Purpose|
|---|---|---|
|Business Requirements Specification|BRS|Describes organizational objectives, business needs, and expected outcomes.|
|Stakeholder Requirements Specification|StRS|Documents stakeholder expectations, needs, and constraints.|
|System Requirements Specification|SyRS|Defines the requirements of the complete system.|
|Software Requirements Specification|SRS|Defines the requirements allocated to the software product or software elements.|

These documents form a requirements hierarchy, in which higher-level needs are progressively translated into more detailed technical requirements.

```mermaid
flowchart TD
    A["Business Requirements<br/>BRS"]
    B["Stakeholder Requirements<br/>StRS"]
    C["System Requirements<br/>SyRS"]
    D["Software Requirements<br/>SRS"]
    E["Software Architecture and Design"]
    F["Implementation"]
    G["Verification and Validation"]

    A --> B --> C --> D --> E --> F --> G
```

The hierarchy establishes traceability between organizational objectives and software implementation.

For example, a university's business objective might be to reduce administrative workload. This leads to stakeholder requirements for online enrollment, which become system requirements for managing registrations and software requirements for validating course prerequisites.

Not every project requires four independent documents. Their information can be integrated into fewer documents or maintained as separate but interconnected specifications, provided that the required content and relationships remain identifiable.

An important distinction is that the SRS does not describe the entire engineering design. It establishes the software requirements that the design and implementation must satisfy.

**Source:** ISO/IEC/IEEE 29148:2018, Clause 7, p. 50; Clause 9.6, pp. 67–74.

## 4. Software Requirements Specification (SRS)

### 4.1. Definition and purpose

The Software Requirements Specification is an organized collection of the essential requirements of a software product, including its functionality, performance, design constraints, quality attributes, and external interfaces.

It constitutes the principal technical specification against which software design, implementation, and verification activities can be developed.

The SRS performs several functions:

- Establishes an agreed description of the software to be delivered.
- Defines the boundaries and scope of the software product.
- Communicates functional and non-functional requirements.
- Provides a foundation for architectural and implementation decisions.
- Establishes the basis for software testing and acceptance.
- Supports future maintenance and requirements evolution.

According to Sommerville (§4.4.4, pp. 126–128), the requirements document must accommodate several different audiences. Its level of detail therefore depends on the complexity, criticality, and development organization of the project.

A safety-critical system or outsourced development project generally requires more detailed documentation than a small internal application developed through an iterative process.

### 4.2. Recommended SRS structure

There is no universally mandatory table of contents suitable for every software project. However, Sommerville's Figure 4.17, based on an earlier IEEE requirements-document structure, provides a useful organizational model.

ISO/IEC/IEEE 29148:2018, Clause 9.6, establishes more recent normative information content for an SRS while permitting the project to adapt its organization and section arrangement.

The following structure combines these perspectives into a practical template:

| Section                                  | Content                                                                                             |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 1. Document Control                      | Title, version, authors, approvers, revision history, and document status.                          |
| 2. Introduction                          | Purpose, scope, objectives, intended audience, and document organization.                           |
| 3. Product Overview                      | System context, general functions, operating environment, and external relationships.               |
| 4. Definitions and Glossary              | Technical terminology, abbreviations, and domain-specific concepts.                                 |
| 5. Stakeholders and User Characteristics | User categories, responsibilities, and relevant operational characteristics.                        |
| 6. Assumptions and Dependencies          | Conditions and external factors affecting the requirements.                                         |
| 7. Functional Requirements               | Detailed system capabilities and expected behavior.                                                 |
| 8. Non-Functional Requirements           | Performance, security, reliability, usability, maintainability, and other quality requirements.     |
| 9. Interface Requirements                | External interfaces, hardware, software, communications, and user interfaces.                       |
| 10. Data Requirements                    | Data entities, formats, relationships, integrity, retention, and storage requirements.              |
| 11. Constraints and Standards            | Technical restrictions, regulatory obligations, and applicable standards.                           |
| 12. Verification Requirements            | Verification methods, acceptance criteria, and qualification provisions.                            |
| 13. Traceability                         | Relationships between requirements, their sources, and their corresponding verification activities. |
| 14. Appendices                           | Supporting models, detailed tables, supplementary specifications, and additional information.       |

This structure is an adapted project template, not a verbatim reproduction of a mandatory ISO table of contents.

The original Sommerville structure also includes a system architecture overview and an evolution section to document anticipated changes and assumptions that affect future development.

**Exact source locations:** Sommerville (2016), Figure 4.17, pp. 127–128; ISO/IEC/IEEE 29148:2018, §9.6, pp. 67–74; NASA Software Engineering Handbook, SWE-109, Sections 1 and 3.

### 4.3. Important sections of an SRS

Several sections deserve particular attention.

**Introduction and Scope**

The document must establish which software product is being specified, its intended purpose, its boundaries, and the objectives it is expected to achieve.

Scope is especially important because it distinguishes functionality included in the proposed solution from functionality outside the project's responsibility.

**Product Overview**

Describes the software's context, principal functions, interfaces, users, and operational environment.

It provides the information necessary to understand the system before examining individual requirements.

**Functional and Quality Requirements**

This is the central technical content of the specification. Each requirement must be individually identifiable and sufficiently precise to support design and verification.

Requirements should be organized into logical groups, such as authentication, registration, data management, performance, security, and availability.

**Interface and Data Requirements**

Define interactions with external systems, hardware, users, communication services, and data stores.

An interface requirement may establish the information exchanged, its format, valid ranges, timing, and communication conditions.

**Verification and Traceability**

Identify how requirements will be demonstrated, tested, inspected, or analyzed, and establish their relationships with higher-level needs and downstream engineering artifacts.

**Source:** ISO/IEC/IEEE 29148:2018, §9.6.2–§9.6.20, pp. 67–74; NASA SWE-109, _Software Requirements Specification_, §§1 and 3.

## 5. Documenting Individual Requirements

The organization of the SRS is only one aspect of requirements documentation. An equally important concern is how each individual requirement is written and recorded.

A requirement should be more than a sentence in a document. It should possess an identity, an established meaning, a known origin, and enough supporting information to permit its management and verification.

### 5.1. Unique Identification

Every requirement should have a unique identifier.

Identifiers make it possible to reference requirements independently, associate them with design components, and trace them through testing and maintenance.

A common convention combines a project abbreviation, a requirement category, and a sequential number.

|Identifier|Meaning|
|---|---|
|ENR-FR-001|Enrollment functional requirement 001.|
|ENR-NFR-001|Enrollment non-functional requirement 001.|
|ENR-SEC-001|Enrollment security requirement 001.|
|ENR-IF-001|Enrollment interface requirement 001.|

The naming convention is project-specific. Its main purpose is to guarantee uniqueness and support consistent references.

### 5.2. Requirement Metadata

In addition to its identifier and textual statement, a requirement can be accompanied by metadata describing its origin, justification, priority, verification conditions, and current status.

| Field               | Purpose                                                                            |
| ------------------- | ---------------------------------------------------------------------------------- |
| ID                  | Unique requirement identification.                                                 |
| Title               | Short description of the requirement.                                              |
| Statement           | Formal expression of the required behavior or condition.                           |
| Type                | Functional, non-functional, interface, security, performance, or other category.   |
| Source              | Stakeholder, document, regulation, or parent requirement from which it originated. |
| Rationale           | Explanation of why the requirement exists.                                         |
| Priority            | Relative importance for development and release planning.                          |
| Dependencies        | Other requirements or conditions affecting its implementation.                     |
| Verification method | Method used to determine whether the requirement is satisfied.                     |
| Acceptance criteria | Conditions that must be demonstrated for successful acceptance.                    |
| Status              | Current state, such as proposed, approved, implemented, verified, or rejected.     |
| Version             | Revision information and modification history.                                     |

Not every project stores all these fields directly inside the SRS. Some information may be maintained in a requirements management database or a separate traceability matrix.

NASA's SWE-050 guidance particularly emphasizes capturing decisions, rationales, assumptions, priorities, and relationships with higher-level requirements.

**Source:** NASA Software Engineering Handbook, SWE-050, _Software Requirements_, Guidance §§3.4–3.5; SWE-109, _Software Requirements Specification_, §3.

### 5.3. Writing Requirements Correctly

A requirements document must use consistent language and a standardized writing structure.

Sommerville identifies natural language as the most common method of expressing requirements, frequently supplemented by tables, diagrams, and structured specifications.

One important convention is the use of modal verbs:

|Expression|Typical interpretation|
|---|---|
|Shall|Mandatory requirement.|
|Should|Desirable requirement.|
|May|Permission or optional capability.|

The project must define its terminology consistently. In NASA's requirements-writing guidance, mandatory requirements are expressed using **shall**, while ambiguous alternatives such as _could_, _should_, _must_, and _will_ are discouraged in normative requirement statements.

A useful structure is:

`[System or component] + [shall] + [required action or property] + [applicable condition or measurable threshold].`

For example:

**Poorly written requirement:**

"The system should process enrollment requests quickly and send notifications to students."

Problems: The response time is undefined, the word "quickly" is subjective, and multiple obligations have been combined into one statement.

**Improved specification:**

`ENR-NFR-001: The enrollment system shall process 95% of valid enrollment requests within two seconds under the specified normal operating workload.`

`ENR-FR-002: The enrollment system shall notify the student after an enrollment request has been successfully processed.`

The two requirements are now separately identifiable, and the performance requirement has an objectively measurable condition.

### 5.4. Characteristics of a Well-Formed Requirement

NASA and the requirements engineering literature identify several important quality properties.

|Characteristic|Meaning|
|---|---|
|Necessary|Addresses a legitimate stakeholder or system need.|
|Unambiguous|Has one clear interpretation.|
|Complete|Contains sufficient information to establish its intended meaning.|
|Consistent|Does not contradict other applicable requirements.|
|Feasible|Can be satisfied within the relevant constraints.|
|Verifiable|Can be evaluated through a defined verification method.|
|Traceable|Can be connected to its source and related engineering artifacts.|
|Singular|Expresses one principal obligation rather than several unrelated requirements.|
|Modifiable|Can be updated without creating unnecessary confusion or inconsistency.|
|Measurable|Defines observable or quantitative conditions where appropriate.|

Natural-language requirements are particularly vulnerable to ambiguity. Expressions such as "user-friendly", "fast", "adequate", and "as soon as possible" should be replaced with more precise conditions whenever possible.

**Source:** Sommerville (2016), §4.4.1, pp. 121–123; NASA SWE-050, _Software Requirements_, Guidance §3.4.

## 6. Requirement Documentation Formats

Requirements do not have to be documented exclusively through paragraphs of natural language.

Different representations are useful depending on the type of requirement and the technical complexity of the system.

### 6.1. Natural Language

Requirements are written as numbered statements using ordinary language.

This is particularly appropriate for user requirements because stakeholders can understand and review them without specialized technical knowledge.

Its principal weakness is ambiguity, especially when several conditions are combined into a single statement.

### 6.2. Structured Natural Language

A standardized template is used to record each requirement through predefined fields.

For example:

|Field|Content|
|---|---|
|Requirement ID|ENR-FR-003|
|Description|The system shall verify course prerequisites before accepting enrollment.|
|Input|Student academic record and selected course.|
|Processing condition|All mandatory prerequisites must be satisfied.|
|Expected result|Enrollment proceeds to the remaining validation checks.|
|Exception|Enrollment is rejected when a prerequisite is not satisfied.|

This format introduces consistency without requiring a formal mathematical notation.

### 6.3. Graphical Models

Graphical representations supplement textual requirements by describing system structure, interactions, and behavior.

Common examples include:

- UML use case diagrams for identifying system functions and actors.
- Sequence diagrams for describing interactions over time.
- Activity diagrams for representing workflows.
- State machine diagrams for specifying state-dependent behavior.
- Entity-relationship diagrams for representing information structures.

These diagrams provide additional context, but they do not automatically replace detailed textual requirements.

### 6.4. Mathematical and Formal Specifications

Formal specification uses mathematical concepts and precise notation to describe system behavior.

Examples include finite-state machines, logical predicates, set theory, and preconditions and postconditions.

These representations are particularly useful in safety-critical or mathematically complex systems because they reduce ambiguity and support formal analysis.

However, their technical nature may make them difficult for non-specialist stakeholders to interpret.

**Source:** Sommerville (2016), §4.4, pp. 120–124.

## 7. Requirements Traceability

Requirements traceability is the ability to establish and maintain relationships between individual requirements and their origins, related requirements, design elements, implementation components, and verification artifacts.

Its purpose is to ensure that every important system capability has a justified origin and that approved requirements are addressed during implementation and testing.

Traceability is generally bidirectional.

**Forward traceability** follows requirements toward design, implementation, and tests. It helps determine whether every approved requirement has been addressed.

**Backward traceability** follows implementation and lower-level requirements toward their originating needs. It helps identify unjustified functionality and requirements without a valid source.

### 7.1. Traceability chain

```mermaid
flowchart TD
    A["Business Objective"]
    B["Stakeholder Requirement"]
    C["System Requirement"]
    D["Software Requirement"]
    E["Architecture / Design Element"]
    F["Implementation Component"]
    G["Verification Test"]

    A --> B --> C --> D --> E --> F --> G

    G -.->|"Verification evidence"| D
```

### 7.2. Requirements Traceability Matrix (RTM)

A Requirements Traceability Matrix is a structured table used to record relationships between requirements and associated development artifacts.

Example:

|Requirement ID|Design Component|Implementation|Test Case|Status|
|---|---|---|---|---|
|ENR-FR-001|Authentication module|AuthService|TC-001|Verified|
|ENR-FR-002|Course module|CourseService|TC-002|Verified|
|ENR-FR-003|Enrollment module|EnrollmentService|TC-003|Implemented|
|ENR-NFR-001|Application architecture|Performance configuration|TC-004|Pending|

The table makes it possible to identify requirements that have not yet been implemented or verified and to evaluate the impact of proposed modifications.

A traceability matrix is particularly valuable in large systems, outsourced projects, regulated environments, and projects involving several development teams.

**Source:** ISO/IEC/IEEE 29148:2018, Clause 6 and Clause 7; NASA SWE-050, Guidance §§3.4–3.5; NASA SWE-109, requirement (d), bidirectional requirements traceability.

## 8. Requirements Baselines and Change Management

Requirements documentation is not a static artifact. Stakeholder expectations, technical discoveries, and external conditions can require modifications throughout development.

A **requirements baseline** is an approved reference set of requirements established at a particular point in the project. Once established, changes must be handled through the project's defined change-control process.

A typical procedure involves:

1. Recording the proposed change and its origin.
2. Evaluating its justification and impact.
3. Examining affected requirements, architecture, implementation, and tests.
4. Obtaining the appropriate approval or rejection decision.
5. Updating the requirements documentation and traceability records.
6. Communicating the revised baseline to affected stakeholders.

A revision history should identify the document version, modification date, responsible person, and nature of the change.

This process prevents undocumented modifications from producing inconsistencies between what stakeholders approved and what developers implement.

NASA SWE-050 specifically requires establishing, capturing, recording, approving, and maintaining software requirements. Its guidance also emphasizes documenting decisions, assumptions, and rationales.

## 9. Practical Example: SRS Excerpt for a University Enrollment System

The following example illustrates how the concepts discussed can be applied within an actual requirements specification.

### 9.1. System Overview

**Product name:** University Enrollment Management System (UEMS).

**Purpose:** Provide a centralized platform for managing student course enrollment, academic eligibility, course availability, and enrollment records.

**Scope:** The system supports students, academic administrators, and authorized university personnel in managing enrollment activities.

### 9.2. Functional Requirements

|ID|Requirement|Priority|
|---|---|---|
|UEMS-FR-001|The system shall authenticate students using their institutional credentials.|Must|
|UEMS-FR-002|The system shall display courses available for the student's academic program.|Must|
|UEMS-FR-003|The system shall verify prerequisite completion before accepting an enrollment request.|Must|
|UEMS-FR-004|The system shall prevent enrollment when the selected course has reached its approved capacity.|Must|
|UEMS-FR-005|The system shall generate enrollment reports for authorized administrators.|Should|

### 9.3. Non-Functional Requirements

|ID|Requirement|Quality attribute|
|---|---|---|
|UEMS-NFR-001|The system shall respond to 95% of course queries within two seconds under the specified normal workload.|Performance|
|UEMS-NFR-002|The system shall maintain at least 99.9% monthly service availability, excluding scheduled maintenance.|Reliability|
|UEMS-NFR-003|The system shall restrict access to academic records according to assigned user permissions.|Security|
|UEMS-NFR-004|The system shall support 5,000 concurrent users under the specified load-test conditions.|Capacity|

### 9.4. Detailed Requirement Record

Consider UEMS-FR-003.

|Attribute|Specification|
|---|---|
|Identifier|UEMS-FR-003|
|Title|Course prerequisite verification|
|Type|Functional|
|Priority|Must|
|Source|Academic Registry Department|
|Requirement|The system shall verify that a student's academic record satisfies all mandatory prerequisites associated with the selected course before accepting the enrollment request.|
|Rationale|Prevent enrollment in courses for which students do not meet the established academic conditions.|
|Dependencies|Student academic records and course prerequisite information.|
|Verification method|Functional testing.|
|Acceptance criteria|Enrollment is rejected when at least one mandatory prerequisite remains unsatisfied.|
|Status|Approved|

This record demonstrates the difference between the requirement itself and its supporting metadata. The requirement defines the required behavior; the additional fields provide the information needed to understand, manage, prioritize, and verify it.

### 9.5. Verification Example

A test case can be derived directly from UEMS-FR-003.

|Test condition|Expected result|
|---|---|
|Student has completed all mandatory prerequisites.|Prerequisite validation succeeds.|
|Student has not completed one mandatory prerequisite.|Enrollment request is rejected.|
|Student academic record is unavailable.|The system must not confirm enrollment without successful prerequisite verification.|

Each test case provides evidence about whether the specified requirement has been satisfied.