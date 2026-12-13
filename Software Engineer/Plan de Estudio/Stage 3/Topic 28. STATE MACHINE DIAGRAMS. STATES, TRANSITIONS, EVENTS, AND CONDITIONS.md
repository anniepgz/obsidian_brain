## Fundamental Purpose and Conceptual Foundation

A **state machine diagram** is a UML behavioral diagram that represents the different states an entity can occupy during its existence and the transitions through which it moves from one state to another in response to events and conditions.

Its principal purpose is to describe **state-dependent behavior**: how the response of an object changes according to its current state and the events it receives.

For example, a membership in a gym management system may exist in several states throughout its lifecycle:

- `Pending`: The membership has been created but payment has not been completed.
- `Active`: The membership is valid and grants access to the gym.
- `Suspended`: Access has been temporarily disabled.
- `Expired`: The membership has reached its expiration date.
- `Cancelled`: The membership has been terminated.

The system's behavior depends on the current state. A payment confirmation may activate a pending membership, while a suspension request may disable an active one. An event that is meaningful in one state may be irrelevant or invalid in another.

A state machine diagram makes these rules explicit.

### State-dependent behavior

Consider a member attempting to access a gym.

When the membership is `Active`, an access request may be accepted. When it is `Suspended` or `Expired`, the same request must be rejected.

The event is identical, but the response differs according to the current state.

This is the central principle of state machine modeling:

**An object's behavior is determined not only by the events it receives, but also by its current state.**

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Active: paymentConfirmed
    Active --> Suspended: suspendMembership
    Suspended --> Active: reactivateMembership
    Active --> Expired: expirationReached
    Active --> Cancelled: cancelMembership
```

The diagram represents a possible lifecycle of a membership. Each rounded rectangle identifies a state, while each directed arrow represents a transition between states.

### State machines and finite-state behavior

UML state machines are based on a finite-state-machine formalism extended with concepts such as hierarchy, concurrency, and internal behavior.

A basic finite-state machine consists of:

- A set of possible states.
- A set of transitions between states.
- Events that may trigger transitions.
- Conditions that determine whether transitions are enabled.
- Behaviors associated with states and transitions.

UML extends this model through composite states, orthogonal regions, pseudostates, entry and exit behaviors, and other mechanisms that allow more complex behavioral structures to be represented.

A state machine is generally associated with the behavior of a particular classifier or object. Each instance governed by that state machine maintains its own active state configuration.

For example, two memberships may be instances of the same `Membership` class but occupy different states: one may be `Active`, while another is `Suspended`.

The state machine defines the permitted behavior of their instances, not a single global state shared by every object.

## State Machines and Their Modeling Scope

UML defines two important categories of state machines.

| Type | Purpose |
|---|---|
| Behavior State Machine | Specifies the behavior of a classifier, object, or other behavioral context throughout its execution. |
| Protocol State Machine | Specifies the valid sequences of interactions or operations that a classifier must support, without defining the internal implementation of those interactions. |

A behavior state machine is concerned with what an object does when events occur.

A protocol state machine is concerned with which operations are permitted in particular states and the valid ordering of those operations.

For example, a `Payment` behavior state machine may specify that a payment moves from `Pending` to `Authorized` after an authorization event.

A protocol state machine for a payment-processing interface may specify that `authorize()` can be invoked while a payment is pending, but `refund()` is only permitted after payment authorization or registration.

The distinction matters because one model describes behavioral execution, while the other specifies a contract governing valid interaction sequences.

## States

### Definition and purpose

A **State** represents a situation during the execution of a state machine in which a particular invariant condition holds.

In practical terms, it describes the condition or status of an object at a particular point in its lifecycle.

For example:

```text
Pending
Active
Suspended
Expired
Cancelled
```

Each state represents a distinguishable condition of the membership.

A state is not necessarily a period of inactivity. An object can perform substantial processing while remaining in the same state.

For example, a payment may remain in the `Processing` state while the system contacts an external payment gateway, validates the response, and records the authorization result.

The important characteristic is that the object continues to satisfy the condition associated with that state throughout the relevant execution.

### State notation

A state is represented by a rectangle with rounded corners containing its name.

```text
+----------------------+
|                      |
|       Active         |
|                      |
+----------------------+
```

The name should describe a condition or situation rather than an operation.

Compare:

| Appropriate State Names | Inappropriate State Names |
|---|---|
| Pending | Submit Payment |
| Active | Activate Membership |
| Suspended | Suspend Member |
| Processing | Process Transaction |
| Expired | Expire Membership |

The distinction is that a state describes a condition, whereas an action describes something performed.

The naming convention helps prevent confusion between a lifecycle model and an activity diagram.

### Simple states

A **Simple State** is a state without internal substates or regions.

For example:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Active: paymentConfirmed
    Active --> Suspended: suspend
    Suspended --> Active: reactivate
```

