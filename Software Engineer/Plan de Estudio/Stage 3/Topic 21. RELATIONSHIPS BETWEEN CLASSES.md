---
tags:
  - association
  - dependecy
  - aggregatin
  - composition
  - inheritance
---
## 21.1. Purpose and conceptual foundations

In object-oriented software engineering, classes rarely operate independently. A software system is composed of multiple classes that collaborate, communicate, depend on one another, and organize their responsibilities to provide the required functionality.

A **relationship between classes** represents a structural or semantic connection between classifiers in a UML model.

Class relationships describe how classes are connected and how instances of those classes interact or relate within the modeled system.

They are essential for understanding the architecture of an object-oriented application because they establish:

- How objects are connected to other objects.
- Which objects can access or use other objects.
- How responsibilities are distributed across classes.
- Whether one class is composed of or associated with another.
- Whether a class specializes a more general class.
- How the existence and lifecycle of related objects are connected.

UML defines several relationship types, each with distinct semantics and graphical notation.

The five relationships examined in this topic are:

| Relationship | General purpose |
|---|---|
| Association | Represents a structural connection between classifiers. |
| Dependency | Represents a relationship in which one element depends on another. |
| Aggregation | Represents a whole–part relationship with weak ownership. |
| Composition | Represents a whole–part relationship with strong ownership and lifecycle dependence. |
| Generalization (inheritance) | Represents specialization, in which a specific classifier inherits characteristics from a more general classifier. |

Although these relationships may appear visually similar, they represent different structural semantics. Choosing the correct relationship is therefore not merely a graphical decision: it affects the meaning and interpretation of the model.

## 21.2. Association

An **association** is a structural relationship between two or more classifiers that specifies connections between their instances.

In a class diagram, an association indicates that objects of one class may be linked to objects of another class.

It is one of the fundamental mechanisms used to represent relationships between entities in an object-oriented model.

For example, in a university enrollment system, a student may be associated with several enrollment records. Each enrollment record may refer to a particular student.

The association represents a structural connection between the corresponding objects.

### 21.2.1. Association notation

In UML, a basic association is represented by a solid line connecting two classes.

```mermaid
classDiagram
    Student -- Enrollment : has
```

The line represents the association between `Student` and `Enrollment`.

The label `has` is an association name used to describe the meaning of the relationship. It is not mandatory, but meaningful names can improve the readability of complex models.

An association can be:

- Binary: connects two classifiers.
- N-ary: connects three or more classifiers.
- Directed or navigable: indicates that instances at one end can be accessed from the other end according to the modeled navigability.

Most ordinary class diagrams use binary associations.

### 21.2.2. Association roles

An association may specify a **role name** at each end to identify the function played by instances of the connected classes.

For example, consider the relationship between `Student` and `Enrollment`.

```mermaid
classDiagram
    Student "1" -- "0..*" Enrollment : enrollments
```

The multiplicities indicate that:

- One student may be associated with zero or more enrollment records.
- Each enrollment record is associated with exactly one student.

The role at the `Enrollment` end could be named `enrollments`, while the role at the `Student` end could be named `student`.

Role names are particularly useful when the same class participates in multiple associations or when the meaning of each association end is not immediately obvious.

### 21.2.3. Multiplicity in associations

Multiplicity specifies the number of instances that may participate in an association at a particular association end.

It is written near the corresponding class.

| Multiplicity | Meaning |
|---|---|
| `1` | Exactly one instance. |
| `0..1` | Zero or one instance. |
| `0..*` | Zero or more instances. |
| `1..*` | One or more instances. |
| `2..5` | Between two and five instances. |
| `*` | Equivalent to `0..*`. |

Consider the following example:

```mermaid
classDiagram
    Student "1" -- "0..*" Enrollment
```

The multiplicity must be interpreted from each endpoint:

- The `1` next to `Student` means that each `Enrollment` is associated with exactly one `Student`.
- The `0..*` next to `Enrollment` means that a `Student` may be associated with zero or more `Enrollment` instances.

This interpretation is important because multiplicity is not read as a quantity attached to the class nearest to it. It specifies how many instances at that endpoint may be associated with one instance at the opposite endpoint.

