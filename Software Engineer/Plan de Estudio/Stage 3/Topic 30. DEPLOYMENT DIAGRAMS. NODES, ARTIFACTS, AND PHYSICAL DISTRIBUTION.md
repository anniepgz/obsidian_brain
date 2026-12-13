## 1. Fundamental Purpose and Conceptual Foundation

A **deployment diagram** is a UML structural diagram that represents the physical or execution infrastructure of a software system and the allocation of software artifacts to the resources on which they are deployed.

Its primary purpose is to describe the system's execution architecture: where software is installed, which environments host its execution, how its different parts are distributed, and through which communication paths the deployment targets interact.

While component diagrams describe the logical organization of software into modular units, deployment diagrams describe how the resulting software is distributed across an execution infrastructure.

For example, a gym management system may contain:
- A client workstation used by receptionists.
- A web browser that executes the user interface.
- An application server that hosts the backend.
- A database server that manages persistent information.
- An external payment provider that processes transactions.

A deployment diagram represents these resources, the software artifacts assigned to them, and the communication paths connecting them.

### 1.1. Deployment as an architectural concern

Software deployment concerns the allocation and installation of software artifacts within an execution environment.

It establishes the relationship between two fundamental architectural dimensions:

**Software dimension:** The executable files, application packages, libraries, configuration files, scripts, and other artifacts produced or used by the development process.

**Infrastructure dimension:** The physical devices, virtualized resources, operating systems, application servers, database management systems, and other environments responsible for hosting those artifacts.

The deployment model connects these dimensions and specifies how the software is distributed.

For instance, a backend application may be packaged into a JAR file, deployed to a Java execution environment, and hosted by a server. The deployment diagram represents this relationship without needing to describe the internal implementation of every class contained in the application.

### 1.2. Deployment diagrams and runtime architecture

A deployment diagram generally describes a static representation of the execution architecture.

It shows the infrastructure configuration and software allocation, rather than the sequence of operations occurring while the application runs.

Consider the following conceptual architecture:

```mermaid
flowchart TB
    subgraph CLIENT["Client Environment"]
        BROWSER["Web Browser"]
    end

    subgraph SERVER["Application Server"]
        RUNTIME["Application Runtime"]
        APP["Gym Management Application"]
    end

    subgraph DATABASE["Database Server"]
        DBMS["Database Management System"]
        DATA[("Persistent Data")]
    end

    BROWSER ---|"HTTPS"| RUNTIME
    RUNTIME --> APP
    APP ---|"Database Connection"| DBMS
    DBMS --> DATA
```

The diagram illustrates the distribution of the application across separate execution environments.

The client interacts with the application server, which communicates with the database server to access persistent information.

The diagram does not describe the detailed processing of a payment request or the chronological order of operations. Those concerns are better represented through sequence or activity diagrams.

### 1.3. Main elements of a deployment diagram

The principal UML elements are:

| Element | Main Purpose |
|---|---|
| Node | Represents a computational resource that can host deployed artifacts. |
| Device | Represents a physical computational resource. |
| Execution Environment | Represents a software environment capable of hosting artifacts. |
| Artifact | Represents a physical or deployable information item used or produced by the development process. |
| Deployment | Defines the allocation of an artifact to a deployment target. |
| Deployment Specification | Defines properties that determine execution parameters of deployed artifacts. |
| Communication Path | Represents a communication relationship between deployment targets. |
| Manifestation | Establishes how an artifact physically represents or implements a model element. |

These elements form the basis of deployment modeling and allow an architect to describe the relationship between software deliverables and their execution infrastructure.

## 2. Nodes and Deployment Targets

### 2.1. Node

A **Node** is a computational resource upon which artifacts may be deployed for execution.

It represents a resource capable of hosting software and providing the infrastructure required for its operation.

Nodes may represent physical hardware or software execution environments.

Common examples include:
- Application servers.
- Client workstations.
- Mobile devices.
- Database servers.
- Operating systems.
- Application servers and container runtimes.

In UML, `Node` is a classifier that specializes the more general concept of a `DeploymentTarget`.

A deployment target identifies the location where a deployed artifact is allocated. A Node is the principal kind of deployment target used in deployment diagrams.

### 2.2. Node notation

A node is represented by a three-dimensional rectangular symbol, commonly called a cube.

Its name identifies the computational resource, and its stereotype may specify whether it represents a device or an execution environment.

The general node notation is extended through two specialized node types:

- `«device»`
- `«executionEnvironment»`

The following Mermaid representation illustrates their conceptual hierarchy:

```mermaid
classDiagram
    class DeploymentTarget
    class Node
    class Device
    class ExecutionEnvironment

    DeploymentTarget <|-- Node
    Node <|-- Device
    Node <|-- ExecutionEnvironment
```

The diagram illustrates the UML classifier hierarchy. It is not intended to reproduce the three-dimensional graphical notation of a deployment node.

### 2.3. Device nodes

A **Device** represents a physical computational resource upon which artifacts may be deployed for execution.

It is a specialized type of Node and generally represents hardware with processing capabilities.

Examples include:

| Device | Deployment Context |
|---|---|
| Desktop Workstation | Runs a browser or desktop application. |
| Application Server | Hosts backend software. |
| Database Server | Hosts database management software. |
| Mobile Device | Executes a mobile application. |
| Embedded Controller | Executes software controlling a physical device. |

A device can contain other nodes, allowing the model to represent a physical resource together with its internal execution environments.

For example, an application server may contain an operating system, a container runtime, and a JVM.

A device represents the physical resource, not necessarily the software environment installed on it.

### 2.4. Execution environment nodes

An **ExecutionEnvironment** represents a software environment that provides services for the execution of deployed artifacts.

It is a specialized type of Node and may provide capabilities such as:
- Process execution.
- Memory management.
- Resource allocation.
- Transaction management.
- Request dispatching.
- Application lifecycle management.

Common examples include:

| Execution Environment | Function |
|---|---|
| Operating System | Provides fundamental software execution and resource-management services. |
| Java Virtual Machine | Executes Java bytecode. |
| Web Application Server | Hosts and manages web applications. |
| Database Management System | Executes database operations and manages persistent data. |
| Container Runtime | Creates and manages application containers. |
| Workflow Engine | Executes defined workflows. |

An execution environment is not itself necessarily an artifact deployed in the same sense as an application package. It is a node that provides the environment in which other artifacts execute.

For example, a Java application may be deployed inside a JVM, which is itself hosted by an operating system running on a physical server.

### 2.5. Devices versus execution environments

The distinction between these two node types is important because they represent different infrastructure layers.

| Aspect | Device | Execution Environment |
|---|---|---|
| Nature | Physical computational resource | Software execution resource |
| Main responsibility | Provides hardware capabilities. | Provides software services required for execution. |
| Typical examples | Server, workstation, mobile device | OS, JVM, application server, DBMS |
| Can contain nested nodes | Yes | Yes |
| Can host artifacts | Yes | Yes |
| Relationship | May contain execution environments. | Commonly runs within a device or another execution environment. |

A physical database server is a device, while PostgreSQL running on that server is an execution environment.

Similarly, a physical workstation is a device, while the browser executing the application's frontend can be represented as an execution environment.

### 2.6. Nested nodes and internal structure

UML permits nodes to contain other nodes, allowing deployment diagrams to represent hierarchical execution infrastructures.

This is particularly useful when the system uses several layers of virtualization or software execution environments.

For example:

```mermaid
flowchart TB
    subgraph DEVICE["«device» Physical Server"]
        subgraph OS["«executionEnvironment» Linux Operating System"]
            subgraph CONTAINER["«executionEnvironment» Container Runtime"]
                subgraph JVM["«executionEnvironment» Java Virtual Machine"]
                    APP["«artifact» gym-management-api.jar"]
                end
            end
        end
    end
```

The diagram represents a hierarchy in which the physical server hosts the operating system, the operating system hosts the container runtime, and the execution environment ultimately hosts the application artifact.

The exact hierarchy depends on the technology being modeled. A deployment diagram should reflect the actual execution architecture rather than impose an arbitrary nesting structure.

### 2.7. Node types and node instances

Deployment diagrams can describe an architecture at two different levels of abstraction.

**Type-level deployment:** Describes a general deployment configuration using node and artifact types.

For example, an application server may host a backend application without identifying a particular machine.

**Instance-level deployment:** Describes a specific deployment using instances of nodes and artifacts.

For example, the system may be deployed on a particular server named `appServer01`.

The distinction is related to UML's `InstanceSpecification` concept.

A node type is represented by its classifier name. A node instance identifies a particular instance of that classifier and is conventionally underlined in UML notation.

| Level | Example | Meaning |
|---|---|---|
| Type | `ApplicationServer` | General kind of deployment target. |
| Instance | `appServer01 : ApplicationServer` | A specific server instance. |
| Type | `DatabaseServer` | General database hosting resource. |
| Instance | `dbServer01 : DatabaseServer` | A specific database server. |

Type-level diagrams are useful during architectural design, while instance-level diagrams are useful for documenting concrete development, testing, staging, or production infrastructures.

