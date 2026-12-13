## Purpose and Conceptual Foundation

An **object diagram** represents a structural configuration of a system at a particular moment. It shows specific instances of classes, the values assigned to their attributes, and the relationships that exist between those instances.

Where a class diagram describes the general structure of a system, an object diagram presents a concrete example of that structure. It illustrates how the classes defined in the model may be instantiated and connected in a particular situation.

Object diagrams are particularly useful for examining complex relationships, validating structural models, illustrating business scenarios, documenting system states, and identifying inconsistencies in class diagrams.

### Class diagrams versus object diagrams

The fundamental difference is the level of abstraction at which each diagram operates.

| Aspect | Class Diagram | Object Diagram |
|---|---|---|
| Main element | Class | Object (instance) |
| Representation | General structure | Specific configuration |
| Attributes | Attribute definitions and types | Attribute values |
| Relationships | Associations between classes | Links between instances |
| Multiplicity | Defines permitted cardinalities | Shows a particular set of links |
| Perspective | Abstract and structural | Concrete and instance-level |
| Temporal interpretation | Generally independent of a particular moment | Can represent a snapshot in time |

Consider a class diagram containing `Member`, `Coach`, and `Membership`. It establishes which types of entities exist and how they may be associated.

An object diagram could represent one particular member, the coach assigned to that member's membership, and the membership's current attribute values.

The class diagram describes what is structurally possible; the object diagram illustrates a particular configuration of that structure.

## Objects and Instance Specifications

### Objects as instances of classifiers

An object is an individual instance of a classifier, usually a class. It possesses an identity and has values for the structural features defined by its classifier.

For example, `Member` is a class, whereas `member42` represents a specific instance of that class.

The distinction can be expressed as follows:

- `Member` defines the structure shared by its instances.
- `member42` represents one particular member.
- `memberId = 42` is a value assigned to an attribute of that instance.

An object does not define a new class or introduce new structural features. Its properties are determined by the classifier or classifiers to which it conforms.

### InstanceSpecification

In UML, an `InstanceSpecification` is the model element used to represent an instance in a modeled system. It can describe an actual instance or illustrate a possible instance.

This distinction is important: the `InstanceSpecification` is part of the UML model, while the object it describes belongs to the system being modeled.

An instance specification can provide a complete or partial description. It does not need to represent every attribute or structural feature of the corresponding object.

For example, an instance of `Member` may possess the attributes `memberId`, `fullName`, `email`, `phoneNumber`, and `registrationDate`. An object diagram might display only `memberId` and `fullName` because those are the properties relevant to the scenario.

The omission of an attribute from an instance specification does not mean that the object lacks that attribute. It means that the property is not represented in that particular model description.

### Object identity and naming

Objects are commonly identified using an instance name followed by the name of their classifier:

`instanceName : Classifier`

Examples:

```text
member42 : Member
coach7 : Coach
membership31 : Membership
```

In standard UML notation, the complete instance designation is **underlined**.

An object can also be represented without an explicit instance name:

```text
: Member
```

This notation identifies an anonymous instance of `Member`.

The classifier identifies the type of object, whereas the instance name distinguishes a particular modeled object from other instances of the same classifier.

Multiple classifiers may be specified when an instance conforms to more than one classifier. Their names are separated by commas.

## Object Diagram Notation

### Object representation

An object is normally represented using a rectangle divided into compartments.

The upper compartment contains the instance designation, while the lower compartment contains its slot values.

A simplified representation is:

```text
+----------------------------------+
| member42 : Member                |
+----------------------------------+
| memberId = 42                    |
| fullName = "Elena Ruiz"          |
| status = Active                  |
+----------------------------------+
```

The instance designation is underlined in an actual UML diagram. The representation above uses a plain text layout to distinguish the compartments.

The operation compartment used in class diagrams is generally unnecessary in object diagrams because the diagram focuses on instance state rather than class behavior.

### Slots and attribute values

A **slot** specifies the value or values held by an instance for a particular structural feature.

In an object diagram, slots are normally written as:

`attributeName = value`

For example:

```text
membership31 : Membership
--------------------------------
membershipId = 31
status = Active
startDate = "2026-11-01"
endDate = "2027-01-31"
```

A slot corresponds to an attribute or another structural feature defined by the classifier. Its values must conform to the type and multiplicity constraints of that feature.

Consider the following class definition:

```text
Member
-------------------------------
memberId : Integer
fullName : String
email : String
active : Boolean
```

An object diagram may represent an instance as:

```text
member42 : Member
-------------------------------
memberId = 42
fullName = "Elena Ruiz"
email = "elena@example.com"
active = true
```

The difference is significant: the class diagram defines the attribute types, whereas the object diagram supplies concrete values.

A slot may optionally include the type of its defining feature:

```text
streetNumber : Integer = 381
```

### Attribute values and multiplicity

The values assigned to slots must respect the multiplicity of the corresponding structural features.

For example, consider:

```text
Member
-------------------------------
memberId : Integer
phoneNumbers : String [0..*]
```

An instance may have no phone numbers, one phone number, or several phone numbers.

An object diagram can illustrate a particular instance with multiple values:

```text
member42 : Member
-------------------------------
memberId = 42
phoneNumbers = {
    "+1-555-0101",
    "+1-555-0102"
}
```

The precise visual representation of multiple values can vary according to the modeling tool. The essential requirement is that the represented values conform to the feature's multiplicity and type.

A missing slot must not automatically be interpreted as a null value. It may simply mean that the value is outside the scope of the current representation.

### Values and references to other objects

A slot may contain a value that refers to another instance.

For example, suppose a `Membership` has a property referencing its assigned coach. A textual representation could show:

```text
membership31 : Membership
-------------------------------
membershipId = 31
assignedCoach = coach7
```

Here, `coach7` identifies an instance rather than a primitive value such as a number or string.

UML also permits an `InstanceValue` to be represented graphically. This is distinct from an actual link representing an association instance, although the visual forms can sometimes be similar.

The underlying model determines whether a graphical connection represents a property value or an instance of an association.

## Links and Relationships Between Objects

### Links

A **link** is an instance of an association. It represents a particular relationship between specific objects.

In a class diagram, an association connects classifiers. In an object diagram, the corresponding link connects instances of those classifiers.

For example, consider an association between `Member` and `Membership`.

The class diagram may define that a member can have multiple memberships, while each membership belongs to one member.

An object diagram can illustrate this relationship with a specific member and a specific membership:

```text
member42 : Member
        |
        |
membership31 : Membership
```

The connecting solid line represents a link between the two instances.

A link does not represent a method invocation, a message, or a sequence of execution. It represents a structural relationship that exists in the modeled configuration.

### Association roles

Association-end roles can be displayed in object diagrams to clarify the meaning of a link.

For example, a relationship between a member and a membership may use the roles `member` and `memberships`.

Role names help distinguish the perspective of each participant in the relationship.

They are particularly useful when:
- Both ends of an association connect instances of the same class.
- A class participates in multiple associations with another class.
- The meaning of a relationship is not sufficiently clear from the instance names alone.

### Navigability

Navigation arrows may be included in links to indicate the navigability defined by the underlying association.

When used, these arrows must agree with the navigation properties of the corresponding association ends.

Navigability does not determine whether a relationship exists. It indicates the direction in which the relationship may be traversed according to the model.

### Multiplicity and object links

Multiplicity is defined by associations in the class diagram. An object diagram illustrates particular instances of those associations.

Consider the following structural rules:

| Association | Multiplicity |
|---|---|
| Member — Membership | One member may have zero or more memberships; each membership belongs to exactly one member. |
| Coach — Membership | One coach may be assigned to zero or more memberships; each membership has one assigned coach. |
| Membership — Payment | One membership may have zero or more payments; each payment belongs to exactly one membership. |

An object diagram can illustrate a configuration containing one member, one coach, one membership, and two payments.

The diagram provides a concrete example of how the specified multiplicities can be satisfied.

An important distinction must be maintained: **the multiplicity describes the permitted structural relationships, not necessarily the number of objects displayed in every diagram.** An object diagram may represent only a selected portion of the system.

