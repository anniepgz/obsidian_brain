## 1. Purpose and Scope

Class relationships describe how classifiers are structurally connected. However, identifying an association between two classes is not sufficient to define its complete semantics. A precise class diagram must also specify how many objects may participate in that relationship, which objects can be accessed from one another, what role each participant performs, and which additional conditions must remain valid.

UML provides several mechanisms for expressing these properties:

| Concept | Main question answered |
|---|---|
| Multiplicity | How many instances may participate at an association end? |
| Navigability | From which end can the associated objects be accessed? |
| Roles | What function does each participating object perform in the association? |
| Constraints | What additional conditions must the model satisfy? |

These concepts refine associations and make class diagrams more precise. They are especially important when transitioning from conceptual analysis to software design, because they help eliminate ambiguity before implementation decisions are made.

## 2. Multiplicity

### 2.1 Definition

Multiplicity specifies the permitted number of instances that may participate in a relationship at a particular association end.

In a binary association between classes `A` and `B`, the multiplicity written near `B` indicates how many instances of `B` may be associated with one instance of `A`.

For example:

```text
Student "1" -------- "0..*" Enrollment
```

This means that one `Student` may be associated with zero or more `Enrollment` instances. Conversely, the multiplicity `1` near `Student` means that each `Enrollment` is associated with exactly one `Student`.

The position of the multiplicity is fundamental: it describes the number of instances at the end where it is written, not the number of instances at the opposite end.

### 2.2 Multiplicity notation

UML expresses multiplicity using lower and upper bounds:

```text
lower..upper
```

The lower bound specifies the minimum permitted number of instances, while the upper bound specifies the maximum.

| Notation | Meaning |
|---|---|
| `1` | Exactly one instance |
| `0..1` | Zero or one instance |
| `0..*` | Zero or more instances |
| `1..*` | One or more instances |
| `2..5` | At least two and at most five instances |
| `3` | Exactly three instances |
| `0..0` | No instances permitted |

The asterisk (`*`) represents an unlimited upper bound.

A multiplicity range is inclusive. Therefore, `2..5` permits two, three, four, or five instances.

A multiplicity with an upper bound lower than its lower bound is invalid. For example, `4..2` does not describe a valid range.

When a multiplicity is omitted from an association end, UML defines its default value as `1`. Nevertheless, explicitly displaying multiplicities is preferable because it makes the model easier to interpret and review.

### 2.3 Interpreting multiplicity correctly

Consider the following association:

```mermaid
classDiagram
    class Customer
    class Order

    Customer "1" --> "0..*" Order : places
```

Its interpretation is:

- A customer may place zero or more orders.
- Each order belongs to exactly one customer.

The two multiplicities describe different constraints. They must be interpreted independently.

Now consider a many-to-many relationship:

```mermaid
classDiagram
    class Student
    class Course

    Student "0..*" --> "0..*" Course : enrolls in
```

This represents a situation in which a student may enroll in several courses, and a course may have several students.

However, the model does not express additional business rules such as enrollment limits, prerequisites, or whether duplicate enrollment records are permitted. Those require further modeling.

### 2.4 Multiplicity and association classes

Multiplicity becomes particularly important when an association is represented by an intermediate class.

Consider a university system in which students enroll in courses. The enrollment itself has relevant properties, such as registration date, academic term, and final grade.

Instead of modeling a direct many-to-many association, an `Enrollment` class can represent each individual enrollment.

```mermaid
classDiagram
    class Student {
        +studentId
        +name
    }

    class Enrollment {
        +enrollmentDate
        +term
        +finalGrade
    }

    class Course {
        +courseCode
        +title
    }

    Student "1" --> "0..*" Enrollment : enrollments
    Course "1" --> "0..*" Enrollment : registrations
```

The multiplicities establish that:

- A student may have multiple enrollment records.
- A course may have multiple enrollment records.
- Every enrollment record refers to exactly one student.
- Every enrollment record refers to exactly one course.

This representation also makes it possible to attach attributes and operations to the enrollment relationship itself.

### 2.5 Multiplicity in attributes

Multiplicity is not restricted to associations. It can also be applied to structural features such as attributes and association-end properties.

For example:

```text
Student
--------------------------------
- studentId: Integer
- name: String
- email: String [1]
- phoneNumbers: String [0..*]
```

The notation indicates that a student has exactly one email value and may have any number of phone numbers.

An attribute with multiplicity greater than one represents a collection of values rather than a single value.

Multiplicity therefore helps distinguish between scalar properties and collection-valued properties in a model.

### 2.6 Multiplicity does not express ownership or business logic

Multiplicity describes cardinality, not the complete semantics of a relationship.

For example, the multiplicity `1` does not establish that an object owns another object, controls its lifecycle, or is responsible for its creation. Those concerns are modeled through other UML mechanisms, such as composition, or through explicit constraints.

Similarly, `0..*` does not imply that duplicate values are permitted. Collection uniqueness is a separate property.

This distinction prevents multiplicity from being overloaded with responsibilities it does not have.

## 3. Navigability

### 3.1 Definition

Navigability specifies whether instances at one association end can be reached or accessed through an instance at the opposite end.

In practical terms, it describes the direction in which an association can be traversed.

Consider a system containing `Student` and `Enrollment`. A student may provide access to all their enrollment records. The enrollment may also provide access to the student to whom it belongs.

Both directions can be navigable, but this is not mandatory.

Navigability is a property of an association end and should not be confused with multiplicity. Multiplicity describes how many objects may participate; navigability describes whether those objects can be reached through the relationship.

### 3.2 Graphical notation

UML commonly uses the following graphical conventions:

| Notation | Interpretation |
|---|---|
| Solid line without an end marker | Navigability is unspecified |
| Open arrowhead at an end | Navigable toward that end |
| Cross (`×`) at an end | Non-navigable end |

An association can therefore have navigability in one direction, both directions, neither direction, or an unspecified direction.

The distinction between non-navigable and unspecified is important. An unspecified end does not necessarily mean that navigation is prohibited; it means that the model has not explicitly established its navigability.

### 3.3 Unidirectional navigability

A unidirectional association allows navigation in one direction.

```mermaid
classDiagram
    class Student
    class Enrollment

    Student "1" --> "0..*" Enrollment : enrollments
```

The arrow indicates navigation from `Student` toward `Enrollment`.

A student can access their enrollment records through this relationship. The diagram does not establish the reverse navigation from an enrollment to its student.

This distinction can influence the design of object references and access operations.

For example, an implementation might provide a collection of enrollment objects within the `Student` class without storing a corresponding student reference within `Enrollment`.

That is an implementation possibility, not a universal rule imposed by UML.

### 3.4 Bidirectional navigability

Bidirectional navigability allows objects at either end to access associated objects at the opposite end.

Conceptually:

```mermaid
classDiagram
    class Student
    class Enrollment

    Student "1" <--> "0..*" Enrollment : participates in
```

In this model:

- A student can access their enrollment records.
- An enrollment can access its associated student.

Bidirectional navigation can be useful when operations frequently require access from both sides.

However, it introduces additional implementation considerations. If both ends maintain references, the consistency of those references must be preserved when associations are created, modified, or removed.

For example, adding an enrollment to a student's collection should not leave the enrollment referring to a different student.

### 3.5 Navigability and implementation

Navigability is often reflected in implementation structures such as object references, collection-valued attributes, or access methods.

Nevertheless, it should not be interpreted as a direct one-to-one specification of source-code fields.

A navigable association might be implemented through:

- An object reference.
- A collection of object references.
- A query or repository operation.
- An indirect access mechanism.

The appropriate implementation depends on the architecture, persistence strategy, and performance requirements.

Furthermore, navigability does not describe the direction of control flow, message execution, or data transmission. Those concerns belong to other modeling concepts, particularly interactions and dependencies.

## 4. Roles in Associations

### 4.1 Definition

A role identifies the function performed by a class instance at a particular association end.

Role names provide semantic information about the participation of objects in a relationship. They clarify how one class relates to another, especially when the same class participates in multiple associations or appears more than once in a single association.

Consider:

```text
Employee ---------------- Employee
```

This relationship is ambiguous without additional information. It could represent supervision, collaboration, mentorship, or another relationship.