## 3. Artifacts

### 3.1. Definition and purpose

An **Artifact** represents a concrete, usually reifiable item of information used or produced by a software development process or by the operation of a system.

In deployment modeling, artifacts represent the physical software deliverables that can be assigned to nodes.

Common examples include:

| Artifact Category | Examples |
|---|---|
| Source files | `.java`, `.cs`, `.py`, `.js` |
| Executable files | `.exe`, `.dll` |
| Application packages | `.jar`, `.war`, `.ear` |
| Configuration files | `.yaml`, `.xml`, `.properties` |
| Database scripts | `.sql` |
| Libraries | `.jar`, `.dll`, shared libraries |
| Container images | Packaged application images |
| Documentation | Technical documents and deployment instructions |

An artifact can represent more than an executable application.

Source files, configuration documents, scripts, and other deliverables may also be modeled as artifacts when they are relevant to the deployment architecture.

For example, a gym management system may contain:

- `gym-management-api.jar`
- `gym-admin-web.bundle`
- `payment-adapter.jar`
- `database-migrations.sql`
- `application.properties`

Each artifact represents a concrete information item that participates in the software's development, configuration, installation, or execution.

### 3.2. Artifact notation

An artifact is represented using a rectangle containing the stereotype:

`«artifact»`

A document-like icon may optionally appear in the upper-right corner.

A simplified Mermaid representation is:

```mermaid
flowchart TB
    A["«artifact»<br/>gym-management-api.jar"]
    B["«artifact»<br/>payment-adapter.jar"]
    C["«artifact»<br/>application.properties"]
    D["«artifact»<br/>database-migrations.sql"]
```

The names should identify the actual deliverables being represented.

Using realistic filenames is generally preferable to generic labels such as `Application File` or `Configuration`, especially when documenting a concrete infrastructure.

### 3.3. Artifacts versus components

Components and artifacts are related, but they represent different modeling concepts.

A **Component** represents a logical modular unit of the system, encapsulating functionality behind defined interfaces.

An **Artifact** represents a physical information item that can be deployed or otherwise used by the system.

For example:

| Component | Corresponding Artifact |
|---|---|
| Payment Processing | `payment-processing.jar` |
| Membership Management | `membership-service.jar` |
| Administration Interface | `gym-admin-web.bundle` |
| Reporting | `reporting-service.jar` |

The component describes the logical software unit, while the artifact represents a concrete deliverable associated with its implementation.

A single component may be manifested by one or more artifacts. Likewise, an artifact may manifest more than one model element.

This means that there is not necessarily a one-to-one relationship between components and artifacts.

### 3.4. Manifestation relationships

A **Manifestation** is a specialized abstraction relationship that indicates how an artifact represents or implements a model element.

It establishes the relationship between a logical modeling element and its physical realization.

For example, a component named `Payment Processing` may be realized by an executable artifact named `payment-processing.jar`.

The manifestation relationship is represented by a dashed dependency-style arrow labeled:

`«manifest»`

The arrow points from the artifact toward the model element it manifests.

```mermaid
flowchart TD
    A["«artifact»<br/>payment-processing.jar"]
    C["«component»<br/>Payment Processing"]

    A -. "«manifest»" .-> C
```

The diagram expresses that the JAR artifact manifests the logical Payment Processing component.

This relationship is especially important in UML 2.x because software components are typically deployed indirectly through their artifacts.

The logical component is represented by an artifact, and the artifact is allocated to a deployment target.

### 3.5. Artifact dependencies

Artifacts may depend on other artifacts.

For example, an executable application may require a shared library or another package to function correctly.

A dependency between artifacts can indicate that one artifact requires another for its implementation or execution.

```mermaid
flowchart LR
    APP["«artifact»<br/>gym-management-api.jar"]
    LIB["«artifact»<br/>payment-library.jar"]

    APP -. "«use»" .-> LIB
```

The API artifact depends on the payment library.

Such dependencies are useful when analyzing deployment completeness. An artifact may not be executable in isolation if its required libraries, configuration files, or runtime resources are missing.

The diagram should distinguish dependencies between artifacts from their deployment relationships with nodes.

## 4. Deployment Relationships

### 4.1. Definition and purpose

A **Deployment** is a UML relationship representing the allocation of an artifact or artifact instance to a deployment target.

It establishes where an artifact is deployed and, consequently, where it is expected to be available for execution or use.

For example, the artifact `gym-management-api.jar` may be deployed to a Java execution environment hosted on an application server.

The deployment relationship connects the software deliverable to the resource responsible for hosting it.

In UML, Deployment is a specialized Dependency relationship.

