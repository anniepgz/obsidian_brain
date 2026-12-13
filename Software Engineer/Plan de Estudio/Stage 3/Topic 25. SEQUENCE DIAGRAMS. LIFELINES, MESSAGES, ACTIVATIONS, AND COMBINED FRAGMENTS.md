## Fundamental Purpose and Conceptual Foundation

A **sequence diagram** is a UML interaction diagram that represents the exchange of messages between participants in a system, emphasizing the chronological order in which those interactions occur.

While class diagrams describe the static structure of a system, sequence diagrams describe how its elements collaborate to accomplish a particular behavior. They make explicit which participants communicate, what information they exchange, which operations are invoked, and how alternative or repetitive interactions are handled.

A sequence diagram generally models a particular scenario associated with a use case, operation, or system requirement. It does not attempt to describe every possible behavior of the system in a single representation. Instead, it focuses on a selected interaction and the possible execution paths relevant to it.

For example, consider the process of registering a membership payment in a gym management system. The process may involve a receptionist, a user interface, a payment controller, a membership service, a payment gateway, and a database. A sequence diagram can represent the communication between these participants, including successful payments, rejected transactions, and optional receipt generation.

### Organization of a sequence diagram

The fundamental reading convention is that **time progresses from top to bottom**.

Participants are arranged horizontally, while their lifelines extend vertically. Messages connect lifelines and establish the order of interactions.

```mermaid
sequenceDiagram
    actor User
    participant UI as User Interface
    participant S as System
    participant DB as Database

    User->>UI: Submit request
    UI->>S: processRequest()
    S->>DB: retrieveData()
    DB-->>S: Return data
    S-->>UI: Return result
    UI-->>User: Display response
```

The horizontal arrangement of participants does not establish a temporal relationship. Their relative positions are primarily organizational. The vertical arrangement of message occurrences communicates their ordering.

A sequence diagram therefore combines two complementary dimensions:

| Dimension | Meaning |
|---|---|
| Horizontal | Identifies participants and their communication relationships. |
| Vertical | Represents the ordering of events and interactions over time. |

The vertical distance between two messages should not automatically be interpreted as a measured duration. Unless timing constraints or observations are explicitly modeled, the diagram expresses relative ordering rather than precise elapsed time.

## Interactions and Their Components

An **Interaction** is the UML behavioral construct underlying a sequence diagram. It describes communication between participants through messages and the occurrence events associated with those messages.

Its principal elements include:

- **Lifelines:** Represent the participants involved in the interaction.
- **Messages:** Represent communication between participants.
- **Occurrence specifications:** Identify relevant events, such as sending and receiving a message.
- **Execution specifications:** Represent periods during which a participant performs an execution.
- **Interaction fragments:** Organize interaction behavior, including conditional, repetitive, and parallel behavior.

These elements are not independent decorative symbols. Together, they establish the behavioral structure of the modeled interaction.

## Lifelines

### Definition and purpose

A **lifeline** represents an individual participant in an interaction and specifies its involvement in the modeled behavior over time.

A participant may represent an object, an instance of a component, a part of a structured classifier, an actor, or another entity capable of participating in an interaction.

Each lifeline identifies a distinct participant. Two lifelines may represent instances of the same class, but they are not necessarily the same instance.

For example:

```text
member : Member
membership : Membership
paymentService : PaymentService
```

These labels identify three participants and their respective classifiers.

A lifeline does not represent a class in the abstract sense. It represents a particular participant playing a role in the interaction.

### Lifeline notation

A lifeline is represented by a rectangle at the top of the diagram, followed by a vertical dashed line.

The rectangle identifies the participant, while the dashed line represents its presence throughout the modeled interaction.

A common designation is:

`instanceName : Classifier`

Examples:

```text
member : Member
paymentController : PaymentController
database : PaymentRepository
: NotificationService
```

An anonymous participant can be represented by omitting its instance name while retaining its classifier.

An actor can also participate in a sequence diagram. Actors generally represent external entities interacting with the system, whereas object or component lifelines generally represent internal participants.

### Lifelines and object identity

The relationship between a lifeline and an object must be understood precisely.