If the intention is to describe a complete system snapshot, however, the represented objects and links should be consistent with the complete state being modeled.

## Modeling a Snapshot of a System

An object diagram can represent the state of a system at a particular point in time.

For example, a gym management system could be represented immediately after a member completes a payment. The diagram could show:

- The member's identity and current information.
- The membership associated with that member.
- The coach assigned to the membership.
- The payment records associated with the membership.

This representation captures a particular configuration rather than describing every possible configuration of the system.

The distinction becomes especially relevant when attributes or relationships change over time.

Suppose a member changes their assigned coach. Two object diagrams can represent the membership before and after that modification.

**Initial configuration:**

```text
membership31 : Membership
-------------------------------
membershipId = 31
assignedCoach = coach7
```

**Updated configuration:**

```text
membership31 : Membership
-------------------------------
membershipId = 31
assignedCoach = coach12
```

The two diagrams represent different snapshots of the same modeled instance.

However, object diagrams do not describe the sequence of operations that produced the change. A sequence diagram or another behavioral model is more appropriate for representing the interactions and events responsible for state transitions.

## Integrated Example: Gym Management System

Consider a gym management system with the following classifiers:

- `Member`: represents a registered gym member.
- `Coach`: represents a trainer responsible for supervising memberships.
- `Membership`: represents a member's contracted membership.
- `Payment`: represents a payment associated with a membership.

For this example, assume the following associations:

```text
Member "1" -- "0..*" Membership
Coach "1" -- "0..*" Membership
Membership "1" -- "0..*" Payment
```

These definitions establish the structural constraints that the object diagram must respect.

### Concrete object configuration

Assume the system contains the following instances:

| Object | Classifier | Relevant values |
|---|---|---|
| `member42` | Member | memberId = 42; fullName = "Elena Ruiz" |
| `coach7` | Coach | coachId = 7; fullName = "Daniel Pérez" |
| `membership31` | Membership | membershipId = 31; status = Active |
| `payment81` | Payment | amount = 25.00; status = Paid |
| `payment82` | Payment | amount = 25.00; status = Paid |

The diagram should represent the member and coach connected to the same membership, with two payment instances connected to that membership.

```mermaid
flowchart LR
    M["member42 : Member<br/>memberId = 42<br/>fullName = Elena Ruiz"]
    C["coach7 : Coach<br/>coachId = 7<br/>fullName = Daniel Pérez"]
    MS["membership31 : Membership<br/>membershipId = 31<br/>status = Active"]
    P1["payment81 : Payment<br/>amount = 25.00<br/>status = Paid"]
    P2["payment82 : Payment<br/>amount = 25.00<br/>status = Paid"]

    M ---|"member / memberships"| MS
    C ---|"coach / assigned memberships"| MS
    MS ---|"payments"| P1
    MS ---|"payments"| P2
```

This diagram illustrates a concrete configuration of the modeled system.

The member has one membership represented in the snapshot. The coach is assigned to that membership, and two payment records are associated with it.

The diagram does not establish that the member can never have other memberships or that the coach supervises only one membership. Those conclusions would contradict the broader multiplicities defined by the class model.

**Notation limitation:** Mermaid does not provide a dedicated UML object-diagram notation equivalent to the formal UML instance notation. The flowchart above is a conceptual representation of the object structure. In a UML modeling tool, the instance names would be underlined, and the links and object compartments would use the corresponding UML notation.

### Interpreting the object diagram

The example demonstrates several important modeling principles.

First, the objects are instances of previously defined classifiers. They do not introduce new classes or redefine the structure of the system.

Second, each object contains values relevant to the represented scenario. The values must be compatible with the attributes defined by its classifier.

Third, the relationships are represented between specific instances rather than between abstract classes. The link between `member42` and `membership31`, for example, represents one actual or possible association instance.

Finally, the configuration must satisfy the constraints of the class diagram. An object diagram should not introduce links or values that contradict the structural model unless the purpose is explicitly to illustrate an invalid configuration.

## Relationship Between Object Diagrams and Other UML Diagrams

Object diagrams complement other UML diagrams because they provide a concrete representation of structures that are otherwise described abstractly.

