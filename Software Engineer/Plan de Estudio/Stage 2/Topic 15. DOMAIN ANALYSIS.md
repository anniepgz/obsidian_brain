## 1. Domain Analysis

Domain analysis is the examination of a particular problem area to identify its fundamental concepts, terminology, information structures, relationships, and operational rules.

A _domain_ represents the area of knowledge or activity for which a software solution is being developed.

For example, in a university enrollment system, the domain includes academic programs, students, courses, enrollment periods, academic prerequisites, and university departments.

The objective is to understand how these concepts exist and interact independently of the technologies eventually used to implement the system.

The primary result of domain analysis is a conceptual representation of the problem domain, commonly expressed through a domain model.

### 1.1. Domain Model

A domain model is an abstract representation of the important concepts within a particular domain and the relationships between them.

It establishes a shared understanding between domain experts, requirements engineers, architects, and developers.

A domain model generally identifies:

- **Entities:** Relevant concepts with distinguishable identities.
- **Attributes:** Properties describing those entities.
- **Relationships:** Associations connecting different entities.
- **Business rules:** Conditions and restrictions governing the domain.

An important distinction is that a domain model describes the problem domain rather than prescribing the software implementation or database architecture.

Sommerville (2016), Chapter 5, §5.3, pp. 149–152, explains how early structural models represent real-world objects through classes and associations. He also relates these representations to semantic data models, which describe entities, attributes, and relationships.

## 2. Entities

An entity is a distinguishable concept within a domain that represents something relevant to the system's operation.

Entities generally possess an identifiable identity that allows individual instances to be distinguished from one another.

For example, a university student is an entity because each student must be identifiable independently of other students, even when several students share the same name.

Typical entities in a university enrollment domain include:

|Entity|Description|
|---|---|
|Student|Individual enrolled or eligible to enroll at the university.|
|Course|Academic subject offered by the institution.|
|Program|Academic degree or educational program.|
|Department|Organizational unit responsible for academic activities.|
|Course Offering|Specific instance of a course scheduled during an academic term.|
|Enrollment|Record associating a student with a particular course offering.|
|Academic Term|Defined period during which academic activities take place.|

### 2.1. Entity Identification

Entity identification begins by examining the domain terminology and determining which concepts must be represented independently.

An effective entity should have a meaningful identity and participate in relevant domain relationships or business processes.

Consider the following distinction:

- `Student` represents an entity.
- `StudentID` identifies an individual instance of that entity.
- `FullName` describes the student and is therefore an attribute.

A student can change their name without becoming a different student. Their identity remains associated with the same student record.

This distinction is especially important when determining which concepts require independent representation.

**Source:** Sommerville (2016), Chapter 5, §5.3.1, pp. 149–151; Vernon's _Implementing Domain-Driven Design_, Chapter 16, on entities and identity.

## 3. Attributes

An attribute is a property that describes an entity or characterizes one of its instances.

Attributes provide information about entities and help distinguish their relevant states and characteristics.

For example, a `Student` entity may contain:

|Attribute|Data type|Description|
|---|---|---|
|StudentID|String|Unique student identifier.|
|FullName|String|Student's complete name.|
|Email|String|Institutional email address.|
|DateOfBirth|Date|Student's date of birth.|
|EnrollmentStatus|Enumeration|Current academic enrollment status.|
|AdmissionDate|Date|Date of admission to the institution.|

Attributes can have different characteristics.

**Simple attributes:** Represent individual values, such as a student's identification number or admission date.

**Composite attributes:** Can be divided into smaller components. For example, an address may contain street, city, postal code, and country.

**Optional attributes:** May be absent for certain instances, depending on the domain requirements.

**Derived attributes:** Are obtained through calculations or other stored information. For example, a student's completed academic credits can be calculated from successfully completed courses.

An attribute must describe the entity appropriately and have a defined meaning within the domain.

During conceptual modeling, it is not necessary to determine every technical detail, such as the exact SQL column type or physical storage format. Those decisions belong to subsequent data modeling and design activities.

**Source:** Sommerville (2016), Chapter 5, §5.3.1, pp. 150–151; OMG, _UML Specification 2.5.1_, §9.5.

## 4. Relationships Between Entities

Relationships represent meaningful associations between entities.

They describe how individual concepts interact or depend on one another within the domain.

For example, a student enrolls in a course offering, a department administers academic programs, and a course belongs to an academic curriculum.

### 4.1. Relationship Cardinality

Cardinality specifies how many instances of one entity can participate in a relationship with instances of another entity.

Three principal relationship types are:

|Relationship|Meaning|Example|
|---|---|---|
|One-to-One (1:1)|One instance is associated with one instance of another entity.|A student has one university identification record.|
|One-to-Many (1:N)|One instance can be associated with several instances of another entity.|A department administers multiple courses.|
|Many-to-Many (M:N)|Multiple instances of each entity can be associated with multiple instances of the other.|Students can enroll in multiple courses, and courses can contain multiple students.|

In UML and ER modeling, additional multiplicities describe optional and mandatory participation.

|Multiplicity|Meaning|
|---|---|
|`1`|Exactly one.|
|`0..1`|Zero or one.|
|`0..*`|Zero or many.|
|`1..*`|One or many.|

For example, a student may have zero or many enrollment records, while each enrollment record must reference exactly one student.

### 4.2. Associative Entities

Many-to-many relationships frequently require additional representation when they possess their own attributes or business meaning.

Consider the relationship between students and course offerings. A student can enroll in several offerings, while each offering can contain several students.

The relationship itself contains information such as enrollment date, enrollment status, and final grade.

