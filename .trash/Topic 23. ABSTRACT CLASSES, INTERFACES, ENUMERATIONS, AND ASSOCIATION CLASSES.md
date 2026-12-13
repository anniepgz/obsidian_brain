## 1. Purpose and Scope

UML class diagrams represent the static structure of an object-oriented system. Beyond ordinary classes and their relationships, UML provides specialized classifiers and modeling mechanisms for representing abstraction, contracts, restricted value sets, and relationships that possess their own attributes and behavior.

Four important concepts extend the expressive capabilities of class diagrams:

| Concept | Primary purpose |
|---|---|
| Abstract classes | Define common structure and behavior for specialized subclasses without permitting direct instantiation |
| Interfaces | Specify contracts that implementing classifiers must fulfill |
| Enumerations | Define a finite set of named values |
| Association classes | Represent relationships that possess their own attributes, operations, or identity |

These elements are particularly important during object-oriented analysis and design because they help separate generalization from implementation, define consistent contracts, restrict domain values, and model complex relationships.

## 2. Abstract Classes

### 2.1 Definition

An abstract class is a classifier that cannot be instantiated directly. It exists to define common properties, operations, and behavior that specialized subclasses inherit or implement.

Abstract classes are used when several classes share structural or behavioral characteristics but represent distinct concrete entities.

Consider a university management system containing different categories of users:

- Students.
- Professors.
- Administrative personnel.

All these entities may share attributes such as an identifier, name, email address, and account status. However, each category may have specialized properties and operations.

Instead of duplicating common characteristics in every class, an abstract superclass can define the shared structure.

For example:

```mermaid
classDiagram
    class User {
        <<abstract>>
        -userId: Integer
        -name: String
        -email: String
        +authenticate()
        +getProfile()
    }

    class Student {
        -studentNumber: String
        +registerCourse()
    }

    class Professor {
        -employeeNumber: String
        +assignGrade()
    }

    class Administrator {
        -department: String
        +manageAccounts()
    }

    User <|-- Student
    User <|-- Professor
    User <|-- Administrator
```

`User` defines the common structure and behavior. `Student`, `Professor`, and `Administrator` specialize that definition.

The abstract class establishes a generalization relationship: the subclasses are specialized forms of the superclass.

### 2.2 Abstract class notation

UML provides two common ways to indicate that a class is abstract:

1. Write the class name in *italics*.
2. Add the property string `{abstract}` or the stereotype-like label `«abstract»` as an explanatory convention.

The italic notation is the standard UML convention for abstract classifiers and abstract operations.

For example:

```text
User
------------------------------
-userId: Integer
-name: String
------------------------------
+authenticate()
```

The class name `User` would be displayed in italics.

In textual representations, the following is also commonly used:

```text
{abstract}
User
------------------------------
-userId: Integer
-name: String
------------------------------
+authenticate()
```

The important semantic property is that the class is abstract, not the particular textual representation chosen by a diagramming tool.

### 2.3 Abstract operations

An abstract class may contain abstract operations.

An abstract operation specifies behavior that must be provided by a concrete subclass. It defines the operation's signature without providing its implementation.

For example:

```text
User
--------------------------------
{abstract}
-userId: Integer
-name: String
--------------------------------
+authenticate(): Boolean
+getPermissions(): Permission [0..*]
```

Suppose `authenticate()` is abstract. Each concrete subclass must provide an implementation compatible with the operation's specification.

UML represents an abstract operation using an italic operation name or an appropriate abstract property declaration.

A class containing an abstract operation must itself be abstract. A concrete subclass must provide implementations for the inherited abstract operations before it can be instantiated.

### 2.4 Abstract classes and inheritance

Abstract classes are closely related to generalization.

A subclass inherits the accessible structural and behavioral features of its superclass, subject to the rules of specialization and redefinition.

For example:

```mermaid
classDiagram
    class Payment {
        <<abstract>>
        +amount: Decimal
        +date: Date
        +process()*
    }

    class CashPayment {
        +process()
    }

    class CardPayment {
        +cardToken: String
        +process()
    }

    Payment <|-- CashPayment
    Payment <|-- CardPayment
```

