---
tags:
  - structure
  - attributes
  - operations
  - visibility
---
## 1. Purpose and conceptual foundations

A **class diagram** is a UML structural diagram that represents the static structure of a system by describing its classes, their characteristics, their operations, and the relationships between them.

It provides an abstract representation of the elements that define the system's object-oriented structure. Unlike behavioral diagrams, which describe how a system behaves over time, a class diagram focuses on the elements that constitute the system and how those elements are organized.

A class diagram is one of the most important UML diagrams in object-oriented software engineering because it can be used to represent:

- The conceptual structure of a problem domain.
- The logical design of an object-oriented application.
- The classes that will participate in software implementation.
- The attributes and operations associated with each class.
- The visibility and accessibility of class members.
- The structural relationships between classes.

A class diagram can be developed at different levels of abstraction. During requirements analysis, it may represent domain concepts without specifying implementation details. During software design, it can describe software classes, interfaces, attributes, operations, and other elements with greater precision.

The same UML notation can therefore support different modeling purposes, provided that the model's abstraction level and intended meaning are clear.

### 1.1. Static structure

The term *static* does not mean that the system never changes during execution. It means that the diagram represents structural information rather than the temporal behavior of the system.

For example, a university enrollment system may contain classes such as:

- `Student`
- `Course`
- `Enrollment`
- `Payment`
- `Attendance`

A class diagram describes these classes and their structural characteristics. It may indicate that a student has an identifier, a name, and contact information, and that the class provides operations for updating information or consulting enrollment records.

It does not, by itself, describe the chronological sequence in which a student registers, selects a course, and completes a payment. That behavior belongs in behavioral models such as sequence or activity diagrams.

## 2. Classes and objects

The central element of a class diagram is the **class**.

A class is a classifier that defines a set of objects sharing common structural features, behavioral features, and semantics.

In object-oriented programming, a class acts as a specification or blueprint for creating objects. It defines the data that objects of that class can maintain and the operations through which their behavior can be accessed.

An **object** is an individual instance of a class. While a class describes a general type, an object represents a particular entity with its own identity and current state.

Consider a class named `Student`. It defines the general structure of student objects. Individual students are instances of that class.

```mermaid
classDiagram
    class Student {
        studentId
        fullName
        email
    }

    class Student_Ana {
        studentId = "ST001"
        fullName = "Ana"
        email = "ana@example.com"
    }

    class Student_Mark {
        studentId = "ST002"
        fullName = "Mark"
        email = "mark@example.com"
    }

    Student <|-- Student_Ana : conceptual instance
    Student <|-- Student_Mark : conceptual instance
```

The diagram above is an illustrative representation of the distinction between a class and its instances. In formal UML, instances are represented using object notation, not by class generalization. Object diagrams are examined separately in Topic 24.

The distinction can be summarized as follows:

| Concept | Meaning | Example |
|---|---|---|
| Class | Definition of a type of object. | `Student` |
| Object | Individual instance of a class. | The student identified by `ST001`. |
| Attribute | Structural feature describing data maintained by a class or its instances. | `fullName` |
| Operation | Behavioral feature specified by a class. | `updateEmail()` |
| State | Current values of an object's attributes. | `fullName = "Ana"` |

A class defines which attributes and operations are available. Each object maintains its own state through the values assigned to its attributes.

## 3. Class notation and compartments

In UML, a class is conventionally represented by a rectangle divided into compartments.

The standard representation contains three principal compartments:

1. **Name compartment:** identifies the class.
2. **Attribute compartment:** lists the structural properties of the class.
3. **Operation compartment:** lists the behavioral features provided by the class.

```mermaid
classDiagram
    class Student {
        studentId
        fullName
        email
        registerForCourse()
        updateEmail()
        consultEnrollment()
    }
```

The diagram illustrates the conceptual structure of the three compartments. In a conventional UML class symbol, the class name occupies the top compartment, attributes appear in the middle, and operations appear in the bottom compartment.

### 3.1. Class name compartment

