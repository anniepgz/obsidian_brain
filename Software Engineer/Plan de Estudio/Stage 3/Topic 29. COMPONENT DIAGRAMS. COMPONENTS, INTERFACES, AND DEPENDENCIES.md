## 29.1. Fundamental Purpose and Conceptual Foundation

A **component diagram** is a UML structural diagram that represents the modular organization of a software system, emphasizing its components, interfaces, and dependencies.

Its primary purpose is to describe the system's architecture at the component level. It identifies the major software units, the services they provide, the services they require, and the relationships through which they collaborate.

Unlike class diagrams, which describe the internal structure of objects through attributes, operations, and relationships, component diagrams focus on larger architectural units and their external contracts.

For example, a gym management system may be organized into the following components:

- `Member Management`: Handles member registration and personal information.
- `Membership Management`: Manages membership plans, renewals, and status.
- `Payment Processing`: Coordinates payment operations.
- `Payment Gateway Adapter`: Integrates the application with an external payment provider.
- `Notification Service`: Sends notifications to members.
- `Reporting`: Generates operational and financial reports.

Each component encapsulates a particular responsibility and communicates with other components through defined interfaces or dependencies.

### 29.1.1. Component-based software architecture

Component-based architecture organizes a system into modular units that encapsulate implementation details and expose well-defined contracts.

A component should provide a clearly identified set of services while minimizing direct dependence on the internal implementation of other components.

This organization promotes:

**Encapsulation:** Internal implementation details remain hidden behind the component's external interfaces.

**Modularity:** The system is divided into units with identifiable responsibilities.

**Replaceability:** A component can be replaced by another implementation when the replacement satisfies the required contracts and behavioral expectations.

**Reusability:** A component may be used in different parts of the system or in other applications when its interfaces and assumptions are compatible.

**Maintainability:** Changes to an implementation can be isolated when the external contracts remain stable.

These properties depend on how components are designed. Merely dividing an application into separate packages or executable files does not automatically produce a well-structured component architecture.

### 29.1.2. Component diagrams and levels of abstraction

A component diagram operates at a higher level of abstraction than a class diagram.

A component may contain several classes, interfaces, artifacts, or other implementation elements. Its external representation does not need to expose all of them.

Consider the relationship between a payment component and its implementation:

```mermaid
flowchart TB
    C["«component»<br/>Payment Processing"]

    subgraph INTERNAL["Internal implementation"]
        PC["PaymentController"]
        PV["PaymentValidator"]
        PR["PaymentRepository"]
        TM["PaymentTransactionManager"]
    end

    C -.-> PC
    C -.-> PV
    C -.-> PR
    C -.-> TM
```

The component groups related implementation elements under one architectural responsibility.

The internal classes may communicate with one another, but other components should interact with the payment functionality through its defined external contracts rather than directly accessing every internal class.

### 29.1.3. Main elements of a component diagram

| Element | Purpose |
|---|---|
| Component | Represents an encapsulated architectural unit. |
| Interface | Specifies a contract of services or features. |
| Provided interface | Defines functionality offered by a component. |
| Required interface | Defines functionality needed by a component. |
| Port | Defines an interaction point on a component boundary. |
| Dependency | Represents a usage or specification relationship between elements. |
| Assembly connector | Connects a required interface to a compatible provided interface. |
| Delegation connector | Routes an interaction between an external port and an internal part or port. |
| Component realization | Relates a component to classifiers that implement its behavior. |

These elements describe both the external contracts and the internal organization of a component-based system.

## 29.2. Components

### 29.2.1. Definition and purpose

A **Component** is a modular part of a system that encapsulates its implementation and exposes well-defined interfaces through which its environment can interact with it.

In UML, a component is a specialized kind of Classifier, specifically a specialization of `Class`. It can therefore participate in structural modeling while providing an architectural abstraction over its implementation.

A component may represent:

- A business module.
- An application service.
- An infrastructure subsystem.
- An integration adapter.
- A user-interface subsystem.
- A reusable software unit.

For example, `Payment Processing` may represent the software responsible for validating payment requests, coordinating authorization, and recording transactions.