The states in this example are simple because none of them contains another state or a more complex internal state structure.

Simple states are sufficient when the lifecycle being modeled does not require hierarchical decomposition.

### Composite states

A **Composite State** is a state that contains one or more regions with their own internal states and transitions.

It allows a complex behavioral condition to be divided into smaller, more manageable substates.

For example, a membership may have a composite state named `Active` containing the following substates:

```text
Active
    |
    +-- Normal
    |
    +-- Temporarily Restricted
    |
    +-- Under Review
```

The external model can treat `Active` as a single state, while the internal model describes more specific conditions.

This hierarchical organization is useful when the internal behavior of a state becomes too complex to represent through transitions between only top-level states.

A transition entering the composite state may initiate its internal behavior through an initial pseudostate.

A transition leaving the composite state may exit the currently active substate and the enclosing composite state, depending on the transition's source and target.

### Substates

A **Substate** is a state contained within a composite state.

For example, consider the following structure:

```mermaid
stateDiagram-v2
    [*] --> Inactive

    state Active {
        [*] --> Normal
        Normal --> Restricted: restrictionApplied
        Restricted --> Normal: restrictionRemoved
    }

    Inactive --> Active: activateMembership
    Active --> Inactive: deactivateMembership
```

The `Normal` and `Restricted` states are substates of `Active`.

The membership is considered to be within the composite `Active` state whenever one of its internal substates is active.

This enables the model to describe both general and specific behavioral conditions.

### Initial pseudostate

An **Initial Pseudostate** identifies the starting point of a region within a state machine.

It is represented by a filled black circle.

The initial pseudostate is not an ordinary state. It is a transient control vertex through which the state machine enters its initial state configuration.

A transition originates from the initial pseudostate and points toward the first state.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Active: paymentConfirmed
```

The filled circle indicates where execution begins. The `Pending` state represents the first actual state of the membership.

A region can have at most one initial pseudostate. Its outgoing transition cannot have a trigger or guard, although it may have an effect.

### Final states

A **FinalState** represents the completion of the behavior of the region in which it is contained.

It is represented by a filled black circle surrounded by an outer circle.

```mermaid
stateDiagram-v2
    [*] --> Processing
    Processing --> [*]: operationCompleted
```

The final state indicates that the modeled behavior has completed.

A critical distinction must be maintained between a final state and a terminal business status.

For example, `Expired` and `Cancelled` may be terminal states in a membership's business lifecycle, but they are not automatically UML FinalState elements.

A UML FinalState indicates completion of a state-machine region. It does not simply mean that an object's current status is no longer expected to change.

A state machine may therefore contain business states with no outgoing transitions without requiring an explicit final state.

## State Behaviors: Entry, Do, and Exit

A state can specify behaviors associated with entering it, remaining in it, or leaving it.

These behaviors provide a way to describe what the system does in connection with a particular state.

### Entry behavior

An **entry behavior** is executed whenever a state is entered through an external transition.

It is represented using:

```text
entry / behavior()
```

For example:

```text
Active
------------------------------
entry / enableMemberAccess()
```

Whenever the membership enters `Active`, the system enables the corresponding access permissions.

Entry behavior is associated with the state itself rather than with one specific incoming transition. Therefore, it is executed regardless of which applicable external transition enters that state.

This prevents the same behavior from having to be duplicated across multiple transitions.

### Exit behavior

An **exit behavior** is executed when a state is exited.

Its notation is:

```text
exit / behavior()
```

For example:

```text
Active
------------------------------
exit / disableTemporaryAccess()
```

Whenever the membership leaves `Active`, the specified behavior is executed.

Exit behaviors are useful for operations that must occur consistently whenever an object leaves a particular state.

### Do activity

A **do activity** represents ongoing behavior performed while a state is active.

It is represented as:

```text
do / behavior()
```

For example:

```text
Processing
------------------------------
do / contactPaymentGateway()
```

The activity begins after the state's entry behavior completes and continues while the state remains active.

It ends when its execution completes or when the state is exited. If the state is exited before the do activity finishes, the ongoing behavior is aborted.

Unlike an entry or exit behavior, a do activity represents behavior that may take time.

### Comparison of state behaviors

| Behavior | UML Notation | Execution |
|---|---|---|
| Entry | `entry / behavior()` | Executed when the state is entered. |
| Do | `do / behavior()` | Runs while the state remains active, until completion or interruption. |
| Exit | `exit / behavior()` | Executed when the state is exited. |

Consider a payment-processing state:

```text
Processing
--------------------------------
entry / initializeTransaction()
do / communicateWithGateway()
exit / closeTransactionSession()
```

The execution order is:

1. The object enters `Processing`.
2. `initializeTransaction()` executes.
3. The ongoing gateway communication begins.
4. The do activity completes or is interrupted.
5. When the object leaves `Processing`, `closeTransactionSession()` executes.

Entry and exit behaviors are particularly useful when a state has operations that must happen consistently regardless of which transition enters or leaves it.

## Transitions

### Definition and purpose

A **Transition** is a directed relationship between vertices in a state machine. It specifies how execution moves from a source state to a target state.

A transition defines a valid change in the state configuration.

For example:

```text
Pending ────────> Active
       paymentConfirmed
