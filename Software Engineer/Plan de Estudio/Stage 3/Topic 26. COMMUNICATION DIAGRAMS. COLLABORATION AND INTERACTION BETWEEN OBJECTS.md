## Fundamental Purpose and Conceptual Foundation

A **communication diagram** is a UML interaction diagram that represents how a collection of objects or other participants collaborate to accomplish a particular behavior through the exchange of messages.

Its primary emphasis is the structural organization of the participants and the communication paths connecting them. Rather than arranging participants along a vertical time axis, as sequence diagrams do, communication diagrams use a relatively flexible spatial arrangement and identify the order of messages through explicit numbering.

A communication diagram therefore combines two complementary aspects of a system:

- **Structural perspective:** Shows the participants and the links through which they communicate.
- **Behavioral perspective:** Shows the messages exchanged between those participants and the order in which they occur.

For example, processing a gym membership payment may require collaboration between a receptionist, a payment interface, a controller, a membership service, a payment gateway, and a payment repository.

A communication diagram can illustrate which objects interact, which objects depend on others to fulfill their responsibilities, and how the messages travel through the system.

### Relationship with other interaction diagrams

Communication diagrams belong to the UML behavioral category of interaction diagrams, alongside sequence diagrams, interaction overview diagrams, and timing diagrams.

They describe the same general type of model as sequence diagrams: an interaction involving participants and messages. Their difference lies primarily in the information emphasized by their notation.

| Aspect | Sequence Diagram | Communication Diagram |
|---|---|---|
| Primary emphasis | Chronological ordering of interactions | Structural relationships and collaboration |
| Participant arrangement | Horizontal arrangement of lifelines | Flexible spatial arrangement |
| Message ordering | Vertical position | Numbered sequence expressions |
| Relationships between participants | Represented by message connections | Explicitly emphasized through links |
| Time representation | Vertical progression | No explicit time axis |
| Main analytical value | Understanding execution order | Understanding object responsibilities and communication paths |

Neither diagram replaces the other. They offer complementary representations of the same general interaction model.

## Collaboration Between Objects

### Concept of collaboration

In object-oriented software engineering, collaboration describes how multiple objects cooperate to fulfill a responsibility that cannot be adequately accomplished by considering each object independently.

Each participant contributes specialized behavior and communicates with other participants through defined interactions.

For example, processing a payment may require several responsibilities:

| Participant | Responsibility |
|---|---|
| Payment UI | Receives payment information and presents the result. |
| Payment Controller | Coordinates the payment-processing workflow. |
| Membership Service | Validates the member's membership status. |
| Payment Gateway | Authorizes the transaction. |
| Payment Repository | Persists payment information. |
| Notification Service | Sends payment-related notifications. |

The system's behavior emerges from the cooperation of these participants. The payment controller coordinates the process, but it does not necessarily perform every operation itself.

This separation of responsibilities is fundamental to object-oriented design. Objects collaborate by requesting services from other objects rather than concentrating all application logic in a single component.

### Collaboration as a formal UML element

An important distinction exists between collaboration as a general software engineering concept and **Collaboration** as a specific UML modeling element.

In UML, a `Collaboration` describes a structure of cooperating elements, called *roles*, that collectively accomplish a particular functionality.

It identifies the participating roles and the connectors required for their interaction while omitting details that are irrelevant to the collaboration's purpose.

For example, a reusable collaboration named `ProcessPayment` might define the following roles:

```text
«collaboration» ProcessPayment

requester : Requester
coordinator : PaymentCoordinator
authorizer : PaymentAuthorizer
recorder : PaymentRecorder
```

These roles describe the responsibilities required by the collaboration, rather than necessarily identifying particular implementation classes or objects.

The classifiers assigned to the roles determine the characteristics that participating instances must provide.

A single classifier can participate in multiple collaborations by playing different roles in different contexts.

### Collaboration roles

A **collaboration role** represents the function performed by a participating element within a specific collaborative structure.

The role is not necessarily the participant's actual class name or implementation identity. Instead, it describes what the participant contributes to the collaboration.

Consider an example involving a payment controller.

The same controller could play different roles in different collaborations:

- In a payment-processing collaboration, it may act as the coordinator.
- In a reporting collaboration, it may act as a request handler.
- In a membership-renewal collaboration, it may act as an intermediary between the interface and membership services.

The responsibilities associated with a role are determined by the particular collaboration being modeled.

This distinction supports the separation of concerns and allows reusable interaction structures to be defined independently of individual implementations.