Role names eliminate this ambiguity:

```mermaid
classDiagram
    class Employee

    Employee "0..1" --> "0..*" Employee : manager / subordinates
```

The association distinguishes two roles:

- `manager`: an employee who supervises another employee.
- `subordinates`: employees supervised by a manager.

The role names clarify the meaning of each association end.

### 4.2 Role names and association names

Role names and association names describe different aspects of a relationship.

| Element | Purpose | Example |
|---|---|---|
| Class name | Identifies the classifier | `Employee` |
| Association name | Describes the relationship | `supervises` |
| Role name | Identifies the participant's function | `manager`, `subordinates` |

An association name describes the relationship as a whole, while a role name describes the function of a participant at one end.

For example:

```mermaid
classDiagram
    class Employee
    class Department

    Employee "0..*" --> "1" Department : works in
```

The association name is `works in`. A more detailed diagram could name the role at the `Department` end `employerDepartment`, and the role at the `Employee` end `members`.

Role names are particularly useful when the same pair of classes participates in multiple associations.

### 4.3 Roles in recursive associations

A recursive association occurs when a class is associated with itself.

A typical example is an employee hierarchy, in which one employee supervises other employees.

```mermaid
classDiagram
    class Employee {
        +employeeId
        +name
    }

    Employee "0..1" --> "0..*" Employee : supervises
```

The multiplicities establish that:

- An employee may have zero or one direct supervisor.
- An employee may supervise zero or more other employees.

The role names can further distinguish the two ends:

```text
Employee
  manager: Employee [0..1]
  subordinates: Employee [0..*]
```

This distinction is essential because both ends refer to the same class, but they represent different semantic responsibilities.

### 4.4 Roles as association-end properties

In UML, an association end is represented by a property. Its name can therefore identify the role played by the connected instance.

An association-end property can have additional characteristics, including:

- Name.
- Multiplicity.
- Navigability.
- Visibility.
- Aggregation kind.
- Ordering and uniqueness properties.

This is why role names are more than decorative labels. They contribute to the structural definition of the model.

A role name may correspond to a property or reference in an implementation, particularly when the association end is navigable. However, the model's role semantics should remain independent of a particular programming language.

## 5. Constraints in Class Diagrams

### 5.1 Definition

A constraint is a condition or restriction that must be satisfied by one or more elements of a UML model.

Multiplicity already establishes certain structural restrictions, but many systems require rules that cannot be expressed through cardinality alone.

For example, a class diagram may specify that an order must contain at least one item. However, it may also need to establish that:

- The order's total cannot be negative.
- Its creation date cannot occur after its delivery date.
- A student cannot enroll in the same course twice during the same academic term.
- A course cannot exceed its configured capacity.

These conditions require constraints.

### 5.2 Graphical notation

UML commonly represents constraints using text enclosed in curly braces:

```text
{constraint expression}
```

A constraint can be placed near the element it restricts or represented through a note connected to the relevant model element.

For example:

```text
Order
-------------------------
- total: Decimal
- itemCount: Integer

{total >= 0}
```

The expression indicates that the order's total must be greater than or equal to zero.

The constraint is not an ordinary attribute or operation. It expresses a condition that the model must preserve.

### 5.3 Types of constraints

Constraints can express several categories of rules.

| Category | Purpose | Example |
|---|---|---|
| Value constraint | Restricts attribute values | `{age >= 18}` |
| Cardinality constraint | Restricts the number of related objects | `{maximum 30 students}` |
| Temporal constraint | Restricts dates or time intervals | `{startDate <= endDate}` |
| Uniqueness constraint | Prevents duplicate values or relationships | `{student, course, term is unique}` |
| Relationship constraint | Defines conditions between associations | `{enrolled implies registered}` |
| Business constraint | Represents domain-specific rules | `{course capacity must not be exceeded}` |

These categories are useful for organizing requirements, although UML does not require every constraint to belong to a single exclusive category.

### 5.4 Constraints on attributes and relationships

Constraints may apply to individual attributes, entire objects, association ends, or combinations of model elements.

Consider an academic system:

```text
Enrollment
--------------------------------
- enrollmentDate: Date
- term: String
- finalGrade: Decimal [0..1]

{finalGrade >= 0 and finalGrade <= 100}
```

