---
tags:
  - requirements
  - structure
  - behavior
---
## 1. Fundamental Concepts

A software system is usually represented through multiple UML diagrams, each describing a different aspect of its architecture or behavior.

For example, use case diagrams describe system functionality, class diagrams represent static structure, sequence diagrams describe interactions, and state machine diagrams specify object lifecycles.

Although these diagrams have different purposes, they must describe compatible aspects of the same system.

**Consistency** ensures that the models do not contradict one another.

**Traceability** establishes relationships between requirements and the corresponding elements of analysis, design, implementation, and testing.

Both are necessary to maintain the correctness and completeness of the software specification.

### 1.1. Consistency across UML models

Consider the requirement:

`REQ-PAY-01: The system shall activate a membership only after successful payment authorization.`

This requirement has implications across several models:

- The use case diagram must represent membership payment registration.
- The activity diagram must include payment authorization before activation.
- The class diagram must provide the necessary payment and membership structures.
- The sequence diagram must represent the authorization interaction.
- The state machine must prevent activation before successful authorization.
- The component diagram must identify the components responsible for payment processing and membership management.

All these models must express compatible interpretations of the requirement.

```mermaid
flowchart TD
    R["REQ-PAY-01<br/>Payment authorization required"]

    R --> UC["Use Case Diagram"]
    R --> CD["Class Diagram"]
    R --> AD["Activity Diagram"]
    R --> SD["Sequence Diagram"]
    R --> SM["State Machine Diagram"]
    R --> COMP["Component Diagram"]
```

### 1.2. Types of consistency

The most important consistency checks concern:

| Type | What must remain consistent? |
|---|---|
| Structural | Classes, attributes, associations, multiplicities, and interfaces. |
| Behavioral | Operations, interactions, decisions, and state transitions. |
| Terminological | Names and definitions of domain concepts. |
| Architectural | Component responsibilities, dependencies, and deployment decisions. |
| Requirements | Models must preserve the original requirements and business rules. |

For example, if a class diagram defines that each payment belongs to exactly one membership, an object diagram should not represent a payment associated with multiple memberships.

Similarly, a sequence diagram should not activate a membership through an interaction that contradicts the state machine's transition rules.

## 2. Requirements Traceability

### 2.1. Definition

**Traceability** is the ability to establish and follow relationships between requirements and the elements that refine, implement, or verify them.

It helps answer three fundamental questions:

- Where did this design element originate?
- Which requirements does this element address?
- How can we verify that the requirements have been satisfied?

A requirement should be traceable throughout the development process, from its original specification to its implementation and verification.

### 2.2. Forward and backward traceability

**Forward traceability** follows requirements toward their corresponding design, implementation, and verification elements.

It helps identify requirements that have not been adequately implemented or tested.

**Backward traceability** follows design and implementation elements toward the requirements or decisions that justify their existence.

It helps identify unnecessary functionality or elements without an established justification.

```mermaid
flowchart TD
    R["Requirement"]
    M["Analysis Model"]
    D["Design Model"]
    I["Implementation"]
    T["Test Case"]

    R --> M --> D --> I --> T
    T -. "Verification evidence" .-> R
```

**Bidirectional traceability** combines both approaches, allowing requirements and their corresponding development elements to be examined in either direction.

### 2.3. Traceability matrix

A **Traceability Matrix** is a table that records relationships between requirements and other development elements.

Example:

| Requirement | Use Case | UML Models | Test Case |
|---|---|---|---|
| REQ-MEM-01 | Register Member | Class, Activity | TC-MEM-01 |
| REQ-PAY-01 | Register Payment | Sequence, State Machine | TC-PAY-01 |
| REQ-PAY-02 | Register Payment | Class, Component | TC-PAY-02 |
| REQ-SEC-01 | Authenticate User | Activity, Sequence | TC-SEC-01 |

The matrix helps identify missing relationships, requirements without implementation, and functionality without an established justification.

It does not replace the diagrams themselves; it provides an organized view of their relationships.

## 3. UML Relationships for Traceability

UML provides general relationships that can connect model elements at different levels of abstraction.

It does not define a dedicated requirements diagram or a complete requirements-management framework.

The most relevant relationships include:

| Relationship | Purpose |
|---|---|
| `«trace»` | Establishes a general relationship between related model elements. |
| `«refine»` | Indicates that an element provides a more detailed representation of another. |
| `«derive»` | Indicates that an element is derived from another element. |
| Realization | Relates an implementation element to the specification it implements. |
| Dependency | Expresses that one model element relies on another. |

For example, a detailed activity diagram may refine a high-level requirement by specifying the workflow required to satisfy it.

```mermaid
flowchart TD
    R["REQ-PAY-01<br/>Authorize payment before activation"]
    A["Activity Diagram<br/>Payment Processing"]
    S["Sequence Diagram<br/>Gateway Authorization"]

    A -. "«refine»" .-> R
    S -. "«trace»" .-> R
```