The abstract `Payment` class defines a common payment contract. `CashPayment` and `CardPayment` provide specialized processing behavior.

The `*` after `process()` in this Mermaid example is a diagramming convention indicating an abstract operation; it is not standard UML operation notation.

### 2.5 When to use abstract classes

An abstract class is appropriate when:

- Several classes share attributes and operations.
- Common behavior can be implemented once and inherited.
- A general concept should not exist as an independent object.
- Subclasses must provide specialized implementations of certain operations.
- The model requires a common superclass to represent a family of related classifiers.

However, abstract classes should not be introduced merely because two classes happen to share a few attributes. Their relationship should represent a genuine specialization relationship.

### 2.6 Abstract classes versus concrete classes

| Characteristic | Abstract class | Concrete class |
|---|---|---|
| Direct instantiation | Not permitted | Permitted |
| Attributes | May define attributes | May define attributes |
| Implemented operations | May contain them | May contain them |
| Abstract operations | May contain them | Cannot remain without implementation |
| Inheritance | May have subclasses | May have subclasses |
| Primary purpose | Define a general abstraction | Represent an instantiable classifier |

An abstract class can contain fully implemented operations. Abstractness does not imply that every operation must be abstract.

## 3. Interfaces

### 3.1 Definition

An interface is a classifier that specifies a contract describing services or behavior that another classifier makes available.

Unlike an ordinary class, an interface primarily defines what a classifier must provide rather than how that behavior is implemented.

Interfaces support abstraction and reduce direct dependence between components.

For example, a university system may need to send notifications through different mechanisms:

- Email.
- SMS.
- In-application notifications.

The system should be able to request that a notification be sent without depending on the implementation details of a particular delivery mechanism.

An interface can define a common contract:

```text
«interface»
NotificationService
--------------------------------
+send(message: String, recipient: String): Boolean
```

Different classes can implement that contract:

```mermaid
classDiagram
    class NotificationService {
        <<interface>>
        +send(message, recipient)*
    }

    class EmailNotification {
        +send(message, recipient)
    }

    class SMSNotification {
        +send(message, recipient)
    }

    class AppNotification {
        +send(message, recipient)
    }

    NotificationService <|.. EmailNotification
    NotificationService <|.. SMSNotification
    NotificationService <|.. AppNotification
```

The diagram expresses that all three concrete classes provide the behavior specified by `NotificationService`.

### 3.2 Interface notation

UML commonly represents an interface in two ways.

**Classifier rectangle notation**

An interface can be displayed using a rectangle with the stereotype `«interface»` above its name.

```text
«interface»
NotificationService
--------------------------------
+send(message: String, recipient: String): Boolean
```

The stereotype identifies the classifier as an interface.

**Lollipop notation**

An interface can also be represented by a small circle connected to the classifier that provides it.

The circle represents the interface, while the connecting line indicates that the classifier provides the specified contract.

<text color="secondary" size="xs">Conceptual representation of a provided interface.</text>

```mermaid
flowchart LR
    C[EmailNotification] --- I((NotificationService))
```

This Mermaid diagram is only a conceptual illustration. The circle is commonly called lollipop notation in UML component diagrams.

### 3.3 Interface realization

A class implements an interface through a UML relationship called *interface realization*.

The relationship is represented by a dashed line with a hollow triangular arrowhead pointing toward the interface.

```mermaid
classDiagram
    class NotificationService {
        <<interface>>
        +send(message, recipient)
    }

    class EmailNotification {
        +send(message, recipient)
    }

    NotificationService <|.. EmailNotification
```

The relationship indicates that `EmailNotification` provides an implementation conforming to the contract defined by `NotificationService`.

This relationship is different from generalization:

- Generalization establishes an inheritance relationship between classifiers.
- Interface realization establishes that a classifier fulfills an interface contract.

### 3.4 Provided and required interfaces