### Connectors between collaboration roles

A collaboration defines connectors between its roles to establish the communication paths required by the participants.

For example:

```text
Requester -------- Coordinator
                         |
                         |
                  Payment Authorizer
                         |
                         |
                    Payment Recorder
```

The connectors indicate which roles are structurally connected within the collaboration.

A connector does not, by itself, describe the sequence of messages exchanged. That behavioral information is provided by the interaction associated with the collaboration.

This distinction is important:

| Element | Purpose |
|---|---|
| Role | Defines the function performed by a participant. |
| Connector | Defines a communication relationship between roles. |
| Message | Represents a particular communication between participants. |
| Collaboration | Defines the cooperating structure required to accomplish a task. |

### CollaborationUse

A `CollaborationUse` represents the application of a previously defined collaboration to a specific situation.

It binds the roles defined by the collaboration to actual connectable elements in the context where the collaboration is used.

For example, a collaboration may define the abstract roles:

```text
requester
coordinator
authorizer
```

A particular application could bind these roles to:

```text
receptionistUI
paymentController
paymentGateway
```

The collaboration defines the reusable arrangement, while the collaboration use establishes its application to a particular system context.

This mechanism is especially relevant when modeling architectural patterns or recurring interaction structures.

**Important distinction:** A Communication Diagram is not the same thing as the UML `Collaboration` element. A collaboration defines a reusable cooperating structure; a communication diagram represents an interaction between participants through messages and links.

## Participants and Object Representation

### Participants in communication diagrams

The participants in a communication diagram are generally represented as lifelines.

A participant may represent an object, a part of a structured classifier, or an actor involved in the interaction.

Unlike sequence diagrams, communication diagrams do not arrange participants along vertical lifelines representing an explicit time progression.

Instead, participants are placed in positions that make their communication relationships easy to understand.

A participant designation commonly follows this structure:

`instanceName : Classifier`

Examples:

```text
receptionist : Receptionist
paymentUI : PaymentUI
paymentController : PaymentController
paymentGateway : PaymentGateway
: NotificationService
```

An anonymous participant can be represented by omitting the instance name.

The classifier identifies the type of participant, while the instance name identifies its particular role in the modeled interaction.

### Objects versus classes

Communication diagrams focus on participants that take part in a particular interaction. Their representation should therefore be understood at the instance or role level rather than as an abstract description of classes.

For example:

```text
paymentController : PaymentController
```

identifies a participant classified by `PaymentController`.

It does not represent the class definition itself.

This distinction is consistent with object-oriented modeling: classes define the structure and behavior of their instances, whereas interactions describe how particular participants collaborate during execution.

### Actors as participants

An actor can participate in a communication diagram when the interaction involves an external entity.

For example, a receptionist may initiate a payment request through the user interface.

The actor is connected to the application participant through which the interaction begins.

Actors are not necessarily software objects belonging to the system being modeled. They represent external roles that interact with the system boundary.

## Links and Communication Paths

### Definition of a link

A **link** represents a structural relationship between participants through which communication can occur.

It is conventionally represented by a solid line connecting two participant rectangles.

In a communication diagram, links are especially important because they make the communication structure of the system explicit.

For example:

```text
paymentController : PaymentController
                  |
                  |
paymentGateway : PaymentGateway
```

The link indicates that the controller and payment gateway have a communication relationship within the modeled interaction.

A link may correspond to an instance of an association defined in the class model. It may also be represented without specifying the exact association from which it originates.

This means that the diagram can emphasize the existence of a communication path without necessarily detailing every underlying structural implementation.

### Links versus associations

Links and associations are related concepts, but they operate at different modeling levels.

An **association** defines a relationship between classifiers in the static structure of a system.

A **link** represents a particular relationship between participants or instances in an interaction.

| Concept | Modeling level | Meaning |
|---|---|---|
| Association | Classifier level | Defines a possible structural relationship between classes. |
| Link | Instance or interaction level | Represents a particular communication relationship between participants. |
| Connector | Collaboration or structured-classifier level | Defines a connection between collaborating roles or structural parts. |

A class diagram may define an association between `PaymentController` and `PaymentGateway`. A communication diagram can then represent the corresponding participants and show the messages exchanged through their relationship.

### Communication through links

A link establishes the structural path through which a participant can communicate with another participant.

Messages are placed along or near the corresponding link and directed toward their receiving participants.

This notation makes it possible to understand not only which messages are exchanged, but also which relationships support those communications.

