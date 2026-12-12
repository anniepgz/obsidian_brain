**Purpose, evolution, modeling concepts, elements, and notation**

## 1. Introduction to UML

### 1.1. Definition

The **Unified Modeling Language (UML)** is a standardized visual modeling language used to specify, visualize, construct, and document the artifacts of software systems.

It was developed to establish a common notation for representing software structures, interactions, and behavior, particularly in object-oriented and component-based systems.

> [!info]
UML is maintained by the Object Management Group (OMG), an international standards consortium responsible for developing and maintaining technological specifications.
The current formal specification listed by OMG is **UML 2.5.1**, adopted in December 2017.

Its purpose is not simply to produce graphical representations of software. UML establishes a defined vocabulary of modeling elements, relationships, and rules that allow software engineers to describe systems with a consistent interpretation.

The language can be applied throughout the software lifecycle, from requirements analysis and architectural design to implementation, testing, and documentation.

### 1.2. What UML Is and What It Is Not

A common conceptual mistake is to treat UML as a development methodology or a programming language. It is neither.

UML is a **modeling language**, meaning that it provides a standardized notation for describing systems without prescribing the entire process through which those systems must be developed.

|Concept|Purpose|
|---|---|
|UML|Describes systems through standardized models and diagrams.|
|Development methodology|Establishes methods and practices for organizing software development.|
|Programming language|Expresses executable computational instructions.|
|Software process model|Organizes development activities and their relationships throughout the lifecycle.|
|Modeling tool|Provides an environment for creating, editing, storing, and exchanging models.|

For example, a team can use UML while following Waterfall, Scrum, or another development approach. UML does not prescribe which methodology must be selected.

Likewise, a UML class diagram can represent a software structure without automatically generating the corresponding source code.

Although model-driven engineering techniques can transform UML models into executable implementations, this requires additional modeling conventions, tools, and transformation mechanisms.

**An essential distinction:** UML standardizes how systems can be modeled, not how every software project must be managed or developed.

## 2. Purpose and Importance of UML

The development of complex software systems requires a way to represent their structure and behavior before implementation.

Source code alone is not always an effective medium for communicating architectural decisions, understanding dependencies, or discussing interactions between components.

UML addresses this problem through visual abstraction.

### 2.1. Specification

Specification involves describing the characteristics, structure, and behavior expected from a system through precisely defined models.

For example, a class diagram can specify the classes, attributes, operations, and relationships required by a university enrollment application.

A sequence diagram can specify how the application components interact when a student requests enrollment.

These representations provide technical descriptions that can support subsequent engineering activities.

### 2.2. Visualization

Visualization makes complex systems easier to understand by representing relevant information graphically.

Rather than examining thousands of lines of source code, an engineer can inspect a diagram that exposes the principal components, relationships, or interactions.

This is especially useful during architectural discussions, requirements analysis, and technical reviews.

### 2.3. Construction

UML models can serve as a basis for software construction.

In conventional development, engineers use diagrams as design references while manually implementing the corresponding components.

In model-driven engineering (MDE), more formal models can be transformed into source code or executable artifacts through specialized tools.

However, not every UML diagram is executable or sufficiently detailed for automatic code generation.

### 2.4. Documentation

UML can document the architecture, design decisions, system interactions, and behavior of an existing or proposed software product.

This documentation facilitates communication between developers, architects, testers, and maintenance engineers.

It also preserves technical knowledge that might otherwise exist only in the understanding of individual developers.

### 2.5. Summary of UML's purposes

|Purpose|Main contribution|
|---|---|
|Specification|Defines relevant system properties and behavior.|
|Visualization|Makes complex structures and interactions understandable.|
|Construction|Provides models that can guide or support implementation.|
|Documentation|Preserves and communicates system knowledge.|

These purposes are not independent. A single UML model may support architectural specification, stakeholder communication, and technical documentation simultaneously.

## 3. Historical Evolution of UML

### 3.1. The Object-Oriented Modeling Problem

During the late 1980s and early 1990s, object-oriented software development became increasingly influential.