### 21.2.4. Association types according to cardinality

Associations are commonly classified according to the number of participating instances.

**One-to-one (1:1)**

Each instance of one class is associated with at most one instance of the other class, and vice versa.

Example: a student may have one active university identification card, and each active card belongs to one student.

```mermaid
classDiagram
    Student "1" -- "1" UniversityCard : owns
```

**One-to-many (1:N)**

One instance of a class may be associated with multiple instances of another class.

Example: one student may have several enrollment records, while each enrollment belongs to one student.

```mermaid
classDiagram
    Student "1" -- "0..*" Enrollment : has
```

**Many-to-many (N:M)**

Multiple instances of each class may be associated with multiple instances of the other class.

Example: students may enroll in several courses, and each course may have several students.

```mermaid
classDiagram
    Student "0..*" -- "0..*" Course : enrolls in
```

A many-to-many association is often implemented through an intermediate class or association class when the relationship itself contains relevant information.

For example, `Enrollment` may represent the relationship between `Student` and `Course`, maintaining information such as the enrollment date, status, and final grade.

```mermaid
classDiagram
    Student "1" -- "0..*" Enrollment
    Course "1" -- "0..*" Enrollment
```

This model represents each enrollment as an independent entity connecting one student with one course.

### 21.2.5. Association classes

An **association class** is a UML construct that combines the characteristics of an association with those of a class.

It is useful when a relationship between two classes has its own attributes or operations.

For example, the relationship between `Student` and `Course` may contain:

- Enrollment date.
- Enrollment status.
- Final grade.
- Academic period.

These properties do not necessarily belong exclusively to `Student` or `Course`. They describe the relationship between a particular student and a particular course.

An `Enrollment` class can therefore represent this relationship.

```mermaid
classDiagram
    Student "1" -- "0..*" Enrollment : participates in
    Course "1" -- "0..*" Enrollment : receives
    class Enrollment {
        - enrollmentId : String
        - enrollmentDate : Date
        - status : String
        - finalGrade : Decimal
        + confirmEnrollment() Boolean
        + cancelEnrollment() Boolean
    }
```

The model separates the student, the course, and the enrollment record.

Although this example represents the relationship through an intermediate class, a formal UML association class is specifically attached to an association and has both association and class semantics. The distinction becomes relevant when modeling the relationship itself as a classifier rather than simply introducing an ordinary intermediary class.

## 21.3. Dependency

A **dependency** is a relationship in which one model element requires another element for its specification or implementation, such that a change in the supplier may affect the dependent element.

In class diagrams, dependency commonly represents a temporary or usage-based relationship between classes.

Unlike an association, a dependency does not necessarily imply a persistent structural connection between their instances.

For example, a `ReportGenerator` class may use a `Student` class to retrieve student information while generating a report. The report generator depends on the student class, but it does not necessarily maintain a permanent reference to a particular student object.

### 21.3.1. Dependency notation

In UML, a dependency is represented by a dashed line with an open arrowhead pointing toward the supplier.

```mermaid
classDiagram
    ReportGenerator ..> Student : uses
```

The direction indicates that:

- `ReportGenerator` is the client or dependent element.
- `Student` is the supplier or element being depended upon.

The dependency arrow points from the dependent class toward the class on which it depends.

### 21.3.2. Dependency through operations

A class may depend on another class because it uses that class as:

- A method parameter.
- A return type.
- A local variable.
- A temporary object.
- A type required to execute an operation.

For example:

```mermaid
classDiagram
    class PaymentService {
        + processPayment(payment : Payment) Boolean
    }

    class Payment {
        - paymentId : String
        - amount : Decimal
    }

    PaymentService ..> Payment : parameter type
```

`PaymentService` depends on `Payment` because its operation requires a `Payment` object as an input.

The diagram does not necessarily imply that `PaymentService` maintains a persistent association with a particular payment instance.

### 21.3.3. Dependency versus association

The distinction between dependency and association is fundamental.