### 4.2. Deployment notation

A deployment can be represented in two principal ways.

**Containment notation:** The artifact is drawn inside the node that hosts it.

**Explicit deployment notation:** A dashed arrow labeled `«deploy»` is drawn from the artifact toward its deployment target.

The second form is useful when the artifact and node are drawn separately.

```mermaid
flowchart LR
    ART["«artifact»<br/>gym-management-api.jar"]
    NODE["«executionEnvironment»<br/>Java Application Runtime"]

    ART -. "«deploy»" .-> NODE
```

The arrow indicates that the artifact is allocated to the execution environment.

The first form communicates the same relationship through visual containment:

```mermaid
flowchart TB
    subgraph SERVER["«device» Application Server"]
        subgraph RUNTIME["«executionEnvironment» Java Runtime"]
            APP["«artifact»<br/>gym-management-api.jar"]
            CFG["«artifact»<br/>application.properties"]
        end
    end
```

Both representations describe the deployment of the artifacts within the specified execution environment.

### 4.3. Deployment of artifacts versus components

A fundamental distinction exists between the logical software component and the artifact deployed on a node.

In UML 2.x, an artifact may manifest a component, and the artifact is then deployed to the appropriate node.

The relationship can be understood through the following model:

```mermaid
flowchart TB
    COMPONENT["«component»<br/>Payment Processing"]
    ARTIFACT["«artifact»<br/>payment-processing.jar"]
    RUNTIME["«executionEnvironment»<br/>Java Runtime"]
    DEVICE["«device»<br/>Application Server"]

    ARTIFACT -. "«manifest»" .-> COMPONENT
    ARTIFACT -. "«deploy»" .-> RUNTIME
    RUNTIME --- DEVICE
```

The component represents the logical unit, the artifact represents its physical implementation, and the runtime is responsible for hosting that artifact.

The artifact-to-component and artifact-to-node relationships describe different aspects of the deployment model.

### 4.4. Type-level and instance-level deployment

Deployment relationships can be modeled at the type level or at the instance level.

At the **type level**, a general artifact type is allocated to a general deployment target type.

For example:

`gym-management-api.jar` is deployed to `ApplicationServer`.

At the **instance level**, a specific artifact instance is allocated to a specific deployment-target instance.

For example:

`gym-api-v2.4.jar` is deployed to `appServer01`.

This distinction is important when documenting multiple environments.

A type-level architecture might describe the required deployment structure, whereas an instance-level diagram might document the concrete production configuration.

### 4.5. Multiple deployments and replication

An artifact may be deployed to multiple deployment targets.

This is common when an application requires redundancy, load distribution, or additional processing capacity.

For example, two application server instances may host the same backend artifact.

```mermaid
flowchart TB
    APP["«artifact»<br/>gym-management-api.jar"]

    subgraph SERVER1["«device» appServer01"]
        R1["«executionEnvironment»<br/>Application Runtime"]
    end

    subgraph SERVER2["«device» appServer02"]
        R2["«executionEnvironment»<br/>Application Runtime"]
    end

    APP -. "«deploy»" .-> R1
    APP -. "«deploy»" .-> R2
```

The diagram illustrates the deployment of the same artifact type to two separate execution environments.

This architecture can support horizontal scaling and redundancy, although the deployment diagram alone does not establish that traffic is distributed correctly or that failover is operationally configured.

Those properties depend on additional architectural mechanisms such as load balancers, replication policies, health monitoring, and deployment configurations.

## 5. Deployment Specifications

### 5.1. Definition and purpose

A **DeploymentSpecification** defines a set of properties that determine the execution parameters of a component artifact deployed on a node.

It provides a way to model configuration information associated with a deployment.

For example, a software application may require specific execution parameters, deployment locations, or container-related configuration.

A deployment specification can represent the configuration associated with the artifact and the environment in which it executes.

### 5.2. Deployment specification notation

A deployment specification is represented using a classifier-like rectangle containing the stereotype:

`«deployment spec»`

Its properties may appear in a compartment.

For example:

```mermaid
classDiagram
    class DeploymentSpecification {
        <<deployment spec>>
        execution : String
        deploymentLocation : String
        memoryLimit : String
    }
```

The diagram is a conceptual illustration of deployment properties rather than a complete representation of the UML metamodel.

The exact properties depend on the deployment environment and the model's requirements.

### 5.3. Deployment descriptors

A **Deployment Descriptor** is an artifact that reifies or implements deployment specification properties.

It provides a concrete representation of the configuration required for a deployment.

Examples may include:
- Application server deployment descriptors.
- Container configuration manifests.
- Runtime configuration files.
- Application deployment metadata.