The component does not necessarily correspond to a single source file, class, or executable. Its implementation may involve multiple model elements.

### 29.2.2. Component notation

A component is represented by a rectangle containing the stereotype:

`«component»`

UML also permits an alternative notation using a component icon.

The component's name identifies its architectural responsibility.

```mermaid
flowchart TB
    P["«component»<br/>Payment Processing"]
    M["«component»<br/>Membership Management"]
    N["«component»<br/>Notification Service"]
```

The rectangles provide a convenient Mermaid representation of the component elements. In a formal UML diagram, the component icon or standard component notation should be used.

### 29.2.3. Component responsibilities

A component should encapsulate functionality that belongs to a cohesive architectural responsibility.

For example, the `Membership Management` component may be responsible for:

- Creating memberships.
- Activating memberships.
- Suspending memberships.
- Processing renewals.
- Calculating membership validity.

It should not automatically absorb unrelated responsibilities such as generating financial reports or implementing external notification protocols.

Those responsibilities may belong to separate components that collaborate through interfaces.

The objective is to avoid components that are either excessively broad or unnecessarily fragmented.

### 29.2.4. Components versus classes

Components and classes are related UML classifiers, but they represent different architectural concerns.

| Aspect | Class | Component |
|---|---|---|
| Main concern | Structure and behavior of objects | Encapsulation of a modular software unit |
| Abstraction level | Object-oriented design | Software architecture |
| Structural elements | Attributes, operations, relationships | Interfaces, ports, internal parts, and realizations |
| Implementation | Defines the structure of instances | May be implemented through several classifiers |
| Example | `PaymentController` | `Payment Processing` |

A class may be part of a component's internal implementation without representing the component itself.

A component diagram therefore complements a class diagram rather than replacing it.

### 29.2.5. Black-box and white-box views

A component can be represented from two complementary perspectives.

**Black-box view:** Describes the component through its external interfaces and dependencies, without exposing its internal implementation.

**White-box view:** Describes the internal structure of the component, including the parts and connectors that realize its behavior.

The black-box perspective is useful for architectural analysis because it emphasizes what the component offers and requires.

The white-box perspective is useful when explaining how the component is internally organized.

```mermaid
flowchart TB
    subgraph BLACK["Black-box view"]
        B["«component»<br/>Payment Processing<br/><br/>Provides: IPaymentService<br/>Requires: IPaymentGateway"]
    end

    subgraph WHITE["White-box view"]
        subgraph COMPONENT["Payment Processing"]
            PC["PaymentController"]
            PV["PaymentValidator"]
            PR["PaymentRepository"]
            PC --> PV
            PC --> PR
        end
    end
```

The two views describe the same architectural unit at different levels of detail.

## 29.3. Interfaces

### 29.3.1. Definition and purpose

An **Interface** is a UML Classifier that specifies a contract defining the features that another element can provide or require.

In component modeling, interfaces establish the contracts through which components communicate.

An interface describes what functionality is available without specifying the complete implementation of that functionality.

For example, a payment-processing component may expose the interface `IPaymentService`:

```text
IPaymentService
    authorizePayment()
    registerPayment()
    refundPayment()
```

The interface establishes the operations that a compatible implementation must provide.

It does not prescribe the internal algorithms used to execute them.

UML interfaces may specify operations and receptions, among other permitted features. Their purpose is to define externally visible functionality rather than implementation details.

### 29.3.2. Interface notation

An interface can be represented using a rectangle containing the stereotype:

`«interface»`

Its name identifies the contract, while its compartment may contain the operations it specifies.

```mermaid
classDiagram
    class IPaymentService {
        <<interface>>
        +authorizePayment()
        +registerPayment()
        +refundPayment()
    }
```

This is a Mermaid class-diagram representation of an interface. UML component diagrams can alternatively represent interfaces using the lollipop and socket notation.

### 29.3.3. Provided interfaces

A **Provided Interface** represents functionality that a component makes available to its environment.

The component offers the services defined by this interface and must provide a conforming implementation.

For example, `Payment Processing` may provide `IPaymentService`, allowing other components to request payment operations.

The conventional UML notation is a small circle attached to the component or one of its ports. It is commonly called a *lollipop*.