The name compartment identifies the class.

Class names are conventionally written as singular nouns and use PascalCase in many object-oriented programming conventions.

Examples:

- `Student`
- `Course`
- `Enrollment`
- `Payment`
- `AttendanceRecord`

A class name should describe the concept represented by the class rather than a particular object or an operation.

For example, `Student` is an appropriate class name, while `RegisterStudent` normally describes an operation or use case rather than a structural entity.

### 3.2. Attribute compartment

The attribute compartment specifies the structural properties associated with the class.

Attributes represent information maintained by instances of the class or, when declared static, information associated with the classifier itself.

For a `Student` class, attributes might include:

- `studentId`
- `fullName`
- `email`
- `dateOfBirth`
- `registrationStatus`

Each attribute describes a property of the objects represented by the class.

### 3.3. Operation compartment

The operation compartment identifies the operations specified by the class.

Operations represent the services or behavioral features that instances of the class can provide.

For example, a `Student` class might define:

- `updateEmail()`
- `changeContactInformation()`
- `getEnrollmentHistory()`

An operation specifies a behavior available through the class. It does not necessarily describe the internal algorithm used to perform that behavior.

A class diagram can show the operation's name, parameters, parameter types, and return type without specifying its implementation.

## 4. Attributes

An **attribute** is a structural feature of a classifier that represents a property of the instances of that classifier.

In object-oriented design, attributes are commonly implemented as fields or properties that maintain an object's state.

For example, a `Student` object may contain an identifier, a full name, an email address, and a registration status.

These values describe the current state of the object.

### 4.1. Attribute syntax

UML defines a structured notation for specifying attributes:

`visibility name : type [multiplicity] = defaultValue {property-string}`

The components have the following meanings:

| Component | Meaning |
|---|---|
| `visibility` | Defines the accessibility of the attribute. |
| `name` | Identifies the attribute. |
| `type` | Specifies the attribute's data type. |
| `multiplicity` | Specifies the number of values that may be associated with the attribute. |
| `defaultValue` | Defines the value assigned when no other value is specified. |
| `property-string` | Specifies additional properties or constraints. |

Not every attribute requires all these components. The notation can be simplified when certain details are unnecessary at the current modeling level.

For example:

```text
- studentId : String
- fullName : String
- email : String
- registrationStatus : RegistrationStatus
```

The visibility symbols indicate that these attributes are private. Their names identify the properties, while the types specify the kinds of values they represent.

### 4.2. Attribute types

An attribute's type defines the values it can represent.

Common types include:

| Type | Typical purpose |
|---|---|
| `String` | Textual information. |
| `Integer` | Whole numbers. |
| `Real` | Numeric values that may contain fractional components. |
| `Boolean` | Logical values: true or false. |
| `Date` | Calendar dates. |
| `DateTime` | Date and time values. |
| `Decimal` | Precise numeric values, often used for monetary amounts. |
| Enumeration | A predefined set of named values. |
| Class type | A reference to an instance of another classifier, depending on the modeling context. |

The type should reflect the semantic meaning of the information, not merely the representation selected by a particular programming language.

For example, a payment amount should not be modeled as an arbitrary text string simply because a user interface displays it as text. It represents a numeric monetary value and should be modeled accordingly.

### 4.3. Multiplicity of attributes

Multiplicity specifies how many values an attribute may contain.

The most common multiplicities include:

| Multiplicity | Meaning |
|---|---|
| `1` | Exactly one value. |
| `0..1` | Zero or one value. |
| `0..*` | Zero or more values. |
| `1..*` | One or more values. |
| `2..5` | Between two and five values. |
| `*` | Equivalent to `0..*` in multiplicity notation. |

For example:

```text
- email : String [1]
- secondaryPhone : String [0..1]
- previousAddresses : Address [0..*]
```

These declarations indicate that an object must have exactly one email value, may have one secondary phone number, and may maintain multiple previous addresses.

Multiplicity is particularly important because it expresses structural constraints that affect the valid state of objects.