Different researchers and organizations introduced their own approaches to object-oriented analysis and design. These approaches included different modeling concepts, graphical representations, and methodological procedures.

By 1994, the number of competing modeling languages had increased considerably. Although many shared similar principles, they expressed these concepts through different notations.

This situation created fragmentation within the software engineering community. Engineers working with different methods and tools often had difficulty exchanging models and interpreting one another's documentation.

The need for a common modeling language became increasingly evident.

### 3.2. The Three Foundational Methods

UML emerged from the unification of three particularly influential object-oriented methods.

|Method|Principal contributor|Contribution|
|---|---|---|
|Booch Method|Grady Booch|Object-oriented analysis and design notation, emphasizing system architecture and design.|
|Object Modeling Technique (OMT)|James Rumbaugh|Object, dynamic, and functional modeling.|
|Object-Oriented Software Engineering (OOSE) / Objectory|Ivar Jacobson|Use cases and actor-oriented requirements and analysis.|

The three contributors are commonly known as the _Three Amigos_.

Their work established the foundations of a unified modeling language that combined concepts from the three approaches.


### 3.3. Historical Timeline

```mermaid
timeline
    title Evolution of UML
    1989–1994 : Proliferation of object-oriented modeling methods
               : Methodological fragmentation
    1994 : Booch and Rumbaugh begin unification
    1995 : Jacobson joins Rational
         : OOSE incorporated
    1996 : UML 0.9 and 0.91
    1997 : UML 1.0 submitted
         : UML 1.1 adopted by OMG
    2005 : UML 2.0 adopted
    2015 : UML 2.5
    2017 : UML 2.5.1 published
```

The historical development of UML is important because it explains why the language combines different modeling perspectives rather than focusing exclusively on class-based object-oriented design.
Its evolution also demonstrates the importance of standardization and interoperability in professional software development.


## 4. Fundamental Concepts of UML Modeling

Before understanding the individual UML diagrams, it is necessary to understand what constitutes a model and how that model represents a system.

### 4.1. System Modeling

System modeling is the process of constructing abstract representations of a system.

A system can contain numerous components, relationships, interactions, and operational states. Representing all of these characteristics simultaneously would frequently produce an excessively complex description.

A model therefore selects the information relevant to a particular analytical or engineering purpose. Is an abstract view of a system that deliberately omits some details to make its relevant characteristics easier to understand.

### 4.2. Model Versus Diagram

These concepts are related but not equivalent.

A **model** is the underlying representation of the system, consisting of elements and relationships that express statements about the modeled system.

A **diagram** is a graphical representation of selected elements from that model, organized to communicate a particular perspective.

Consequently, one system model can be represented through several complementary diagrams.

For example, a university enrollment system can have:

- A class diagram describing its classes and structural relationships.
- A use case diagram describing its external actors and system functionality.
- A sequence diagram describing the interactions involved in enrollment.
- An activity diagram describing the workflow of the enrollment operation.
- A state machine diagram describing the possible states of an enrollment record.

Each diagram describes a different aspect of the same system.

```mermaid
flowchart TD
    A["University Enrollment System<br/>UML Model"]

    A --> B["Structural View<br/>Class Diagram"]
    A --> C["Interaction View<br/>Sequence Diagram"]
    A --> D["Functional View<br/>Use Case Diagram"]
    A --> E["Workflow View<br/>Activity Diagram"]
    A --> F["Lifecycle View<br/>State Machine Diagram"]
```

The model is not equivalent to any individual diagram. Each diagram exposes selected information while leaving other aspects outside its scope.

This distinction becomes especially important when a project maintains several diagrams describing the same elements. Changes in one part of the model may require corresponding updates in other diagrams.

### 4.3. Modeling Perspectives

There are four fundamental perspectives through which software systems can be modeled.

| Perspective        | What it represents                                                          | Typical UML diagrams                            |
| ------------------ | --------------------------------------------------------------------------- | ----------------------------------------------- |
| External / Context | The system's environment and its boundaries.                                | Use case diagrams; contextual representations.  |
| Interaction        | Communication between the system, external actors, and internal components. | Use case, sequence, and communication diagrams. |
| Structural         | Organization of the system and its components or data.                      | Class, object, component, and package diagrams. |
| Behavioral         | Dynamic behavior and responses to events.                                   | Activity and state machine diagrams.            |