```

The membership moves from `Pending` to `Active` when the corresponding event is received and the transition's guard conditions, if any, are satisfied.

Transitions are represented by directed arrows connecting states or pseudostates.

A transition may also include an effect behavior executed when it is traversed.

### Transition notation

The conventional UML transition label follows this structure:

```text
trigger [guard] / effect
```

Each component has a distinct meaning:

| Component | Purpose |
|---|---|
| Trigger | Identifies the event that may cause the transition to occur. |
| Guard | Defines the Boolean condition that must be satisfied. |
| Effect | Specifies the behavior executed when the transition is traversed. |

For example:

```text
paymentReceived [amount >= amountDue] / activateMembership()
```

This transition means:

- The system receives a `paymentReceived` event.
- The payment amount is checked against the outstanding amount.
- If the condition is true, the transition occurs.
- The `activateMembership()` behavior is executed as the transition effect.

The trigger, guard, and effect are not interchangeable. Each expresses a different part of the transition's semantics.

### Triggerless transitions

A transition does not always require an explicit event trigger.

When a transition has no trigger, it may represent a **completion transition**.

A completion transition becomes eligible when the behavior associated with its source state has completed.

For example:

```text
Processing ────────> Completed
```

If `Processing` contains an ongoing do activity, the transition can occur when that activity finishes, provided the guard requirements are satisfied.

If no relevant entry or do behaviors are defined, a completion event can be generated upon entry into the state.

A completion transition should not be confused with an event-triggered transition. It represents progression resulting from the completion of state behavior rather than the receipt of an external event.

### Self-transitions

A **Self-Transition** begins and ends at the same state.

For example:

```text
Waiting ────────> Waiting
      timeout
```

A self-transition can represent a repeated operation or an event that causes the object to leave and re-enter the same state.

However, the precise semantics depend on the transition kind.

An external self-transition exits the source state and subsequently enters it again. Its exit and entry behaviors therefore execute.

This is different from an internal transition, which processes an event without leaving the state.

### Transition kinds

UML defines three transition kinds according to their relationship with the source state.

| Transition Kind | Meaning |
|---|---|
| External | Exits the source state and enters the target state. |
| Local | Does not exit the containing composite state, although it can exit and enter relevant substates. |
| Internal | Processes an event without exiting and re-entering the source state. |

An external transition is the standard form used in most state diagrams.

A local transition is useful when a composite state contains several substates and the transition must change the active substate without exiting the containing composite state.

An internal transition is useful when an event must produce an effect while the object remains in its current state.

For example, a membership may remain in `AwaitingPayment` after receiving an incomplete payment:

```text
AwaitingPayment
--------------------------------
paymentReceived [amount < amountDue] / updateOutstandingBalance()
```

This internal transition updates the outstanding balance without exiting and re-entering `AwaitingPayment`.

The distinction is particularly important when entry and exit behaviors are defined. An internal transition does not execute those behaviors.

### Transition execution order

When an external transition fires, the relevant execution sequence is:

1. Execute the exit behaviors of the states being exited, beginning with the innermost active state when composite states are involved.
2. Execute the effect behavior associated with the transition.
3. Execute the entry behaviors of the target state configuration, beginning with the appropriate outermost state.

For a simple transition, this can be represented as:

```text
Exit Source State
        |
        v
Transition Effect
        |
        v
Entry Target State
```

Consider the transition:

```text
Pending --> Active:
    paymentConfirmed / activateAccess()