For example, an application may require a descriptor that specifies its execution configuration and deployment parameters.

```mermaid
flowchart TD
    SPEC["«deployment spec»<br/>Application Deployment"]
    DESC["«artifact»<br/>application-deployment.xml"]
    NODE["«executionEnvironment»<br/>Application Server"]

    DESC -. "«deploy»" .-> NODE
    DESC -. "Configuration for" .-> SPEC
```

The descriptor provides concrete configuration information associated with deployment.

The precise syntax and properties of the descriptor depend on the platform being modeled. UML does not prescribe a particular file format.

### 5.4. Deployment specifications versus configuration artifacts

These concepts are closely related but not identical.

| Element | Meaning |
|---|---|
| Deployment Specification | UML model element describing properties that parameterize deployment and execution. |
| Deployment Descriptor | Artifact that implements or represents deployment specification properties. |
| Configuration Artifact | Concrete file containing configuration information used by the application or its environment. |

A configuration file can be modeled as an artifact, but it is not automatically a UML DeploymentSpecification.

The distinction depends on whether the model uses it as a concrete deployment descriptor or as a more general application configuration resource.

## 6. Communication Paths

### 6.1. Definition and purpose

A **CommunicationPath** is an association between two deployment targets through which they may exchange signals and messages.

It represents the communication relationship between computational resources in the deployment architecture.

For example, an application server may communicate with a database server through a network connection, while a client workstation communicates with the application server through HTTPS.

These relationships are represented in deployment diagrams using communication paths.

### 6.2. Communication path notation

A communication path is represented by a solid association line connecting two nodes.

Unlike a deployment dependency, which is represented using a dashed arrow, a communication path represents a structural communication relationship.

```mermaid
flowchart LR
    CLIENT["«device»<br/>Client Workstation"]
    APP["«device»<br/>Application Server"]
    DB["«device»<br/>Database Server"]

    CLIENT ---|"HTTPS"| APP
    APP ---|"Database Protocol"| DB
```

The labels identify the communication technologies or protocols relevant to the architecture.

The communication path itself does not necessarily describe the direction or sequence of individual messages.

A communication path is an association between deployment targets, not a behavioral sequence diagram.

### 6.3. Protocols and communication constraints

Communication paths may be annotated with information describing their communication characteristics.

Examples include:

| Protocol or Technology | Typical Use |
|---|---|
| HTTPS | Secure communication between clients and web applications. |
| TCP/IP | Network communication between application resources. |
| JDBC | Java application access to relational databases. |
| AMQP | Messaging between distributed services. |
| WebSocket | Persistent bidirectional communication. |

These labels describe the intended communication mechanism.

A protocol label such as `HTTPS` is not automatically a built-in UML stereotype. It may be represented through a comment, constraint, tagged value, or a stereotype defined by an applied UML profile.

The diagram should distinguish the communication relationship from additional technical details describing its implementation.

### 6.4. Communication paths versus deployment dependencies

These relationships express different architectural information.

| Aspect | Communication Path | Deployment Dependency |
|---|---|---|
| Notation | Solid association line | Dashed dependency arrow |
| Main purpose | Represents communication between deployment targets. | Allocates an artifact to a deployment target. |
| Connects | Deployment targets | Artifact and deployment target |
| Example | Application Server — Database Server | `gym-api.jar` deployed to Application Server |

The first relationship concerns communication between infrastructure resources, while the second concerns software allocation.

## 7. Physical Distribution and Deployment Architectures

Deployment diagrams are particularly useful for describing how a system is physically distributed.

The organization of software across infrastructure can significantly affect performance, availability, scalability, security, and maintainability.

### 7.1. Client-server architecture

In a client-server architecture, client devices request services from centralized or distributed servers.

For example, a receptionist workstation may execute a web browser that communicates with the backend application hosted on an application server.

The backend processes requests and retrieves persistent information from a database server.

```mermaid
flowchart TB
    subgraph CLIENT["Client Device"]
        UI["«executionEnvironment»<br/>Web Browser"]
    end

    subgraph APP["Application Server"]
        API["«executionEnvironment»<br/>Backend Runtime"]
        A["«artifact» gym-management-api.jar"]
    end

    subgraph DB["Database Server"]
        DBMS["«executionEnvironment»<br/>PostgreSQL"]
    end

    UI ---|"HTTPS"| API
    API ---|"Database Connection"| DBMS
```

This architecture separates presentation, application processing, and data persistence.

### 7.2. Multi-tier deployment

A multi-tier architecture distributes application responsibilities across separate execution tiers.