| Aspect | Association | Dependency |
|---|---|---|
| Nature | Structural relationship. | Usage or specification dependency. |
| Typical meaning | Objects are connected. | One element uses or depends on another. |
| Notation | Solid line. | Dashed arrow. |
| Direction | May be navigable in one or both directions. | From client to supplier. |
| Persistence | Often represents a structural link between instances. | Does not necessarily imply a persistent object reference. |
| Example | A student has enrollment records. | A report generator uses student information. |

An association can imply a stronger structural connection than a dependency, but a dependency is not simply an association with a shorter lifetime. The defining distinction is the semantics of the relationship.

A class may depend on another without maintaining an association with it.

Conversely, an association may also imply that one class uses another, but it expresses a more specific structural relationship.

## 21.4. Aggregation

**Aggregation** is a specialized form of association that represents a whole–part relationship between classes.

It indicates that one class represents a whole that is related to other classes representing its parts.

The defining characteristic of shared aggregation is that the parts are not necessarily owned exclusively by the whole and their lifecycles are not controlled by it.

For example, a `Department` may aggregate several `Professor` objects. Professors belong to the department in an organizational sense, but their existence is not necessarily dependent on that department. They may be reassigned to another department or continue to exist independently.

### 21.4.1. Aggregation notation

In UML, shared aggregation is represented by a solid line with a hollow diamond at the **whole** end.

```mermaid
classDiagram
    Department o-- Professor : includes
```

The hollow diamond identifies the aggregate, or whole.

The opposite endpoint identifies the parts.

The direction of the diamond is important: it must be placed next to the class representing the whole, not next to the class representing the part.

### 21.4.2. Semantics of aggregation

Aggregation expresses a whole–part relationship without imposing the strong ownership and lifecycle restrictions associated with composition.

Its principal characteristics are:

- The whole groups or contains parts conceptually.
- The parts may exist independently of the whole.
- The parts may participate in other relationships.
- The lifecycle of a part is not necessarily controlled by the aggregate.
- The relationship is represented by a hollow diamond.

Consider a university containing several academic departments.

```mermaid
classDiagram
    University o-- Department : contains
    Department o-- Professor : groups
```

The model represents two whole–part relationships:

- A university aggregates departments.
- A department aggregates professors.

The departments and professors can exist independently of a particular aggregate relationship.

The example is conceptual. Whether a university's departments or professors can be reassigned or exist independently depends on the actual organizational rules being modeled.

### 21.4.3. Shared aggregation and its limitations

Shared aggregation has relatively weak and deliberately limited semantics in UML.

The UML specification does not impose a universal lifecycle policy for the parts of a shared aggregate. In particular, it does not automatically define whether a part may belong to several aggregates simultaneously or whether removing a part from the aggregate destroys it.

Those rules must be established by the model's domain constraints where they are important.

This is why aggregation should not be interpreted simply as "a class contains another class." It represents a whole–part relationship, but the precise ownership and lifecycle rules are not determined by the hollow diamond alone.

## 21.5. Composition

**Composition** is a strong form of aggregation that represents a whole–part relationship with exclusive ownership and lifecycle dependence.

In a composition, the composite object is responsible for the existence and organization of its parts within the modeled relationship.

A part belongs to at most one composite at a time. Its lifecycle is strongly connected to that of the composite, although UML does not require every implementation to physically destroy a part whenever the composite is destroyed in every possible situation. The model expresses the ownership semantics and lifecycle constraints that the implementation must respect.

For example, an `Enrollment` may contain several `EnrollmentDetail` objects. These details exist as components of that particular enrollment and are not independently shared between unrelated enrollment records.

### 21.5.1. Composition notation

In UML, composition is represented by a solid line with a **filled diamond** at the composite, or whole, end.

```mermaid
classDiagram
    Enrollment *-- EnrollmentDetail : contains
```

The filled diamond identifies the composite.

The opposite endpoint identifies the parts.

As with aggregation, the diamond must be placed at the whole end of the relationship.

### 21.5.2. Lifecycle dependency

The principal distinction between composition and ordinary association is the ownership semantics.

Consider an `Order` and its `OrderLine` objects.

An order may contain several order lines. Each order line represents an individual component of that particular order.

If the order is removed, its order lines generally cease to have independent meaning within the modeled domain.