```

If `Pending` defines `exit / closePaymentRequest()` and `Active` defines `entry / enableAccess()`, the execution order is:

```text
closePaymentRequest()
activateAccess()
enableAccess()
```

This order ensures that the source state is exited before the transition effect is performed and the target state is entered.

Internal transitions are different because they do not exit or re-enter their source state.

## Events

### Definition and purpose

An **Event** represents an occurrence that may trigger a response in a state machine.

Events are fundamental to state-driven behavior because they provide the circumstances under which transitions may become enabled.

Examples include:

```text
paymentReceived
membershipSuspended
expirationReached
refundApproved
cancelRequested
```

An event is not the transition itself. It is the occurrence that may cause a transition to execute, provided the relevant state and guard requirements are satisfied.

For example, `paymentReceived` may trigger a transition when a membership is `Pending`, but the same event may have no defined effect when the membership is already `Cancelled`.

Events are therefore interpreted within the context of the active state configuration.

### Call events

A **CallEvent** represents the receipt of a message invoking an operation.

For example:

```text
cancelMembership()
```

If the membership receives this operation while in `Active`, the corresponding transition may move it to `Cancelled`.

Call events are appropriate when transitions are triggered by operation invocations.

### Signal events

A **SignalEvent** represents the receipt of an asynchronous signal.

Signals are useful when an object must react to notifications or external occurrences without requiring the sender to wait for a synchronous response.

For example:

```text
paymentGatewayApproved
```

The payment service may receive this signal from the payment gateway and transition a payment from `Processing` to `Authorized`.

Signal events are particularly relevant in event-driven and distributed systems.

### Time events

A **TimeEvent** represents an occurrence associated with a specified point in time.

There are two common forms:

- Relative time events: Occur after a specified duration.
- Absolute time events: Occur at a specified time.

Typical notation includes:

```text
after(30 days)
at(2027-01-31)
```

For example:

```text
Active --> Expired:
    after(30 days)
```

This represents a transition triggered after the specified duration, measured according to the time-event specification.

Time events are useful for expiration, deadlines, timeouts, automatic retries, and scheduled behavior.

A relative event such as `after(30 days)` is measured from the relevant time reference established when the state is entered. It should not be treated as an arbitrary calendar-date comparison.

### Change events

A **ChangeEvent** represents a change in the system configuration that makes a Boolean condition true.

Its conventional notation is:

```text
when(condition)
```

For example:

```text
when(outstandingBalance == 0)
```

This event occurs when the specified expression changes from false to true.

Change events are useful when a transition must occur as a result of a condition becoming satisfied rather than through an explicit operation call or external signal.

Consider a membership awaiting payment. When its outstanding balance becomes zero, the state machine may activate the membership.

A significant distinction exists between a change event and a guard:

- A change event detects that an expression has changed from false to true.
- A guard evaluates whether a condition is satisfied when a transition is considered for firing.

They may contain similar expressions, but their semantics are different.

### Any-receive events

An **AnyReceiveEvent** represents the receipt of a message without identifying a particular operation call or signal type.

It can be used when the state machine must respond to a broader category of incoming messages.

It is less common in ordinary business-domain models because explicitly identifying the relevant signals or operations usually makes the model easier to understand.

### Completion events

A **CompletionEvent** is generated when the relevant behavior associated with a state or region has completed.

It enables completion transitions, which do not require an explicit external trigger.

For example, after a payment-processing activity finishes, the state machine may automatically transition to a state representing the completed operation.

Completion events are particularly relevant when states contain entry or do behaviors.

### Comparison of event types

| Event Type | What Causes It? | Example |
|---|---|---|
| CallEvent | Invocation of an operation | `cancelMembership()` |
| SignalEvent | Receipt of an asynchronous signal | `paymentApproved` |
| TimeEvent | Reaching a specified time | `after(30 days)` |
| ChangeEvent | A Boolean expression changing from false to true | `when(balance == 0)` |
| AnyReceiveEvent | Receipt of a message of a qualifying type | `any message received` |
| CompletionEvent | Completion of associated state behavior | Processing activity finishes. |

These event types allow a state machine to respond to external requests, internal conditions, elapsed time, and completed behavior.

## Guards and Conditions

### Definition of a guard

A **Guard** is a Boolean condition associated with a transition. It determines whether that transition is eligible to fire when its trigger occurs.

A guard is written inside square brackets:

```text
[condition]
```

For example:

```text
paymentReceived [amount >= amountDue]
```

The event `paymentReceived` identifies the occurrence, while the guard determines whether the payment amount satisfies the required condition.

A transition without an explicit guard is treated as having a condition that is always true.

### Guards and transition selection

A transition is enabled when its source configuration is active, an appropriate trigger matches the dispatched event when a trigger is specified, and the guard conditions required along the transition path are satisfied.

For example, an active membership may have two transitions triggered by the same operation:

```text
Active --> Suspended:
    suspendMembership [policyViolation]