These perspectives are complementary. A structural model does not adequately explain how a system behaves during execution, while a behavioral model may not expose the complete architecture underlying that behavior.

A reliable system description generally requires multiple representations.

## 5. Fundamental Architecture of the UML Language

A particularly important aspect of UML is that it is not simply a collection of drawings. It is a formally defined language containing concepts, rules, and representations.

The OMG specification establishes three fundamental components:

1. Abstract syntax.
2. Semantics.
3. Concrete syntax (notation).

Understanding these concepts is necessary to interpret UML diagrams correctly.

### 5.1. Abstract Syntax

Abstract syntax defines the modeling elements available in UML and the rules governing their relationships.

It establishes what kinds of elements can exist in a model and how they can be combined.

For example, a UML model can contain classes, interfaces, attributes, operations, associations, dependencies, and behaviors.

The abstract syntax is formally represented through the UML **metamodel**.

A metamodel is a model that defines the structure and rules of another modeling language.

For UML, the metamodel specifies the concepts and relationships that constitute the language itself.

This makes it possible for modeling tools to determine whether a model contains valid UML elements and relationships.

### 5.2. Semantics

Semantics defines the meaning of the modeling elements.

It explains what a particular element or relationship represents within the system being modeled.

For example, a generalization relationship has a specific meaning: it indicates that one classifier is a specialization of another.

Its interpretation is not determined merely by the appearance of a line. The relationship's graphical notation and its formally defined meaning must correspond.

The UML specification distinguishes:

**Structural semantics:** Defines the meaning of structural elements and relationships at a particular point in the system's modeled existence.

**Behavioral semantics:** Defines the meaning of elements describing how systems and their objects behave and change over time.

This distinction is fundamental because a class diagram and a sequence diagram do not describe the same kind of information, even when they refer to the same objects.

### 5.3. Concrete Syntax and Notation

Concrete syntax defines how the elements of the language are visually represented.

It establishes the symbols, connectors, arrowheads, compartments, and textual conventions used in UML diagrams.

For example:

- A class is represented by a rectangular classifier symbol.
- An actor is conventionally represented by a stick figure.
- A use case is represented by an ellipse.
- A generalization relationship uses a solid line with a hollow triangular arrowhead.
- A dependency relationship uses a dashed arrow.

The notation allows a model to be communicated visually.

### 5.4. Relationship Between Syntax, Semantics, and Notation

Consider a simple class diagram containing `Student` and `Enrollment`.

```mermaid
classDiagram
    class Student {
        -studentId: String
        +enroll(): Boolean
    }

    class Enrollment {
        -enrollmentId: String
        -status: String
    }

    Student "1" --> "0..*" Enrollment : has
```

This example can be understood through three dimensions:

|Dimension|Interpretation|
|---|---|
|Abstract syntax|The model contains two classes and an association with defined multiplicities.|
|Semantics|Each student can have zero or many enrollment records; each enrollment belongs to one student.|
|Concrete notation|Rectangles represent classes, connecting lines represent associations, and labels indicate multiplicity.|

The visual symbols alone are insufficient if their meaning is misunderstood.

For example, a hollow triangular arrowhead and a simple arrow may look similar but represent different UML relationships.

## 6. Fundamental UML Model Elements

The UML specification identifies several fundamental categories of model elements. These provide the conceptual foundation for its structural and behavioral representations.

### 6.1. Classifiers

A **classifier** describes a set of objects sharing common characteristics.

It defines properties that instances can possess and, where applicable, behavior that they can perform.

Examples include:

| Classifier | Meaning                                                                      |
| ---------- | ---------------------------------------------------------------------------- |
| Class      | Describes objects with common attributes and operations.                     |
| Interface  | Defines a contract of available operations or services.                      |
| Component  | Represents a modular software unit with defined interfaces and dependencies. |
| Node       | Represents a computational resource in a deployment environment.             |
| Data Type  | Defines a domain of values and associated characteristics.                   |