A provided interface establishes what the component offers to other elements.

### 29.3.4. Required interfaces

A **Required Interface** represents functionality that a component expects from its environment.

It identifies services the component needs but does not necessarily implement itself.

For example, `Payment Processing` may require `IPaymentGateway` to communicate with an external payment provider.

The conventional notation is a semicircular socket attached to the component or one of its ports.

The socket indicates that the component requires a compatible provider.

### 29.3.5. Provided versus required interfaces

| Aspect | Provided Interface | Required Interface |
|---|---|---|
| Meaning | Service offered by a component | Service needed by a component |
| Responsibility | The component supplies the implementation. | Another component must supply a compatible implementation. |
| Conventional notation | Lollipop (circle) | Socket (semicircle) |
| Architectural perspective | Service provision | Service consumption |
| Example | `IPaymentService` | `IPaymentGateway` |

A component can provide several interfaces and require several others.

For example, the payment-processing component may provide `IPaymentService` while requiring `IPaymentGateway`, `IPaymentRepository`, and `INotificationService`.

### 29.3.6. Interface realization

An **InterfaceRealization** is a UML relationship specifying that a classifier implements an interface contract.

For example, `PaymentController` may implement the operations defined by `IPaymentService`.

The relationship is represented by a dashed line with a hollow triangular arrowhead pointing toward the interface.

```mermaid
classDiagram
    class IPaymentService {
        <<interface>>
        +authorizePayment()
        +registerPayment()
    }

    class PaymentController {
        +authorizePayment()
        +registerPayment()
    }

    IPaymentService <|.. PaymentController
```

The relationship represents conformance to the interface, not ordinary inheritance.

A component can expose a provided interface through its internal realizing classifiers. The component's external contract can therefore remain unchanged even when its internal implementation is modified.

### 29.3.7. Interface compatibility

Two components can be connected through an interface relationship when their contracts are compatible.

Compatibility involves more than matching operation names.

Relevant considerations include:

- Operation signatures and parameter types.
- Return types.
- Required and provided feature specifications.
- Behavioral expectations.
- Preconditions and postconditions.
- Data formats and communication protocols.

For example, an alternative payment provider may expose an operation named `authorizePayment()`, but that alone does not guarantee compatibility with the interface required by the application.

The provider must satisfy the contract expected by the client component.

## 29.4. Ports

### 29.4.1. Definition and purpose

A **Port** is an interaction point on the boundary of a component through which it communicates with its environment or internal structure.

Ports organize how a component exposes or requires services.

For example, a `Membership Management` component may provide separate interfaces for membership operations and reporting requests.

Instead of treating the component as one undifferentiated interaction point, ports make its external communication boundaries explicit.

### 29.4.2. Port notation

A port is represented by a small square positioned on the boundary of the component.

It can be associated with one or more provided or required interfaces.

```mermaid
flowchart LR
    EXT["External Application"]
    PORT["Port: Membership API"]
    COMP["«component»<br/>Membership Management"]

    EXT --> PORT
    PORT --> COMP
```

The flowchart illustrates the port's conceptual role. The square-port notation belongs to formal UML component modeling.

### 29.4.3. Ports and interfaces

A port and an interface are not interchangeable.

An interface defines a contract. A port defines the interaction point through which a component makes that contract available or requires it.

A port may specify multiple provided and required interfaces, allowing it to represent a more complex interaction boundary.

| Element | Purpose |
|---|---|
| Interface | Defines the available or required services. |
| Port | Defines where those services are exposed or required. |
| Component | Encapsulates the implementation and its interaction boundaries. |

Ports are particularly useful in composite components, where communication must be routed between an external boundary and internal parts.

## 29.5. Dependencies

### 29.5.1. Definition and purpose

A **Dependency** is a UML relationship in which one element, called the client, depends on another element, called the supplier.

A change to the supplier may affect the client because the client uses or relies on functionality, information, or a specification provided by the supplier.

In component diagrams, dependencies are useful for representing architectural reliance between software modules.

For example, `Reporting` may depend on `Payment Processing` because it requires payment information to generate financial reports.

### 29.5.2. Dependency notation