A required attribute and an optional attribute do not represent the same domain rule. Modeling both as if they were mandatory would introduce an incorrect constraint into the design.

### 4.4. Default values

An attribute may specify a default value, which is used when a value is not explicitly supplied during initialization or creation.

For example:

```text
- registrationStatus : String = "Pending"
- isActive : Boolean = true
- attemptCount : Integer = 0
```

A default value does not mean that the attribute is immutable. It establishes an initial or default value according to the model's semantics.

### 4.5. Derived attributes

A **derived attribute** is an attribute whose value can be calculated from other properties or relationships.

In UML, derived attributes are prefixed with a slash (`/`).

For example, an enrollment's total amount might be calculated from its base amount and applicable discounts.

```text
- baseAmount : Decimal
- discountAmount : Decimal
/ finalAmount : Decimal
```

The derived attribute `/finalAmount` indicates that the value is obtained from other information rather than necessarily maintained as an independent stored value.

A derived attribute is useful when the model needs to make calculated properties explicit.

However, the notation alone does not define the calculation. The derivation rule may need to be specified through a constraint, an expression, or accompanying documentation.

### 4.6. Static attributes

A static attribute belongs to the class itself rather than to each individual instance.

In UML, static features are underlined.

For example, a class may maintain a shared value representing the total number of student objects created.

```text
Student
-------------------------
- studentId : String
- fullName : String
-------------------------
totalStudents : Integer
```

In a formal UML diagram, `totalStudents` would be underlined to indicate that it is a classifier-level feature.

By contrast, `studentId` and `fullName` belong to individual student instances.

Static attributes are therefore useful when a property represents information shared by the classifier rather than state that varies independently between objects.

## 5. Operations

An **operation** is a behavioral feature of a classifier that specifies a service or behavior that can be invoked on instances of that classifier.

In object-oriented programming, operations are commonly implemented as methods. However, UML distinguishes the specification of an operation from its implementation.

An operation defines what behavior is available, including its name, parameters, return type, and applicable constraints. Its implementation describes how that behavior is performed.

For example, a `Student` class may define an operation called `updateEmail()`. The operation specifies that the student object supports changing its email address, but the class diagram does not necessarily describe how the new address is validated or stored.

### 5.1. Operation syntax

UML provides a structured notation for specifying operations:

`visibility name(parameter-list) : return-type {property-string}`

The components are:

| Component | Meaning |
|---|---|
| `visibility` | Defines the accessibility of the operation. |
| `name` | Identifies the operation. |
| `parameter-list` | Specifies the parameters accepted by the operation. |
| `return-type` | Defines the type of the returned value, when applicable. |
| `property-string` | Specifies additional properties or constraints. |

For example:

```text
+ updateEmail(newEmail : String) : Boolean
+ getStudentName() : String
+ calculateBalance() : Decimal
- validateEmail(email : String) : Boolean
```

These declarations describe four operations:

- `updateEmail` receives a string and returns a Boolean value.
- `getStudentName` does not require parameters and returns a string.
- `calculateBalance` returns a decimal value.
- `validateEmail` receives a string and returns a Boolean value, but its private visibility restricts its accessibility.

### 5.2. Parameters

A parameter represents an input or output value associated with an operation.

In UML, a parameter can specify:

- Its name.
- Its type.
- Its direction.
- Its multiplicity.
- An optional default value.

A parameter is conventionally written as:

`parameterName : Type`

For example:

```text
+ registerStudent(studentId : String, courseId : String) : Enrollment
+ calculateDiscount(amount : Decimal, percentage : Real) : Decimal
```

The first operation receives a student identifier and a course identifier, then returns an `Enrollment` value. The second receives a monetary amount and a percentage, then returns the calculated discount.

UML also defines parameter directions:

| Direction | Meaning |
|---|---|
| `in` | The parameter supplies information to the operation. |
| `out` | The operation provides a value through the parameter. |
| `inout` | The parameter supplies an initial value and may be modified by the operation. |
| `return` | The parameter represents the value returned by the operation. |