In UML, interfaces can describe both services that a classifier provides and services that it requires.

**Provided interface**

A provided interface represents a service or contract that a classifier offers to other elements.

For example, `EmailNotification` provides the `NotificationService` interface.

**Required interface**

A required interface represents a service that a classifier needs from another component to perform its responsibilities.

For example, a `RegistrationService` may require a `NotificationService` to notify students after successful registration.

```mermaid
flowchart LR
    R[RegistrationService] -. requires .-> N((NotificationService))
    E[EmailNotification] --- N
```

This diagram illustrates a dependency on a notification contract rather than on a specific notification implementation.

The distinction is useful in component-based architectures, where components expose services and declare the services they depend on.

### 3.5 Interfaces and implementation independence

Interfaces reduce coupling by allowing one component to depend on an abstraction instead of a specific implementation.

Consider this design:

```text
RegistrationService
        |
        v
EmailNotification
```

If `RegistrationService` depends directly on `EmailNotification`, replacing the delivery mechanism may require modifications to the registration component.

A more flexible design introduces an interface:

```text
RegistrationService
        |
        v
NotificationService
        ^
        |
EmailNotification
```

Now `RegistrationService` depends on the contract. An alternative implementation can replace `EmailNotification` without changing the contract used by the registration component.

This design is consistent with the Dependency Inversion Principle: high-level modules should depend on abstractions rather than directly on low-level implementation details.

### 3.6 Interfaces versus abstract classes

Interfaces and abstract classes both support abstraction, but they serve different modeling purposes.

| Characteristic | Abstract class | Interface |
|---|---|---|
| Main purpose | Share structure and behavior | Define a contract |
| Instantiation | Cannot be instantiated directly | Cannot be instantiated directly |
| Attributes | Can define instance attributes and state | Can specify properties, but does not serve as a conventional state-sharing superclass |
| Implemented behavior | Can provide implemented operations | Primarily specifies contracts; UML interface operations are contract-oriented |
| Abstract operations | Supported | Operations are typically specified as contracts |
| Inheritance relationship | Generalization | Realization |
| Multiple participation | A class can have multiple generalization relationships subject to UML generalization rules | A classifier can realize multiple interfaces |

An abstract class is especially appropriate when subclasses share state or common implementation. An interface is appropriate when different classifiers must provide compatible services, even if they are otherwise unrelated.

A class may inherit from an abstract class and realize several interfaces simultaneously.

### 3.7 When to use interfaces

Interfaces are appropriate when:

- Different classes must expose the same set of operations.
- Implementations should be interchangeable.
- Components must communicate through stable contracts.
- A class must fulfill several independent behavioral contracts.
- The architecture should minimize dependencies on concrete implementations.

Interfaces are especially important in systems with multiple implementations of the same service, such as storage providers, authentication mechanisms, notification systems, and payment gateways.

## 4. Enumerations

### 4.1 Definition

An enumeration is a data type whose possible values are explicitly defined as a finite set of named literals.

Enumerations are used when an attribute must accept one value from a restricted collection of alternatives.

For example, a university system may classify enrollment records according to their current status:

- Pending.
- Active.
- Completed.
- Cancelled.

Rather than storing arbitrary text, the model can define an enumeration called `EnrollmentStatus`.

### 4.2 Enumeration notation

UML represents an enumeration using a classifier rectangle with the stereotype `«enumeration»`.

Its literals are listed in a compartment below the enumeration name.

```text
«enumeration»
EnrollmentStatus
------------------------------
Pending
Active
Completed
Cancelled
```

Each literal represents one permitted value of the enumeration.

### 4.3 Using enumerations in attributes

An enumeration becomes useful when it is assigned as the type of an attribute.

For example:

```mermaid
classDiagram
    class Enrollment {
        +enrollmentId: Integer
        +status: EnrollmentStatus
        +changeStatus()
    }

    class EnrollmentStatus {
        <<enumeration>>
        Pending
        Active
        Completed
        Cancelled
    }

    Enrollment --> EnrollmentStatus : status
```