In this situation, **Enrollment** becomes an associative entity connecting Student and Course Offering.

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : submits
    COURSE_OFFERING ||--o{ ENROLLMENT : receives

    ENROLLMENT {
        string enrollment_id
        date enrollment_date
        string status
        decimal final_grade
    }
```

The associative entity allows information about the relationship itself to be represented independently.

This is a fundamental concept in domain and data modeling.

**Source:** Sommerville (2016), Chapter 5, §5.3.1, pp. 149–152; OMG, _UML Specification 2.5.1_, §11.5, Associations.

## 5. Business Rules

A business rule is a specific, practicable, and testable directive controlled by an organization that establishes conditions for guiding behavior, making decisions, or governing its operations.

Business rules represent the policies and operational logic of the domain. They exist independently of the software that might eventually enforce them.

For a university enrollment system, examples include:

- A student must satisfy all mandatory prerequisites before enrolling in a course.
- Enrollment cannot exceed the approved capacity of a course offering.
- Only students with an active academic status may enroll.
- A student cannot enroll twice in the same course offering.
- Enrollment requests must be submitted within the authorized registration period.

### 5.1. Types of Business Rules

The IIBA Business Analysis Body of Knowledge (BABOK) distinguishes two relevant forms of business rules:

**Definitional (Structural) Rules**

Establish facts or conditions that define concepts and information within the domain.

Example:

> Every course offering must belong to exactly one academic term.

**Behavioral (Operative) Rules**

Establish obligations or prohibitions governing actions, practices, and procedures.

Example:

> A student may enroll in a course only when all mandatory prerequisites have been satisfied.

The distinction is important because structural rules define how concepts and information are related, whereas behavioral rules govern what actors are permitted or required to do.

### 5.2. Business Rules vs. Software Requirements

These concepts are related but should not be confused.

A business rule expresses an organizational condition. A software requirement describes how the proposed system must behave to satisfy or enforce that condition.

|Business rule|Derived software requirement|
|---|---|
|Students must satisfy course prerequisites before enrollment.|The system shall verify prerequisite completion before accepting an enrollment request.|
|Course enrollment cannot exceed its approved capacity.|The system shall reject enrollment requests when the offering has reached its maximum capacity.|
|Only active students may enroll.|The system shall prevent enrollment when the student's academic status is inactive.|

The business rule establishes the domain condition; the software requirement translates it into expected system behavior.

## 6. Integrated Domain Model: University Enrollment System

The following example combines entities, their attributes, relationships, and relevant domain rules.

### 6.1. Domain Entities and Attributes

```mermaid
classDiagram
    class Department {
        +DepartmentID
        +Name
    }

    class Program {
        +ProgramID
        +Name
        +DegreeLevel
    }

    class Student {
        +StudentID
        +FullName
        +Email
        +AdmissionDate
        +EnrollmentStatus
    }

    class Course {
        +CourseID
        +Title
        +Credits
    }

    class CourseOffering {
        +OfferingID
        +Section
        +Capacity
        +Status
    }

    class AcademicTerm {
        +TermID
        +Name
        +StartDate
        +EndDate
    }

    class Enrollment {
        +EnrollmentID
        +EnrollmentDate
        +Status
        +FinalGrade
    }

    Department "1" --> "0..*" Program : administers
    Department "1" --> "0..*" Course : maintains
    Program "1" --> "0..*" Student : includes
    Course "1" --> "0..*" CourseOffering : has offerings
    AcademicTerm "1" --> "0..*" CourseOffering : schedules
    Student "1" --> "0..*" Enrollment : submits
    CourseOffering "1" --> "0..*" Enrollment : receives
```

This model illustrates the conceptual structure of the enrollment domain. It does not establish a complete database implementation or prescribe a particular programming language.

### 6.2. Business Rules Associated with the Model

|ID|Business rule|Related entities|
|---|---|---|
|BR-01|Every student must belong to an academic program.|Student, Program|
|BR-02|Every course offering must correspond to an existing course.|Course, Course Offering|
|BR-03|Every course offering must belong to an academic term.|Course Offering, Academic Term|
|BR-04|An enrollment can only reference one student and one course offering.|Student, Enrollment, Course Offering|
|BR-05|A student must satisfy mandatory prerequisites before enrollment.|Student, Course|
|BR-06|Enrollment cannot exceed the capacity of the course offering.|Enrollment, Course Offering|
|BR-07|A student cannot have duplicate enrollment records for the same course offering.|Student, Enrollment, Course Offering|

These rules constrain the information relationships and operations represented by the domain model.

### 6.3. Domain Analysis Process

```mermaid
flowchart TD
    A["Understand the Application Domain"]
    B["Identify Domain Concepts"]
    C["Identify Entities and Attributes"]
    D["Establish Relationships and Cardinalities"]
    E["Identify Business Rules"]
    F["Construct Domain Model"]
    G["Review with Domain Experts"]

    A --> B --> C --> D --> E --> F --> G
    G -.->|"Corrections and additional information"| B
```

Domain analysis is iterative. New business information may require adding entities, redefining relationships, modifying attributes, or revising previously identified rules.

## 7. Important Distinction: Domain Model, Database Model, and Software Design

Although these representations are related, they serve different purposes.

|Representation|Main purpose|
|---|---|
|Conceptual domain model|Represent real-world concepts, attributes, relationships, and business rules.|
|Logical data model|Define data structures, identifiers, relationships, and integrity constraints in greater detail.|
|Physical database model|Specify the actual database implementation, including tables, columns, indexes, and database-specific types.|
|Software design model|Represent software components, classes, interfaces, and their responsibilities.|

A domain entity does not automatically correspond to a database table or an implementation class. The relationships between these representations must be established during subsequent design activities.

The conceptual domain model provides the foundation for those decisions without prematurely committing the project to a particular implementation.