A common arrangement includes:

**Presentation tier:** Handles user interaction and presentation logic.

**Application tier:** Implements business rules and application services.

**Data tier:** Manages persistent information and database operations.

```mermaid
flowchart TB
    subgraph PRESENTATION["Presentation Tier"]
        CLIENT["Client Device"]
        FRONTEND["«artifact»<br/>gym-admin-web.bundle"]
    end

    subgraph APPLICATION["Application Tier"]
        APPHOST["Application Server"]
        API["«artifact»<br/>gym-management-api.jar"]
    end

    subgraph DATA["Data Tier"]
        DBHOST["Database Server"]
        DBMS["PostgreSQL"]
    end

    CLIENT --> FRONTEND
    FRONTEND ---|"HTTPS"| APPHOST
    APPHOST --> API
    APPHOST ---|"SQL / TCP"| DBHOST
    DBHOST --> DBMS
```

The separation allows each tier to be managed and scaled according to its own requirements.

For example, the application tier may require additional processing capacity without necessarily requiring an equivalent expansion of the database tier.

### 7.3. Distributed deployment

A distributed system distributes its software components and execution responsibilities across multiple network-connected nodes.

The nodes communicate through defined network paths and may operate independently or coordinate through service calls and message exchanges.

For example, a gym management system may communicate with an external payment provider and a separate notification platform.

```mermaid
flowchart LR
    subgraph INTERNAL["Gym Management Infrastructure"]
        API["Application Server"]
        DB["Database Server"]
        API ---|"Database Connection"| DB
    end

    subgraph PAYMENT["External Payment Infrastructure"]
        PG["Payment Provider"]
    end

    subgraph NOTIFICATION["External Messaging Infrastructure"]
        NS["Notification Provider"]
    end

    API ---|"HTTPS"| PG
    API ---|"HTTPS / API"| NS
```

The deployment diagram identifies the external infrastructure dependencies and the communication paths required by the application.

### 7.4. Replication and high availability

Distributed applications may deploy identical artifacts across multiple nodes to improve availability and processing capacity.

For example, two backend application servers may host the same artifact while a load balancer distributes incoming requests.

```mermaid
flowchart TB
    CLIENT["Client Devices"]
    LB["«device»<br/>Load Balancer"]

    subgraph SERVER1["«device» Application Server 1"]
        APP1["«artifact»<br/>gym-api.jar"]
    end

    subgraph SERVER2["«device» Application Server 2"]
        APP2["«artifact»<br/>gym-api.jar"]
    end

    subgraph DATABASE["«device» Database Server"]
        DBMS["«executionEnvironment»<br/>PostgreSQL"]
    end

    CLIENT ---|"HTTPS"| LB
    LB --- APP1
    LB --- APP2
    APP1 ---|"Database Connection"| DBMS
    APP2 ---|"Database Connection"| DBMS
```

This model illustrates replicated application deployment.

However, deploying the same artifact to multiple servers does not automatically provide high availability. The infrastructure must also support appropriate traffic distribution, health checks, failure detection, and data consistency.

The deployment diagram represents the architecture required for these mechanisms, not their complete runtime behavior.

### 7.5. Deployment environments

A software system may have several deployment environments throughout its lifecycle.

| Environment | Purpose |
|---|---|
| Development | Supports implementation and developer testing. |
| Testing | Supports functional and integration testing. |
| Staging | Provides a production-like environment for final verification. |
| Production | Hosts the operational application used by its actual users. |

The same logical deployment architecture may be instantiated differently in each environment.

For example, a production environment may use multiple application servers and a dedicated database server, while a development environment may run the application and database on a single workstation.

Deployment diagrams can document these differences through separate type-level or instance-level models.

## 8. Integrated Example: Gym Management System

Consider a gym management system deployed using a client-server architecture.

The infrastructure contains the following elements:

| Deployment Target | Type | Responsibility |
|---|---|---|
| Receptionist Workstation | Device | Hosts the user-facing environment. |
| Web Browser | Execution Environment | Executes the administration interface. |
| Physical Application Server | Device | Hosts backend execution environments. |
| Linux Operating System | Execution Environment | Provides system-level services. |
| Container Runtime | Execution Environment | Hosts the application container. |
| Java Virtual Machine | Execution Environment | Executes the backend application. |
| Database Server | Device | Hosts database software. |
| PostgreSQL | Execution Environment | Manages persistent application data. |
| External Payment Provider | Execution Environment | Provides external transaction authorization. |

### 8.1. Deployed artifacts

The system produces and uses the following artifacts:

| Artifact | Deployment Target | Purpose |
|---|---|---|
| `gym-admin-web.bundle` | Web Browser | Provides the administration interface. |
| `gym-management-api.jar` | Java Virtual Machine | Implements backend application functionality. |
| `payment-adapter.jar` | Java Virtual Machine | Integrates the application with the payment provider. |
| `application.properties` | Application Runtime | Defines application configuration. |
| `database-migrations.sql` | Database Environment | Defines database initialization and schema changes. |

These artifacts represent the concrete deliverables assigned to the appropriate deployment targets.

The database itself is managed by PostgreSQL. The database records and their live contents are not automatically modeled as deployment artifacts.

### 8.2. Complete deployment diagram

```mermaid
flowchart TB
    subgraph CLIENT["«device» Receptionist Workstation"]
        subgraph BROWSER["«executionEnvironment» Web Browser"]
            FRONTEND["«artifact»<br/>gym-admin-web.bundle"]
        end
    end

    subgraph APPHOST["«device» Physical Application Server"]
        subgraph LINUX["«executionEnvironment» Linux"]
            subgraph CONTAINER["«executionEnvironment» Container Runtime"]
                subgraph JVM["«executionEnvironment» Java Virtual Machine"]
                    API["«artifact»<br/>gym-management-api.jar"]
                    ADAPTER["«artifact»<br/>payment-adapter.jar"]
                    CONFIG["«artifact»<br/>application.properties"]
                end
            end
        end
    end

    subgraph DBHOST["«device» Database Server"]
        subgraph DBMS["«executionEnvironment» PostgreSQL"]
            MIGRATION["«artifact»<br/>database-migrations.sql"]
        end
    end

    subgraph EXTERNAL["External Payment Infrastructure"]
        PAYMENT["«executionEnvironment»<br/>Payment Provider API"]
    end

    BROWSER ---|"HTTPS"| JVM
    JVM ---|"Database Connection"| DBMS
    JVM ---|"HTTPS"| PAYMENT
```
### 8.3. Analysis of the deployment

The receptionist workstation provides the physical environment for the administration interface.

The browser acts as the execution environment for the frontend artifact. It communicates with the Java runtime hosted on the application server through HTTPS.

The application server contains the operating system and container runtime. Within this environment, the Java Virtual Machine hosts the backend API and payment adapter artifacts.

The backend communicates with PostgreSQL to access persistent application information. It also communicates with the external payment provider through a separate network connection.

The deployment separates the user interface, business processing, database management, and external integrations across different execution targets.

This distribution improves the architectural separation of responsibilities and allows infrastructure resources to be configured independently.

### 8.4. Logical components and physical deployment

The component model and deployment model can be related through artifact manifestation.

For example:

```mermaid
flowchart TB
    C1["«component»<br/>Administration Interface"]
    C2["«component»<br/>Payment Processing"]
    C3["«component»<br/>Membership Management"]

    A1["«artifact»<br/>gym-admin-web.bundle"]
    A2["«artifact»<br/>gym-management-api.jar"]

    N1["«executionEnvironment»<br/>Web Browser"]
    N2["«executionEnvironment»<br/>Java Runtime"]

    A1 -. "«manifest»" .-> C1
    A2 -. "«manifest»" .-> C2
    A2 -. "«manifest»" .-> C3

    A1 -. "«deploy»" .-> N1
    A2 -. "«deploy»" .-> N2
```

The diagram distinguishes the logical software components from the physical artifacts and their deployment targets.

The same backend artifact may manifest multiple logical components when they are packaged together. Alternatively, separate artifacts may be created for each component.

The appropriate mapping depends on the project's packaging and architectural decisions.

## 9. Relationship with Other UML Diagrams

Deployment diagrams complement other UML diagrams by connecting logical software organization with its physical execution infrastructure.

| Diagram | Main Concern | Relationship with Deployment Diagrams |
|---|---|---|
| Component Diagram | Modular organization and component interfaces | Identifies the logical components that may be manifested by deployed artifacts. |
| Class Diagram | Internal object-oriented structure | Describes the classes and relationships contained within software components. |
| Package Diagram | Organization of model elements | Groups related model elements into logical packages. |
| Composite Structure Diagram | Internal structure of a classifier | Describes internal parts, ports, and connectors that may be realized by deployed software. |
| Sequence Diagram | Communication between participants over time | Describes runtime interactions between elements distributed across the deployment infrastructure. |
| Communication Diagram | Collaboration between objects | Shows object-level communication that occurs through the deployed system. |
| Activity Diagram | Workflow and control flow | Describes business or system processes executed by deployed software. |

The relationship between component and deployment diagrams is particularly important.