A dependency is represented by a dashed line with an open arrowhead pointing toward the supplier.

Its direction is:

`Client → Supplier`

For example:

```mermaid
flowchart LR
    R["«component»<br/>Reporting"]
    P["«component»<br/>Payment Processing"]

    R -. "depends on" .-> P
```

The reporting component is the client because it depends on the payment-processing component.

The arrow points toward the supplier, not the client.

### 29.5.3. Usage dependencies

A **Usage** is a specialized dependency indicating that a client requires another element for its implementation or operation.

It is represented using the stereotype:

`«use»`

For example, the reporting component may use a payment service to retrieve transaction information.

```mermaid
flowchart LR
    R["Reporting"]
    P["Payment Processing"]

    R -. "«use»" .-> P
```

The relationship communicates that reporting depends on functionality supplied by payment processing.

A usage dependency does not necessarily specify the complete interface contract or communication mechanism.

When the precise service contract is relevant, the component's required and provided interfaces should also be modeled.

### 29.5.4. Dependencies versus associations

| Aspect | Dependency | Association |
|---|---|---|
| Meaning | One element uses or relies on another. | Defines a structural relationship between instances of classifiers. |
| Notation | Dashed arrow | Solid line |
| Main concern | Usage or specification dependence | Structural relationship |
| Example | Reporting depends on Payment Processing. | Member is associated with Membership. |

A dependency does not necessarily imply that the client maintains a permanent reference to the supplier.

It represents reliance, not automatically an object-level connection.

### 29.5.5. Dependencies versus interface realization

These relationships express different architectural concepts.

| Relationship | Meaning |
|---|---|
| Dependency | A component uses or relies on another element. |
| Interface realization | A classifier implements an interface contract. |
| Interface usage | A component requires functionality described by an interface. |

For example, `PaymentController` may realize `IPaymentService`, while `Reporting` depends on the payment-processing component.

The first relationship concerns implementation of a contract. The second concerns architectural reliance.

### 29.5.6. Dependency management

The structure of component dependencies influences the maintainability of the architecture.

A component with numerous unnecessary dependencies can become difficult to modify because changes to other components may affect its implementation.

Circular dependencies are particularly problematic.

For example:

```mermaid
flowchart LR
    A["Member Management"]
    B["Membership Management"]
    C["Payment Processing"]

    A --> B
    B --> C
    C --> A
```

In this example, each component depends on another component that eventually depends on the first one.

Such a dependency cycle can complicate development, testing, replacement, and independent deployment.

Architectural design should minimize unnecessary dependency cycles and establish clear responsibility boundaries.

## 29.6. Assembly Connectors

### 29.6.1. Definition and purpose

An **Assembly Connector** connects a required interface to a compatible provided interface.

It represents how a component obtains a service from another component.

For example, `Payment Processing` requires `IPaymentGateway`, while `Payment Gateway Adapter` provides that interface.

The assembly connector connects the required service to its provider.

### 29.6.2. Assembly connector notation

UML commonly represents an assembly connector using the ball-and-socket notation:

- The ball represents a provided interface.
- The socket represents a required interface.
- Their connection represents the assembly relationship.

The following Mermaid diagram illustrates the architectural relationship conceptually:

```mermaid
flowchart LR
    PP["«component»<br/>Payment Processing<br/><br/>Requires:<br/>IPaymentGateway"]

    PG["«component»<br/>Payment Gateway Adapter<br/><br/>Provides:<br/>IPaymentGateway"]

    PP -->|"IPaymentGateway"| PG
```

The connection means that the payment-processing component obtains the required functionality from the payment gateway adapter.

The arrow in this Mermaid illustration represents the direction of service dependency. It is not a literal reproduction of UML's ball-and-socket notation.

### 29.6.3. Assembly connectors versus dependencies

| Aspect | Assembly Connector | Dependency |
|---|---|---|
| Main purpose | Connects compatible required and provided interfaces. | Expresses a general relationship of dependence. |
| Interface contract | Explicitly involved | Not necessarily specified |
| Typical representation | Ball-and-socket connection | Dashed arrow |
| Architectural meaning | Service wiring | Usage or specification reliance |
| Example | Payment Processing connected to Payment Gateway Adapter | Reporting depends on Payment Processing |