Active --> Cancelled:
    suspendMembership [permanentViolation]
```

The same event may potentially enable different transitions depending on the value of the associated conditions.

The model must avoid ambiguous cases in which multiple conflicting transitions are simultaneously eligible unless the UML selection rules and intended behavior resolve the situation appropriately.

### Multiple guards

A state can have several outgoing transitions, each associated with different conditions.

For example:

```mermaid
stateDiagram-v2
    [*] --> AwaitingPayment

    state decision <<choice>>

    AwaitingPayment --> decision: paymentReceived
    decision --> Active: [amount >= amountDue]
    decision --> AwaitingPayment: [amount < amountDue]
    decision --> Rejected: [paymentInvalid]
```

The choice pseudostate evaluates the outgoing guards when the transition path reaches that point.

This is useful when the decision depends on information obtained or computed during the transition itself.

In UML, a choice pseudostate is a dynamic conditional branch, whereas a junction pseudostate evaluates its guards earlier as part of the compound transition.

For ordinary state transitions, guards are generally evaluated when the state machine processes the event and determines whether a transition can be enabled.

### The `else` guard

UML provides a predefined guard called `[else]`.

It represents the default path when none of the other guards is satisfied.

For example:

```text
paymentReceived [amount >= amountDue]
paymentReceived [else]
```

The second transition is eligible when the other guards do not evaluate to true.

This mechanism helps make default behavior explicit, especially when several conditions determine the outcome of an event.

### Event versus guard versus effect

These three elements must be clearly distinguished.

| Element | Question It Answers | Example |
|---|---|---|
| Event | What happened? | `paymentReceived` |
| Guard | Under what condition may the transition occur? | `[amount >= amountDue]` |
| Effect | What behavior is executed during the transition? | `/ activateMembership()` |

A complete transition might therefore be expressed as:

```text
paymentReceived [amount >= amountDue] / activateMembership()
```

The system receives a payment, verifies that the required amount has been paid, and activates the membership.

Using an event to express a condition or a guard to represent an operation would confuse separate parts of the state machine's behavioral semantics.

## Composite States and State History

### Hierarchical state organization

As systems become more complex, the number of possible states and transitions can become difficult to manage.

Composite states address this problem by allowing a state machine to contain nested states.

Consider an online payment process with a composite state named `Processing`:

```mermaid
stateDiagram-v2
    [*] --> Pending

    state Processing {
        [*] --> Validating
        Validating --> Authorizing: validationPassed
        Authorizing --> Recording: authorizationApproved
    }

    Pending --> Processing: submitPayment
    Processing --> Completed: recordingFinished
    Processing --> Failed: processingError