For example, an operation with an output parameter can be represented conceptually as:

```text
+ calculateBalance(in payments : Payment[*], out balance : Decimal)
```

The `in` and `out` directions describe the information flow associated with the parameters. They are not equivalent to the visibility modifiers discussed later.

In many class diagrams, parameters are modeled as input parameters by default, so explicitly writing `in` is unnecessary unless the direction needs to be emphasized.

### 5.3. Return types

An operation may return a value after execution.

The return type is specified after a colon:

```text
+ getStudent() : Student
+ calculateTotal() : Decimal
+ isEligible() : Boolean
```

An operation without a return value omits the return type:

```text
+ updateStudentInformation(name : String, email : String)
```

Some programming languages represent operations without return values using the keyword `void`. UML does not require that keyword; the absence of a return type indicates that the operation has no return value.

### 5.4. Operations versus methods

Although the terms *operation* and *method* are frequently used interchangeably in informal object-oriented discussions, they have different meanings in UML.

An operation specifies a behavioral feature. A method is the implementation or procedure that realizes that operation.

For example:

```text
Student
------------------------------
- studentId : String
- email : String
------------------------------
+ updateEmail(newEmail : String) : Boolean
```

The class diagram specifies that `Student` provides the operation `updateEmail`.

The implementation could contain validation logic, update an internal attribute, and return a Boolean indicating success. Those implementation details belong in source code or a more detailed behavioral model, not necessarily in the class diagram.

This distinction allows the model to describe the system's design independently of the specific programming language or implementation technique.

### 5.5. Static operations

A static operation belongs to the class itself rather than to an individual instance.

In UML, static features are represented by underlining their names.

Consider an operation that calculates the default registration fee independently of any particular student object:

```text
Student
------------------------------
- studentId : String
- fullName : String
------------------------------
+ updateEmail(newEmail : String) : Boolean
calculateDefaultFee() : Decimal
```

In a formal UML class diagram, `calculateDefaultFee()` would be underlined.

The distinction is:

| Instance operation | Static operation |
|---|---|
| Invoked on an object instance. | Invoked on the class or classifier. |
| Can operate on the instance's state. | Does not require a particular instance. |
| Normally not underlined. | Underlined in UML notation. |

Static operations are useful for functionality that does not depend on the individual state of an object.

### 5.6. Abstract operations

An **abstract operation** specifies behavior that must be provided by a concrete specialization but does not define its implementation at the current level of abstraction.

Abstract operations are written in italics in UML notation. When the diagramming tool cannot display italics, the property `{abstract}` may be used.

For example:

```text
PaymentMethod
------------------------------
- transactionId : String
------------------------------
+ processPayment(amount : Decimal) : Boolean {abstract}
```

A specialized class such as `CardPayment` may provide the concrete implementation of `processPayment`.

Abstract operations are particularly useful when a general class defines a common interface for several specialized classes.

Their relationship with abstract classes and inheritance will be examined in greater depth in Topic 23.

## 6. Visibility

**Visibility** defines the accessibility of a class feature from other elements in the model.

It establishes which classes or classifiers may access an attribute or invoke an operation.

Visibility is an important aspect of object-oriented design because it supports encapsulation: the principle of controlling access to an object's internal state and behavior.

UML defines four principal visibility levels:

| Symbol | Visibility | Meaning |
|---|---|---|
| `+` | Public | The feature is accessible to any element that can access the classifier. |
| `-` | Private | The feature is accessible only within the owning classifier. |
| `#` | Protected | The feature is accessible within the owning classifier and its permitted specializations. |
| `~` | Package | The feature is accessible within the namespace or package that owns it. |

These symbols appear before the names of attributes and operations.

### 6.1. Public visibility (`+`)

Public visibility indicates that a feature can be accessed by other elements that can access the classifier.

For example:

```text
Student
------------------------------
+ getStudentName() : String
+ updateEmail(email : String) : Boolean
```

The operations are public, meaning that other objects may invoke them through an accessible reference to the student object.