An assembly connector communicates more precisely how a required service is fulfilled.

A general dependency is sufficient when the objective is simply to identify architectural reliance.

## 29.7. Delegation Connectors

### 29.7.1. Definition and purpose

A **Delegation Connector** connects a port on the boundary of a composite component to a port or part within its internal structure.

It specifies how an interaction received or exposed by the composite component is delegated to an internal element.

For example, a `Gym Management System` component may expose an external payment interface while delegating the processing of those requests to its internal `Payment Processing` component.

### 29.7.2. Delegation connector representation

Consider the following architecture:

```mermaid
flowchart TB
    subgraph GYM["«component» Gym Management System"]
        EXT["External Payment Port"]

        subgraph INTERNAL["Internal Structure"]
            PP["«component»<br/>Payment Processing"]
            PG["«component»<br/>Payment Gateway Adapter"]
        end

        EXT -->|"Delegates request"| PP
        PP -->|"Requires gateway service"| PG
    end
```

The external component boundary receives the interaction, which is routed to the internal payment-processing component.

The diagram illustrates the purpose of delegation. In formal UML notation, the connector links the external port to an appropriate internal part or port.

### 29.7.3. Assembly versus delegation connectors

| Aspect | Assembly Connector | Delegation Connector |
|---|---|---|
| Connection | Required interface to provided interface | External port to internal part or port |
| Main purpose | Connects service consumer and provider | Routes communication into or out of a composite component |
| Architectural perspective | Component-to-component interaction | External-to-internal interaction |
| Example | Payment Processing uses Payment Gateway Adapter | Gym Management System delegates payment requests to Payment Processing |

The distinction is important when modeling a component that contains several internal components and exposes a unified external interface.

## 29.8. Component Realization and Internal Structure

### 29.8.1. Component realization

A component may be realized by other classifiers that implement its behavior.

For example, the `Payment Processing` component may be implemented through the following classes:

- `PaymentController`
- `PaymentValidator`
- `PaymentRepository`
- `PaymentTransactionManager`

These classes collectively implement the functionality exposed by the component.

The component provides the architectural abstraction, while its realizing classifiers describe the internal implementation.

### 29.8.2. Internal component structure

A component may contain internal parts, which represent instances or roles of other classifiers within its structure.

These parts can be connected through connectors to establish their internal communication relationships.

For example, the payment-processing component may contain a controller, validator, and repository.

```mermaid
flowchart TB
    subgraph PAYMENT["«component» Payment Processing"]
        PC["Payment Controller"]
        PV["Payment Validator"]
        PR["Payment Repository"]

        PC -->|"validate request"| PV
        PC -->|"persist transaction"| PR
    end
```

The internal structure shows how the component's responsibility is distributed across its implementation elements.

The external environment does not necessarily need to know that these internal elements exist.

### 29.8.3. Component boundaries and encapsulation

The component boundary separates its internal structure from its external environment.

External elements should interact with the component through its declared interfaces and ports rather than directly accessing its internal implementation.

This creates an architectural contract that can remain stable while the internal organization evolves.

For example, the payment validator could be replaced with another implementation without requiring changes in external components, provided that the component continues to satisfy its declared interfaces.

## 29.9. Integrated Example: Gym Management System

Consider a gym management system organized into several architectural components.

Each component has a defined responsibility and communicates with other components through interfaces.

### 29.9.1. Component responsibilities

| Component | Responsibility |
|---|---|
| Administration Interface | Provides the user interface for administrative operations. |
| Member Management | Handles member registration and personal information. |
| Membership Management | Manages membership plans, renewals, and status. |
| Payment Processing | Coordinates payment operations. |
| Payment Gateway Adapter | Communicates with an external payment provider. |
| Payment Repository | Provides payment persistence. |
| Notification Service | Sends notifications to members. |
| Reporting | Produces operational and financial reports. |

### 29.9.2. Interface contracts