The constraint restricts the permitted value of `finalGrade`.

A different rule could apply to the relationship between students and courses:

```text
{A student may have only one enrollment
 in a given course during a given term.}
```

This second constraint cannot be expressed adequately through the multiplicities of the individual associations alone. It depends on a combination of related objects and their attributes.

### 5.5 Constraints and multiplicity

Multiplicity is a specialized form of structural restriction, while general constraints can express more complex conditions.

Consider the following model:

```mermaid
classDiagram
    class Course {
        +courseCode
        +capacity
    }

    class Enrollment {
        +term
    }

    Course "1" --> "0..*" Enrollment : registrations
```

The multiplicity allows a course to have any number of enrollment records. It does not, by itself, limit the number of active enrollments to the course's capacity.

A separate constraint is necessary:

```text
{number of active enrollments <= course.capacity}
```

This example demonstrates why multiplicity and constraints complement one another rather than replace one another.

## 6. Object Constraint Language (OCL)

### 6.1 Purpose

The Object Constraint Language (OCL) is a formal language associated with UML for expressing precise conditions over models.

While natural-language constraints are convenient for communication, they can be ambiguous. OCL provides a structured notation for specifying invariants, preconditions, postconditions, and queries.

OCL expressions are declarative: they describe conditions that must hold or results that must be obtained, rather than specifying an algorithm for achieving them.

### 6.2 Invariants

An invariant is a condition that must remain true for every valid instance of a specified classifier.

The general structure is:

```text
context ClassName
inv ConstraintName:
    expression
```

For example:

```ocl
context Enrollment
inv ValidDateRange:
    self.startDate <= self.endDate
```

This invariant establishes that the starting date of an enrollment cannot be later than its ending date.

The keyword `self` refers to the current instance being evaluated.

Another example:

```ocl
context Order
inv NonNegativeTotal:
    self.total >= 0
```

Every valid `Order` instance must satisfy this condition.

### 6.3 Preconditions and postconditions

OCL can also specify the conditions associated with operations.

A precondition describes what must be true before an operation executes.

A postcondition describes what must be true after the operation completes successfully.

For example:

```ocl
context Course::enroll(s: Student)
pre HasAvailableCapacity:
    self.enrollments->size() < self.capacity
```

This precondition states that enrollment can proceed only when the number of existing enrollments is lower than the course capacity.

A postcondition might specify:

```ocl
context Course::enroll(s: Student)
post StudentEnrolled:
    self.enrollments->exists(e | e.student = s)
```

The postcondition states that, after the operation, an enrollment associated with the supplied student must exist.

Preconditions and postconditions help define operation contracts without prescribing their internal implementation.

### 6.4 Collection operations

OCL provides operations for working with collections of model elements.

Some commonly used operations include:

| Operation | Meaning |
|---|---|
| `->size()` | Returns the number of elements |
| `->includes(x)` | Determines whether an element is present |
| `->exists(...)` | Checks whether at least one element satisfies a condition |
| `->forAll(...)` | Checks whether every element satisfies a condition |
| `->select(...)` | Selects elements satisfying a condition |
| `->isEmpty()` | Determines whether a collection contains no elements |
| `->notEmpty()` | Determines whether a collection contains at least one element |

For example:

```ocl
context Course
inv CapacityNotExceeded:
    self.enrollments->size() <= self.capacity
```

This invariant formalizes the relationship between the number of enrollment records and the course's configured capacity.

Another example:

```ocl
context Student
inv UniqueCoursePerTerm:
    self.enrollments->forAll(e1, e2 |
        e1 <> e2 implies
        (e1.course <> e2.course or e1.term <> e2.term)
    )
```

This expression ensures that a student cannot have two distinct enrollment records for the same course during the same term.

The expression assumes that `Student` has a navigable `enrollments` property and that `Enrollment` exposes the properties `course` and `term`.

### 6.5 OCL and implementation

OCL specifies conditions over a model but does not automatically implement them.

A development team must decide how to enforce these conditions through application logic, database constraints, validation mechanisms, or other architectural components.

For this reason, OCL is particularly valuable during analysis and design: it makes requirements precise before implementation begins.

