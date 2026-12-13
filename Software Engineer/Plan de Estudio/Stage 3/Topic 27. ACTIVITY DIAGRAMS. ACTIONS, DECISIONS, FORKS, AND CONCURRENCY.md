## Fundamental Purpose and Conceptual Foundation

An **activity diagram** is a UML behavioral diagram used to represent the flow of activities, decisions, and concurrent operations involved in a process or system behavior.

It describes how work progresses from an initial condition toward one or more possible outcomes. Unlike sequence diagrams, which emphasize communication between participants, activity diagrams focus on the organization and execution of behavior.

They are particularly useful for modeling business processes, algorithms, workflows, use case scenarios, and the internal logic of system operations.

For example, a gym management system may require several activities to register a membership payment:

- Receive the payment information.
- Validate the member's membership.
- Verify the payment details.
- Authorize the transaction.
- Record the payment.
- Update the membership.
- Generate a receipt.

Some activities must occur sequentially, while others can proceed independently. Decisions determine which path is followed, and synchronization elements coordinate operations that execute concurrently.

### Activity diagrams as behavioral models

An activity diagram represents an `Activity`, which is a UML behavior defined through the coordination of subordinate units using control and data flows.

Its structure consists of **ActivityNodes**, connected by **ActivityEdges**.

There are three fundamental categories of activity nodes:

| Node Category | Purpose | Examples |
|---|---|---|
| Executable nodes | Perform the actual behavior of the activity. | Actions and other executable behaviors. |
| Control nodes | Coordinate the progression of tokens through the activity. | Decisions, merges, forks, joins, and final nodes. |
| Object nodes | Represent data or objects flowing between activity nodes. | Input pins, output pins, and object nodes. |

Activity edges establish the directed paths through which tokens travel between nodes.

The interaction between nodes and edges determines when an action can execute, which data it receives, and how the activity progresses.

### Token-flow semantics

UML uses the concept of **tokens** to describe the execution of activities.

Tokens are conceptual elements used to specify the movement of control and data through an activity. They do not normally appear as explicit objects in the diagram.

Two fundamental types are relevant:

**Control tokens:** Represent the permission or availability to execute behavior. They do not carry application data.

**Object tokens:** Carry values or object references through object flows. They represent the data required by actions or produced as a result of their execution.

For example, when a payment-validation action completes, it may produce a control token allowing the next action to execute and an object token containing the validation result.

The distinction between these tokens is essential:

- Control flow determines the progression of execution.
- Object flow determines the movement of information.

The activity diagram therefore describes both the coordination of behavior and the movement of data.

## Actions

### Definition and purpose

An **Action** is a fundamental unit of executable behavior within an activity.

It represents a specific operation or transformation performed by the modeled system. An action may manipulate data, invoke another operation, execute another behavior, create or destroy objects, or interact with external entities.

An action is considered a single unit from the perspective of the activity containing it, even when its internal behavior is complex.

For example, an activity diagram may contain an action named `Process Payment`. Its internal implementation could involve several operations, validations, and interactions with external services, but those details do not necessarily need to be represented in the same diagram.

This abstraction allows activity diagrams to describe processes at different levels of detail.

### Action notation

An action is represented by a rectangle with rounded corners containing its name.

A common naming convention is to use a verb followed by an object or target:

```text
Validate Membership
Register Payment
Calculate Monthly Fee
Generate Receipt
Update Member Record
```

This convention emphasizes that an action represents something being performed rather than an entity or a static condition.

In an activity diagram, actions are connected through directed activity edges.

```mermaid
flowchart TD
    A([Initial Node]) --> B([Receive Payment])
    B --> C([Validate Membership])
    C --> D([Authorize Payment])
    D --> E([Register Payment])
    E --> F([Generate Receipt])
    F --> G(((Activity Final)))
```

Each action represents a distinct behavioral responsibility. The arrows establish the order in which the actions become eligible for execution.

### Action execution

An action does not execute merely because it appears after another action in the diagram.

Its execution depends on the availability of the required control and object tokens.

For an action with incoming control flows, the required control tokens must be available before execution can begin. Its input pins must also receive the necessary input values, according to their multiplicity requirements.

When the action completes, it offers control tokens on its outgoing control flows and may provide object tokens through its output pins.

This mechanism establishes the dependencies between actions.

For example, `Register Payment` cannot execute successfully if the required payment information has not been supplied or if the previous validation process has not established the necessary conditions.