A class diagram defines the classifiers and their structural characteristics. An object diagram represents particular instances of those classifiers. A sequence diagram uses lifelines to represent participants in a particular interaction.

For example, a lifeline labeled `paymentController : PaymentController` identifies a participant classified by `PaymentController`. It does not define the class itself or describe every instance of that class.

This distinction becomes important when multiple objects of the same classifier collaborate within the same interaction.

### Lifeline existence and destruction

A lifeline represents the participant's involvement in the modeled interaction. Its vertical extent must not be interpreted automatically as the complete lifetime of the corresponding object.

The interaction may begin after the object has already been created, and it may end before the object is destroyed.

When an interaction explicitly models the creation of an object, a create message can target the new participant's header. Its lifeline begins at the corresponding creation occurrence.

When an interaction models the destruction of an object, its lifeline terminates with an **X symbol**, called a destruction occurrence.

A destruction occurrence indicates that the represented participant ceases to exist within the modeled scenario. It is not simply the end of the participant's participation in a particular operation.

### State invariants on lifelines

A state invariant specifies a condition that must hold at a particular point during an interaction.

It is generally represented as a constraint placed on or near a lifeline.

For example:

```text
{payment.status = Approved}
```

This indicates that the payment must satisfy the specified condition at that point in the interaction.

State invariants are useful when a particular message or subsequent interaction depends on an established state. They can connect sequence modeling with the state-machine model of an object.

## Messages

### Definition and purpose

A **message** represents a communication between lifelines within an interaction.

It identifies the information or request transmitted from one participant to another. Depending on its type, a message may represent an operation invocation, an asynchronous communication, a signal, a reply, or an object creation or destruction event.

Messages are represented by horizontal arrows connecting lifelines.

The arrow's direction identifies the sender and receiver, while its label generally identifies the operation, signal, or information being communicated.

A conventional message label may contain:

```text
operationName(argument1, argument2)
```

For example:

```text
authorizePayment(paymentId, amount)
```

The message label can include arguments, return information, or other relevant details. The purpose is to describe the interaction at an appropriate level of abstraction, not necessarily reproduce the exact source-code syntax of a method call.

### Synchronous messages

A **synchronous message** represents a communication in which the sender waits for the invoked operation to complete before proceeding with the subsequent part of that interaction.

The receiving participant performs the requested operation, and control is eventually returned to the sender.

In standard UML notation, a synchronous call is represented by a solid line with a filled arrowhead.

Example:

```text
PaymentController -> PaymentGateway:
    authorizePayment(amount)
```

The controller invokes the operation and waits for its response before continuing.

This type of interaction is appropriate when the result of the invoked operation is required before the sender can perform its next relevant step.

A synchronous call does not imply that the operation is instantaneous. The receiver may perform several internal operations before returning control.

### Asynchronous messages

An **asynchronous message** represents communication in which the sender does not wait for the receiving participant to complete its processing before continuing.

The sender transmits the message and can proceed independently of the receiver's subsequent behavior.

In standard UML notation, an asynchronous message is represented by a solid line with an open arrowhead.

Example:

```text
PaymentController -> NotificationService:
    notifyPaymentCompleted(paymentId)
```

The controller sends a notification request without requiring the notification service to complete the operation before the controller continues.

Asynchronous communication is useful for modeling notifications, event distribution, background processing, messaging systems, and other interactions in which immediate completion is not required.

A related concept is the **signal message**, which represents the asynchronous sending of a signal rather than an operation call. UML distinguishes asynchronous operation calls and signal transmissions through their message semantics.

### Reply messages

A **reply message** represents the return of information or control following a previous synchronous call.

It is conventionally represented by a dashed line with an open arrowhead, directed from the receiver back toward the original sender.

For example:

```text
PaymentController -> PaymentGateway:
    authorizePayment(amount)

PaymentGateway --> PaymentController:
    authorizationResult
```

The first message invokes the operation. The second communicates its result.

A reply may contain a returned value, an acknowledgment, or other information required by the caller.

An explicit reply message is not mandatory in every sequence diagram. It may be omitted when the result is obvious or when including it would unnecessarily complicate the diagram.