```

The internal states provide detailed information about the processing phase, while the external state machine treats `Processing` as a single higher-level condition.

This creates two levels of abstraction:

- The external level describes the major lifecycle phases.
- The internal level describes the detailed behavior within a particular phase.

### Shallow history

A **ShallowHistory** pseudostate allows a composite state to remember which immediate substate was active when the composite state was last exited.

When the composite state is entered again through the history pseudostate, the state machine resumes from that previously active immediate substate.

It is represented by a circle containing `H`.

For example, a payment process may be interrupted while `Processing` is active. A shallow history transition can restore the most recently active substate when processing resumes.

### Deep history

A **DeepHistory** pseudostate restores the complete previous nested state configuration of a composite state's region.

It is represented by a circle containing `H*`.

The distinction is:

| History Type | Restored Configuration |
|---|---|
| Shallow History | Restores the previously active immediate substate. |
| Deep History | Restores the full previously active nested state configuration. |

History states are useful when a process must resume after interruption without restarting its entire internal sequence.

If the composite state has never been entered, or if its previous configuration ended in a final state, a default history transition may be provided to define the initial destination.

## Concurrency and Orthogonal Regions

Although state machines are often presented as a single sequence of states, UML also permits concurrent behavior through **orthogonal regions**.

An orthogonal state is a composite state containing multiple regions that can be active concurrently.

Each region has its own substates and transitions.

For example, an order may have two independent behavioral dimensions:

- Payment processing.
- Order fulfillment.

The order may be paid while still awaiting shipment. These conditions are not mutually exclusive; they describe different aspects of the same order lifecycle.

A composite state can therefore contain two orthogonal regions.

```text
Order
+---------------------------------------------+
| Payment Region        | Fulfillment Region  |
|                       |                     |
| Pending               | Preparing           |
|   |                   |   |                 |
|   v                   |   v                 |
| Paid                  | Shipped             |
+---------------------------------------------+
```

Both regions are active while the composite state is active.

A transition in one region does not automatically deactivate the other region.

This is useful when the modeled entity has several independent state dimensions that can evolve separately.

### Fork and join pseudostates

State machines also use specialized pseudostates for synchronization.

A **Fork** divides an incoming transition into multiple transitions entering orthogonal regions.

A **Join** synchronizes transitions originating from different orthogonal regions. All incoming transitions must complete before execution can proceed through the outgoing transition.

The symbols are represented by thick bars.

```mermaid
stateDiagram-v2
    [*] --> Pending

    state fork_state <<fork>>
    state join_state <<join>>

    Pending --> fork_state: authorizeOrder
    fork_state --> PaymentProcessing
    fork_state --> FulfillmentProcessing

    PaymentProcessing --> join_state: paymentCompleted
    FulfillmentProcessing --> join_state: fulfillmentCompleted

    join_state --> ReadyForDispatch
    ReadyForDispatch --> [*]
```

The fork activates the independent regions, while the join ensures that both required conditions have been reached before the subsequent state becomes active.

This is different from a choice pseudostate:

- A choice selects one alternative.
- A fork initiates multiple paths.
- A join synchronizes multiple paths.

Concurrent regions are particularly useful when several independent state dimensions must be modeled without creating an excessive number of combined states.

## Pseudostates and Their Purpose

A **Pseudostate** is a transient vertex used to connect transitions and organize more complex state-machine paths.

Unlike ordinary states, pseudostates do not represent stable situations in which an object remains.

| Pseudostate | Notation | Purpose |
|---|---|---|
| Initial | Filled black circle | Defines the starting point of a region. |
| Choice | Hollow diamond | Selects a path using dynamically evaluated guards. |
| Junction | Filled black circle | Connects transition segments and supports static conditional branching. |
| Shallow History | Circle containing `H` | Restores the most recently active immediate substate. |
| Deep History | Circle containing `H*` | Restores the complete previous nested state configuration. |
| Fork | Thick bar | Splits a transition into multiple concurrent paths. |
| Join | Thick bar | Synchronizes transitions from orthogonal regions. |
| Entry Point | Hollow circle on or near a composite-state boundary | Defines a controlled entry into a composite state. |
| Exit Point | Circle containing `X` on or near a composite-state boundary | Defines a controlled exit from a composite state. |
| Terminate | X-shaped symbol | Immediately terminates the state-machine execution. |

These elements make it possible to represent more sophisticated behavioral structures without introducing additional ordinary states for every intermediate control step.

## Integrated Example: Membership Lifecycle

Consider a gym management system in which a membership moves through a defined lifecycle.

The membership can be created, submitted for payment, activated, suspended, reactivated, expired, or cancelled.

The behavior is governed by the following rules:

| Current State | Event | Condition | Resulting State |
|---|---|---|---|
| Draft | `submitApplication` | Application details are complete. | Pending Payment |
| Pending Payment | `paymentReceived` | Amount paid satisfies the required fee. | Active |
| Pending Payment | `paymentDeclined` | None | Payment Rejected |
| Payment Rejected | `retryPayment` | Attempts remain. | Pending Payment |
| Active | `suspendMembership` | Policy violation exists. | Suspended |
| Suspended | `reactivateMembership` | Outstanding fees are zero. | Active |
| Active | Expiration condition | Current date reaches the expiration date. | Expired |
| Active | `cancelMembership` | Cancellation is permitted. | Cancelled |

### Complete state machine diagram

```mermaid
stateDiagram-v2
    [*] --> Draft

    Draft --> PendingPayment: submitApplication [detailsComplete] / createInvoice()

    PendingPayment --> Active: paymentReceived [amountPaid >= amountDue] / enableAccess()
    PendingPayment --> PaymentRejected: paymentDeclined / notifyMember()

    PaymentRejected --> PendingPayment: retryPayment [attemptsRemaining] / issueNewRequest()

    Active --> Suspended: suspendMembership [policyViolation] / disableAccess()
    Suspended --> Active: reactivateMembership [outstandingFees == 0] / enableAccess()

    Active --> Expired: when(currentDate >= expirationDate) / disableAccess()
    Active --> Cancelled: cancelMembership [cancellationAllowed] / revokeAccess()