### Types of actions

UML defines different specialized actions according to the behavior they perform.

| Action Type | Purpose | Example |
|---|---|---|
| Opaque Action | Represents behavior specified through an implementation-dependent textual body. | `CalculateLateFee` |
| Call Operation Action | Invokes an operation defined by a classifier. | `member.updateStatus()` |
| Call Behavior Action | Invokes another behavior, such as an activity. | `ProcessMembershipRenewal` |
| Send Signal Action | Sends a signal to another participant. | `NotifyMember` |
| Accept Event Action | Waits for and accepts an event. | `ReceivePaymentConfirmation` |
| Create Object Action | Creates an instance of a classifier. | Create a new `Payment` object. |
| Destroy Object Action | Destroys an existing object. | Remove an obsolete temporary object. |
| Read Structural Feature Action | Retrieves the value of a structural feature. | Read a member's membership status. |
| Write Structural Feature Action | Modifies the value of a structural feature. | Update a membership's expiration date. |

These specialized actions provide more precise descriptions when the model requires them. In higher-level business process models, a general action notation is often sufficient.

### Actions versus activities

An action and an activity are related but distinct UML concepts.

An **Activity** represents an overall behavior composed of coordinated nodes and flows.

An **Action** represents one executable unit contained within that behavior.

For example:

```text
Activity: Process Membership Payment

    Action: Validate Membership
    Action: Verify Payment Details
    Action: Authorize Transaction
    Action: Register Payment
    Action: Update Membership
```

The activity organizes the process, whereas its actions describe the subordinate behaviors required to complete it.

An action may also invoke another activity. This allows a complex behavior to be decomposed into smaller models without representing every internal operation in one diagram.

## Control Flow and Object Flow

Activity diagrams use activity edges to establish connections between nodes.

Although both types of flow are represented through directed edges, their semantics are different.

### Control flow

A **ControlFlow** establishes the progression of execution between activity nodes.

It represents the availability of control tokens rather than the transfer of application data.

For example:

```text
Validate Membership
        |
        v
Authorize Payment
```

The control flow indicates that the authorization action becomes eligible after the preceding validation behavior completes and the required control token becomes available.

Control flows can connect executable nodes and control nodes, allowing the diagram to represent sequential and conditional behavior.

### Object flow

An **ObjectFlow** represents the movement of data or objects between activity nodes.

It carries object tokens rather than merely indicating that an action may execute.

For example:

```text
Retrieve Membership
        |
        | Membership
        v
Validate Membership
```

The object flow transfers the membership information required by the validation action.

Object flows are particularly useful when the information produced by one action becomes the input of another.

### Input and output pins

An action can contain specialized object nodes called **Pins** to represent its inputs and outputs.

An `InputPin` receives values required by an action, whereas an `OutputPin` represents values produced by its execution.

Pins are conventionally represented as small rectangles attached to the action boundary.

A simplified example is:

```text
+------------------------------------+
| Validate Membership                |
|                                    |
| Membership                         |
|                                    |
+------------------------------------+
```

The input pin provides the membership object required for validation.

An output pin might provide a Boolean result or another object describing the validation outcome.

The actual UML notation positions the pins at the appropriate sides of the action and connects them through object flows.

### Comparison of control and object flows

| Aspect | Control Flow | Object Flow |
|---|---|---|
| Token type | Control token | Object token |
| Main purpose | Coordinate execution | Transfer data or objects |
| Carries application data | No | Yes |
| Typical use | Establish action ordering | Supply action inputs and outputs |
| Example | Validation completes before authorization. | Membership information is passed to validation. |

An action can participate in both types of flow simultaneously.

For example, `Register Payment` may receive a control token indicating that authorization succeeded and an object token containing the authorized transaction.

Both conditions contribute to the action's execution.

## Decisions and Alternative Paths

### Decision nodes

A **DecisionNode** is a control node that selects an outgoing activity edge according to specified conditions.

It introduces conditional branching into an activity.

A decision node is represented by a diamond-shaped symbol. It normally has one incoming edge and multiple outgoing edges, each potentially associated with a guard condition.

The guards determine which outgoing path is eligible for the token.

For example, after validating a membership, the system may determine whether the membership is active:

```text
                    Membership Active?
                           ◇
                         /   \
             [Yes]      /     \      [No]
                       /       \
               Process Payment  Reject Payment
```

The two possible paths represent alternative outcomes of the same decision.

### Guards