The attribute `status` can only contain a value defined by `EnrollmentStatus`.

The association-like dependency in this Mermaid example is illustrative; in UML, the enumeration is the type of the attribute rather than necessarily an independently navigable object associated with the enrollment.

### 4.4 Enumerations and data integrity

Enumerations restrict the values that an attribute can represent.

Compare the following definitions:

```text
status: String
```

and:

```text
status: EnrollmentStatus
```

The first definition permits arbitrary strings unless additional validation is implemented.

The second definition restricts the modeled values to the enumeration literals.

This improves consistency because the model establishes a controlled vocabulary for the attribute.

For example, without an enumeration, different parts of an application might use:

```text
"Active"
"active"
"ACT"
"Enabled"
```

These values could unintentionally represent the same conceptual state.

An enumeration provides a single, explicit set of permitted values.

### 4.5 Enumerations versus ordinary classes

An enumeration is not simply a class containing several attributes.

| Characteristic | Enumeration | Ordinary class |
|---|---|---|
| Represents | A finite set of named values | A category of objects |
| Instances | Defined literals | Runtime object instances |
| Attributes | Literals define its values | Attributes describe object state |
| Operations | May have operations in UML, although commonly used as value types | Can define arbitrary operations |
| Typical use | Statuses, categories, priorities | Students, courses, payments |

For example, `EnrollmentStatus` should normally be modeled as an enumeration because it represents a restricted set of values.

`Enrollment`, on the other hand, is a class because each enrollment record is an individual entity with its own attributes and relationships.

### 4.6 Enumerations and state transitions

An enumeration defines the possible states or categories an attribute can represent, but it does not automatically define which transitions between values are valid.

For example, an enrollment may have the following literals:

```text
Pending
Active
Completed
Cancelled
```

The enumeration itself does not specify whether a completed enrollment can become active again.

Such rules require additional constraints or behavioral modeling, for example through a state machine diagram.

This distinction is important: enumerations define the permitted values, whereas behavioral models define how the system changes between states.

## 5. Association Classes

### 5.1 Definition

An association class is a UML modeling element that combines the characteristics of an association and a class.

It represents a relationship between classifiers that possesses its own attributes, operations, or other structural features.

An ordinary association describes how objects are related. However, sometimes the relationship itself contains information that cannot naturally belong to either participating class.

Consider a university system in which students enroll in courses.

A direct association can represent the relationship:

```mermaid
classDiagram
    class Student
    class Course

    Student "0..*" --> "0..*" Course : enrolls in
```

However, the enrollment relationship may have its own information:

- Enrollment date.
- Academic term.
- Final grade.
- Registration status.

These properties do not naturally belong exclusively to `Student` or `Course`. They describe the relationship between a particular student and a particular course.

An association class provides a way to model this information while retaining the semantics of the association.

### 5.2 Association class notation

An association class is represented by a class rectangle connected to its association through a dashed line.

Conceptually:

```text
Student ---------------- Course
          enrolls in
               |
               | - - - - -
               |
          Enrollment
          ----------------
          enrollmentDate
          term
          finalGrade
```

The association line represents the relationship between `Student` and `Course`.

The `Enrollment` class is attached to that association and defines its additional properties.

Unlike a simple association, the model can now describe information specific to each student-course relationship.

### 5.3 Example

```mermaid
classDiagram
    class Student {
        +studentId: Integer
        +name: String
    }

    class Course {
        +courseCode: String
        +title: String
    }

    class Enrollment {
        +enrollmentDate: Date
        +term: String
        +finalGrade: Decimal
        +status: EnrollmentStatus
    }

    Student "0..*" --> "0..*" Course : enrolls in
    Student "1" --> "0..*" Enrollment : records
    Course "1" --> "0..*" Enrollment : contains
```

This Mermaid representation models `Enrollment` as an ordinary intermediary class. It communicates the conceptual structure, but it does not reproduce the exact UML association-class notation.