A `Student` class, for example, describes the structure and behavior that individual student objects can possess.

An object such as `student123` represents a particular instance of that class.

### 6.2. Events

An event represents an occurrence that has some consequence within the system being modeled.

Events can cause a system to respond, alter its state, or initiate an activity.

Examples in a university application include:

- A student submits an enrollment request.
- A payment confirmation is received.
- The enrollment period closes.
- An administrator cancels a course offering.

Events are particularly important in behavioral modeling, especially state machine and interaction diagrams.

### 6.3. Behaviors

A behavior describes a set of possible executions involving actions and events.

It explains how the system performs operations and how its elements respond to occurrences.

Examples include:

- Processing an enrollment request.
- Validating academic prerequisites.
- Calculating a student's academic average.
- Generating an enrollment report.

UML supports several ways of representing behavior, including activities, interactions, and state machines.

### 6.4. Structural and Behavioral Elements

The relationship between these concepts can be summarized as follows:

```mermaid
flowchart TD
    A["UML Model Elements"]

    A --> B["Structural Elements"]
    A --> C["Behavioral Elements"]

    B --> D["Classifiers"]
    B --> E["Properties"]
    B --> F["Relationships"]

    C --> G["Events"]
    C --> H["Actions"]
    C --> I["Behaviors"]

    D --> J["Objects and System Structure"]
    G --> K["Occurrences and Triggers"]
    H --> L["Operations and Execution"]
```

The UML specification explains that structural semantics provide the foundation for behavioral semantics because behavior describes how elements of a modeled system interact and change state over time.

## 7. Relationships Between UML Elements

UML relationships describe how model elements are connected and how they depend on one another.

The following relationships are essential to recognize before studying class diagrams in detail.

| Relationship   | Meaning                                                                              | General notation                  |
| -------------- | ------------------------------------------------------------------------------------ | --------------------------------- |
| Association    | Structural relationship between classifiers.                                         | Solid line.                       |
| Dependency     | One element relies on another element.                                               | Dashed arrow.                     |
| Generalization | Specialized classifier inherits characteristics from a more general classifier.      | Solid line with hollow triangle.  |
| Realization    | One element implements or fulfills a specification established by another.           | Dashed line with hollow triangle. |
| Aggregation    | Represents a whole-part relationship with shared or independent part existence.      | Solid line with hollow diamond.   |
| Composition    | Represents a strong whole-part relationship with ownership and lifecycle dependence. | Solid line with filled diamond.   |

These relationships will be studied in greater depth in [[Topic 20. CLASS DIAGRAMS.|Topics 20]] and [[Topic 21. RELATIONSHIPS BETWEEN CLASSES|21]].

For now, the essential principle is that UML relationship symbols possess specific meanings. Replacing one connector with another changes the statement made by the model.

## 8. UML Notation: Reading and Interpreting Diagrams

The notation is the visible language of UML. Correct interpretation requires understanding the meaning of its shapes, labels, lines, and annotations.

Different diagram types use different combinations of notation elements, but several general conventions appear repeatedly.

### 8.1. Classifier Notation

Classes are conventionally represented using rectangles divided into compartments.

A basic class representation contains:

1. Classifier name.
2. Attributes.
3. Operations.

```mermaid
classDiagram
    class Student {
        -studentId: String
        -fullName: String
        -email: String
        +enroll(courseId: String): Boolean
        +viewAcademicRecord(): void
    }
```

The first compartment identifies the class. The second specifies its attributes, and the third describes its operations.

This representation allows developers to understand the structural characteristics and available behavior of a classifier.

### 8.2. Visibility Notation

UML uses visibility markers to describe the accessibility of attributes and operations.

| Symbol | Visibility | Meaning                                                                      |
| ------ | ---------- | ---------------------------------------------------------------------------- |
| `+`    | Public     | Accessible to other classifiers.                                             |
| `-`    | Private    | Accessible only within the defining classifier.                              |
| `#`    | Protected  | Accessible within the defining classifier and its permitted specializations. |
| `~`    | Package    | Accessible within the relevant package visibility scope.                     |

For example:

```
Student
-------------------------
- studentId: String
- email: String
+ enroll(): Boolean
+ viewRecord(): void
```

The attributes are private, while the operations are public.

This notation communicates aspects of encapsulation and access control in object-oriented design.

### 8.3. Attribute and Operation Notation

A UML attribute commonly follows this general structure:

```
[visibility] name: Type [multiplicity] = defaultValue
```

Example:

```
- enrollmentDate: Date
- credits: Integer
- email: String [1]
```

An operation follows this structure:

```
[visibility] name(parameter: Type): ReturnType
```

Example:

```
+ enroll(courseId: String): Boolean
```

The operation accepts a course identifier and returns a Boolean result.

The notation provides a language-independent description of the classifier's interface and structure.

### 8.4. Multiplicity

Multiplicity specifies how many instances can participate in a relationship or how many values a property can contain.

| Notation | Interpretation        |
| -------- | --------------------- |
| `1`      | Exactly one.          |
| `0..1`   | Zero or one.          |
| `*`      | Zero or more.         |
| `0..*`   | Zero or more.         |
| `1..*`   | One or more.          |
| `2..5`   | Between two and five. |

For example, in a university enrollment system, one student may have zero or more enrollment records.

```mermaid
classDiagram
    Student "1" --> "0..*" Enrollment : has
```

Multiplicity is essential because it specifies structural rules that cannot be inferred merely from the existence of a relationship.

### 8.5. Stereotypes, Constraints, and Notes

UML provides additional notation for refining the meaning of modeling elements.

**Stereotypes**

Stereotypes specialize an existing UML element by assigning it a more specific modeling role.

They are written using double angle quotation marks.

Examples:

```
«interface»
PaymentService
```

```
«entity»
Student
```

The stereotypes classify the modeled elements according to conventions established by the applied UML profile or modeling context.

**Constraints**

Constraints establish conditions or restrictions that model elements must satisfy. They are conventionally written inside braces.

Example:

```
CourseOffering
-------------------------
capacity: Integer
{capacity > 0}
```

The expression indicates that the capacity must be greater than zero.

**Notes**

Notes provide explanatory information associated with model elements. They are conventionally represented by a rectangle with a folded corner and connected through an annotation relationship.

Notes are useful for clarifying assumptions, documenting decisions, and explaining details that would otherwise make the diagram unnecessarily complicated.

### 8.6. Common Behavioral Notation

Behavioral diagrams use additional graphical conventions.

|Element|Typical representation|Purpose|
|---|---|---|
|Initial node|Filled black circle|Marks the beginning of an activity or state machine.|
|Final node|Circle surrounding a filled circle|Marks termination.|
|Action|Rounded rectangle|Represents an executable activity or task.|
|Decision node|Diamond|Controls alternative paths.|
|Lifeline|Vertical dashed line|Represents a participant over time in a sequence diagram.|
|Message|Horizontal arrow|Represents communication between participants.|
|State|Rounded rectangle|Represents a condition or state of an object.|
|Transition|Directed arrow|Represents movement between states.|

The meaning of these elements depends on the diagram type and the formal UML rules governing their use.

### 8.7. Why Arrowheads and Connectors Matter

In UML, a connector is not simply a graphical line used to improve the appearance of a diagram.

Its shape and direction express a specific semantic relationship.

For example, in a generalization relationship, the hollow triangular arrowhead points toward the more general classifier.

In a dependency relationship, a dashed arrow points toward the element on which another element depends.

Confusing these notations changes the interpretation of the system.

This is particularly important in class diagrams, where associations, dependencies, generalizations, realizations, aggregations, and compositions express fundamentally different relationships.

## 9. Classification of UML Diagrams

UML provides different diagram types because no single diagram can adequately describe every aspect of a complex software system.

Its diagrams are organized into two principal families: **Structural Diagrams** and **Behavioral Diagrams**.

UML 2.5.1's official taxonomy, presented in Annex A, Figure A.5, identifies fourteen diagram types.

### 9.1. Structural Diagrams

Structural diagrams describe the static organization of a system. They focus on the elements that constitute the system, their properties, and their relationships.

They answer questions such as:

- What components or classes exist?
- How are the elements related?
- How is the system organized?
- Where are its components deployed?

\The seven structural diagrams are:

|Diagram|Purpose|
|---|---|
|Class Diagram|Describes classes, attributes, operations, and relationships.|
|Object Diagram|Represents specific object instances and their relationships at a particular moment.|
|Package Diagram|Organizes model elements into packages and represents dependencies between them.|
|Component Diagram|Represents software components, interfaces, and dependencies.|
|Composite Structure Diagram|Shows the internal structure of a classifier, including its parts and connectors.|
|Deployment Diagram|Represents the physical deployment of software artifacts on computational nodes.|
|Profile Diagram|Defines extensions to UML through stereotypes, constraints, and related profile elements.|

An important distinction is that structural diagrams do not primarily describe the sequence of events during system execution. They describe the organization of the modeled elements.

For example, a class diagram describes the relationship between `Student`, `CourseOffering`, and `Enrollment`, while a deployment diagram describes the nodes on which the enrollment application and database execute.

### 9.2. Behavioral Diagrams

Behavioral diagrams represent the dynamic characteristics of a system. They describe how the system reacts to events, performs activities, changes state, and interacts with other entities.

They answer questions such as:

- What happens when a user performs an operation?
- Which activities must be executed?
- How do system components exchange information?
- Under what conditions can an object change its state?

The seven behavioral diagrams are:

| Diagram                      | Purpose                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| Use Case Diagram             | Represents actors and the functionality they expect from a system.                          |
| Activity Diagram             | Represents workflows, actions, decisions, and parallel execution.                           |
| State Machine Diagram        | Represents states, events, and transitions throughout an object's lifecycle.                |
| Sequence Diagram             | Represents messages exchanged between participants in chronological order.                  |
| Communication Diagram        | Represents interactions through the structural relationships between participating objects. |
| Interaction Overview Diagram | Provides an overview of interactions and their control flow.                                |
| Timing Diagram               | Represents changes in states or values in relation to time.                                 |

The final four are interaction diagrams, which constitute a specialized group within behavioral modeling.

### 9.3. Structural vs. Behavioral Modeling

The distinction can be summarized through a simple example.

A university enrollment system contains a `Student` class, an `Enrollment` class, and a `CourseOffering` class.

A structural perspective describes these elements and their relationships.

A behavioral perspective describes what happens when a student requests enrollment, including the messages exchanged, prerequisite validation, and final registration.

```mermaid
flowchart TD
    A["UML Diagrams"]

    A --> B["Structural Diagrams"]
    A --> C["Behavioral Diagrams"]

    B --> D["Classes and Objects"]
    B --> E["Components and Packages"]
    B --> F["Deployment and Internal Structure"]
    B --> G["Profiles"]

    C --> H["Use Cases"]
    C --> I["Activities and State Machines"]
    C --> J["Interactions"]

    J --> K["Sequence"]
    J --> L["Communication"]
    J --> M["Interaction Overview"]
    J --> N["Timing"]
```

Both perspectives are necessary to understand the system comprehensively. A structural model without behavioral information cannot adequately describe how functionality is executed, while a behavioral model without structural information may lack important architectural context.

## 10. Applying UML to the University Enrollment System

To connect the theoretical concepts with an engineering context, consider the University Enrollment Management System (UEMS) used in previous Stage 2 lessons.

Suppose the system must support course enrollment, academic prerequisite validation, and registration management.

The same software system can be described through several UML diagrams, each addressing a different modeling question.

### 10.1. Structural Representation: Class Diagram

The following diagram represents a simplified part of the system's logical structure.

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
        -status: String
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

Interpretation:

A student may have multiple enrollment records, while each enrollment record is associated with exactly one student.

Similarly, a course offering may receive multiple enrollment records, while each enrollment belongs to one offering.

This diagram describes the system's static structure without showing the sequence in which enrollment operations occur.

### 10.2. Interaction Representation: Sequence Diagram

A sequence diagram provides a different perspective. It describes the messages exchanged between participants during a particular operation.