A **guard** is a Boolean condition associated with an activity edge.

It determines whether a token can traverse that edge.

Guards are written inside square brackets:

```text
[membershipActive]
[paymentApproved]
[amount > 0]
[attemptsRemaining]
```

For example:

```mermaid
flowchart TD
    A([Validate Membership]) --> D{Membership active?}
    D -- "[Yes]" --> B([Authorize Payment])
    D -- "[No]" --> C([Reject Payment])
```

The decision node evaluates the conditions associated with its outgoing edges and routes the token according to the applicable guard.

An important modeling principle is that guards should be designed so that the intended execution path is unambiguous.

For mutually exclusive business conditions, exactly one guard should normally be satisfied for each possible input.

UML does not establish priority based on the visual order of outgoing edges. A diagram should therefore never rely on the assumption that the uppermost or leftmost branch is evaluated first.

### The `else` guard

UML provides a predefined guard named `[else]`.

It represents the default outgoing path when none of the other guards is satisfied.

For example:

```text
                  Payment Approved?
                         ◇
                       /   \
           [approved] /     \ [else]
                     /       \
             Register Payment
                              |
                       Reject Payment
```

At most one outgoing edge from a decision node may use the `[else]` guard.

Using it is especially useful when the model must explicitly represent the default or exceptional outcome.

### Decision input

A decision node may also use an additional input to evaluate its outgoing guards.

UML provides the concepts of:

- **Decision input behavior:** A behavior whose output is used when evaluating the outgoing guards.
- **Decision input flow:** An additional incoming object flow that supplies a value used in the evaluation.

These mechanisms are useful when the decision depends on a calculated or externally supplied value rather than a simple Boolean condition.

For example, the system may calculate a payment classification and use that result to select the appropriate processing path.

They are not necessary for ordinary decision nodes, but they are part of the formal UML decision model.

## Merge Nodes

A **MergeNode** brings together multiple alternative activity flows into a single outgoing flow.

It is represented by the same diamond-shaped notation used for decision nodes, but its structure and purpose are different.

A merge node normally has multiple incoming edges and one outgoing edge.

For example, two alternative conditions may lead to the same subsequent action:

```mermaid
flowchart TD
    D{Payment outcome?}
    D -- "[Approved]" --> A([Display Confirmation])
    D -- "[Rejected]" --> B([Display Rejection])
    A --> M{Merge}
    B --> M
    M --> C([Return Result])
```

The merge node accepts whichever alternative flow arrives and forwards it through its outgoing edge.

### Merge versus decision

Although both nodes use diamond-shaped symbols, their responsibilities are opposite.

| Aspect | Decision Node | Merge Node |
|---|---|---|
| Main purpose | Select an alternative path | Reunite alternative paths |
| Typical incoming edges | One | Two or more |
| Typical outgoing edges | Two or more | One |
| Conditions | Guards are placed on outgoing edges. | No decision guards are required to select an incoming path. |
| Token behavior | Routes a token through an eligible outgoing edge. | Passes incoming tokens to the outgoing edge. |

The distinction between merging and synchronization is particularly important.

A merge node does not wait for all incoming paths to complete. It simply forwards tokens as they arrive.

It must not be used to synchronize concurrent flows. That responsibility belongs to a join node.

## Forks, Joins, and Concurrency

### Concurrency in activity diagrams

Concurrency occurs when different parts of an activity are allowed to progress independently.

Not every activity must execute as one strictly sequential chain. Some operations can be performed in parallel because they do not depend on one another's immediate results.

For example, after a membership payment is successfully recorded, the system may:

- Update the membership record.
- Generate the payment receipt.
- Send a notification to the member.

Depending on the system requirements, these operations may be independent and therefore eligible for concurrent execution.

UML activity diagrams represent this behavior through fork and join nodes.

### Fork nodes

A **ForkNode** divides one incoming flow into multiple concurrent flows.

It is represented by a thick line segment, typically with one incoming edge and two or more outgoing edges.

When a token reaches a fork node, copies of that token are made available on the outgoing edges.

This allows multiple branches to proceed independently.

For example:

```mermaid
flowchart TD
    A([Register Payment]) --> F[FORK]
    F --> B([Update Membership])
    F --> C([Generate Receipt])
    F --> D([Notify Member])
```

The three actions represent separate branches initiated by the same fork.

The branches are not alternatives. They all receive the relevant flow and may progress independently.

This is the fundamental difference between a decision and a fork:

- A decision selects an alternative path.
- A fork activates multiple concurrent paths.

### Join nodes

A **JoinNode** synchronizes multiple incoming activity flows into one outgoing flow.

It is represented by the same thick line notation as a fork, but its direction of flow is reversed: multiple edges enter the node, and one edge leaves it.

A join ensures that the required incoming flows have arrived before the subsequent behavior can proceed.

For example, suppose the system must complete both membership updating and receipt generation before displaying a final confirmation.

```mermaid
flowchart TD
    F[FORK] --> A([Update Membership])
    F --> B([Generate Receipt])
    A --> J[JOIN]
    B --> J
    J --> C([Display Confirmation])
```

The confirmation action cannot proceed until the two required branches have reached the join.

This is synchronization, not simply the convergence of alternative paths.

### Join specifications

A join node can define a `joinSpec`, which specifies the condition under which it may produce an outgoing token.

The default join specification is `and`.

It requires at least one token to be offered on every incoming edge before the join can proceed.

For example, if a join has three incoming flows, the default behavior requires all three to provide the necessary tokens.

UML also permits a different Boolean join specification when the model requires more specialized synchronization behavior.

However, ordinary activity models generally use the default AND synchronization.

### Fork versus join

| Aspect | Fork Node | Join Node |
|---|---|---|
| Main purpose | Initiates concurrent flows | Synchronizes concurrent flows |
| Incoming edges | Exactly one | Two or more |
| Outgoing edges | Two or more | Exactly one |
| Token behavior | Distributes copies across outgoing edges. | Waits for the required incoming tokens before continuing. |
| Primary function | Parallelization | Synchronization |
| Notation | Thick bar | Thick bar |

A fork and a join are often used together to delimit a parallel section of an activity.

The same thick-bar notation is used for both. Their roles are determined by the number and direction of their incoming and outgoing edges.

### Concurrency does not imply physical simultaneity

A concurrent activity model does not necessarily mean that multiple processors or threads execute the operations at precisely the same instant.

Concurrency represents the absence of a required sequential dependency between the modeled flows.

The implementation may execute the branches using separate threads, asynchronous tasks, distributed services, or a sequential scheduler that interleaves their execution.

The diagram specifies the permitted behavioral relationships, not the particular hardware or runtime mechanism.

### Implicit concurrency

UML also allows concurrency to arise without explicitly drawing fork and join nodes.

An executable node with multiple outgoing control flows offers control tokens on all of them when its execution completes. This has the effect of an implicit fork.

Likewise, an executable node with multiple incoming control flows normally requires tokens on all those flows before it can begin execution. This has the effect of an implicit join.

Explicit fork and join nodes are nevertheless valuable because they make synchronization and parallel execution more visible to the reader.

## Initial and Final Nodes

Activity diagrams use initial and final control nodes to define the boundaries of execution.

### Initial node

An **InitialNode** identifies the starting point of an activity.

It is represented by a filled black circle.

When the activity begins, a control token is offered on its outgoing flow.

An activity may contain more than one initial node. In that case, each initial node can initiate a separate concurrent control flow.

Although multiple initial nodes are valid, a single initial node is usually sufficient for straightforward workflow models.

### Activity final node

An **ActivityFinalNode** represents the termination of the entire activity.

It is represented by a filled circle surrounded by an outer circle.

When a token reaches an activity final node, the activity execution terminates, including any other flows still active within that activity.

This makes it appropriate when the overall behavior has reached its final outcome.

### Flow final node

A **FlowFinalNode** terminates only the flow that reaches it.

It is represented by a circle containing an X.

Other concurrent flows may continue executing.

This distinction is important when modeling parallel behavior. Ending one branch must not necessarily terminate the entire activity.

| Final Node | Notation | Effect |
|---|---|---|
| Activity Final | Filled circle inside an outer circle | Terminates the entire activity. |
| Flow Final | Circle containing an X | Terminates only the arriving flow. |

An activity final node should be used when the overall process is complete, whereas a flow final node is appropriate when only one branch or path must terminate.

## Activity Partitions and Swimlanes

An **ActivityPartition** divides an activity into groups of nodes according to responsibility, ownership, or another organizational criterion.

It is commonly represented through a swimlane: a region of the diagram labeled with the responsible actor, role, department, or system component.

For example, a membership payment workflow may be divided into:

| Partition | Responsibility |
|---|---|
| Receptionist | Receives payment information and initiates the request. |
| Gym Management System | Validates membership and coordinates processing. |
| Payment Gateway | Authorizes the transaction. |
| Accounting System | Records the financial operation. |

