## 1. Purpose and conceptual foundations

A **use case diagram** is a UML behavioral diagram that represents the externally observable functionality of a system by identifying the interactions between the system and the external entities that use or communicate with it.

Its primary purpose is to describe **what a system must provide from the perspective of its environment**, rather than how that functionality is internally implemented.

A use case diagram provides a high-level representation of the system's functional requirements. It identifies the services the system makes available, the external roles that interact with those services, and the relationships between the different use cases.

Use case modeling is particularly valuable during requirements engineering because it helps stakeholders establish the functional scope of a proposed system. It also provides a foundation for more detailed requirements specifications, including textual use case descriptions, activity diagrams, and sequence diagrams.

A use case diagram does not describe the internal algorithms, data structures, or implementation architecture of a system. Instead, it establishes a model of externally observable behavior.

The central concepts are:

| Element        | Meaning                                                                                                   |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| Actor          | An external role that interacts with the system.                                                          |
| Use case       | A unit of functionality that provides an observable result to an actor.                                   |
| Subject        | The system or subsystem whose behavior is being modeled.                                                  |
| Association    | A relationship representing communication between an actor and a use case.                                |
| Generalization | A relationship in which a specialized actor or use case inherits characteristics from a more general one. |
| Include        | A relationship through which one use case incorporates the behavior of another use case.                  |
| Extend         | A relationship through which one use case conditionally adds behavior to another.                         |
## 19.2. The system boundary and subject

The **system boundary** establishes which functionality belongs to the system being modeled and which entities exist outside it.

Graphically, the boundary is represented by a rectangle containing the use cases that belong to the system. Actors are positioned outside this rectangle because they represent external entities interacting with the system.

This distinction is fundamental: a use case describes behavior provided by the subject, whereas an actor represents something external that participates in that behavior.

Consider the University Enrollment Management System (UEMS). Its boundary contains functionality such as registering students, managing memberships or enrollment records, recording payments, and consulting information. Students, administrative personnel, trainers, and external payment services remain outside the boundary.

```mermaid
flowchart LR
    Student["Student"]
    Staff["Administrative Staff"]
    Payment["External Payment Service"]

    subgraph UEMS["University Enrollment Management System"]
        Register(["Register Student"])
        Consult(["Consult Enrollment"])
        Record(["Record Payment"])
    end

    Student --- Register
    Student --- Consult
    Staff --- Register
    Staff --- Record
    Record --- Payment
```

The diagram illustrates three important principles:

1. The rectangle defines the scope of the modeled system.
2. The use cases inside the rectangle represent functionality provided by the system.
3. The actors outside the rectangle represent external roles or systems that interact with that functionality.

The system boundary is not necessarily equivalent to a physical or deployment boundary. It is a modeling decision that defines the scope of the subject under consideration.

For example, an external payment service may be physically hosted on the same infrastructure as UEMS but still be modeled as an external actor if it represents a separate system outside the scope of the UEMS subject.

The selected boundary therefore depends on the purpose of the model. A component that is external in one diagram may become internal when a larger system or subsystem is selected as the subject.

## 3. Actors

An **actor** represents a role played by an external entity that interacts with the subject.

Actors are not necessarily human users. They may represent individuals, organizations, external software systems, hardware devices, or other entities that participate in interactions with the system.

The essential condition is that the actor must exist outside the subject being modeled.

### 3.1. Actors represent roles, not individual identities

An actor represents a particular role in relation to a system, rather than a specific person.

For example, consider a university employee who performs administrative operations in UEMS. The employee is represented by the actor `Administrative Staff`, not by their personal name.

Likewise, a single person may participate in several different roles. A person who works as an administrator and also manages training sessions may interact with the system through two distinct actor roles.

Conversely, multiple individuals may perform the same actor role.

This distinction prevents the model from becoming unnecessarily dependent on individual identities.

### 3.2. Types of actors

Actors can be classified according to their participation in the system.

