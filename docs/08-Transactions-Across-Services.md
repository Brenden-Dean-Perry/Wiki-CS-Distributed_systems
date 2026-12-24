[← Distributed Systems](../README.md) | [Previous: Consensus](07-Consensus.md) | [Next: Designing and operating →](09-Designing-and-Operating.md)

# Transactions across services

> **In short:** one database can make several changes all-or-nothing. Across several services you lose that, so either avoid the split, or plan how to undo each step.

Inside one database, a **transaction** makes several changes **atomic**: all happen, or none do. When the changes are in different databases or services, that protection stops at each boundary.

An order needs three changes: create the order, charge the card, and reserve the stock. If the charge succeeds and the reservation fails, the customer has paid for nothing.

## First, try to avoid it

If data must always change together, that is strong evidence that it belongs in **one database**, and perhaps in one service. Redrawing the boundary is often better than any technique below.

## Two-phase commit

In **two-phase commit** (2PC), a **coordinator** asks everyone to prepare, and then tells them all to commit.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant O as Orders DB
    participant S as Stock DB
    C->>O: Prepare
    C->>S: Prepare
    O-->>C: Yes (locks held)
    S-->>C: Yes (locks held)
    Note over C: Saves the decision to disk
    C->>O: Commit
    C->>S: Commit
```

A "yes" is a binding promise: that participant must be able to commit later, even after a crash.

**The weakness:** if the coordinator fails after the votes and before announcing the decision, participants are stuck. They cannot commit, because another may have voted no. They cannot abort, because the coordinator may have decided to commit. Meanwhile they hold their **locks**, which stop anyone else from changing the same data. 2PC is therefore called a **blocking** protocol.

It suits databases within one operator's control, over short distances. Some distributed databases run the coordinator and participants on consensus groups, so that no single crash can block them. It does not suit calls to outside companies, which will not hold locks for you.

2PC and consensus are easily confused. Consensus needs a **majority** to agree. 2PC needs **everyone**.

## Sagas

A **saga** splits the work into local transactions, each with a **compensating action** that undoes it in business terms.

```mermaid
flowchart LR
    A[Create order] --> B[Reserve stock]
    B --> C[Charge card]
    C -->|success| D[Confirm order]
    C -->|card declined| E[Release stock]
    E --> F[Cancel order]
```

If the card is declined, the saga runs the compensating actions in reverse: release the stock, then cancel the order. The charge comes late on purpose. Releasing stock is invisible to the customer, but a refund is not.

No locks are held between steps, so a saga can run for minutes or days. In return it gives up **isolation**: others can see the halfway state, such as stock that is reserved for an order that is later cancelled.

Design guidelines:

- **Compensation is not rollback.** Rollback makes it as if nothing happened. A refund is a new event that the customer sees, and an email cannot be unsent.
- **Show the state honestly,** for example "pending".
- **Order the steps** so that those that are hard to undo come last.
- **Each step and each compensation must be idempotent,** since both will be retried.
- A compensation that keeps failing needs an alert and a person.

| Style | How | Trade-off |
| --- | --- | --- |
| **Orchestration** | One component directs each step | Easy to follow, but one more service |
| **Choreography** | Services react to each other's events | Loosely connected, but the full flow is hard to see |

## The dual-write problem and the outbox

A service often must update its database **and** publish a message. These are two systems:

- Save first, then crash: the message is never sent.
- Publish first, then crash: the message describes something that never happened.

The **transactional outbox** solves this by writing the message to a table *in the same database transaction*:

```mermaid
flowchart LR
    S[Order service] -->|one transaction| DB[("orders table<br/>+ outbox table")]
    DB --> R[Relay process]
    R --> Q[[Message broker]]
    Q --> N[Other services]
```

The **message broker** is a service that stores messages and passes them to receivers. A separate relay reads the outbox, publishes each message, and marks it as sent. If the relay crashes after publishing but before marking, it publishes again. Delivery is **at least once**, so receivers must ignore duplicates. Recording processed message IDs in the receiver's own database, in the same transaction as the work, is called the **inbox** pattern.

## Choosing

| Situation | Use |
| --- | --- |
| Data always changes together | One database |
| Several databases, one operator, short transactions | 2PC, or a distributed database |
| Several services, or outside companies | Saga |
| One database change plus a message | Outbox |