However, when the returned information is relevant to the interaction's logic, representing it explicitly improves clarity.

### Self-messages

A **self-message** represents an interaction in which a participant sends a message to itself.

This notation can represent an internal operation, a recursive invocation, or a processing step that is relevant to the modeled interaction.

For example:

```text
PaymentController -> PaymentController:
    validatePaymentData()
```

A self-message is particularly useful when an internal operation influences the subsequent communication with other participants.

It should not be used to represent every internal instruction executed by an object. Sequence diagrams are intended to communicate relevant interactions, not reproduce the complete internal implementation of every participant.

### Create and destroy messages

A create message models the creation of a participant during an interaction.

The message is directed toward the lifeline header of the newly created participant rather than toward an already existing vertical lifeline.

For example, a controller may create a receipt-generation object after a payment is accepted.

A destroy message models the destruction of a participant. Its receiving end is associated with the destruction occurrence, represented by an X at the end of the lifeline.

These messages are relevant when object creation or termination is an important part of the scenario.

### Comparison of message types

| Message type | Standard UML notation | Behavioral meaning |
|---|---|---|
| Synchronous call | Solid line, filled arrowhead | Sender waits for the invoked operation to complete. |
| Asynchronous call | Solid line, open arrowhead | Sender continues without waiting for completion. |
| Signal | Solid line, open arrowhead | Asynchronous transmission of a signal. |
| Reply | Dashed line, open arrowhead | Returns information or control to the caller. |
| Self-message | Arrow returning to the same lifeline | Represents an internal or recursive invocation. |
| Create message | Message directed to a new lifeline header | Creates a participant within the interaction. |
| Destroy message | Message terminating at an X | Models the destruction of a participant. |

The distinction between synchronous and asynchronous communication is behavioral, not merely visual. Choosing the wrong message type can produce an incorrect representation of the dependencies between system components.

## Occurrence Specifications and Message Ordering

Messages are associated with events that represent their sending and receiving occurrences.

A message therefore has two relevant endpoints:

- The **send occurrence**, which identifies when the message is sent.
- The **receive occurrence**, which identifies when the message is received.

These occurrences contribute to the ordering of events within the interaction.

The vertical arrangement of messages communicates the relative order of their occurrences. For example, if a participant sends a request and subsequently receives a response, the sending occurrence precedes the receiving occurrence of the corresponding reply.

However, event ordering in UML is more precise than simply reading arrows from top to bottom.

The interaction model establishes ordering relationships between occurrences. Events on the same lifeline have an established sequence, while messages also establish ordering between their send and receive occurrences.

When different participants are involved, events may be only partially ordered. This distinction becomes especially important when modeling parallel interactions.

The diagram therefore does not necessarily define a single total ordering of every event. Some occurrences can remain unordered relative to one another, allowing different valid execution sequences.

## Activations and Execution Specifications

### Definition and purpose

An **activation**, commonly referred to as an execution specification, represents a period during which a participant is executing behavior within an interaction.

It is represented by a narrow vertical rectangle placed over the participant's lifeline.

An activation begins when the participant starts executing the corresponding behavior and ends when that execution finishes.

For example, when a controller receives a synchronous request to process a payment, an activation may be shown on its lifeline for the period during which it performs that operation.

```mermaid
sequenceDiagram
    participant UI as Payment UI
    participant PC as Payment Controller
    participant PG as Payment Gateway

    UI->>PC: processPayment()
    activate PC
    PC->>PG: authorizePayment()
    activate PG
    PG-->>PC: authorizationResult
    deactivate PG
    PC-->>UI: paymentResult
    deactivate PC
```

The narrow rectangles represent the periods of execution associated with the participants.

### Activation notation and semantics

An activation is drawn as a thin rectangle over a lifeline. Its vertical position identifies the beginning and end of the modeled execution.

It is important to distinguish three related concepts:

| Element | Meaning |
|---|---|
| Lifeline | Represents the participant's presence in the interaction. |
| Activation | Represents an execution period on that participant's lifeline. |
| Message | Represents communication between participants. |

A participant can exist throughout an interaction while performing several separate activations.