| Actor category   | Description                                                                     | Example                            |
| ---------------- | ------------------------------------------------------------------------------- | ---------------------------------- |
| Primary actor    | Initiates an interaction to achieve a goal through the system.                  | Student registering for a course.  |
| Supporting actor | Provides a service or information required by the system during an interaction. | External payment service.          |
| Human actor      | Represents a human role interacting with the system.                            | Administrator or student.          |
| System actor     | Represents an external software system.                                         | University authentication service. |
| Hardware actor   | Represents an external hardware device participating in an interaction.         | Biometric identification device.   |

The distinction between primary and supporting actors is based on their role in a particular use case, not on a permanent classification.

For example, an external payment service is normally a supporting actor when a student initiates a payment. However, in another system or use case, that same service could initiate an interaction.

### 3.3. Actor notation

In standard UML notation, an actor is represented by a stick figure. The actor's name is placed below or beside the figure.

An actor may also be represented using a classifier rectangle containing the stereotype `«actor»`.

```mermaid
flowchart TB
    A["Actor"]
    B["«actor» Student"]
    A --- B
```

The diagram above illustrates the conceptual identity of an actor, although Mermaid does not reproduce the exact graphical notation of a UML stick figure.

Actor names should describe roles rather than individuals. They are normally expressed as nouns or noun phrases, such as:

- Student
- Administrator
- Trainer
- Payment Service
- Authentication System

### 3.4. Identifying actors

Actor identification begins with an examination of the system's environment and its functional requirements.

Useful questions include:

- Who initiates interactions with the system?
- Who receives information or results from the system?
- Which external systems provide information or services?
- Which external devices communicate with the system?
- Which organizational roles interact with the system?

An actor should not be introduced merely because an entity appears in the business domain.

For example, a database table representing student information is not automatically an actor. If the database is an internal implementation component of UEMS, it belongs inside the system boundary and should not be modeled as an external actor.

The distinction is between an external participant and an internal implementation element.

## 4. Use cases

A **use case** represents a unit of externally observable behavior performed by a system in response to an interaction with an actor, producing a result that is meaningful to an actor or stakeholder.

A use case describes a goal that an actor wants to accomplish through the system.

For example, a student may want to register for a course. The system provides the functionality necessary to perform that operation, validate the submitted information, and establish the corresponding enrollment record.

The use case is therefore named `Register Student`.

A use case should represent a meaningful unit of functionality, rather than an individual screen, button, database operation, or programming method.

### 4.1. Use case notation

A use case is represented by an ellipse containing its name.

The name should normally follow a verb–object structure because it describes an action or goal provided by the system.

Examples:

| Appropriate name           | Inappropriate name          |
| -------------------------- | --------------------------- |
| Register Student           | Student Registration Screen |
| Process Payment            | Payment Button              |
| Consult Enrollment         | Enrollment Database         |
| Generate Attendance Report | Report Module               |
| Update Membership          | Membership Table            |

The first column identifies system functionality. The second describes implementation elements or technical artifacts rather than externally observable goals.

### 4.2. Level of abstraction

Use cases should be defined at an appropriate **level of abstraction.

A use case that is too broad may represent an entire business domain without identifying meaningful system functionality. A use case that is too detailed may describe internal operations that do not constitute independent goals.

Consider the following hierarchy:

```mermaid
flowchart TD
    A["Manage Student Enrollment"]
    A --> B["Register Student"]
    A --> C["Modify Enrollment"]
    A --> D["Cancel Enrollment"]

    B --> E["Validate Student Information"]
    B --> F["Select Course"]
    B --> G["Confirm Enrollment"]
```

`Manage Student Enrollment` may describe a broad functional area, while `Register Student`, `Modify Enrollment`, and `Cancel Enrollment` represent more specific goals.

The individual validation and selection operations may be steps within a use case rather than independent use cases. Whether they should become separate use cases depends on whether they represent reusable or independently meaningful system behavior.

### 4.3. Use cases and requirements

Use cases are closely related to functional requirements, but they are not identical to individual requirement statements.

A use case groups the interactions necessary to achieve a goal. Its textual specification can contain several functional requirements, alternative flows, preconditions, and postconditions.

For example, `Register Student` may involve requirements concerning:

- Student identification.
- Validation of personal information.
- Verification of course availability.
- Creation of an enrollment record.
- Generation of an enrollment confirmation.

These requirements describe specific system obligations within the broader use case.

