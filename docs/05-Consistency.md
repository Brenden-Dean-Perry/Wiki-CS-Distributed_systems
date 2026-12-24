[← Distributed Systems](../README.md) | [Previous: Replication](04-Replication.md) | [Next: Partitioning →](06-Partitioning.md)

# Consistency

> **In short:** when copies of data differ for a moment, what may a reader see? Stronger promises are easier to build on but slower, and they can force the system to refuse requests when the network breaks.

This is often the hardest topic for newcomers, so it starts with one concrete problem.

## The problem: a comment that disappears

Ana posts a comment, then refreshes the page. The write goes to the leader. The refresh happens to read from a follower that is slightly behind:

```mermaid
sequenceDiagram
    participant A as Ana
    participant L as Leader
    participant F as Follower (behind)
    A->>L: Post "Hello"
    L-->>A: Saved
    A->>F: Show comments
    F-->>A: No comments yet
    L->>F: Copy "Hello" (too late)
```

Nothing failed and nothing was lost. Yet from Ana's side, her comment vanished. A second later, it is back.

Is that a bug? It depends on **what the system promised**. That promise is called a **consistency model**: a contract that says which results a read may return.

## The two ends of the scale

**Strong consistency** (precisely, **linearizability**) promises that the system behaves *as if there were only one copy*. Once a write is confirmed, every later read, by anyone, sees it. Ana's problem cannot happen.

**Eventual consistency** promises only that if writes stop, all copies become the same *at some point*. It does not say when, or what you see until then. Ana's problem is allowed.

## The useful middle

| Model | Promise | Example |
| --- | --- | --- |
| **Linearizable** | Behaves like one copy | A stock count that everyone can rely on |
| **Sequential** | Everyone sees the same order of events, but possibly late | Two viewers of a scoreboard may be at different points, but see goals in the same order |
| **Causal** | An effect never appears before its cause | You never see a reply before the question |
| **Eventual** | Copies match in the end | A "like" count |

Users often need only a promise about **their own** view. These are **session guarantees**:

- **Read your writes:** after you post a comment, *you* see it. Others may wait.
- **Monotonic reads:** refreshing never takes you back to an older state.

"Read your writes" is all Ana needs, and it costs far less than strong consistency. One way to provide it is to send a user's reads to the leader for a short time after they write.

## When the network breaks: CAP

Now suppose the link between two replicas breaks (a **network partition**), and both are still running. Node 1 is the leader and holds a new price of 12. Node 2 still has 10. A customer asks **node 2** for the price.

Node 2 cannot reach node 1, so it cannot know whether its value is current. It has two choices:

- **Refuse to answer.** Nobody gets a wrong price, but this customer gets an error. The system chose **consistency** ("CP").
- **Answer 10.** The customer gets a reply, but it is out of date. The system chose **availability** ("AP").

There is no third choice, and no clever engineering can add one. That is the **CAP theorem**:

> **While a network partition lasts**, a system must give up either consistency or availability.

The letters have precise meanings:

- **C, consistency:** linearizability, as defined above
- **A, availability:** *every* request to a working node gets a proper answer, not an error
- **P, partition tolerance:** the system keeps its promises even when the network drops messages between nodes

CAP is often summarized as "pick two of three". That misleads, because partitions happen whether or not you pick them. The real choice is between C and A, and only while the partition lasts.

The choice can differ for each operation. A shop can let you add to your cart during a partition (AP), yet refuse to sell the last item twice (CP).

## On normal days: PACELC

Partitions are rare. Is consistency free the rest of the time? No. To be sure that a write is visible everywhere, a node must **wait** for others. If the nearest other replica is 80 ms away (round trip), a write that waits for it takes at least 80 ms.

**PACELC** ("pass-elk") adds this to CAP:

> If there is a **P**artition, choose **A**vailability or **C**onsistency. **E**lse, choose **L**atency or **C**onsistency.

| Type | During a partition | On normal days | Suits |
| --- | --- | --- | --- |
| **PC/EC** | Consistent | Consistent, slower | Payments, stock |
| **PA/EL** | Available | Fast, sometimes out of date | Feeds, carts, metrics |

The second half applies to *every* request, not only during rare faults, so it often matters more in practice.

## How to choose

Ask of each operation: **what does it cost if this answer is a few seconds old?**

| Operation | Cost of an old answer | Enough |
| --- | --- | --- |
| Show a like count | None | Eventual |
| Show my own new comment | Confusion | Read your writes |
| Show a conversation | Replies make no sense | Causal |
| Sell the last ticket | Two people have the same seat | Linearizable |

## One word, several meanings

*Consistency* is used for different ideas, which causes real confusion:

| Term | Meaning |
| --- | --- |
| The C in **CAP** | Linearizability: reads see the latest write |
| The C in **ACID** (the four promises of database transactions: atomicity, consistency, isolation, durability) | A transaction leaves the data obeying its rules, such as "every order has a customer" |
| **Serializable** | Whole *transactions* behave as if they ran one at a time. This concerns groups of operations, while linearizability concerns single reads and writes |