```mermaid
classDiagram
    Order "1" *-- "1..*" OrderLine : consists of
```

The relationship expresses the following constraints:

- An order contains one or more order lines.
- Each order line belongs to exactly one order.
- An order line cannot simultaneously be a component of multiple orders.
- The lifecycle of the order lines is dependent on the composite order.

The lifecycle semantics distinguish composition from aggregation.

### 21.5.3. Exclusive ownership

A defining property of composition is that a part may belong to at most one composite object at a time.

This prevents the same component from being shared as an owned part of multiple composites.

For example, an `EnrollmentDetail` should not simultaneously belong to two different enrollment records if the domain defines it as an exclusive component of one enrollment.

The constraint concerns the part's participation in composite relationships, not necessarily every association in which the part may participate.

### 21.5.4. Composition in software design

Composition is particularly important when modeling objects that represent components of a larger entity.

Examples include:

- An order containing order lines.
- A document containing pages.
- A form containing form sections.
- A configuration containing configuration entries.
- An enrollment containing enrollment details.

These examples are valid compositions only when the domain rules establish the required ownership and lifecycle semantics.

The fact that one object is physically stored inside another object or represented by a field does not automatically make the relationship a UML composition.

The model must reflect the conceptual ownership rules of the system.

## 21.6. Aggregation versus composition versus association

Association, aggregation, and composition are related concepts, but they express different levels of structural meaning.

| Characteristic | Association | Aggregation | Composition |
|---|---|---|---|
| Relationship | General structural connection. | Whole–part relationship. | Strong whole–part relationship. |
| Ownership | Not implied. | Weak or shared aggregation. | Exclusive ownership. |
| Part independence | Not specified by the association itself. | Parts may exist independently. | Part lifecycle is dependent on the composite. |
| Shared parts | Depends on the association constraints. | Not prohibited by the UML shared-aggregation semantics. | A part belongs to at most one composite at a time. |
| UML notation | Solid line. | Hollow diamond. | Filled diamond. |
| Typical example | Student–Course. | Department–Professor. | Order–OrderLine. |

The following diagram compares the three notations:

```mermaid
classDiagram
    Customer -- Address : association
    Department o-- Professor : aggregation
    Order *-- OrderLine : composition
```

The three lines represent different semantics:

- `Customer -- Address`: a general structural connection.
- `Department o-- Professor`: a whole–part relationship without exclusive lifecycle ownership.
- `Order *-- OrderLine`: a whole–part relationship with strong ownership and lifecycle dependence.

A common modeling mistake is to use composition whenever one class contains a reference to another. This is incorrect because a reference or field does not necessarily imply exclusive ownership or lifecycle dependence.

The appropriate relationship must be determined from the domain rules, not from the way the software happens to store its objects.

## 21.7. Generalization and inheritance

**Generalization** is a relationship in which a more specific classifier inherits the characteristics and relationships of a more general classifier.

In object-oriented modeling, it represents an *is-a* relationship.

For example, an `Administrator` and a `Trainer` may both be specialized forms of a general class called `StaffMember`.

Both classes share common characteristics, such as an employee identifier and a name, while each may introduce additional attributes and operations.

```mermaid
classDiagram
    StaffMember <|-- Administrator
    StaffMember <|-- Trainer

    class StaffMember {
        - employeeId : String
        - fullName : String
        + getEmployeeInformation() String
    }

    class Administrator {
        + manageEnrollment() Boolean
    }

    class Trainer {
        + recordAttendance() Boolean
    }
```

The diagram represents the general class `StaffMember` and two specialized classes.

The hollow triangular arrowhead points toward the general classifier.

### 21.7.1. Generalization notation

In UML, generalization is represented by a solid line with a hollow triangular arrowhead pointing toward the more general classifier.

The direction is:

`Specialized class → General class`

For example:

```mermaid
classDiagram
    Vehicle <|-- Car
    Vehicle <|-- Motorcycle
```

`Car` and `Motorcycle` are specialized forms of `Vehicle`.

The general class represents shared characteristics, while the specialized classes represent more specific forms of the same concept.

### 21.7.2. Inherited attributes and operations