Public operations commonly represent the services that a class exposes to other parts of the system.

### 6.2. Private visibility (`-`)

Private visibility restricts access to the owning classifier.

For example:

```text
Student
------------------------------
- studentId : String
- email : String
------------------------------
- validateEmail(email : String) : Boolean
```

The attributes and operation are private.

Other classes cannot directly access these features through ordinary UML visibility rules. The owning class controls how its internal information is accessed or modified.

This is especially important for attributes that must preserve domain constraints.

For example, directly modifying a student's email address without validation could introduce invalid information. A private attribute combined with a public operation allows the class to control how that value changes.

### 6.3. Protected visibility (`#`)

Protected visibility allows access within the owning classifier and its permitted specializations.

For example:

```text
StaffMember
------------------------------
# employeeId : String
# employmentStatus : String
------------------------------
# validateEmploymentStatus() : Boolean
```

A specialized class such as `Administrator` may access the protected features inherited from `StaffMember`, subject to the applicable language and modeling semantics.

Protected visibility is commonly associated with inheritance because it allows specialized classes to reuse or extend selected features of a more general class.

### 6.4. Package visibility (`~`)

Package visibility restricts access to elements within the owning package or namespace.

For example:

```text
EnrollmentService
------------------------------
~ validateEnrollmentData() : Boolean
```

The operation is accessible within the relevant package but is not publicly exposed to arbitrary external classifiers.

Package visibility can be useful when a system is divided into packages that group related classes and responsibilities.

### 6.5. Visibility and encapsulation

Visibility is closely related to encapsulation, but the two concepts should not be treated as identical.

Visibility is a modeling mechanism that specifies accessibility. Encapsulation is a broader object-oriented design principle concerned with controlling access to internal state and implementation details.

Consider the following design:

```mermaid
classDiagram
    class Student {
        - studentId : String
        - email : String
        + getEmail() String
        + updateEmail(newEmail : String) Boolean
        - validateEmail(email : String) Boolean
    }

    class RegistrationService {
        + registerStudent(studentId : String) Boolean
    }

    RegistrationService --> Student : uses
```

The `Student` class exposes public operations while keeping its attributes private.

`RegistrationService` can interact with a student through the public interface without directly modifying the student's internal attributes.

The private operation `validateEmail()` remains an implementation detail controlled by the `Student` class.

This design establishes a controlled interface between objects and reduces the possibility of external elements introducing inconsistent states.

### 6.6. Visibility is not the same as multiplicity or navigability

Visibility, multiplicity, and navigability describe different aspects of a model.

| Concept | Question answered |
|---|---|
| Visibility | Who can access this feature? |
| Multiplicity | How many values or related instances are permitted? |
| Navigability | In which direction can an association be traversed? |

For example, an attribute may be private and have multiplicity `0..*`. This means that the attribute is accessible only within the owning classifier and may contain zero or more values.

These properties are independent and should not be confused when interpreting a class diagram.

## 7. Complete class representation

The following diagram combines class names, attributes, operations, data types, multiplicities, default values, derived attributes, and visibility.

```mermaid
classDiagram
    class Student {
        - studentId : String
        - fullName : String
        - email : String
        - registrationStatus : RegistrationStatus
        - secondaryPhone : String [0..1]
        / enrollmentCount : Integer
        + getStudentName() String
        + updateEmail(newEmail : String) Boolean
        + consultEnrollmentHistory() Enrollment[*]
        - validateEmail(email : String) Boolean
    }

    class Enrollment {
        - enrollmentId : String
        - enrollmentDate : Date
        - status : String = "Pending"
        - totalAmount : Decimal
        + calculateTotal() Decimal
        + confirmEnrollment() Boolean
        + cancelEnrollment() Boolean
    }

    class Payment {
        - paymentId : String
        - amount : Decimal
        - paymentDate : Date
        - paymentStatus : String
        + processPayment() Boolean
        + generateReceipt() String
    }

    class RegistrationStatus {
        <<enumeration>>
        Pending
        Active
        Suspended
        Completed
    }
```