These relationships document correspondences between model elements. They do not automatically prove that a requirement has been completely implemented or verified.

### 3.1. UML versus SysML

An important distinction is that specialized requirements relationships such as `«satisfy»`, `«verify»`, and `«deriveReqt»` belong to **SysML**, not standard UML.

SysML extends UML-based modeling with dedicated requirements constructs and relationships.

| SysML Relationship | Purpose |
|---|---|
| `«deriveReqt»` | Relates a derived requirement to its source requirement. |
| `«satisfy»` | Relates a design element to a requirement it is intended to satisfy. |
| `«verify»` | Relates a test or verification element to a requirement. |
| `«refine»` | Provides a more detailed representation of another element. |
| `«trace»` | Establishes a general traceability relationship. |

These relationships are useful when requirements must be integrated directly into a formal system model.

## 4. Consistency Between Structural and Behavioral Models

Different UML diagrams must remain compatible because they describe complementary aspects of the same system.

### 4.1. Structural consistency

Structural diagrams must agree on the organization of the system.

Examples include:

- Object diagrams must conform to their corresponding class diagrams.
- Component interfaces must be compatible with their implementations.
- Component responsibilities must agree with the classes assigned to their implementation.
- Deployment diagrams must provide suitable environments for the deployed artifacts.

### 4.2. Behavioral consistency

Behavioral diagrams must describe compatible system behavior.

For example:

- Use case specifications should agree with their corresponding activity diagrams.
- Activity diagrams should preserve the order of operations established by the requirements.
- Sequence diagrams should represent valid interactions between participants.
- State machines should prohibit transitions that contradict business rules.

Consider the membership activation requirement:

```mermaid
flowchart TD
    A([Receive Payment])
    B([Authorize Payment])
    C{Payment Approved?}
    D([Activate Membership])
    E([Reject Payment])

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

The corresponding state machine must preserve the same rule:

```mermaid
stateDiagram-v2
    [*] --> PendingPayment
    PendingPayment --> Active: paymentAuthorized
    PendingPayment --> PaymentRejected: paymentDeclined
    PaymentRejected --> PendingPayment: retryPayment
```

If another diagram permits activation following a rejected payment, the models are inconsistent.

## 5. Change Management and Impact Analysis

### 5.1. Impact of requirement changes

A modification to one requirement may affect several diagrams and implementation elements.

For example, suppose the business rule changes from requiring full payment before activation to allowing activation after the first installment of an approved payment plan.

This change may affect:

- Payment and membership requirements.
- Membership registration use cases.
- Activity and sequence diagrams.
- Payment and membership class structures.
- Membership state transitions.
- Payment-processing components.
- Associated verification procedures.

Updating only the original requirement would leave the other models potentially outdated.

### 5.2. Impact analysis

**Impact Analysis** identifies the model elements, implementation artifacts, and tests that may be affected by a proposed change.

Traceability relationships provide the information necessary to perform this analysis.

```mermaid
flowchart TD
    C["Requirement Change"]
    R["Review Related Requirements"]
    S["Review Structural Models"]
    B["Review Behavioral Models"]
    A["Review Architecture"]
    T["Review Test Cases"]

    C --> R
    C --> S
    C --> B
    C --> A
    C --> T

    R --> V["Consistency Review"]
    S --> V
    B --> V
    A --> V
    T --> V

    V --> F["Approve Updated Models"]
```

The purpose is to ensure that every affected element is reviewed and updated when necessary.

### 5.3. Versioning and baselines

A **baseline** is an approved version of a set of project artifacts used as a reference for subsequent development and change control.

Requirements, diagrams, and related documentation should maintain version information.

When a requirement changes, its affected models and verification procedures should be reviewed and updated.

This prevents different project documents from describing incompatible revisions of the system.

## 6. Common Problems

| Problem | Explanation |
|---|---|
| Untraced requirements | Requirements have no corresponding design or verification elements. |
| Unjustified model elements | Design elements have no documented requirement or approved rationale. |
| Contradictory diagrams | Different models describe incompatible behavior. |
| Inconsistent terminology | The same concept has different names across diagrams. |
| Missing verification | Requirements lack corresponding test cases or verification procedures. |
| Outdated models | Changes have not been reflected in the related diagrams. |
| Incorrect trace relationships | Links exist but do not represent the actual relationship between elements. |
| Inconsistent versions | Documents represent different system revisions without identifying their baselines. |

## 7. Practical Guidelines

1. Assign unique and stable identifiers to requirements.
2. Maintain consistent terminology across all UML diagrams.
3. Link requirements to the models that refine, implement, or address them.
4. Maintain forward and backward traceability.
5. Verify that structural models support the behavior described by behavioral models.
6. Ensure that every relevant requirement has an appropriate verification procedure.
7. Review all affected diagrams whenever a requirement changes.
8. Maintain version information and approved baselines.
9. Distinguish general UML traceability relationships from specialized SysML requirement relationships.
10. Do not interpret the existence of a traceability link as proof that a requirement has been satisfied.