Consequently, the lifeline and activation are not interchangeable. A lifeline represents participation, whereas an activation represents the execution of behavior.

### Nested activations

Nested activations occur when an executing participant invokes another operation that results in an additional execution context.

Consider a controller that invokes a service, which subsequently invokes a repository.

The controller remains active while waiting for the service. The service becomes active when it receives the call, and the repository becomes active when the service invokes it.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant C as Controller
    participant S as Service
    participant R as Repository

    UI->>C: executeRequest()
    activate C
    C->>S: processRequest()
    activate S
    S->>R: retrieveData()
    activate R
    R-->>S: data
    deactivate R
    S-->>C: result
    deactivate S
    C-->>UI: response
    deactivate C
```

This representation makes the dependency between nested operations visible.

The controller's activation encompasses the service invocation, while the service's activation encompasses the repository invocation.

### Self-invocation and recursive activation

A participant may invoke one of its own operations while already executing another operation.

This can create a nested activation on the same lifeline.

For example:

```text
PaymentController:
    processPayment()
        validatePayment()
            validateAmount()
```

A sequence diagram may represent these operations using self-messages and nested execution specifications.

Recursive operations follow the same general principle: each invocation can establish an additional execution context.

### What activations do not represent

An activation should not be interpreted as a precise measurement of CPU utilization or elapsed execution time.

Its primary purpose is to represent execution within the interaction model.

The length of an activation rectangle is generally determined by the diagram's layout and the relative position of relevant occurrences. Unless explicit time or duration constraints are added, its visual length does not establish a quantitative execution duration.

Similarly, an activation does not necessarily correspond directly to a thread, process, or operating-system task. Such implementation details require additional modeling information.

## Combined Fragments

### Definition and purpose

A **CombinedFragment** is a UML construct used to organize interaction fragments according to a specified interaction operator.

Combined fragments allow a sequence diagram to represent behavior that cannot be adequately described by a simple linear series of messages.

They provide a formal way to model:

- Alternative execution paths.
- Optional interactions.
- Repetitive behavior.
- Parallel interactions.
- Conditional interruption of an interaction.
- Constraints on the ordering of messages.

A combined fragment is represented by a rectangular frame enclosing the relevant interaction. Its upper-left corner contains an operator label identifying the type of behavior being modeled.

For example:

```text
+----------------------------------+
| alt                              |
| [paymentApproved]                |
|                                  |
| Controller -> Database: save()   |
|----------------------------------|
| [paymentRejected]                |
|                                  |
| Controller -> UI: showError()    |
+----------------------------------+
```

The horizontal divider separates the operands of the fragment.

Each **interaction operand** represents a portion of the interaction governed by the combined fragment's operator.

### Guards and interaction operands

A guard is a condition that determines whether an interaction operand is applicable.

It is written inside square brackets:

```text
[paymentApproved]
[attempts < maximumAttempts]
[receiptRequested]
[else]
```

Guards express logical conditions rather than implementation instructions.

A guard should represent the condition under which a particular behavior is valid. It should not be used as a substitute for describing the actual interaction.

For example, `[paymentApproved]` determines whether the successful-payment operand applies, while the messages inside that operand describe what the participants do after approval.

### Alternative fragment — `alt`

The `alt` operator represents alternative interaction paths.

It is conceptually similar to an `if/else` decision in conventional programming, although its purpose is to specify alternative interaction behavior rather than a particular source-code construct.

An `alt` fragment contains multiple operands, each associated with a guard.

At most one operand is selected for a given execution of the alternative fragment.

Consider payment authorization:

```mermaid
sequenceDiagram
    participant C as Payment Controller
    participant PG as Payment Gateway
    participant UI as Payment UI

    C->>PG: authorizePayment(amount)
    PG-->>C: authorizationResult

    alt payment approved
        C->>UI: showConfirmation()
    else payment rejected
        C->>UI: showDeclinedMessage()
    end