A specialized class inherits the features of its general class, subject to the visibility and redefinition rules of the model.

For example:

```mermaid
classDiagram
    class Person {
        - fullName : String
        - dateOfBirth : Date
        + getFullName() String
    }

    class Student {
        - studentId : String
        + registerForCourse() Boolean
    }

    class Trainer {
        - specialization : String
        + recordAttendance() Boolean
    }

    Person <|-- Student
    Person <|-- Trainer
```

Both `Student` and `Trainer` inherit the general characteristics defined by `Person`.

The specialized classes also introduce their own features:

- `Student` adds `studentId` and `registerForCourse()`.
- `Trainer` adds `specialization` and `recordAttendance()`.

The inherited features are not normally repeated inside the specialized class compartments because they are already defined by the general class.

This reduces duplication and makes the shared structure explicit.

### 21.7.3. Substitutability

An important consequence of generalization is **substitutability**.

An instance of a specialized class can be used wherever an instance of its general class is expected, provided that the specialization respects the behavioral contract of the general class.

For example, a method that accepts a `Person` may also accept a `Student` or a `Trainer`, because both are specialized forms of `Person`.

```mermaid
classDiagram
    class Person {
        + getFullName() String
    }

    class Student {
        + registerForCourse() Boolean
    }

    class Trainer {
        + recordAttendance() Boolean
    }

    Person <|-- Student
    Person <|-- Trainer

    class PersonService {
        + displayInformation(person : Person) String
    }

    PersonService ..> Person : depends on
```

The `PersonService` class depends on the general type `Person`. It can therefore work with instances of the specialized classes without requiring separate operations for every specialization.

Substitutability is important because it allows software designs to rely on abstractions rather than depending on every concrete class individually.

### 21.7.4. Generalization and specialization constraints

UML allows generalization sets to express constraints concerning the specialization of a general classifier.

Two important distinctions are:

**Disjoint versus overlapping**

- `{disjoint}`: an instance of the general classifier may belong to at most one of the specializations in the generalization set.
- `{overlapping}`: an instance may belong to more than one specialization in the set.

**Complete versus incomplete**

- `{complete}`: the specified specializations cover all instances of the general classifier.
- `{incomplete}`: additional specializations may exist or be introduced.

For example, if a system defines `PaymentMethod` as having exactly two possible specializations, `CardPayment` and `BankTransfer`, the generalization set may be considered complete and disjoint if the domain rules establish that every payment method belongs to exactly one of these categories.

These constraints should only be applied when the domain rules justify them.

### 21.7.5. Generalization versus implementation inheritance

Generalization is a UML modeling relationship that expresses specialization.

Inheritance is the corresponding object-oriented programming mechanism through which a class may acquire features from another class.

Although they are closely related, the concepts should not be treated as perfectly interchangeable in every context.

UML generalization describes a semantic relationship between classifiers. Programming-language inheritance is an implementation mechanism whose exact rules depend on the language.

For example, some languages support multiple inheritance, while others restrict classes to a single direct superclass. UML can represent generalization structures independently of those language-specific restrictions.

## 21.8. Comparing all five relationships

The five relationships can be distinguished by examining what they communicate about the participating classes.

| Relationship | Main question answered | UML notation | Typical example |
|---|---|---|---|
| Association | Are instances structurally connected? | Solid line | Student–Enrollment |
| Dependency | Does one class use or depend on another? | Dashed arrow | ReportGenerator → Student |
| Aggregation | Does one class represent a whole containing independent parts? | Hollow diamond | Department ◇— Professor |
| Composition | Does one class exclusively own parts whose lifecycle depends on it? | Filled diamond | Order ◆— OrderLine |
| Generalization | Is one class a specialized form of another? | Hollow triangle | Student → Person |

A useful conceptual distinction is:

- Association describes a structural connection.
- Dependency describes a usage or specification dependency.
- Aggregation and composition describe particular forms of whole–part association.
- Generalization describes specialization and inheritance.

Aggregation and composition are not alternatives to association in the sense of being unrelated relationship types. Both are specialized forms of association.

Similarly, inheritance is not a mechanism for representing object containment. It represents an *is-a* relationship, whereas aggregation and composition represent whole–part relationships.