Consequently, a use case diagram provides an overview of functional scope, while the associated textual specifications provide the detailed behavioral requirements.

## 5. Associations between actors and use cases

An **association** represents a relationship between an actor and a use case, indicating that the actor participates in or communicates with the system during that functionality.

In a use case diagram, an association is represented by a solid line connecting an actor to a use case.

For example, a student may interact with the use cases `Register Student` and `Consult Enrollment`, while an administrator may interact with `Register Student`, `Modify Enrollment`, and `Generate Enrollment Report`.

```mermaid
flowchart LR
    Student["Student"]
    Admin["Administrator"]

    Register(["Register Student"])
    Consult(["Consult Enrollment"])
    Modify(["Modify Enrollment"])
    Report(["Generate Enrollment Report"])

    Student --- Register
    Student --- Consult

    Admin --- Register
    Admin --- Modify
    Admin --- Report
```

The association establishes participation, but it does not describe the detailed sequence of messages exchanged or the internal steps performed by the system.

### 5.1. Direction and multiplicity

An ordinary actor–use case association is generally represented by an undirected solid line. It does not inherently specify which participant initiates every individual message or the direction of information flow.

Direction should not be inferred from the physical arrangement of the elements in the diagram.

Multiplicity may be specified at association ends when the model requires explicit information about the number of participating instances. However, it is not normally necessary in introductory use case diagrams because the principal purpose is to identify participation rather than quantify object instances.

Associations should be meaningful. Connecting every actor to every use case without considering actual participation weakens the model and obscures the system's interaction structure.

## 6. Generalization

**Generalization** is a relationship in which a specialized actor or use case inherits the characteristics and relationships of a more general actor or use case.

It expresses an *is-a* relationship.

The specialized element represents a more specific form of the general element and may introduce additional characteristics or behavior.

Generalization is applicable to both actors and use cases.

### 6.1. Actor generalization

Actor generalization is useful when several actors share common responsibilities but also have distinct responsibilities.

Consider a UEMS in which both administrators and trainers are members of a broader category called `Staff Member`.

Both specialized actors inherit the relationships associated with the general actor, while each may participate in additional use cases.

```mermaid
flowchart BT
    Staff["Staff Member"]
    Admin["Administrator"]
    Trainer["Trainer"]

    Admin -->|"Generalization"| Staff
    Trainer -->|"Generalization"| Staff

    U1(["Consult Student Information"])
    U2(["Manage Enrollment"])
    U3(["Manage Training Sessions"])

    Staff --- U1
    Admin --- U2
    Trainer --- U3
```

The model expresses the following semantics:

- `Staff Member` represents the general actor.
- `Administrator` and `Trainer` are specialized actors.
- Both specialized actors inherit the participation relationship with `Consult Student Information`.
- The administrator has an additional relationship with `Manage Enrollment`.
- The trainer has an additional relationship with `Manage Training Sessions`.

In standard UML notation, the generalization relationship is represented by a solid line ending in a hollow triangular arrowhead that points toward the more general actor.

The direction is important: the specialized actor points toward its general actor.

### 6.2. Use case generalization

Use case generalization allows a specialized use case to inherit the behavior and relationships of a more general use case.

The specialized use case may refine or extend the inherited behavior with additional details.

For example, a system may provide a general use case called `Process Payment`, with specialized forms for different payment methods.

```mermaid
flowchart BT
    General(["Process Payment"])
    Card(["Process Card Payment"])
    Transfer(["Process Bank Transfer"])

    Card -->|"Generalization"| General
    Transfer -->|"Generalization"| General
```

Both specialized use cases represent forms of payment processing and inherit the general characteristics of the parent use case.

Unlike `«include»` and `«extend»`, generalization represents specialization and inheritance rather than the insertion of behavior into another use case.

### 6.3. Generalization semantics

The essential characteristics of generalization are:

| Property | Explanation |
|---|---|
| Direction | From specialized element toward the general element. |
| Notation | Solid line with a hollow triangular arrowhead. |
| Semantics | Specialization and inheritance. |
| Applicability | Actors and use cases. |
| Purpose | Represent common characteristics while preserving specialized behavior. |

Generalization should be used only when a genuine specialization relationship exists.