The diagram illustrates several aspects of class representation:

- Attributes and operations are separated into different compartments.
- The visibility symbols indicate the accessibility of each feature.
- Types describe the values represented by attributes and returned by operations.
- `secondaryPhone` is optional.
- `status` has a default value.
- `/enrollmentCount` is a derived attribute.
- `RegistrationStatus` is represented as an enumeration.

The diagram is a structural model. It does not specify the complete implementation of the operations or the relationships between all the classes. Those relationships will be developed in the following topics.

**Mermaid notation limitation:** Mermaid's `classDiagram` syntax supports class compartments, attributes, methods, visibility symbols, and several structural annotations. However, it does not reproduce every UML property exactly. In particular, some detailed UML multiplicity, default-value, return-type, and underlining conventions may require a UML-compliant modeling tool for precise graphical rendering. The declarations remain useful as a readable representation of the intended model.

## 8. Modeling attributes and operations correctly

The quality of a class diagram depends not only on the correct use of UML notation but also on whether its elements represent appropriate domain concepts and responsibilities.

Several modeling decisions are particularly important.

### 20.8.1. Distinguishing attributes from operations

An attribute represents information or a property maintained by a classifier. An operation represents behavior that the classifier makes available.

Consider a `Payment` class:

```text
Payment
------------------------------
- paymentId : String
- amount : Decimal
- paymentDate : Date
- paymentStatus : PaymentStatus
------------------------------
+ processPayment() : Boolean
+ generateReceipt() : Receipt
+ cancelPayment() : Boolean
```

The first compartment contains information describing a payment. The second contains behavior associated with payment processing.

A common modeling error is to represent an action as an attribute or a data property as an operation.

For example, `paymentStatus` is an attribute because it represents information about the current state of a payment. `cancelPayment()` is an operation because it represents behavior that can be invoked.

### 8.2. Assigning responsibilities to classes

An operation should belong to the class whose responsibilities and information make it appropriate to perform that behavior.

For example, calculating the final amount of a payment may be assigned to a `Payment` or `Invoice` class, depending on the domain model and the responsibilities defined for each class.

Assigning every operation to a single general-purpose class creates excessive coupling and weakens the separation of responsibilities.

The design should distribute behavior according to the concepts represented by the classes and the information each class maintains.

### 8.3. Avoiding unnecessary attributes

Not every value displayed by a user interface must become an attribute of a domain class.

An attribute should represent meaningful information maintained by the modeled classifier.

For example, a temporary message displayed after a successful registration is not necessarily an attribute of `Student`. It may belong to the interface or application layer.

Likewise, a value that can be derived reliably from other information may be modeled as a derived attribute rather than duplicated as independent state.

### 8.4. Avoiding excessive public visibility

Making every attribute public weakens encapsulation because external classes can directly modify an object's state.

A more controlled design commonly uses private attributes and public operations.

This does not mean every attribute must always be private. Visibility should be selected according to the intended architecture, language constraints, and responsibilities of the classifier.

The important principle is that access to internal state should be deliberate rather than unrestricted by default.

## 9. Class diagrams at different modeling levels

Class diagrams can represent different levels of system abstraction. The same class may therefore be modeled with different amounts of detail depending on the stage of development.

| Modeling level | Main purpose | Typical content |
|---|---|---|
| Conceptual domain model | Represent important concepts in the problem domain. | Domain classes, attributes, and conceptual relationships. |
| Analysis model | Describe the information and responsibilities required by the system. | Domain entities, relevant attributes, and high-level operations. |
| Design model | Define the logical structure of the software solution. | Detailed classes, attributes, operations, visibility, types, and relationships. |
| Implementation model | Represent implementation-oriented structures. | Language-specific types, interfaces, visibility, signatures, and technical details. |

### 9.1. Conceptual class diagram

A conceptual class diagram focuses on concepts in the real-world domain.

For example:

```mermaid
classDiagram
    class Student {
        studentId
        fullName
    }

    class Course {
        courseCode
        courseName
    }

    class Enrollment {
        enrollmentDate
        status
    }
```

The objective is to identify the principal concepts and their relevant information, without necessarily specifying implementation details.

### 9.2. Design class diagram

A design class diagram provides more precise information about the software structure.

```mermaid
classDiagram
    class Student {
        - studentId : String
        - fullName : String
        - email : String
        + updateEmail(email : String) Boolean
        + getStudentId() String
    }

    class Enrollment {
        - enrollmentId : UUID
        - enrollmentDate : Date
        - status : EnrollmentStatus
        + confirm() Boolean
        + cancel(reason : String) Boolean
    }
```

The design model specifies types, visibility, operation signatures, and implementation-oriented details.

The distinction is not that conceptual models are inherently less rigorous. Rather, each model expresses different information according to its purpose.

## 10. Relationship with other UML concepts

Class diagrams do not exist independently of the other UML models. Their elements should correspond to the requirements and behaviors identified during earlier modeling activities.

| Previous or related topic | Relationship with class diagrams |
|---|---|
| Use case diagrams | Identify the system functionality that classes must support. |
| Domain analysis | Provides the conceptual entities and relationships from which domain classes can be derived. |
| Activity diagrams | Describe workflows that may be realized through operations belonging to different classes. |
| Sequence diagrams | Show how operations are invoked through messages exchanged between objects. |
| Object diagrams | Show specific instances of classes and their links at a particular moment. |
| State machine diagrams | Describe the state transitions that may affect the behavior of class instances. |

For example, the use case `Register Student` identifies a system goal. Domain analysis identifies concepts such as `Student`, `Course`, and `Enrollment`. A class diagram then defines their structural representation and the operations they provide.

A sequence diagram may subsequently describe how these objects collaborate to execute the registration process.

This establishes traceability between requirements, conceptual models, and software design.

## 11. Modeling guidelines

A technically sound class diagram should follow these principles:

1. **Use meaningful class names.** Names should represent domain concepts or clearly defined software responsibilities.
2. **Separate structural and behavioral features.** Attributes describe properties, while operations describe available behavior.
3. **Specify types where appropriate.** Attribute and parameter types reduce ambiguity and improve design precision.
4. **Use multiplicity to express valid cardinalities.** Optional and repeated values should be modeled explicitly when relevant.
5. **Represent derived information accurately.** Use the `/` notation when an attribute is calculated from other properties.
6. **Apply visibility deliberately.** Avoid exposing internal state without a clear design reason.
7. **Assign operations according to responsibility.** Classes should provide behavior appropriate to their domain concepts and responsibilities.
8. **Distinguish operations from their implementations.** A class diagram specifies available behavior without necessarily describing its algorithm.
9. **Select the appropriate abstraction level.** Conceptual models should not be overloaded with unnecessary implementation details.
10. **Maintain consistency with requirements and other diagrams.** Classes, attributes, and operations should support the functionality established by the system's requirements.

## 12. UML notation reference

| Element | UML notation | Meaning |
|---|---|---|
| Class | Rectangle with compartments | Defines a classifier. |
| Attribute | `name : Type` | Represents a structural property. |
| Operation | `name(parameters) : Type` | Represents an available behavior. |
| Public visibility | `+` | Accessible publicly. |
| Private visibility | `-` | Accessible within the owning classifier. |
| Protected visibility | `#` | Accessible within the owning classifier and permitted specializations. |
| Package visibility | `~` | Accessible within the owning package or namespace. |
| Multiplicity | `[0..1]`, `[1]`, `[0..*]` | Specifies the permitted number of values. |
| Default value | `= value` | Specifies a default value. |
| Derived attribute | `/name` | Indicates a calculated property. |
| Static feature | Underlined name | Belongs to the classifier rather than individual instances. |
| Abstract feature | Italicized name or `{abstract}` | Specifies behavior or a classifier without a concrete implementation at that level. |
| Enumeration | `«enumeration»` | Defines a finite set of named values. |