```mermaid
sequenceDiagram
    actor Student
    participant UI as Enrollment Interface
    participant Service as Enrollment Service
    participant Academic as Academic Record Service
    participant Course as Course Offering

    Student->>UI: Request enrollment
    UI->>Service: enroll(studentId, offeringId)

    Service->>Academic: checkPrerequisites(studentId, offeringId)
    Academic-->>Service: Prerequisites satisfied

    Service->>Course: reservePlace()
    Course-->>Service: Place reserved

    Service-->>UI: Enrollment confirmed
    UI-->>Student: Display confirmation
```

The diagram establishes several important details:

- The student initiates the interaction.
- The enrollment interface delegates processing to the enrollment service.
- The enrollment service requests prerequisite verification.
- After successful verification, it requests a place reservation.
- The student receives confirmation after successful processing.

Unlike the class diagram, this representation emphasizes chronological communication rather than static relationships.

### 10.3. Why Both Diagrams Are Necessary

The two diagrams describe the same system but answer different engineering questions.

| Class diagram                             | Sequence diagram                      |
| ----------------------------------------- | ------------------------------------- |
| Describes system structure.               | Describes system interaction.         |
| Represents classifiers and relationships. | Represents participants and messages. |
| Focuses on static organization.           | Focuses on chronological behavior.    |
| Helps establish structural design.        | Helps analyze interaction logic.      |

A complete UML model may contain both representations, alongside other diagrams required to document the system.

## 11. Modeling Rigor and Appropriate Diagram Usage

Not every UML diagram needs the same level of detail or precision.

Sommerville (2016), Chapter 5, pp. 140–141, identifies three common ways graphical models are used.

**Discussion models**

These are created to support communication and analysis during development. They may omit details or use simplified notation when the objective is to explore an idea or clarify a design decision.

**Documentation models**

These describe selected aspects of an existing or proposed system. They do not need to represent the entire system, but the information they contain must be accurate and the notation must be used correctly.

**Detailed or implementation-oriented models**

These provide sufficiently precise representations to support implementation or automatic model transformation. They require greater completeness, consistency, and formal accuracy.

This distinction is important because producing exhaustive diagrams for every project is not necessarily beneficial.

The appropriate modeling effort depends on the complexity of the system, the purpose of the model, the development methodology, and the requirements of the organization.

### 11.1. Characteristics of Good UML Models

A useful UML model should satisfy several practical criteria:

- **Correctness:** Elements and relationships must represent the intended system accurately.
- **Consistency:** Different diagrams describing the same system must not contradict one another.
- **Clarity:** Names, symbols, and relationships must be understandable.
- **Relevance:** Every included element should contribute to the modeling objective.
- **Appropriate abstraction:** Unnecessary implementation details should not obscure the information being communicated.
- **Traceability:** Important model elements should be connectable to requirements and related engineering artifacts.
- **Maintainability:** Models must be updated when significant changes occur in the system.

A diagram with many elements is not necessarily better than a smaller one. The purpose is to communicate meaningful system information without introducing unnecessary complexity.

## 12. Using UML and Mermaid in Obsidian

Since these lessons are being maintained in Obsidian, it is useful to understand the relationship between UML tools and Mermaid diagrams.

Mermaid supports several diagram syntaxes that resemble or represent subsets of UML modeling, particularly:

| Mermaid syntax    | Modeling purpose                                    |
| ----------------- | --------------------------------------------------- |
| `classDiagram`    | Class and structural relationships.                 |
| `sequenceDiagram` | Participant interactions and message sequences.     |
| `stateDiagram-v2` | States and transitions.                             |
| `flowchart`       | General workflows and process-like representations. |

Mermaid is useful for study notes because diagrams can be written as editable text and rendered directly in Obsidian.

However, Mermaid is not a complete implementation of the OMG UML specification. Its diagram types and supported notation cover only selected aspects of UML.

For formal UML modeling, it is preferable to use a dedicated UML modeling tool capable of representing the required elements and relationships according to UML 2.5.1.

**Important:** When using Mermaid for these lessons, treat the diagrams as visual learning representations. Their purpose is to understand UML concepts and notation, not to claim formal UML conformance.