Swimlanes clarify which participant or organizational unit is responsible for each action.

They are particularly useful in business process modeling, where the distribution of responsibilities is as important as the sequence of activities.

Partitions do not automatically define concurrency or execution order. They organize the nodes according to the selected modeling criterion.

## Integrated Example: Processing a Membership Payment

Consider a gym management system in which a receptionist registers a payment for a member.

The process must validate the membership, verify the payment information, authorize the transaction, and record the result.

After a successful payment, the system must update the membership and generate a receipt. These two operations are independent and may be executed concurrently.

The process can be organized as follows.

### Main workflow

1. The receptionist submits the payment information.
2. The system validates the membership.
3. A decision determines whether the membership is active.
4. If the membership is inactive, the payment is rejected.
5. If the membership is active, the system validates the payment details.
6. A second decision determines whether the payment information is valid.
7. Valid payment information is sent for authorization.
8. A third decision determines whether the transaction is approved.
9. An approved payment is recorded.
10. A fork initiates the membership update and receipt-generation activities.
11. A join waits for both activities to complete.
12. The system displays the payment confirmation.

The rejection paths converge through a merge node because they represent alternative outcomes of the same process.

### Activity diagram

```mermaid
flowchart TD
    S((Initial)) --> A([Receive Payment Request])
    A --> B([Validate Membership])
    B --> D1{Membership Active?}

    D1 -->|No| R1([Reject: Inactive Membership])
    D1 -->|Yes| C([Validate Payment Details])

    C --> D2{Details Valid?}
    D2 -->|No| R2([Reject: Invalid Details])
    D2 -->|Yes| P([Authorize Payment])

    P --> D3{Payment Approved?}
    D3 -->|No| R3([Reject: Authorization Failed])
    D3 -->|Yes| REG([Register Payment])

    R1 --> M{Merge}
    R2 --> M
    R3 --> M

    M --> REJ([Display Rejection])
    REJ --> EF(((Activity Final)))

    REG --> F[FORK]
    F --> U([Update Membership])
    F --> RC([Generate Receipt])

    U --> J[JOIN]
    RC --> J

    J --> CONF([Display Confirmation])
    CONF --> ES(((Activity Final)))
```

**Notation limitation:** Mermaid supports flowchart structures that can illustrate actions, decisions, branching, and parallel paths, but it does not reproduce the complete UML Activity Diagram metamodel or all of its execution semantics. The labels `FORK`, `JOIN`, and `Merge` are explanatory representations of UML nodes. A formal UML model must use the appropriate activity-node notation and edge semantics.

### Analysis of the model

The diagram combines several fundamental activity-diagram constructs.

**Actions** represent the operations performed during payment processing, such as validating membership, authorizing payment, and registering the transaction.

**Decision nodes** determine whether the membership is active, whether the payment information is valid, and whether authorization succeeds. Each decision selects an appropriate alternative according to its guards.

**The merge node** brings the three rejection paths together. It does not wait for all three paths; only the path selected by the preceding decisions reaches it during a particular execution.

**The fork node** divides the successful payment flow into two concurrent branches. Membership updating and receipt generation can progress independently.

**The join node** synchronizes these branches. The confirmation action becomes eligible only after both required activities have completed.

**The activity final nodes** terminate the process after either a rejected payment or a successfully completed payment.

The example demonstrates how activity diagrams can represent complex business logic while maintaining a clear distinction between sequential execution, alternative paths, and concurrent processing.

## Relationship with Other UML Diagrams

Activity diagrams complement other UML diagrams because they describe the organization of behavior rather than only the system's structure or object interactions.

| Diagram | Main Concern | Relationship with Activity Diagrams |
|---|---|---|
| Use Case Diagram | Functional requirements and system goals | Identifies the functionality that an activity may detail. |
| Class Diagram | Static structure and relationships | Defines the classifiers and operations used by the modeled actions. |
| Sequence Diagram | Communication between participants over time | Describes the interactions that may occur during an activity. |
| Communication Diagram | Collaboration between objects | Shows how participants communicate while realizing a behavior. |
| State Machine Diagram | States and transitions of an object | Defines state-dependent behavior that may influence activity decisions. |
| Interaction Overview Diagram | Coordination of interactions | Uses activity-like control flow to organize interaction fragments. |