A component diagram explains how the software is logically organized, whereas a deployment diagram explains where its resulting artifacts are allocated.

The deployment model therefore provides the physical or execution perspective of the system architecture.

## 10. Common Modeling Errors

| Error | Technical Explanation |
|---|---|
| Confusing nodes with artifacts | Nodes represent deployment resources; artifacts represent software deliverables. |
| Confusing devices with execution environments | Devices represent physical resources, while execution environments represent software resources that host artifacts. |
| Treating components as artifacts | Components describe logical modular units; artifacts represent their concrete physical manifestations. |
| Deploying logical components without considering artifacts | UML 2.x typically models component deployment through artifacts that manifest components. |
| Confusing deployment with manifestation | Deployment allocates artifacts to nodes; manifestation relates artifacts to model elements. |
| Using communication paths to represent deployment | Communication paths connect deployment targets, while deployment relationships connect artifacts to deployment targets. |
| Ignoring nested execution environments | Operating systems, container runtimes, and application runtimes may need to be represented hierarchically. |
| Treating configuration files as deployment specifications automatically | A configuration artifact is not automatically a UML DeploymentSpecification. |
| Reversing deployment relationships | The `«deploy»` dependency is directed from the artifact toward its deployment target. |
| Confusing type-level and instance-level deployment | A general architecture and a concrete infrastructure instance represent different modeling levels. |
| Representing protocols as message sequences | A communication path describes connectivity, not the chronological exchange of messages. |
| Assuming replication guarantees high availability | Multiple deployments require additional infrastructure and operational mechanisms to provide resilience. |
| Overloading the diagram with implementation details | Only infrastructure and deployment information relevant to the architectural purpose should be included. |
| Treating a deployment diagram as a complete network specification | The diagram describes deployment targets and their relationships, but may not capture every network, security, or routing detail. |

## 11. Guidelines for Constructing Deployment Diagrams

A deployment diagram should be developed from the system's execution requirements and infrastructure architecture.

1. Identify the infrastructure resources required by the system. Distinguish physical devices from software execution environments.
2. Identify the software artifacts that must be installed, executed, or otherwise used by those resources.
3. Determine the appropriate deployment targets for each artifact. Consider operating systems, application runtimes, database environments, and external services.
4. Represent the deployment relationships. Use containment or explicit `«deploy»` dependencies according to the level of detail required.
5. Identify the components manifested by the artifacts when the relationship between logical architecture and physical implementation is relevant.
6. Represent nested nodes when the deployment depends on several layers of execution environments.
7. Add deployment specifications when execution parameters or deployment configuration require explicit modeling.
8. Connect communicating deployment targets using communication paths. Annotate the paths when their protocols or technical characteristics are relevant.
9. Distinguish general deployment architecture from concrete node and artifact instances.
10. Consider infrastructure requirements such as redundancy, scalability, security, and performance when determining the deployment arrangement.
11. Verify consistency with component diagrams, interfaces, dependencies, and system requirements.
12. Maintain an appropriate abstraction level. Avoid including infrastructure details that do not contribute to understanding the deployment architecture.

The primary objective is to describe how the system's software artifacts are distributed across execution resources and how those resources are interconnected.

## 12. Notation Reference

| Element                  | UML Representation                                        | Meaning                                                           |
| ------------------------ | --------------------------------------------------------- | ----------------------------------------------------------------- |
| Node                     | Three-dimensional rectangular symbol                      | Represents a computational deployment resource.                   |
| Device                   | Node with `«device»`                                      | Represents a physical computational resource.                     |
| Execution Environment    | Node with `«executionEnvironment»`                        | Represents a software environment that hosts artifacts.           |
| Artifact                 | Rectangle with `«artifact»`                               | Represents a concrete information item or software deliverable.   |
| Deployment               | Artifact inside a node or dashed `«deploy»` dependency    | Allocates an artifact to a deployment target.                     |
| Manifestation            | Dashed dependency labeled `«manifest»`                    | Relates an artifact to a model element it physically represents.  |
| Deployment Specification | Rectangle with `«deployment spec»`                        | Defines properties that parameterize artifact execution.          |
| Deployment Descriptor    | Artifact implementing deployment specification properties | Provides concrete deployment configuration.                       |
| Communication Path       | Solid association line between nodes                      | Represents communication connectivity between deployment targets. |
| Node Composition         | Nested node representation                                | Represents the internal structure of a deployment resource.       |
| Instance Specification   | Underlined instance designation                           | Represents a concrete instance of a node or artifact.             |
| Dependency               | Dashed arrow                                              | Represents a general dependency between model elements.           |