For example, if the payment controller sends an authorization request to the payment gateway, the communication diagram should contain an appropriate connection between those participants.

A message should not be represented as though it travels through an unrelated participant or through a communication path that the model does not establish.

### Structural significance of links

The distribution of links can reveal important architectural properties.

A participant with connections to many other objects may have a central coordination responsibility. Conversely, a participant with a small number of communication relationships may have a more specialized responsibility.

The structure can also reveal excessive coupling. If a single object must communicate directly with many unrelated objects, the design may concentrate too many responsibilities in one participant.

However, the number of links alone does not establish whether a design is good or bad. Their meaning must be evaluated in relation to the responsibilities and architectural requirements of the system.

## Messages in Communication Diagrams

### Definition and representation

A **message** represents a communication between two participants within an interaction.

In a communication diagram, messages are represented as labeled arrows placed along the corresponding communication links.

The arrow indicates the direction of communication, while the label identifies the message and its arguments.

A message commonly follows this form:

`sequenceExpression : messageName(arguments)`

For example:

```text
1: submitPayment(memberId, amount)
```

The sequence expression identifies the message's position within the interaction. The message name identifies the operation, signal, or communication being represented.

The message can reference an operation belonging to the receiving participant or describe another form of communication.

### Message direction

The direction of the arrow identifies the sender and receiver.

For example:

```text
paymentController
        |
        |  1: authorizePayment(amount)
        v
paymentGateway
```

The payment controller sends the authorization request, and the payment gateway receives it.

The direction of the arrow must be consistent with the modeled communication. Reversing it would change the meaning of the interaction.

### Types of messages

Communication diagrams use the same general message semantics as other UML interaction diagrams.

| Message Type | Meaning |
|---|---|
| Synchronous call | Invokes an operation and waits for its completion. |
| Asynchronous call | Sends a request without requiring the sender to wait for completion. |
| Signal | Represents asynchronous signal transmission. |
| Reply | Communicates a response or returned information. |
| Create message | Represents the creation of a participant. |
| Delete message | Represents the destruction of a participant. |

The message notation must preserve the corresponding UML semantics. A message is not simply a label attached to a line; it represents a specific communication event.

### Synchronous and asynchronous communication

A synchronous message establishes a dependency in which the sender waits for the invoked operation to complete before proceeding with the relevant execution.

An asynchronous message permits the sender to continue without waiting for the receiver to complete its processing.

For example, a payment controller may synchronously invoke an authorization operation, because the authorization result is required before deciding whether to persist the payment.

After successful registration, it may asynchronously send a notification request.

The distinction is particularly important when analyzing the dependencies between objects and identifying which operations can proceed independently.

### Return messages

A return message represents information sent back to the original caller following a previous invocation.

For example:

```text
1: authorizePayment(amount)
2: authorizationResult
```

The second message is directed from the payment gateway back to the payment controller.

Return messages can be included when their information is important for understanding the interaction. They may be omitted when the result is implicit or irrelevant to the purpose of the diagram.

## Message Sequencing and Numbering

### Why message numbering is necessary

Communication diagrams do not use the vertical position of messages to establish their chronological order.

Instead, the order is represented using **sequence expressions**.

Every message receives a sequence expression that identifies its relative position within the interaction.

This notation is essential because communication diagrams allow participants to be arranged freely. Without explicit numbering, the order in which messages occur could become ambiguous.

A simple interaction may use the following numbering:

```text
1: submitPayment()
2: validateMembership()
3: authorizePayment()
4: savePayment()
5: displayResult()
```

The numbers establish the sequence in which the messages occur.

However, UML supports more expressive numbering than a simple consecutive list. Sequence expressions can represent nested procedural calls, concurrent interactions, conditional messages, and iteration.

### Sequence expressions

A sequence expression is a dot-separated list of sequence terms followed by a colon.

General structure:

```text
sequence-term.sequence-term: messageName()
```

Each sequence term represents a level of procedural nesting within the interaction.

For example:

```text
1: processPayment()
1.1: validateMembership()
1.2: authorizePayment()
1.3: savePayment()
```

The interpretation is:

- `1` represents the initial message.
- `1.1` represents a message within the interaction initiated by message `1`.
- `1.2` represents another message at the same nested level as `1.1`.
- `1.3` represents the next message at that same level.

A deeper nested invocation may be represented as:

```text
1.2.1: checkAccountStatus()
1.2.2: verifyTransactionLimit()
1.2.3: returnAuthorization()
```

These messages occur within the procedural context established by the preceding nested message `1.2`.