An activity diagram can describe the overall workflow of a use case, while a sequence diagram can detail how objects communicate during one of its actions.

For example, an activity may contain the action `Authorize Payment`. A separate sequence diagram can explain how the payment controller communicates with the payment gateway to complete that operation.

This separation allows system behavior to be modeled at different levels of abstraction.

## Common Modeling Errors

| Error | Technical Explanation |
|---|---|
| Treating actions as passive objects | Actions represent executable behavior, not entities or data structures. |
| Confusing activities with actions | An activity organizes behavior; an action is one executable unit within it. |
| Confusing control flow with object flow | Control flow coordinates execution, whereas object flow transfers data. |
| Using a decision node to represent concurrency | A decision selects an alternative path; a fork creates multiple concurrent paths. |
| Using a merge node to synchronize parallel paths | A merge accepts alternative incoming flows without waiting for all of them. |
| Using a join node to combine alternatives | A join synchronizes incoming flows and may wait for tokens from every required branch. |
| Omitting guards from conditional branches | Without appropriate conditions, the intended routing logic may be ambiguous. |
| Relying on visual branch priority | UML does not establish priority based on the position of outgoing edges. |
| Using fork branches as mutually exclusive alternatives | A fork activates concurrent branches rather than choosing one of them. |
| Confusing flow final and activity final | A flow final terminates one path, while an activity final terminates the entire activity. |
| Assuming concurrency means simultaneous execution | Concurrent flows express independent progress, not guaranteed physical simultaneity. |
| Adding unnecessary nodes | Excessive decomposition can make the diagram difficult to interpret without improving its explanatory value. |

## Guidelines for Constructing Activity Diagrams

An activity diagram should be developed from a clearly defined process or behavioral requirement.

1. Identify the behavior being modeled. Establish its objective, initial conditions, and expected outcomes.
2. Identify the actions required to complete the behavior. Represent them using meaningful verb-based names.
3. Arrange the actions according to their execution dependencies. Avoid assuming that all actions must follow a single sequential path.
4. Add decision nodes wherever the process requires conditional routing. Define guards that make the intended alternatives unambiguous.
5. Use merge nodes when alternative paths must converge into a common subsequent behavior.
6. Introduce fork nodes when multiple activities can proceed independently.
7. Introduce join nodes when subsequent behavior must wait for the completion of concurrent activities.
8. Distinguish control flows from object flows. Represent important data dependencies through object nodes and action pins.
9. Add initial and final nodes to establish the boundaries of the modeled behavior.
10. Use partitions when responsibility assignment is relevant to understanding the process.
11. Verify that every decision, merge, fork, and join represents the intended execution semantics.
12. Check the consistency of the diagram with the requirements and other UML models.

The primary objective is to represent the process accurately without confusing alternatives, synchronization, and data movement.

## Notation Reference

| Element            | UML Notation                                            | Meaning                                                             |
| ------------------ | ------------------------------------------------------- | ------------------------------------------------------------------- |
| Activity           | Rounded boundary or framed region                       | Represents the overall behavior being modeled.                      |
| Action             | Rounded rectangle                                       | Represents an executable unit of behavior.                          |
| Initial Node       | Filled black circle                                     | Marks the beginning of an activity flow.                            |
| Activity Final     | Filled circle inside an outer circle                    | Terminates the entire activity.                                     |
| Flow Final         | Circle containing an X                                  | Terminates only the arriving flow.                                  |
| Decision Node      | Diamond                                                 | Selects an outgoing path according to guards.                       |
| Merge Node         | Diamond                                                 | Reunites alternative paths without synchronization.                 |
| Fork Node          | Thick bar with one incoming and multiple outgoing edges | Divides a flow into concurrent paths.                               |
| Join Node          | Thick bar with multiple incoming and one outgoing edge  | Synchronizes concurrent paths.                                      |
| Control Flow       | Directed activity edge                                  | Establishes the progression of execution.                           |
| Object Flow        | Directed activity edge between object nodes             | Transfers data or objects.                                          |
| Guard              | `[condition]`                                           | Specifies the condition required for a flow to be traversed.        |
| Input Pin          | Small rectangle attached to an action                   | Supplies data required by an action.                                |
| Output Pin         | Small rectangle attached to an action                   | Represents data produced by an action.                              |
| Object Node        | Rectangle                                               | Holds or represents an object token in an activity.                 |
| Activity Partition | Swimlane or partition region                            | Organizes actions according to responsibility or another criterion. |