| Component | Provided Interfaces | Required Interfaces |
|---|---|---|
| Administration Interface | `IAdministrationUI` | `IMemberService`, `IMembershipService`, `IPaymentService` |
| Member Management | `IMemberService` | `IMemberRepository` |
| Membership Management | `IMembershipService` | `IMemberService`, `IPaymentService` |
| Payment Processing | `IPaymentService` | `IPaymentGateway`, `IPaymentRepository`, `INotificationService` |
| Payment Gateway Adapter | `IPaymentGateway` | External provider interface |
| Payment Repository | `IPaymentRepository` | Database access interface |
| Notification Service | `INotificationService` | External messaging interface |
| Reporting | `IReportingService` | `IMemberService`, `IPaymentRepository` |

The interface contracts establish which functionality is offered by each component and which external capabilities it requires.

### 29.9.3. Overall component architecture

```mermaid
flowchart TB
    UI["Administration Interface"]
    MM["Member Management"]
    MB["Membership Management"]
    PP["Payment Processing"]
    PG["Payment Gateway Adapter"]
    PR["Payment Repository"]
    NS["Notification Service"]
    RP["Reporting"]

    UI -->|"IMemberService"| MM
    UI -->|"IMembershipService"| MB
    UI -->|"IPaymentService"| PP

    MB -->|"IMemberService"| MM
    MB -->|"IPaymentService"| PP

    PP -->|"IPaymentGateway"| PG
    PP -->|"IPaymentRepository"| PR
    PP -->|"INotificationService"| NS

    RP -->|"IMemberService"| MM
    RP -->|"IPaymentRepository"| PR
```

The diagram provides an overview of the communication dependencies between the major components.

The interface names identify the contracts through which those dependencies are established.

### 29.9.4. Analysis of the architecture

The `Administration Interface` depends on the member, membership, and payment services to provide its functionality.

The business components are separated from the user interface, allowing alternative clients to use the same services without duplicating their implementation.

The `Membership Management` component requires member information and payment functionality because membership operations depend on those capabilities.

The `Payment Processing` component exposes `IPaymentService`, allowing other components to initiate payment operations without accessing its internal implementation.

It also requires the payment gateway, payment repository, and notification services.

The `Payment Gateway Adapter` isolates the application from the details of an external payment provider. An alternative provider can potentially be introduced by replacing the adapter, provided that the replacement satisfies the required interface and behavioral contract.

The `Reporting` component obtains the information necessary for its reports through defined service and repository contracts.

The architecture therefore separates responsibilities and makes dependencies explicit.

### 29.9.5. Black-box representation of Payment Processing

The payment-processing component can be modeled independently through its external contracts.

```mermaid
flowchart TB
    subgraph PP["«component» Payment Processing"]
        direction TB
        PROVIDES["Provided:<br/>IPaymentService"]
        REQUIRES["Required:<br/>IPaymentGateway<br/>IPaymentRepository<br/>INotificationService"]
    end

    CLIENT["Administration Interface"]
    GATEWAY["Payment Gateway Adapter"]
    REPOSITORY["Payment Repository"]
    NOTIFICATION["Notification Service"]

    CLIENT -->|"IPaymentService"| PP
    PP -->|"IPaymentGateway"| GATEWAY
    PP -->|"IPaymentRepository"| REPOSITORY
    PP -->|"INotificationService"| NOTIFICATION
```

This representation emphasizes the component's external contract without exposing its internal classes.

It is useful when explaining how a component participates in the system architecture independently of its implementation.

## 29.10. Relationship with Other UML Diagrams

Component diagrams complement other UML diagrams by describing the logical organization of the software architecture.

| Diagram | Main Concern | Relationship with Component Diagrams |
|---|---|---|
| Class Diagram | Attributes, operations, and relationships between classes | Describes the internal classifiers that may implement components. |
| Package Diagram | Organization of model elements into packages | Groups related components and other model elements. |
| Deployment Diagram | Physical allocation of artifacts to execution resources | Shows where the artifacts implementing components are deployed. |
| Composite Structure Diagram | Internal parts, ports, and connectors | Describes the internal structure and interaction boundaries of components. |
| Sequence Diagram | Communication between participants over time | Describes runtime interactions involving component functionality. |
| Communication Diagram | Collaboration between objects | Shows object-level communication within the component architecture. |
| Activity Diagram | Workflow and control flow | Describes processes executed by the system's components. |