```

**Notation limitation:** Mermaid's `stateDiagram-v2` supports state transitions, guards, composite states, choice points, history, forks, and joins. However, it does not implement the complete UML state-machine metamodel or all transition semantics. The diagram is a textual visualization of the model; a UML modeling tool should be used when exact formal notation and constraints are required.

### Analysis of the model

The membership begins in `Draft`, representing an application that has not yet entered the payment process.

When the application is submitted and its details are complete, the membership transitions to `PendingPayment`. The transition effect creates the corresponding invoice.

The membership remains in `PendingPayment` until a payment-related event occurs.

If payment is received and the amount satisfies the outstanding fee, the transition to `Active` occurs and access is enabled.

If the payment is declined, the membership enters `PaymentRejected`. A retry event may return it to `PendingPayment`, but only while additional attempts are available.

Once active, the membership may be suspended when a policy violation is detected. Reactivation requires that outstanding fees be cleared.

The expiration transition uses a change event. It is triggered when the date condition changes from false to true, rather than requiring an explicit user operation.

Cancellation is restricted by a guard representing the applicable cancellation rules.

The diagram therefore describes the permitted lifecycle of a membership and makes invalid state changes easier to identify.

For example, the model does not define a direct transition from `Cancelled` to `Active`. Reactivation is only permitted from `Suspended`.

This restriction is part of the behavioral specification rather than an informal assumption about how the software should operate.

### State invariants and business rules

Each state should correspond to a meaningful condition that must hold while the object occupies it.

For example:

```text
PendingPayment
    outstandingAmount > 0

Active
    membershipStatus = Active
    accessEnabled = true

Suspended
    membershipStatus = Suspended
    accessEnabled = false

Expired
    currentDate >= expirationDate
    accessEnabled = false