The numbering therefore communicates more than chronological order. It also expresses the hierarchical organization of the interaction.

### Nested sequencing

Nested sequence expressions are useful for representing messages exchanged during an operation invoked by another participant.

Consider the following structure:

```text
1: submitPayment()
    1.1: processPayment()
        1.1.1: validateMembership()
        1.1.2: authorizePayment()
        1.1.3: savePayment()
    1.2: displayResult()
```

The notation expresses a nested interaction structure.

Messages `1.1.1`, `1.1.2`, and `1.1.3` are organized within the context of `1.1`. Message `1.2` follows within the higher-level context of `1`.

This allows the reader to identify which operations belong to a particular invocation.

### Concurrent message sequencing

UML communication diagrams can also represent concurrent message flows.

A name can be added to the final sequence term to identify a separate thread of control.

Messages with different names at the same nesting level may represent concurrent interactions.

For example:

```text
1.3a: notifyMember()
1.3b: updateAccounting()
```

These messages are concurrent within the context of the preceding interaction.

The two operations can proceed independently rather than requiring one to complete before the other begins.

This notation is especially useful when a participant initiates multiple independent requests to different services.

The distinction between sequential and concurrent messages must be maintained. Two messages should not be labeled as concurrent when the system requires one to finish before the other can begin.

## Conditional and Iterative Messages

Sequence expressions can include recurrence information to represent conditional or repetitive interactions.

### Conditional messages and guards

A **guard** is a Boolean condition that determines whether a message is executed.

It is written inside square brackets:

`[condition]`

For example:

```text
1.2[ membershipActive ]: authorizePayment()
```

The message is sent only when the membership is active.

Another example:

```text
1.3[ paymentApproved ]: savePayment()
```

The payment record is saved only if the authorization process succeeds.

Guards provide a compact way to express conditional communication without introducing a separate decision structure.

UML does not prescribe a specific programming language or expression syntax for these guards. They may be written using pseudocode, a programming language, or another suitable expression notation.

### Iterative messages

A message may need to be executed repeatedly.

The asterisk `*` indicates iteration, while an optional iteration clause specifies the repetition condition or bounds.

General structure:

```text
*[iterationClause]: messageName()
```

For example:

```text
1.2*[attempt = 1..3]: authorizePayment()
```

This represents repeated authorization attempts within the specified range.

The iteration notation assumes sequential execution by default.

If the iteration clause is omitted, the exact repetition condition is unspecified.

### Concurrent iteration

UML also provides a notation for iterations whose messages are executed concurrently.

The notation uses an asterisk followed by a double vertical line:

`*||`

For example:

```text
1.3*||[i = 1..n]: notifyRecipient(recipient[i])
```

This represents concurrent message transmission for the specified collection of recipients.

The difference is important:

| Notation | Meaning |
|---|---|
| `*[condition]` | Repeated sequential execution. |
| `*||[condition]` | Repeated concurrent execution. |
| `[condition]` | Conditional execution of a message without an iteration marker. |

The loop and guard expressions are attached to the sequence term to which they apply.

In nested structures, each level specifies its own recurrence. An outer iteration is not automatically repeated at every inner level.

## Message Ordering, Control, and Execution Semantics

Communication diagrams express ordering through sequence expressions, but their notation should not be confused with a complete representation of the temporal behavior of a system.

For example, consider:

```text
1: submitRequest()
1.1: validateRequest()
1.2: processRequest()
1.3: returnResult()
```

The numbering establishes the relative order of the messages and their procedural nesting.

However, it does not provide exact execution durations, timestamps, or a detailed representation of all internal execution events.

Similarly, the spatial arrangement of objects does not imply that one participant executes before another.

The diagram's layout is primarily determined by the communication relationships that the modeler wants to emphasize.

### Limitations of communication diagrams

UML 2.5.1 specifies communication diagrams as a representation of relatively simple interactions.

They correspond to simple sequence diagrams that do not use structuring mechanisms such as `InteractionUse` and `CombinedFragment`. The specification also assumes that message overtaking is absent or irrelevant to the modeled interaction.

This has practical consequences.

Communication diagrams can represent individual conditional messages and iterations through sequence expressions, but they are not intended to reproduce every complex interaction structure available in sequence diagrams.

For interactions involving extensive alternatives, nested fragments, complex parallel flows, or detailed event ordering, sequence diagrams generally provide a clearer representation.

Communication diagrams are particularly effective when the main analytical objective is understanding which objects collaborate and how their communication is organized.

## Integrated Example: Processing a Membership Payment