It should not be used simply to indicate that two actors have similar responsibilities or that two use cases share some internal steps. Other relationships may be more appropriate for those situations.

## 7. The `«include»` relationship

The `«include»` relationship represents the incorporation of the behavior defined by one use case into another use case.

It is primarily used to factor out common behavior that is required by multiple use cases or to make a complex use case easier to understand by separating a mandatory part of its behavior.

The including use case depends on the included use case to complete its behavior.

### 19.7.1. Notation and direction

The `«include»` relationship is represented by a dashed dependency arrow labeled `«include»`.

The arrow points **from the including use case toward the included use case**.

This direction is essential for interpreting the relationship correctly.

```mermaid
flowchart LR
    A(["Register Student"])
    B(["Validate Student Information"])

    A -.->|"«include»"| B
```

The diagram means that `Register Student` incorporates the behavior defined by `Validate Student Information`.

The arrow does not point in the opposite direction.

### 7.2. Mandatory behavior

The included use case represents behavior that is required as part of the execution of the including use case.

For example, when UEMS registers a student, it must validate the submitted information before establishing the enrollment record.

The validation functionality can be represented as a separate use case because it may also be reused by other use cases.

```mermaid
flowchart LR
    Register(["Register Student"])
    Modify(["Modify Student Information"])
    Validate(["Validate Student Information"])

    Register -.->|"«include»"| Validate
    Modify -.->|"«include»"| Validate
```

Both `Register Student` and `Modify Student Information` incorporate the behavior defined by `Validate Student Information`.

This separation reduces duplication in the behavioral model and makes the shared functionality explicit.

### 7.3. Characteristics of `«include»`

| Characteristic | Explanation                                                         |
| -------------- | ------------------------------------------------------------------- |
| Purpose        | Factor out mandatory and reusable behavior.                         |
| Execution      | The included behavior is incorporated into the including use case.  |
| Direction      | Including use case → Included use case.                             |
| Notation       | Dashed dependency arrow labeled `«include»`.                        |
| Independence   | The included use case may be referenced by several other use cases. |

The included use case does not necessarily represent an independent goal for the primary actor. It may represent a reusable part of the behavior required to accomplish a larger goal.

For this reason, extracting every individual operation into an included use case is not recommended. The extracted behavior should provide meaningful conceptual separation or reuse.

## 8. The `«extend»` relationship

The `«extend»` relationship represents the insertion of additional behavior into a base use case under specific conditions.

Unlike `«include»`, which represents behavior incorporated as part of the including use case, `«extend»` models behavior that is conditional or supplementary.

The base use case remains meaningful and complete without the extending use case.

### 8.1. Notation and direction

The `«extend»` relationship is represented by a dashed dependency arrow labeled `«extend»`.

The arrow points **from the extending use case toward the base use case**.

This is the reverse of the direction used by `«include»`.

```mermaid
flowchart LR
    Apply(["Apply Discount"])
    Register(["Register Student"])

    Apply -.->|"«extend»"| Register
```

The diagram indicates that `Apply Discount` adds behavior to `Register Student` under the conditions defined by the extension.

The base use case does not depend on the extension to remain meaningful.

### 8.2. Conditional behavior

Consider a student registration process in which a discount may be applied when the student satisfies specific eligibility conditions.

The ordinary registration process can be completed without applying a discount. However, if the student qualifies, the system may execute the additional behavior represented by `Apply Discount`.

```mermaid
flowchart LR
    Register(["Register Student"])
    Discount(["Apply Discount"])

    Discount -.->|"«extend»"| Register
```

The extension is conditional. It does not mean that every execution of `Register Student` must perform `Apply Discount`.

This distinction is fundamental to the semantics of the relationship.

### 8.3. Extension points

An **extension point** identifies a specific location within the behavior of a base use case where an extending use case may insert additional behavior.

Extension points are declared within the base use case.

For example, the use case `Register Student` may define an extension point called `Before Final Confirmation`.

The `Apply Discount` use case can then extend the base use case at that point when the eligibility condition is satisfied.

Conceptually:

```mermaid
flowchart TD
    A["Register Student"]
    B["Validate student information"]
    C["Select course"]
    D["Extension point: Before Final Confirmation"]
    E["Confirm registration"]

    A --> B --> C --> D --> E

    F["Apply Discount"]
    F -.->|"«extend» at extension point"| D
```

This diagram is a conceptual representation of the insertion point. In a formal UML use case model, the extension point belongs to the base use case and is referenced by the extending relationship.

### 8.4. Characteristics of `«extend»`

| Characteristic   | Explanation                                                               |
| ---------------- | ------------------------------------------------------------------------- |
| Purpose          | Represent conditional or supplementary behavior.                          |
| Execution        | The additional behavior occurs when the specified condition is satisfied. |
| Direction        | Extending use case → Base use case.                                       |
| Notation         | Dashed dependency arrow labeled `«extend»`.                               |
| Independence     | The base use case remains meaningful without the extension.               |
| Extension points | Identify where the additional behavior can be inserted.                   |

An extension may be associated with a condition that determines whether the additional behavior is executed.

For example:

`[Student satisfies discount eligibility criteria]`

The condition is evaluated in the context of the base use case's behavior. If it is satisfied, the extending behavior may be inserted at the specified extension point.

## 9. Differences between `«include»`, `«extend»`, and generalization

These relationships are frequently confused because they all connect use cases or actors. However, their semantics are fundamentally different.

| Aspect              | `«include»`                                 | `«extend»`                                   | Generalization                                         |
| ------------------- | ------------------------------------------- | -------------------------------------------- | ------------------------------------------------------ |
| Main purpose        | Incorporate reusable behavior.              | Add conditional behavior.                    | Represent specialization and inheritance.              |
| Relationship type   | Dependency.                                 | Dependency.                                  | Generalization.                                        |
| Direction           | Including → Included.                       | Extending → Base.                            | Specialized → General.                                 |
| Behavior            | Required as part of the including use case. | Additional and conditional.                  | Inherited and specialized.                             |
| Base behavior       | Depends on the included behavior.           | Remains meaningful without the extension.    | Specialized element inherits from the general element. |
| Typical application | Shared validation or authentication.        | Optional discount or exceptional processing. | Specialized actors or specialized use cases.           |

The following decision model summarizes when each relationship is appropriate:

```mermaid
flowchart TD
    A["Two model elements are related"]
    B{"Is one a specialized form of the other?"}
    C["Use Generalization"]
    D{"Must one use case incorporate the other's behavior?"}
    E["Use «include»"]
    F{"Does one use case add conditional behavior to another?"}
    G["Use «extend»"]
    H["Use an association or reconsider the model"]

    A --> B
    B -->|Yes| C
    B -->|No| D
    D -->|Yes| E
    D -->|No| F
    F -->|Yes| G
    F -->|No| H
```

The decision should be based on the actual behavioral semantics, not merely on the visual similarity of the relationships.

### 9.1. Common modeling errors

**Using `«include»` for optional behavior**

If a behavior is executed only under certain conditions and the base use case remains complete without it, `«extend»` may be more appropriate.

**Using `«extend»` for mandatory behavior**

If the base use case always requires another use case's behavior, `«include»` is generally the correct relationship.

**Reversing the arrows**

The direction of the dependency arrow is not interchangeable:

- `«include»`: including use case points to the included use case.
- `«extend»`: extending use case points to the base use case.

**Using generalization to represent code reuse**

Generalization is not simply a mechanism for avoiding duplicated steps. It represents a specialization relationship between model elements.

**Creating excessive use cases**

Not every validation, calculation, database operation, or interface interaction should become a separate use case. Excessive decomposition makes the diagram difficult to interpret and can obscure the goals that the system provides to its actors.

## 10. Complete UEMS use case model

The following model combines the principal concepts introduced in this lesson.

The example represents a simplified University Enrollment Management System with students, administrative staff, trainers, and an external payment service.

It includes:

- Actor generalization.
- Actor–use case associations.
- Use case generalization.
- Mandatory behavior through `«include»`.
- Conditional behavior through `«extend»`.