## 21.9. Selecting the appropriate relationship

Choosing a relationship requires understanding the actual meaning of the connection between the classes.

The following decision process can help determine which relationship is appropriate.

```mermaid
flowchart TD
    A["Two classes are related"]
    B{"Is one a specialized form of the other?"}
    C["Generalization"]
    D{"Does one class depend on the other for its use or specification?"}
    E["Dependency"]
    F{"Is the relationship a whole-part relationship?"}
    G["Association"]
    H{"Does the whole have exclusive ownership and lifecycle responsibility?"}
    I["Composition"]
    J["Aggregation"]

    A --> B
    B -->|Yes| C
    B -->|No| D
    D -->|Yes| E
    D -->|No| F
    F -->|No| G
    F -->|Yes| H
    H -->|Yes| I
    H -->|No| J
```

This decision model is a practical aid rather than a substitute for semantic analysis.

In particular, the distinction between aggregation and composition must be based on domain ownership and lifecycle rules, not simply on whether a class contains a reference to another class.

## 21.10. Complete UEMS class relationship model

The following example combines the principal relationship types in a simplified University Enrollment Management System.

It illustrates how different classes can be connected according to their structural responsibilities.

```mermaid
classDiagram
    class Person {
        - personId : String
        - fullName : String
        - email : String
        + getFullName() String
        + updateEmail(email : String) Boolean
    }

    class Student {
        - studentId : String
        + registerForCourse() Boolean
    }

    class StaffMember {
        - employeeId : String
        + consultStudentInformation() String
    }

    class Administrator {
        + manageEnrollment() Boolean
    }

    class Trainer {
        - specialization : String
        + recordAttendance() Boolean
    }

    class Course {
        - courseId : String
        - courseName : String
        - capacity : Integer
    }

    class Enrollment {
        - enrollmentId : String
        - enrollmentDate : Date
        - status : String
        + confirmEnrollment() Boolean
        + cancelEnrollment() Boolean
    }

    class Payment {
        - paymentId : String
        - amount : Decimal
        - paymentStatus : String
        + processPayment() Boolean
    }

    class PaymentService {
        + processTransaction(payment : Payment) Boolean
    }

    class AttendanceSession {
        - sessionId : String
        - sessionDate : Date
        + recordAttendance() Boolean
    }

    class AttendanceRecord {
        - attendanceId : String
        - attendanceStatus : String
        + updateStatus() Boolean
    }

    Person <|-- Student
    Person <|-- StaffMember
    StaffMember <|-- Administrator
    StaffMember <|-- Trainer

    Student "1" -- "0..*" Enrollment : participates in
    Course "1" -- "0..*" Enrollment : receives

    Enrollment "1" *-- "0..*" Payment : contains
    PaymentService ..> Payment : processes

    Course "1" o-- "0..*" AttendanceSession : organizes
    AttendanceSession "1" *-- "0..*" AttendanceRecord : contains

    Student "1" -- "0..*" AttendanceRecord : has
    Trainer "1" -- "0..*" AttendanceSession : conducts
```

### 21.10.1. Interpretation of the model

**Generalization**

`Student` and `StaffMember` specialize `Person`. `Administrator` and `Trainer` further specialize `StaffMember`.

This structure centralizes common information such as personal identification and contact information while allowing specialized classes to define additional responsibilities.

**Association**

`Student` is associated with `Enrollment`, and `Course` is also associated with `Enrollment`.

An enrollment connects one student with one course. A student may have multiple enrollment records, and a course may be associated with multiple enrollment records.

**Composition**

`Enrollment` composes `Payment` in this particular model, indicating that payment records are treated as components owned by an enrollment. This is a domain assumption that must be validated: if payment transactions must be preserved independently for auditing or financial reporting, a different ownership model may be more appropriate.

`AttendanceSession` also composes `AttendanceRecord`, indicating that attendance records are components of their corresponding sessions.

**Aggregation**

`Course` aggregates `AttendanceSession`, indicating that a course organizes sessions without necessarily imposing exclusive lifecycle ownership over them.

**Dependency**