```

The diagram expresses two possible interaction paths.

When the payment is approved, the confirmation behavior is executed. When the payment is rejected, the alternative behavior is executed.

The `alt` operator is useful whenever a system must choose between different interactions according to a condition.

### Optional fragment — `opt`

The `opt` operator represents an optional interaction.

Its operand is executed only when the associated guard is satisfied. Otherwise, the interaction proceeds without executing the contents of the fragment.

Conceptually, `opt` is equivalent to an alternative fragment containing one conditional operand and an implicit empty alternative.

For example, a receipt may be generated only when the customer requests one.

```mermaid
sequenceDiagram
    participant C as Payment Controller
    participant R as Receipt Service

    C->>C: completePayment()

    opt receiptRequested
        C->>R: generateReceipt()
        activate R
        R-->>C: receipt
        deactivate R
    end
```

The payment operation is completed independently of the optional receipt-generation interaction.

An optional fragment should not be confused with an alternative fragment. `opt` represents whether an interaction occurs, whereas `alt` represents a choice among alternative interaction paths.

### Loop fragment — `loop`

The `loop` operator represents repetitive interaction behavior.

It allows an operand to be executed repeatedly according to a specified condition or iteration constraint.

A loop can represent a process that continues until a condition is satisfied, a maximum number of attempts is reached, or a collection of elements has been processed.

For example, a payment process may allow a limited number of authorization attempts.

```mermaid
sequenceDiagram
    participant UI as Payment UI
    participant C as Payment Controller
    participant PG as Payment Gateway

    loop attempts remain and payment is pending
        UI->>C: submitPaymentData()
        C->>PG: authorizePayment()
        PG-->>C: authorizationResult
        C->>C: updateAttemptStatus()
    end
```

The loop guard expresses the condition under which another iteration may occur.

UML also permits minimum and maximum iteration constraints to be represented.

A loop can therefore express both conditional repetition and bounded repetition.

For example:

```text
loop (1,3) [attempts remain]
```

This represents a loop with a minimum of one iteration and a maximum of three iterations, subject to the specified condition.

The loop operand represents the behavior repeated by the fragment. Its messages are not independent executions merely because they appear inside a rectangular frame.

### Parallel fragment — `par`

The `par` operator represents parallel interaction behavior.

It is used when multiple interaction operands may execute in parallel rather than being constrained to one fixed sequential order.

For example, after a successful payment, the system may notify the member and update an accounting subsystem as independent activities.

```mermaid
sequenceDiagram
    participant C as Payment Controller
    participant N as Notification Service
    participant A as Accounting Service

    par notify member
        C-)N: sendPaymentNotification()
    and update accounting
        C->>A: recordPayment()
        A-->>C: confirmation
    end