| UML Diagram | Primary Concern | Relationship with Object Diagrams |
|---|---|---|
| Class Diagram | Static structure and relationships between classes | Defines the classifiers, features, and associations instantiated by an object diagram. |
| Sequence Diagram | Interactions between participants over time | Can describe the behavior that changes an object configuration. |
| Communication Diagram | Interactions organized around structural links | Uses links between participants to contextualize message exchange. |
| State Machine Diagram | States and transitions of a classifier | Defines possible state changes that may be reflected in different object snapshots. |
| Activity Diagram | Workflow and control flow | Describes processes that may create or modify instances. |

The class diagram is particularly important because it provides the structural foundation for the object diagram. Without the corresponding classifier definitions, it would be difficult to determine whether the represented instances and links are structurally valid.

## Practical Uses of Object Diagrams

Object diagrams are useful in several software engineering activities.

**Validation of class models:** A concrete example can expose incorrect multiplicities, missing associations, or relationships that are difficult to interpret from an abstract class diagram.

**Requirements analysis:** They can represent particular business situations and help stakeholders understand how entities relate in a real scenario.

**Database and domain modeling:** They can illustrate how records or domain entities are connected, although an object diagram should not be confused with a database schema.

**Testing and debugging:** A diagram can document the configuration associated with a test case, an observed defect, or an unexpected system state.

**Reverse engineering:** Existing system data can be represented as object configurations to help identify possible classes, attributes, and relationships.

**Documentation:** They provide concrete examples that complement abstract structural descriptions and make complex associations easier to understand.

## Common Modeling Errors

| Error | Technical Explanation |
|---|---|
| Representing classes instead of instances | An object diagram must describe particular instances, not simply reproduce the class diagram. |
| Omitting the classifier | The object designation should identify the class or other classifier represented. |
| Treating attribute definitions as values | An object diagram shows values such as `memberId = 42`, rather than only the type declaration `memberId : Integer`. |
| Confusing links with method calls | Links represent structural relationships, not execution or message passing. |
| Ignoring multiplicity constraints | The represented configuration must conform to the associations and their multiplicities. |
| Treating omitted slots as nonexistent attributes | A partial instance specification does not imply that the object lacks the omitted properties. |
| Treating a snapshot as a complete lifecycle | A single object diagram does not describe every state or transition experienced by an object. |
| Confusing associations with object references | A slot containing an instance value and a link representing an association are related concepts, but they are not automatically interchangeable notations. |

## Guidelines for Constructing Object Diagrams

A reliable object diagram should be constructed from an existing structural model rather than independently inventing object relationships.

1. Identify the classes and associations relevant to the scenario.
2. Define the specific instances required to represent the selected configuration.
3. Assign each instance its correct classifier and, when useful, a unique instance name.
4. Specify only the attribute values relevant to the modeled situation, ensuring that they conform to the corresponding types and multiplicities.
5. Connect instances through links that represent valid association instances.
6. Check the resulting configuration against the constraints and multiplicities of the class diagram.
7. Establish whether the diagram represents a complete snapshot or only a partial example.

The objective is not to reproduce every object in the system. It is to provide a precise representation of the particular instance configuration being analyzed.

## Notation Reference

| Element | UML Representation | Meaning |
|---|---|---|
| Named object | `instanceName : Classifier` (underlined) | A named instance of a classifier. |
| Anonymous object | `:Classifier` (underlined) | An instance without an explicit name. |
| Slot | `attribute = value` | A value assigned to a structural feature. |
| Typed slot | `attribute : Type = value` | A slot displaying its feature type. |
| Link | Solid line between instances | An instance of an association. |
| Role name | Name placed near an association end | Identifies the role played by an instance. |
| Navigation arrow | Arrowhead on a link | Indicates navigability consistent with the underlying association. |

**Notation and semantic basis:** The formal definitions of instances, `InstanceSpecification`, slots, links, and their notation are specified in OMG's *Unified Modeling Language*, Version 2.5.1, §9.8.1–9.8.5, pages 126–128. The most important distinction is that an instance specification may be partial and may represent either an actual instance or an illustrative possible configuration.