```mermaid
flowchart LR
    Student["Student"]
    Staff["Staff Member"]
    Admin["Administrator"]
    Trainer["Trainer"]
    Payment["External Payment Service"]

    Admin -->|"Generalization"| Staff
    Trainer -->|"Generalization"| Staff

    subgraph UEMS["University Enrollment Management System"]
        Register(["Register Student"])
        Modify(["Modify Student Information"])
        Validate(["Validate Student Information"])
        Process(["Process Payment"])
        Card(["Process Card Payment"])
        Discount(["Apply Discount"])
        Consult(["Consult Enrollment"])
        Attendance(["Record Attendance"])
        Report(["Generate Attendance Report"])

        Card -->|"Generalization"| Process

        Register -.->|"«include»"| Validate
        Modify -.->|"«include»"| Validate
        Register -.->|"«include»"| Process

        Discount -.->|"«extend»"| Register
    end

    Student --- Register
    Student --- Consult
    Student --- Process

    Staff --- Consult
    Admin --- Modify
    Admin --- Report
    Trainer --- Attendance

    Process --- Payment
```

### 19.10.1. Interpretation of the model

**Actor generalization**

`Administrator` and `Trainer` specialize the general actor `Staff Member`. They inherit the general participation relationship with `Consult Enrollment`, while each has additional responsibilities.

**Actor associations**

Students interact with registration, enrollment consultation, and payment functionality. Administrators manage student information and generate reports. Trainers record attendance. The external payment service participates in payment processing.

**Use case generalization**

`Process Card Payment` specializes `Process Payment`, representing a particular form of payment processing.

**Include relationships**

`Register Student` includes `Validate Student Information` and `Process Payment`. Similarly, `Modify Student Information` includes validation.

The included behavior is required as part of the corresponding base functionality.

**Extend relationship**

`Apply Discount` extends `Register Student`. It represents additional behavior that occurs only when the applicable eligibility conditions are satisfied.

The model is intentionally simplified. A production-level UEMS model would require further analysis of payment alternatives, enrollment policies, authorization rules, and the responsibilities of each actor.

The diagram also demonstrates why use case modeling should be performed in conjunction with textual specifications. The diagram establishes the functional relationships, but it does not define the complete sequence of interactions or the detailed business rules.

## 11. Textual use case specifications

A use case diagram provides a visual overview of system functionality. However, it cannot express all the information necessary to define the behavior of a use case precisely.

For this reason, each significant use case should be accompanied by a textual specification.

A textual use case specification describes the interaction between an actor and the system in a structured format.

A commonly used specification contains the following elements:

| Element | Description |
|---|---|
| Identifier | Unique identifier assigned to the use case. |
| Name | Descriptive name of the functionality. |
| Primary actor | Actor that initiates the interaction to achieve a goal. |
| Supporting actors | External entities that provide services during execution. |
| Stakeholders and interests | Parties affected by the use case and their relevant expectations. |
| Trigger | Event that initiates the interaction. |
| Preconditions | Conditions that must be satisfied before execution begins. |
| Postconditions | Conditions guaranteed after successful completion. |
| Main success scenario | Normal sequence of interactions that achieves the goal. |
| Alternative flows | Other valid paths through the interaction. |
| Exceptions | Conditions that prevent normal completion or require error handling. |
| Special requirements | Additional functional or non-functional requirements relevant to the use case. |

### 11.1. Example: Register Student

**Identifier:** UC-01  
**Name:** Register Student  
**Primary actor:** Student  
**Supporting actor:** External Payment Service

**Stakeholders and interests**

- Student: Wants to register successfully and receive confirmation.
- University administration: Requires accurate student and enrollment records.
- Payment service: Requires valid payment information when payment processing is requested.

**Trigger**

The student requests registration through the UEMS interface.

**Preconditions**

- The UEMS is available.
- The student has access to the registration functionality.
- The registration period is open.

**Postconditions**

- A valid enrollment record is created.
- The registration status is stored.
- A confirmation is made available to the student.

**Main success scenario**

1. The student accesses the registration functionality.
2. The system requests the necessary student information.
3. The student provides the requested information.
4. The system validates the submitted information.
5. The system displays the available courses.
6. The student selects a course.
7. The system verifies course availability and registration eligibility.
8. The system calculates the applicable registration amount.
9. The student confirms the registration.
10. The system processes the required payment.
11. The system creates the enrollment record.
12. The system displays the registration confirmation.