Consider a gym management system in which a receptionist registers a payment for a member.

The process involves the following participants:

| Participant | Responsibility |
|---|---|
| `receptionist` | Initiates the payment request. |
| `paymentUI` | Receives payment information and displays the result. |
| `paymentController` | Coordinates the process. |
| `membershipService` | Verifies the member's membership status. |
| `paymentGateway` | Authorizes the transaction. |
| `paymentRepository` | Stores the payment record. |
| `notificationService` | Notifies the member. |
| `accountingService` | Updates accounting information. |

### Communication structure

The objects are connected according to the communication relationships required by the payment process.

The receptionist communicates with the user interface, which forwards the request to the controller.

The controller interacts with the membership service, payment gateway, and payment repository. After successful processing, it can initiate independent communication with the notification and accounting services.

```mermaid
flowchart LR
    R["receptionist : Receptionist"]
    UI["paymentUI : PaymentUI"]
    PC["paymentController : PaymentController"]
    MS["membershipService : MembershipService"]
    PG["paymentGateway : PaymentGateway"]
    PR["paymentRepository : PaymentRepository"]
    NS["notificationService : NotificationService"]
    AS["accountingService : AccountingService"]

    R -->|"1: submitPayment()"| UI
    UI -->|"1.1: processPayment()"| PC
    PC -->|"1.1.1: validateMembership()"| MS
    PC -->|"1.1.2 [membershipActive]: authorizePayment()"| PG
    PC -->|"1.1.3 [paymentApproved]: savePayment()"| PR
    PC -->|"1.1.4a: notifyMember()"| NS
    PC -->|"1.1.4b: updateAccounting()"| AS
```

**Notation limitation:** Mermaid does not provide a dedicated UML communication-diagram syntax. The flowchart above is a conceptual visualization of the participant network and numbered messages, not a formally complete UML communication diagram. In a UML modeling tool, participants would use lifeline notation, and message arrows would be associated with the corresponding links.

### Message sequence

The interaction can be interpreted as follows:

| Sequence Expression | Message | Sender | Receiver | Condition |
|---|---|---|---|---|
| `1` | `submitPayment()` | Receptionist | Payment UI | None |
| `1.1` | `processPayment()` | Payment UI | Payment Controller | None |
| `1.1.1` | `validateMembership()` | Payment Controller | Membership Service | None |
| `1.1.2` | `authorizePayment()` | Payment Controller | Payment Gateway | Membership active |
| `1.1.3` | `savePayment()` | Payment Controller | Payment Repository | Payment approved |
| `1.1.4a` | `notifyMember()` | Payment Controller | Notification Service | Payment approved |
| `1.1.4b` | `updateAccounting()` | Payment Controller | Accounting Service | Payment approved |

The numbering establishes the relationship between the initial request and the messages exchanged during its processing.

The final two messages are identified as concurrent because they belong to different execution threads within the same nested interaction.

The example focuses on the successful payment path. A complete model would also need to account for unsuccessful authorization and inactive memberships when those alternatives are relevant to the purpose of the diagram.

### Interpretation of the collaboration

The payment controller occupies a central position in the communication structure because it coordinates the main processing operations.

However, it delegates specialized responsibilities to other objects.

The membership service is responsible for membership validation. The payment gateway handles transaction authorization. The repository handles persistence, while the notification and accounting services perform separate post-payment activities.

This separation makes the distribution of responsibilities visible.

It also allows the designer to evaluate whether the collaboration is appropriately structured or whether a participant has acquired excessive responsibilities.

## Relationship with Other UML Diagrams

Communication diagrams complement structural and behavioral diagrams by showing how system participants interact through their established relationships.

| Diagram | Main Concern | Relationship with Communication Diagrams |
|---|---|---|
| Class Diagram | Static structure and associations | Defines the classifiers, operations, and associations that support the collaboration. |
| Object Diagram | Instances and their relationships | Provides concrete examples of the participants and structural links. |
| Sequence Diagram | Chronological ordering of messages | Represents the same general interaction with greater emphasis on temporal order. |
| Use Case Diagram | System functionality and external goals | Identifies the use cases that may require detailed interaction modeling. |
| Activity Diagram | Workflow and control flow | Models the activities and decisions involved in a process. |
| Composite Structure Diagram | Internal structure and collaboration roles | Can describe the roles and connectors that define the collaboration's structure. |
| State Machine Diagram | States and transitions | Defines state-dependent behavior that may affect the messages exchanged. |