## 7. Additional Association-End Properties

Multiplicity, navigability, and role names are not the only properties that can refine an association end. UML also provides property modifiers that describe how collections and relationships behave.

### 7.1 Ordered collections

The `{ordered}` modifier indicates that the values of a multi-valued property have a defined order.

For example:

```text
Course
-----------------------------
students: Student [0..*] {ordered}
```

The ordering of students is significant in the model.

This does not necessarily specify the exact sorting criterion. If the order must follow a particular rule, such as registration date, an additional constraint may be required.

### 7.2 Unique collections

The `{unique}` modifier indicates that duplicate values are not permitted.

For example:

```text
Course
-----------------------------
students: Student [0..*] {unique}
```

The collection cannot contain the same student more than once.

In UML, uniqueness is the default for multi-valued properties unless otherwise specified. Consequently, `{unique}` may be omitted when the default behavior is intended.

A property can also be declared `{nonunique}` when repeated values are permitted.

### 7.3 Read-only properties

The `{readOnly}` modifier indicates that the property value cannot be modified after the object is initialized through the modeled interface.

For example:

```text
Student
-----------------------------
studentId: Integer {readOnly}
```

This expresses that the identifier is not intended to be changed after initialization.

The precise enforcement mechanism depends on the implementation.

### 7.4 Subsets and redefinition

UML also supports more advanced relationships between properties.

- `{subsets propertyName}` indicates that the values of one property form a subset of the values of another property.
- `{redefines propertyName}` indicates that a property redefines another property inherited from a more general classifier.

These mechanisms are useful when modeling inheritance and specialized relationships.

They should not be confused with ordinary multiplicity or role names: they establish relationships between model properties themselves.

## 8. Integrated Example: University Enrollment Management System

The following example combines multiplicity, navigability, roles, and constraints in a single model.

The system manages students, courses, and enrollment records.

### 8.1 Structural model

```mermaid
classDiagram
    class Student {
        +studentId: Integer
        +name: String
        +enrollments: Enrollment [0..*]
    }

    class Course {
        +courseCode: String
        +title: String
        +capacity: Integer
        +enrollments: Enrollment [0..*]
    }

    class Enrollment {
        +enrollmentId: Integer
        +enrollmentDate: Date
        +term: String
        +finalGrade: Decimal [0..1]
    }

    Student "1" --> "0..*" Enrollment : enrollments
    Course "1" --> "0..*" Enrollment : registrations
```

The model establishes the following structural rules:

| Relationship | Multiplicity | Interpretation |
|---|---|---|
| Student–Enrollment | `1` at Student | Every enrollment belongs to exactly one student |
| Student–Enrollment | `0..*` at Enrollment | A student may have multiple enrollment records |
| Course–Enrollment | `1` at Course | Every enrollment refers to exactly one course |
| Course–Enrollment | `0..*` at Enrollment | A course may have multiple enrollment records |

The arrows represent navigation from `Student` and `Course` toward `Enrollment`. The diagram does not explicitly establish reverse navigation.

### 8.2 Role interpretation

The association-end roles clarify the structural responsibilities:

| Class | Role | Meaning |
|---|---|---|
| Student | `enrollments` | Enrollment records belonging to the student |
| Enrollment | `student` | Student associated with the enrollment |
| Course | `enrollments` | Enrollment records associated with the course |
| Enrollment | `course` | Course associated with the enrollment |

The role names make the model easier to understand and provide meaningful names for navigable properties.

### 8.3 Domain constraints

>[!info]
>**OCL (Object Constraint Language)** is a formal language used alongside UML to express rules and restrictions that cannot be represented clearly through diagrams alone.
>
Think of it this way:
>- **UML class diagrams** describe the structure of a system: classes, attributes, operations, and relationships.
>- **OCL** describes conditions that this structure must satisfy.
>- This means:
>
>- `context Course`: the rule applies to instances of `Course`.
>- `inv`: declares an invariant, a condition that must always hold.
>- `self`: refers to the current course instance.
>- `enrollments->size()`: obtains the number of enrollments associated with that course.
>- `<= self.capacity`: requires that number to remain within the course's capacity.
>
OCL is **not a programming language**. It does not implement the enrollment operation or automatically enforce the rule. It specifies the condition that a valid system must preserve.