```

The two operands represent independent interaction paths.

Their internal ordering is preserved, but the events belonging to different operands may be interleaved.

This distinction is fundamental: **parallel interaction does not necessarily mean that all messages occur at precisely the same instant.**

It means that the model does not impose a single sequential ordering between the different operands beyond the constraints already established by the interaction.

A `par` fragment should therefore be used when the system's behavior genuinely permits independent or concurrent interactions.

It should not be used simply because two operations are conceptually related or because they appear close together in the diagram.

### Break fragment — `break`

The `break` operator represents an interaction path that interrupts the remaining behavior of the enclosing interaction when its guard is satisfied.

It is particularly useful for modeling exceptional situations, cancellations, and conditions that terminate the normal execution path.

For example, suppose an authorization process detects a blocked account. The system may terminate the remaining payment-processing interaction and return an error.

```text
+------------------------------------------+
| break [accountBlocked]                   |
|                                          |
| Controller -> UI: rejectPayment()        |
| Controller -> Controller: stopProcess()  |
+------------------------------------------+
```

When the break operand is selected, its interaction replaces the remaining behavior of the enclosing interaction for the relevant covered lifelines.

This is more specific than simply representing an alternative response: it models an interruption of the surrounding interaction.

### Critical fragment — `critical`

The `critical` operator identifies a region of interaction that must be treated as indivisible with respect to other events on the covered lifelines.

It is useful when certain operations must not be interleaved with competing interactions during a particular part of the modeled behavior.

For example, a critical region may represent a coordinated operation in which a balance is checked and a corresponding update is performed without an intervening conflicting interaction on the relevant lifelines.

However, a critical fragment should not automatically be interpreted as a database transaction, a mutex, or a specific locking mechanism. It expresses an interaction-ordering constraint, not a particular implementation technique.

### Additional interaction operators

UML provides several other operators for more specialized interaction modeling.

| Operator | Purpose |
|---|---|
| `strict` | Enforces strict sequential ordering between the operands. |
| `seq` | Represents weak sequencing, allowing certain interleavings between events on different lifelines. |
| `neg` | Identifies an interaction fragment representing behavior considered invalid. |
| `assert` | Specifies that the represented interaction is the required behavior for the relevant situation. |
| `ignore` | Indicates that specified messages are irrelevant to the interaction being considered. |
| `consider` | Identifies messages that are relevant to the interaction while other messages may be disregarded. |

These operators are less frequently used in introductory sequence models, but they are part of the UML interaction framework.

Their inclusion is useful when a model must specify more precise constraints than ordinary alternatives, optional behavior, loops, or parallel interactions can express.

## Comparison of Combined Fragment Operators

The most commonly used operators can be distinguished by the behavioral question they address.

| Operator | Main question | Modeling meaning |
|---|---|---|
| `alt` | Which interaction path is selected? | One alternative operand is chosen. |
| `opt` | Does this interaction occur? | The operand executes conditionally. |
| `loop` | Does this interaction repeat? | The operand executes according to iteration constraints. |
| `par` | Can these interactions proceed independently? | Operands may execute in parallel or interleave. |
| `break` | Does this condition interrupt the enclosing interaction? | The break operand replaces the remaining enclosing behavior. |
| `critical` | Must this interaction region avoid certain interleavings? | The region is treated as indivisible for its covered lifelines. |

The selection of an operator should be determined by the actual behavior being modeled.

Using `alt` to represent repetition, for example, would obscure the model's meaning. Likewise, using `par` for operations that must occur in a strict order would introduce an incorrect behavioral interpretation.

## Nested Combined Fragments

Combined fragments can be nested when a scenario contains multiple layers of conditional or repetitive behavior.

For example, a payment interaction may contain:

1. An alternative between an active and inactive membership.
2. A loop for repeated authorization attempts.
3. An alternative between approved and rejected authorization.
4. An optional receipt-generation interaction after successful payment.

These constructs can be represented within the appropriate enclosing fragments.

Nesting allows the model to express complex behavior without duplicating entire sequences for every possible condition.

However, excessive nesting reduces readability. Each fragment should represent a meaningful behavioral condition, and the model should remain understandable without requiring the reader to reconstruct an unnecessarily complicated hierarchy.

## Integrated Example: Processing a Membership Payment

Consider a gym management system in which a receptionist registers a payment for an existing membership.

The process involves the following participants:

| Participant | Responsibility |
|---|---|
| Receptionist | Initiates the payment process. |
| Payment UI | Receives payment information and displays the result. |
| Payment Controller | Coordinates the payment workflow. |
| Membership Service | Verifies the membership's validity. |
| Payment Gateway | Authorizes the transaction. |
| Payment Repository | Persists the payment record. |
| Notification Service | Sends a notification to the member. |
| Accounting Service | Updates accounting information. |
| Receipt Service | Generates the payment receipt. |

### Interaction sequence

The process begins when the receptionist submits payment information.

The controller validates the membership before attempting authorization. If the membership is inactive, the operation is rejected.

If the membership is active, the system attempts authorization while the configured retry conditions remain satisfied.

After authorization, the system follows one of two alternatives. An approved payment is persisted and produces the corresponding post-payment interactions. A rejected payment produces an error response.

After successful persistence, the system can update accounting information and notify the member independently. Receipt generation is optional and depends on whether a receipt was requested.

```mermaid
sequenceDiagram
    actor R as Receptionist
    participant UI as Payment UI
    participant C as Payment Controller
    participant MS as Membership Service
    participant PG as Payment Gateway
    participant DB as Payment Repository
    participant NS as Notification Service
    participant AS as Accounting Service
    participant RS as Receipt Service

    R->>UI: submitPayment(memberId, amount)
    UI->>C: processPayment(memberId, amount)
    activate C

    C->>MS: validateMembership(memberId)
    activate MS
    MS-->>C: membershipStatus
    deactivate MS

    alt membership is active
        loop attempts remain and payment is pending
            C->>PG: authorizePayment(amount)
            activate PG
            PG-->>C: authorizationResult
            deactivate PG
            C->>C: updateAttemptState()
        end

        alt payment is approved
            C->>DB: savePayment(payment)
            activate DB
            DB-->>C: paymentId
            deactivate DB

            par notify member
                C-)NS: notifyPaymentCompleted(paymentId)
            and update accounting
                C->>AS: recordPayment(paymentId)
                activate AS
                AS-->>C: accountingUpdated
                deactivate AS
            end

            opt receipt was requested
                C->>RS: generateReceipt(paymentId)
                activate RS
                RS-->>C: receipt
                deactivate RS
            end

            C-->>UI: paymentAccepted(paymentId)

        else authorization failed
            C-->>UI: paymentRejected(reason)
        end

    else membership is inactive
        C-->>UI: rejectPayment("Inactive membership")
    end

    deactivate C
    UI-->>R: displayPaymentResult()