The class diagram is particularly important because it establishes the structural relationships and operations that support the collaboration.

The object diagram can provide an instance-level representation of the participants, while the sequence diagram can provide a more detailed chronological representation of the same interaction.

A composite structure diagram is especially relevant when the model requires an explicit representation of collaboration roles, connectors, and internal structural organization.

## Common Modeling Errors

| Error | Technical Explanation |
|---|---|
| Confusing communication diagrams with sequence diagrams | Both model interactions, but communication diagrams emphasize structural relationships rather than a vertical timeline. |
| Treating participants as abstract classes | Participants represent lifelines or roles involved in the interaction, not class definitions. |
| Omitting links | Communication diagrams should make the structural paths between communicating participants explicit. |
| Drawing messages without a valid communication path | Messages should be associated with the links through which the participants communicate. |
| Reversing message direction | The arrow must point toward the participant receiving the message. |
| Using arbitrary sequence numbers | Numbering must express the correct order and procedural nesting of messages. |
| Confusing nested numbering with simple chronology | Expressions such as `1.2.1` represent a nested interaction context, not merely another consecutive top-level event. |
| Misrepresenting concurrent messages | Messages should only be modeled as concurrent when the interaction permits independent execution. |
| Using guards incorrectly | A guard must express the condition under which the associated message is executed. |
| Confusing iteration with concurrency | `*` represents iteration, while `*||` specifies concurrent iteration. |
| Using communication diagrams for highly complex interactions | Extensive alternatives and combined fragments are generally clearer in sequence diagrams. |
| Confusing Collaboration with Communication Diagram | A Collaboration is a formal UML modeling element defining roles and connectors; a Communication Diagram represents an interaction between participants. |

## Guidelines for Constructing Communication Diagrams

A communication diagram should be developed from a clearly defined interaction scenario and its corresponding structural model.

1. Identify the specific behavior or use case being modeled. Establish its objective and the relevant system conditions.
2. Identify the participants required to accomplish that behavior. Include external actors and internal objects only when they contribute meaningfully to the collaboration.
3. Determine the responsibilities assigned to each participant. Avoid concentrating unrelated operations in a single object.
4. Establish the links between participants. These should represent valid communication relationships in the modeled structure.
5. Add messages along the corresponding links. Identify the sender, receiver, operation or signal, and relevant arguments.
6. Assign sequence expressions that accurately represent message ordering and procedural nesting.
7. Introduce guards, iterations, and concurrency notation when required by the behavior.
8. Verify that the interactions are consistent with the class model and the responsibilities assigned to each participant.
9. Review the diagram's layout. Place participants so that communication paths remain understandable and unnecessary line crossings are minimized.
10. Evaluate whether the interaction is sufficiently simple for a communication diagram. Use a sequence diagram when precise chronological ordering or complex interaction fragments are essential.

The primary objective is to make the communication structure and distribution of responsibilities explicit while preserving the behavioral order of the modeled interaction.

## Notation Reference

| Element                 | UML Representation                               | Meaning                                                                       |                    |                                                   |
| ----------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------- | ------------------ | ------------------------------------------------- |
| Participant             | Rectangle containing `instanceName : Classifier` | Represents a lifeline involved in the interaction.                            |                    |                                                   |
| Link                    | Solid line between participants                  | Represents a structural communication relationship.                           |                    |                                                   |
| Message                 | Directed arrow placed along a link               | Represents communication between participants.                                |                    |                                                   |
| Message label           | `1: operationName()`                             | Identifies the sequence expression and message.                               |                    |                                                   |
| Nested message          | `1.1: operationName()`                           | Represents a message within a nested interaction context.                     |                    |                                                   |
| Concurrent message      | `1.2a`, `1.2b`                                   | Identifies concurrent threads of control at the same nesting level.           |                    |                                                   |
| Guard                   | `[condition]`                                    | Specifies a condition for message execution.                                  |                    |                                                   |
| Sequential iteration    | `*[iterationClause]`                             | Represents repeated sequential message execution.                             |                    |                                                   |
| Concurrent iteration    | `*                                               |                                                                               | [iterationClause]` | Represents repeated concurrent message execution. |
| Interaction frame       | Frame labeled `sd`                               | Encloses and identifies an interaction.                                       |                    |                                                   |
| Collaboration role      | Named role within a Collaboration                | Defines the function performed by a participant in a collaborative structure. |                    |                                                   |
| Collaboration connector | Connector between collaboration roles            | Defines a communication relationship required by the collaboration.           |                    |                                                   |