The relationship with deployment diagrams is particularly important.

A component diagram describes how the software is logically organized, while a deployment diagram describes where its resulting artifacts are allocated.

Similarly, class diagrams provide the internal object-oriented structure that may realize the responsibilities of a component.

These diagrams represent complementary views of the same system and should remain architecturally consistent.

## 29.11. Common Modeling Errors

| Error | Technical Explanation |
|---|---|
| Confusing components with classes | A component is a modular architectural unit; a class defines the structure and behavior of objects. |
| Treating interfaces as implementations | An interface specifies a contract without defining the complete implementation. |
| Reversing provided and required interfaces | A provided interface offers functionality; a required interface represents functionality needed by the component. |
| Confusing ports with interfaces | An interface defines a contract, whereas a port defines an interaction point on a component boundary. |
| Reversing dependency arrows | A dependency arrow points from the client toward the supplier. |
| Using a general dependency for every interface connection | A dependency expresses general reliance; an assembly connector explicitly connects compatible provided and required interfaces. |
| Confusing assembly and delegation connectors | Assembly connects service consumers and providers; delegation routes interactions between external and internal component boundaries. |
| Exposing internal implementation unnecessarily | The component boundary should preserve encapsulation unless a white-box view is specifically required. |
| Creating excessive component dependencies | Unnecessary dependencies increase coupling and reduce replaceability. |
| Treating a component as a single executable file | A component may be realized through multiple classes, artifacts, and internal elements. |
| Confusing component and deployment diagrams | Component diagrams describe logical software organization; deployment diagrams describe physical or execution allocation. |
| Defining interfaces without clear responsibilities | Interfaces should represent cohesive service contracts rather than arbitrary collections of operations. |

## 29.12. Guidelines for Constructing Component Diagrams

A component diagram should be developed from the system's architectural requirements and the responsibilities assigned to its major software units.

1. Identify the major architectural responsibilities of the system. Group related functionality into cohesive components.
2. Give each component a clear name and responsibility. Avoid grouping unrelated functionality into a single module.
3. Identify the interfaces each component provides. These should represent services that other components can legitimately use.
4. Identify the interfaces each component requires. Model dependencies on contracts rather than unnecessary implementation details.
5. Connect compatible provided and required interfaces through assembly connectors when the precise service wiring is relevant.
6. Use dependency relationships when a general architectural dependency is sufficient.
7. Introduce ports when the component has distinct interaction boundaries or must expose multiple interfaces through defined points.
8. Use delegation connectors when external interactions must be routed to internal parts.
9. Show internal classifiers and components only when a white-box architectural view is necessary.
10. Review the dependency structure for unnecessary coupling, circular relationships, and duplicated responsibilities.
11. Check consistency with class diagrams, deployment diagrams, and other architectural models.
12. Ensure that interfaces describe sufficiently precise contracts to permit compatible implementations.

The primary objective is to represent the modular organization of the system and make its external contracts and architectural dependencies explicit.

## 29.13. Notation Reference

| Element | UML Representation | Meaning |
|---|---|---|
| Component | Rectangle with `«component»` or component icon | Represents an encapsulated modular unit. |
| Interface | Rectangle with `«interface»` | Defines a contract of available features. |
| Provided Interface | Lollipop (circle) | Represents functionality offered by a component. |
| Required Interface | Socket (semicircle) | Represents functionality required by a component. |
| Interface Realization | Dashed line with hollow triangle pointing to the interface | Specifies that a classifier implements an interface contract. |
| Dependency | Dashed line with open arrowhead | Indicates that a client depends on a supplier. |
| Usage Dependency | Dependency with `«use»` | Indicates that a client requires a supplier for its implementation or operation. |
| Port | Small square on a component boundary | Defines an interaction point for provided or required interfaces. |
| Assembly Connector | Connection between compatible provided and required interfaces | Connects a required service to its provider. |
| Delegation Connector | Connector between an external port and an internal part or port | Routes interactions to internal component structure. |
| Component Realization | Realization relationship | Connects a component to classifiers that implement it. |
| Internal Part | Part notation within a composite component | Represents an internal structural element. |