```

### Analysis of the model

The diagram demonstrates how the main UML sequence-diagram concepts cooperate within one interaction.

**Lifelines** identify the participants responsible for each part of the process. The controller coordinates the interaction, while the membership service, payment gateway, repository, and other services perform specialized responsibilities.

**Messages** express the communication between these participants. Synchronous calls are used when the controller requires a result before proceeding, while the notification is modeled as asynchronous communication.

**Activations** show the execution periods of the controller and supporting services. Nested executions make it possible to distinguish the controller's processing from the work performed by other participants.

**The `alt` fragments** represent the different outcomes of membership validation and payment authorization. These conditions determine which interaction path is followed.

**The `loop` fragment** represents repeated authorization attempts while the payment remains pending and attempts are available.

**The `par` fragment** represents independent post-payment activities. Notification and accounting updates are modeled as parallel interaction operands rather than as a mandatory sequence in which one must finish before the other starts.

**The `opt` fragment** represents receipt generation, which only occurs when the receipt-request condition is satisfied.

The model therefore describes a significant business process without having to represent every internal instruction of the payment controller or the implementation details of the external services.

## Relationship with Other UML Diagrams

Sequence diagrams complement structural and behavioral UML models.

| Diagram | Main Concern | Relationship with Sequence Diagrams |
|---|---|---|
| Use Case Diagram | Functional requirements and system goals | Identifies the use cases whose interactions may be detailed through sequence diagrams. |
| Class Diagram | Static structure and classifier relationships | Defines the classes, operations, and associations that provide structural context for the interaction. |
| Object Diagram | Particular instances and their relationships | Can provide concrete examples of the participants involved in the interaction. |
| Activity Diagram | Control flow and workflow | Represents activities and decisions at a process-oriented level. |
| State Machine Diagram | States and transitions of an object | Defines state-dependent behavior that may constrain the messages in a sequence diagram. |
| Communication Diagram | Interactions organized around participant relationships | Presents similar interaction information while emphasizing structural links and message numbering. |

A class diagram may define a `PaymentController` with an operation called `processPayment()`. A sequence diagram can then illustrate how that operation collaborates with other participants to accomplish its responsibility.

The structural and behavioral models should remain consistent. Messages should correspond to plausible operations, signals, or other modeled communication mechanisms, and the participants should have meaningful roles in the interaction.

## Sequence Diagrams and System Behavior

Sequence diagrams describe interactions rather than the complete internal logic of the system.

They are particularly useful for analyzing the distribution of responsibilities between components.

A well-designed sequence diagram should help answer questions such as:

- Which participant initiates the interaction?
- Which component is responsible for processing a particular request?
- What information must be transmitted between components?
- Which operations require a synchronous response?
- Which interactions can occur asynchronously?
- What conditions determine the execution path?
- Which interactions repeat, and under what constraints?
- Which operations can proceed independently?

These questions make sequence diagrams useful during requirements analysis, architectural design, detailed design, and software testing.

They can also expose design problems. For example, a controller that performs every operation itself may indicate excessive responsibility concentration. Similarly, multiple unnecessary calls between components may reveal excessive coupling or an inefficient interaction structure.

## Common Modeling Errors

| Error | Technical Explanation |
|---|---|
| Treating lifelines as classes | Lifelines represent participants in an interaction, not abstract classifier definitions. |
| Confusing lifelines with activations | A lifeline represents participation; an activation represents execution. |
| Using the wrong message type | Synchronous and asynchronous communication have different behavioral semantics. |
| Treating replies as new requests | A reply communicates the result of a previous call rather than introducing an independent request. |
| Omitting relevant conditions | Alternative behavior must be represented with guards when the interaction depends on different outcomes. |
| Using `opt` for mutually exclusive alternatives | Optional behavior and alternative behavior have different meanings. |
| Using `alt` to represent iteration | Repeated interactions should be modeled using `loop`. |
| Treating `par` as strict simultaneous execution | Parallel operands permit interleaving; the fragment does not establish precise physical simultaneity. |
| Using activations as execution-time measurements | Activation length does not establish quantitative duration unless timing information is explicitly modeled. |
| Overloading the diagram with implementation details | A sequence diagram should emphasize relevant interactions rather than reproduce every internal instruction. |
| Introducing impossible message ordering | The interaction must preserve the dependencies and ordering constraints required by the modeled behavior. |
| Using too many nested fragments | Excessive nesting makes the interaction difficult to interpret and maintain. |

## Guidelines for Constructing Sequence Diagrams

A sequence diagram should be developed from a clearly defined interaction scenario.

1. Identify the use case, operation, or requirement being modeled. Establish the starting condition and the expected outcome.
2. Identify the participants required to realize the interaction. Include only those that contribute meaningfully to the scenario.
3. Arrange lifelines according to their responsibilities and communication relationships. External actors are commonly placed toward the left, followed by user-interface and internal system participants.
4. Add messages in their logical order. Identify the sender, receiver, operation or signal, and relevant arguments.
5. Choose the correct message semantics. Distinguish synchronous calls, asynchronous messages, and replies according to the behavior being modeled.
6. Add activations where they help explain the execution responsibilities and nested calls between participants.
7. Introduce combined fragments when the interaction contains meaningful alternatives, optional behavior, repetition, or parallel execution.
8. Check the guards and interaction constraints. Each alternative and loop condition should correspond to a valid system requirement or design rule.
9. Verify consistency with the class diagram and other system models. The messages, participant responsibilities, and operation names should be structurally plausible.
10. Simplify the final diagram without removing behavior necessary to understand the scenario.

The purpose of a sequence diagram is to make interaction behavior explicit. It should provide enough detail to explain how the system accomplishes a particular responsibility without becoming a low-level representation of the implementation.

## Notation Reference

| Element | UML Notation | Meaning |
|---|---|---|
| Lifeline | Participant rectangle with vertical dashed line | Represents an individual participant in the interaction. |
| Synchronous message | Solid line with filled arrowhead | Invokes an operation and waits for completion. |
| Asynchronous message | Solid line with open arrowhead | Sends a message without waiting for completion. |
| Reply message | Dashed line with open arrowhead | Returns information or control to the caller. |
| Self-message | Arrow returning to the same lifeline | Represents an internal or recursive invocation. |
| Activation | Narrow vertical rectangle over a lifeline | Represents an execution specification. |
| Destruction occurrence | X at the end of a lifeline | Represents the destruction of the participant. |
| Guard | `[condition]` | Defines a condition governing an interaction operand. |
| Alternative fragment | `alt` | Selects between alternative interaction paths. |
| Optional fragment | `opt` | Represents behavior that may or may not occur. |
| Loop fragment | `loop` | Represents repeated interaction behavior. |
| Parallel fragment | `par` | Represents parallel interaction operands. |
| Break fragment | `break` | Represents conditional interruption of the enclosing interaction. |
| Critical fragment | `critical` | Identifies an interaction region protected from certain interleavings. |
| Interaction reference | `ref` | References another interaction for reuse. |