In a formal UML class diagram, the `Enrollment` rectangle must be connected by a dashed line to the `Student`–`Course` association.

The distinction matters because an association class is formally both an association and a class, whereas an ordinary intermediary class connected through two associations is a separate modeling construction.

### 5.4 Properties of association classes

An association class has several important characteristics:

**It represents a relationship.** Its instances correspond to links between instances of the associated classifiers.

**It has structural features.** It can define attributes, operations, and other properties just like an ordinary class.

**It participates in an association.** The class is attached to the association it describes rather than merely being another unrelated classifier.

**It can express relationship-specific information.** Its attributes belong to the relationship itself rather than exclusively to either participant.

For example, the `finalGrade` attribute describes a student's result in a particular course. A student may have different grades in different courses, so the attribute cannot appropriately be represented as a single property of `Student`.

Likewise, the course's general definition should not contain an individual student's grade.

### 5.5 Association classes and intermediary classes

Association classes are closely related to intermediary classes, but the two concepts should not be treated as automatically identical.

An ordinary intermediary class replaces a direct association with two separate associations:

```text
Student ---- Enrollment ---- Course
```

An association class, by contrast, is formally attached to an association:

```text
Student -------- Course
          |
          |
      Enrollment
```

Both approaches can represent relationship-specific information, but they communicate different modeling semantics.

The choice depends on the conceptual requirements.

An association class is especially appropriate when the model must explicitly preserve the fact that the class represents the relationship itself.

An ordinary intermediary class may be more appropriate when the relationship is intended to become an independent domain entity, particularly when it has its own lifecycle, identity, or relationships with other classes.

### 5.6 Association classes and multiplicity

Multiplicity remains important when modeling association classes.

Consider a student enrolling in a course during a specific academic term.

A student may have multiple enrollment records, and a course may have multiple enrollment records.

However, the system may require that a student have at most one enrollment for a given course during a particular term.

The association's multiplicities alone do not establish this rule.

A separate uniqueness constraint is required:

```text
{student, course, term is unique}
```

This prevents two distinct enrollment records from representing the same student-course-term combination.

The constraint is especially important because the same student may legitimately enroll in the same course in different academic terms.

### 5.7 When to use association classes

An association class is appropriate when:

- A relationship has attributes that belong to the relationship itself.
- The relationship requires operations or additional structural properties.
- A direct association would lose important domain information.
- The model must preserve the semantic connection between a relationship and its associated data.

Common examples include:

| Domain | Association class | Relationship |
|---|---|---|
| Education | Enrollment | Student–Course |
| Commerce | OrderLine | Order–Product |
| Employment | Assignment | Employee–Project |
| Transportation | Reservation | Passenger–Trip |
| Finance | TransactionAllocation | Account–Transaction |

## 6. Comparing the Four Concepts

Although abstract classes, interfaces, enumerations, and association classes are all used in class diagrams, they solve different modeling problems.

| Element | Represents | Main concern | Typical example |
|---|---|---|---|
| Abstract class | A non-instantiable general classifier | Shared structure and behavior | `User` |
| Interface | A behavioral contract | Required or provided services | `NotificationService` |
| Enumeration | A finite set of named values | Restricted attribute values | `EnrollmentStatus` |
| Association class | A relationship with its own features | Relationship-specific information | `Enrollment` |

Their differences can also be understood through the questions they answer:

- Abstract class: What common structure should specialized classes inherit?
- Interface: What services must a classifier provide or require?
- Enumeration: What values are permitted for this attribute?
- Association class: What information belongs to the relationship itself?

## 7. Integrated UML Example

The following model combines the four concepts in a simplified university management system.