`PaymentService` depends on `Payment` because it receives payment information to process a transaction.

This is a usage relationship rather than necessarily a persistent association.

The example demonstrates that several relationship types may coexist within a single class model. Each one expresses a different structural rule and should be selected according to the domain semantics.

## 21.11. Common modeling errors

Several mistakes frequently occur when defining class relationships.

### 21.11.1. Confusing association with dependency

An association represents a structural connection between instances. A dependency indicates that one element uses or relies on another.

A class that temporarily receives another class as a method parameter may have a dependency without requiring a persistent association.

### 21.11.2. Reversing relationship direction

The direction of dependency and generalization has specific semantics.

- Dependency: client → supplier.
- Generalization: specialized classifier → general classifier.

A reversed arrow changes the meaning of the model.

### 21.11.3. Placing the aggregation or composition diamond incorrectly

The diamond must always be placed at the whole end.

- Hollow diamond: aggregation.
- Filled diamond: composition.

The opposite end represents the parts.

### 21.11.4. Using composition without lifecycle ownership

A class containing a reference to another object does not automatically establish composition.

Composition requires exclusive ownership within the composite relationship and lifecycle dependence.

If the part can exist independently of the whole, a different relationship may be more appropriate.

### 21.11.5. Using inheritance to represent code reuse alone

Inheritance should express a genuine specialization relationship.

Two classes should not inherit from the same class merely because they contain similar operations. If they do not represent specialized forms of a common concept, an alternative design such as composition or an interface may be more appropriate.

### 21.11.6. Ignoring multiplicity

A relationship without appropriate multiplicity may leave important structural constraints undefined.

For example, the relationship between `Student` and `Enrollment` should distinguish whether an enrollment belongs to exactly one student and whether a student may have multiple enrollment records.

Multiplicity is part of the model's semantics, not merely decorative notation.

## 21.12. Modeling guidelines

A technically sound model of class relationships should follow these principles:

1. **Model semantic relationships rather than implementation accidents.** The relationship must represent a meaningful rule in the problem domain or software design.
2. **Use association for structural connections.** It is appropriate when instances of different classes are linked.
3. **Use dependency for usage relationships.** It is appropriate when one class requires another without necessarily maintaining a persistent structural connection.
4. **Use aggregation only for genuine whole–part relationships.** The parts must remain conceptually independent of the aggregate.
5. **Use composition when exclusive ownership exists.** The lifecycle of the parts must be dependent on the composite according to the modeled domain rules.
6. **Use generalization for specialization.** The specialized class must represent a genuine *is-a* relationship.
7. **Define multiplicities explicitly when relevant.** They should reflect the constraints of the domain.
8. **Name associations meaningfully.** Labels and role names improve the interpretability of complex models.
9. **Avoid unnecessary relationships.** Every connection should contribute useful structural information.
10. **Maintain consistency with other diagrams.** The class relationships should support the requirements and interactions represented in the rest of the UML model.

## 21.13. UML notation reference

| Relationship         | Graphical notation              | Direction or placement             | Semantics                                  |
| -------------------- | ------------------------------- | ---------------------------------- | ------------------------------------------ |
| Association          | Solid line                      | Between associated classifiers     | Structural connection.                     |
| Directed association | Solid line with open arrowhead  | Toward the navigable target        | Navigability.                              |
| Dependency           | Dashed line with open arrowhead | Client → Supplier                  | Usage or specification dependency.         |
| Aggregation          | Solid line with hollow diamond  | Diamond at the whole               | Shared whole–part relationship.            |
| Composition          | Solid line with filled diamond  | Diamond at the composite           | Strong ownership and lifecycle dependence. |
| Generalization       | Solid line with hollow triangle | Triangle at the general classifier | Specialization and inheritance.            |
|                      |                                 |                                    |                                            |

>[!note]
**Notation note:** The Mermaid diagrams in this lesson use `classDiagram` syntax to provide copyable representations in Obsidian. Mermaid supports common class relationships, but it does not reproduce every UML constraint or graphical detail. The OMG UML specification remains the authoritative source for the precise semantics of aggregation, composition, navigability, association classes, and generalization sets.