```

These conditions illustrate the conceptual invariants associated with the states.

They are not automatically enforced merely because they appear in a diagram. Their implementation requires corresponding validation and state-management logic.

## State Machines and Object Lifecycle

State machine diagrams are particularly relevant when the behavior of an object changes throughout its lifecycle.

A class diagram may define the attributes and operations of a `Membership` class:

```text
Membership
--------------------------------
membershipId : Integer
startDate : Date
expirationDate : Date
status : MembershipStatus
activate()
suspend()
cancel()
```

The class diagram identifies the structural features and available operations.

The state machine diagram specifies the permitted state changes and the conditions under which those operations can affect the object's lifecycle.

The two models complement each other:

| Class Diagram | State Machine Diagram |
|---|---|
| Defines attributes and operations. | Defines state-dependent behavior. |
| Represents static structure. | Represents changes in behavioral state. |
| Identifies available operations. | Specifies when operations or events are valid. |
| Does not normally specify the complete lifecycle. | Explicitly models permitted lifecycle transitions. |

This relationship is important for preventing invalid operations.

For example, a `cancel()` operation may exist in the `Membership` class, but that does not mean cancellation is valid in every state.

The state machine can specify that cancellation is permitted only under particular conditions or from particular states.

## Relationship with Other UML Diagrams

State machine diagrams complement other UML models by focusing on the lifecycle and event-driven behavior of individual entities.

| Diagram | Main Concern | Relationship with State Machine Diagrams |
|---|---|---|
| Class Diagram | Static structure and relationships | Defines the classifiers whose instances may be governed by state machines. |
| Object Diagram | Particular instances and their relationships | Can illustrate objects that occupy particular states in a modeled configuration. |
| Sequence Diagram | Communication between participants over time | Describes interactions that may trigger state transitions. |
| Communication Diagram | Collaboration between objects | Shows how participants communicate when producing events or requesting state changes. |
| Activity Diagram | Workflow and control flow | Describes processes, while state machines describe the state-dependent behavior of an entity. |
| Use Case Diagram | System functionality and external goals | Identifies requirements whose object lifecycles may require state modeling. |

An activity diagram may describe the workflow for registering a payment, while a state machine diagram describes the lifecycle of the resulting payment object.

A sequence diagram may show how a payment gateway sends an authorization response, while the state machine specifies how the payment object reacts to that event.

These diagrams should be consistent with one another, but they do not represent interchangeable views of the system.

## Common Modeling Errors

| Error | Technical Explanation |
|---|---|
| Treating states as actions | A state represents a condition or situation; an action represents executable behavior. |
| Modeling every operation as a state | Operations generally belong in transitions or state behaviors rather than becoming separate states automatically. |
| Confusing events with transitions | An event is an occurrence that may trigger a transition; the transition defines the resulting state change. |
| Treating guards as events | A guard is a Boolean condition evaluated when determining whether a transition is enabled. |
| Confusing change events with guards | A change event detects a false-to-true condition change; a guard evaluates a condition during transition selection. |
| Omitting relevant guards | Transitions may become ambiguous when their conditions are not sufficiently specified. |
| Using an external self-transition instead of an internal transition | An external self-transition exits and re-enters the state, while an internal transition does not. |
| Confusing entry and do behaviors | Entry executes upon entering a state; a do activity continues while that state remains active. |
| Treating business terminal statuses as UML FinalStates | A business status may have no outgoing transitions without representing completion of the enclosing state-machine region. |
| Using a choice pseudostate as a normal state | A choice is transient and evaluates guards to determine the subsequent path. |
| Using history states incorrectly | Shallow and deep history restore different levels of a previous state configuration. |
| Ignoring state-dependent validity | An operation or event may be valid in one state but invalid in another. |
| Modeling too many insignificant states | Excessive decomposition makes the state machine difficult to understand without necessarily improving its precision. |

## Guidelines for Constructing State Machine Diagrams

A state machine should be developed from the lifecycle requirements of a specific entity or behavioral context.

1. Identify the object, classifier, or protocol whose behavior is being modeled. A state machine should have a clearly defined behavioral subject.
2. Identify its meaningful states. Each state should represent a distinguishable condition that affects the object's behavior.
3. Define the initial state and determine whether the modeled behavior requires a final state.
4. Identify the events that can cause state changes. Include external requests, signals, time events, and relevant condition changes.
5. Establish valid transitions between states. Avoid transitions that contradict the object's lifecycle rules.
6. Add guards when the occurrence of an event is not sufficient by itself to determine whether a transition can execute.
7. Specify transition effects when an operation must accompany the state change.
8. Define entry, do, and exit behaviors when the object must perform operations consistently upon entering, remaining in, or leaving a state.
9. Use composite states when a lifecycle requires hierarchical decomposition.
10. Introduce orthogonal regions only when the object genuinely has independent state dimensions that may progress concurrently.
11. Verify that every transition is consistent with the business rules and the object's permitted operations.
12. Review the diagram for unreachable states, contradictory conditions, missing transitions, and unintended lifecycle paths.

The central objective is to model the valid behavioral configurations of an entity and the conditions under which it may move between them.

## Notation Reference

| Element | UML Notation | Meaning |
|---|---|---|
| Simple State | Rounded rectangle | Represents a condition in which an invariant holds. |
| Composite State | Rounded rectangle containing nested regions and states | Organizes hierarchical behavior. |
| Initial Pseudostate | Filled black circle | Defines the initial point of a region. |
| FinalState | Filled black circle with outer circle | Indicates completion of a region's behavior. |
| Transition | Directed arrow | Defines a permitted state change. |
| Trigger | Event name on a transition | Identifies the occurrence that may initiate a transition. |
| Guard | `[condition]` | Defines the Boolean condition required for a transition to be enabled. |
| Effect | `/ behavior()` | Specifies behavior executed during transition traversal. |
| Entry Behavior | `entry / behavior()` | Executes upon entering a state. |
| Do Activity | `do / behavior()` | Represents ongoing behavior while a state is active. |
| Exit Behavior | `exit / behavior()` | Executes when leaving a state. |
| Internal Transition | Event, guard, and effect inside the state compartment | Processes an event without exiting and re-entering the state. |
| Choice Pseudostate | Hollow diamond | Selects an outgoing path using dynamically evaluated guards. |
| Junction Pseudostate | Filled black circle | Connects transition segments and supports static conditional paths. |
| Shallow History | Circle containing `H` | Restores the last active immediate substate. |
| Deep History | Circle containing `H*` | Restores the complete previous nested state configuration. |
| Fork | Thick bar | Divides a transition into concurrent paths. |
| Join | Thick bar | Synchronizes transitions from orthogonal regions. |
| Entry Point | Hollow circle | Defines entry into a composite state or state machine. |
| Exit Point | Circle containing `X` | Defines exit from a composite state or state machine. |
| Terminate Pseudostate | X-shaped symbol | Terminates state-machine execution immediately. |