The structural model should be complemented by constraints that express the system's academic rules.

```ocl
context Enrollment
inv ValidGrade:
    self.finalGrade.oclIsUndefined() or
    (self.finalGrade >= 0 and self.finalGrade <= 100)
```

This invariant permits an enrollment without a final grade while restricting any assigned grade to the valid interval.

```ocl
context Course
inv CapacityNotExceeded:
    self.enrollments->size() <= self.capacity
```

This invariant prevents the number of enrollment records from exceeding the configured capacity.

```ocl
context Student
inv UniqueEnrollmentPerCourseAndTerm:
    self.enrollments->forAll(e1, e2 |
        e1 <> e2 implies
        (e1.course <> e2.course or e1.term <> e2.term)
    )
```

This invariant prevents duplicate enrollment records for the same course and academic term.

Together, these constraints establish rules that cannot be represented by the association multiplicities alone.

## 9. Common Modeling Errors

| Error | Why it is problematic | Correct approach |
|---|---|---|
| Reversing multiplicity interpretation | Produces incorrect cardinality assumptions | Interpret each multiplicity at the end where it appears |
| Treating `0..*` as mandatory participation | Zero instances are explicitly permitted | Use `1..*` when at least one instance is required |
| Confusing navigability with multiplicity | They describe different properties | Model cardinality and access direction independently |
| Treating an unspecified end as non-navigable | Omits an important semantic distinction | Use the appropriate navigability notation |
| Omitting role names in recursive associations | Makes the two ends ambiguous | Name each role according to its semantic function |
| Using association names as role names | Confuses the relationship with participant responsibilities | Distinguish association labels from end properties |
| Expressing complex business rules only through multiplicity | Cardinality cannot represent every domain condition | Add explicit constraints |
| Assuming navigability determines implementation fields | Ignores alternative architectural implementations | Treat navigability as a design-level access property |
| Assuming every multi-valued property permits duplicates | Ignores UML's default uniqueness semantics | Use `{nonunique}` when duplicates are intended |

## 10. Modeling Guidelines

When refining associations in a class diagram, apply the following principles:

1. **Define multiplicity at both ends.** Determine the minimum and maximum number of related instances for each participant.
2. **Distinguish mandatory participation from optional participation.** Use lower bounds carefully; `0` and `1` express materially different requirements.
3. **Specify navigability according to access requirements.** Avoid adding bidirectional navigation automatically when only one direction is necessary.
4. **Use meaningful role names.** They should describe the responsibility of the associated instance rather than merely repeat its class name.
5. **Express non-cardinality rules explicitly.** Use constraints when requirements involve attribute values, temporal conditions, uniqueness across several properties, or business policies.
6. **Use OCL when precision is necessary.** Natural-language constraints are useful for communication, but formal expressions reduce ambiguity.
7. **Keep the model independent of implementation details where appropriate.** A class diagram should describe the intended structure and semantics, not prematurely impose a particular programming-language representation.

## 11. Notation Reference

| Element | UML notation | Purpose |
|---|---|---|
| Exact multiplicity | `1` | Exactly one instance |
| Optional multiplicity | `0..1` | Zero or one instance |
| Unbounded multiplicity | `0..*` | Zero or more instances |
| Mandatory collection | `1..*` | One or more instances |
| Navigable association end | Open arrowhead | Indicates navigation toward that end |
| Non-navigable association end | `×` | Explicitly prohibits navigation toward that end |
| Unspecified navigability | No end marker | Navigability is not explicitly established |
| Role name | Text at association end | Identifies the participant's function |
| Constraint | `{expression}` | Defines a condition that must hold |
| Ordered collection | `{ordered}` | Establishes a significant ordering |
| Unique collection | `{unique}` | Prohibits duplicate values |
| Non-unique collection | `{nonunique}` | Permits duplicate values |
| Read-only property | `{readOnly}` | Restricts modification of a property |
| Property subset | `{subsets property}` | Defines a subset relationship between properties |
| Property redefinition | `{redefines property}` | Redefines an inherited property |