```mermaid
classDiagram
    class User {
        <<abstract>>
        -userId: Integer
        -name: String
        -email: String
        +authenticate()
    }

    class Student {
        -studentNumber: String
        +registerCourse()
    }

    class Professor {
        -employeeNumber: String
        +assignGrade()
    }

    class NotificationService {
        <<interface>>
        +send(message, recipient)
    }

    class EmailNotification {
        +send(message, recipient)
    }

    class Course {
        -courseCode: String
        -title: String
        -capacity: Integer
    }

    class Enrollment {
        -enrollmentDate: Date
        -term: String
        -finalGrade: Decimal
        -status: EnrollmentStatus
    }

    class EnrollmentStatus {
        <<enumeration>>
        Pending
        Active
        Completed
        Cancelled
    }

    User <|-- Student
    User <|-- Professor
    NotificationService <|.. EmailNotification

    Student "1" --> "0..*" Enrollment : enrollments
    Course "1" --> "0..*" Enrollment : registrations
    Enrollment --> EnrollmentStatus : status
```

The model demonstrates several different relationships:

1. `User` is abstract and defines common characteristics shared by `Student` and `Professor`.
2. `NotificationService` defines a contract that `EmailNotification` realizes.
3. `EnrollmentStatus` restricts the possible values of the enrollment status attribute.
4. `Enrollment` stores information associated with the student-course relationship.

For strict UML notation, the association-class form of `Enrollment` would be drawn attached to the `Student`–`Course` association rather than as an ordinary intermediary class, as shown in this simplified Mermaid representation.

## 8. Common Modeling Errors

| Error | Why it is problematic | Correct approach |
|---|---|---|
| Instantiating an abstract class | Contradicts its abstract semantics | Instantiate a concrete subclass |
| Making every superclass abstract | Introduces unnecessary restrictions | Use abstractness only when direct instantiation should be prohibited |
| Confusing realization with generalization | Treats implementation of a contract as ordinary inheritance | Use realization for interface implementation |
| Using interfaces to represent data categories | Confuses behavioral contracts with value types | Use enumerations for finite sets of values |
| Modeling an enumeration as an ordinary class | Introduces unnecessary object structure | Use `«enumeration»` and define literals |
| Using unrestricted strings for controlled values | Allows inconsistent or invalid values | Define an enumeration when the value set is finite |
| Placing relationship-specific attributes in an unrelated class | Obscures where the information belongs | Consider an association class |
| Treating every intermediary class as an association class | Confuses two different UML modeling structures | Use the exact notation and semantics required by the model |
| Assuming an enumeration defines valid state transitions | Confuses permitted values with behavioral rules | Model transition restrictions separately |

## 9. Modeling Guidelines

When incorporating these elements into a class diagram, apply the following principles:

1. **Use abstract classes to represent genuine generalizations.** Shared attributes and operations should reflect a meaningful common abstraction.
2. **Use interfaces to define contracts.** Depend on stable abstractions rather than unnecessary concrete implementations.
3. **Keep interface responsibilities cohesive.** An interface should represent a clear service or behavioral capability.
4. **Use enumerations for controlled value sets.** They are appropriate when the possible values are finite and explicitly known.
5. **Do not confuse enumeration values with independent domain entities.** If a category has its own attributes, relationships, or lifecycle, an ordinary class may be more appropriate.
6. **Use association classes when relationships have their own information.** Determine whether the information belongs to the relationship rather than either participating classifier.
7. **Preserve precise UML relationship notation.** Generalization, realization, association, and association-class attachment have different semantics.
8. **Avoid unnecessary abstraction.** Every additional interface, superclass, or association class should solve an identifiable modeling problem.

## 10. Notation Reference

| Element | UML notation | Meaning |
|---|---|---|
| Abstract class | Italic classifier name | Class cannot be instantiated directly |
| Abstract operation | Italic operation name | Operation has no concrete implementation in that classifier |
| Interface | `«interface»` | Defines a contract |
| Interface realization | Dashed line with hollow triangle | Classifier fulfills an interface |
| Provided interface | Lollipop notation | Service offered by a classifier or component |
| Required interface | Socket notation | Service required by a classifier or component |
| Enumeration | `«enumeration»` | Defines a finite set of named values |
| Enumeration literal | Named entry in enumeration compartment | One permitted value |
| Association class | Class rectangle connected to association by dashed line | Relationship with its own features |