**Alternative flows**

- If the submitted information is invalid, the system identifies the validation errors and requests corrections.
- If the selected course has no available capacity, the system informs the student and allows another selection.
- If payment processing fails, the system informs the student and does not mark the registration as successfully paid.
- If the student satisfies the discount eligibility criteria, the system applies the corresponding discount before final payment confirmation.

**Special requirements**

- Student information must be protected against unauthorized access.
- Registration records must remain consistent after payment processing.
- The system must provide a clear confirmation of successful registration.

This specification provides information that cannot be inferred from the diagram alone, particularly the order of interactions, preconditions, postconditions, and alternative flows.

## 12. Relationship with other UML diagrams

Use case diagrams are part of a broader system modeling process. They establish functional scope and identify external interactions, but other UML diagrams are needed to describe the internal behavior and structure of the system.

| Diagram | Relationship with use case modeling |
|---|---|
| Activity diagram | Describes the workflow and control flow of a use case. |
| Sequence diagram | Describes the chronological exchange of messages between actors and system objects. |
| Communication diagram | Describes interactions through the structural relationships between participating objects. |
| Class diagram | Defines the structural elements that support the functionality described by use cases. |
| State machine diagram | Describes how an entity changes state in response to events during system execution. |

For example, the use case `Register Student` may be expanded into an activity diagram to describe its workflow, a sequence diagram to model communication between the student interface and internal components, and a class diagram to identify the classes responsible for registration.

This establishes a relationship between requirements modeling, behavioral modeling, and structural modeling.

A use case diagram should therefore not be interpreted as a complete representation of the system. It is one perspective within a collection of complementary models.

## 13. Modeling guidelines

A technically sound use case model should satisfy the following principles:

1. **Define the subject clearly.** The system boundary must establish which functionality belongs to the system being modeled.

2. **Identify actors by their external roles.** Do not model internal software components, database tables, or implementation classes as actors.

3. **Name use cases according to their goals.** Use concise verb–object names that describe externally meaningful functionality.

4. **Maintain an appropriate abstraction level.** Avoid representing every internal operation as an independent use case.

5. **Use associations to represent participation.** Connect actors only to the use cases in which they actually participate.

6. **Apply generalization only when specialization exists.** The specialized element must genuinely represent a more specific form of the general element.

7. **Use `«include»` for mandatory incorporated behavior.** The including use case must incorporate the behavior represented by the included use case.

8. **Use `«extend»` for conditional supplementary behavior.** The base use case must remain meaningful without the extension.

9. **Preserve relationship direction.** The direction of generalization, inclusion, and extension has specific UML semantics.

10. **Complement diagrams with textual specifications.** Important use cases require detailed descriptions of their normal and alternative flows.

11. **Maintain consistency with other models.** Actors, use cases, and requirements should correspond to the system's other behavioral and structural representations.

## 14. UML notation reference

| Element         | UML representation                   | Meaning                                            |
| --------------- | ------------------------------------ | -------------------------------------------------- |
| Actor           | Stick figure or `«actor»` classifier | External role.                                     |
| Use case        | Ellipse                              | Unit of system functionality.                      |
| System boundary | Rectangle                            | Scope of the subject.                              |
| Association     | Solid line                           | Participation or communication.                    |
| Generalization  | Solid line with hollow triangle      | Specialization and inheritance.                    |
| `«include»`     | Dashed dependency arrow              | Mandatory incorporation of behavior.               |
| `«extend»`      | Dashed dependency arrow              | Conditional extension of behavior.                 |
| Extension point | Named point within a base use case   | Location where extension behavior may be inserted. |

>[!note]
>**Notation note:** The diagrams in this lesson use Mermaid flowcharts to provide copyable visual representations in Obsidian. Mermaid flowcharts are not a complete implementation of UML use case diagram notation. In particular, their arrowheads and shapes do not reproduce every UML graphical convention exactly. The UML semantics and relationship directions described above remain the reference for interpreting the models.

For formal UML notation, use a UML-compliant modeling tool or a PlantUML use case diagram when exact actor, ellipse, system-boundary, and relationship notation is required.
