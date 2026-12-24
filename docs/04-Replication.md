[← Distributed Systems](../README.md) | [Previous: Time and ordering](03-Time-and-Ordering.md) | [Next: Consistency →](05-Consistency.md)

# Replication

> **In short:** keep several copies of the data so that losing one machine does not lose the data. The hard part is keeping the copies in step, and deciding how long a writer waits for them.

**Replication** means keeping the same data on several nodes. Each copy is a **replica**. It brings three benefits:

- **Survival:** if one machine dies, another has the data.
- **Faster reads:** several machines can answer.
- **Shorter distances:** a copy can sit near each group of users.

Data that never changes is easy to replicate: copy it once. All the difficulty comes from **changes**. The first question is *who is allowed to accept a write?*

## Option 1: a single leader

One replica, the **leader**, accepts all writes and passes them to the **followers**. Reads can go to any of them.

```mermaid
flowchart LR
    W[Writes] --> L[(Leader)]
    L --> F1[(Follower 1)]
    L --> F2[(Follower 2)]
```

Because one node puts all writes in order, two writes can never conflict. If the leader fails, a follower must be promoted, which is called **failover**. This is the most common design, and the usual one for relational databases. **Start here unless you have a reason not to.**

## Option 2: several leaders

Two or more replicas accept writes and exchange them, often one per region.

```mermaid
flowchart LR
    U[Users in Europe] --> A[(Leader in Europe)]
    V[Users in Asia] --> B[(Leader in Asia)]
    A <--> B
```

Writes are fast everywhere, and each region works if the link between them breaks. The price is **conflicts**: both leaders may change the same record before hearing from each other.

## Option 3: no leader

The client (or a node acting for it) sends each write to several replicas directly, and reads from several.

```mermaid
flowchart LR
    W[Writes] --> X[(Node 1)]
    W --> Y[(Node 2)]
    W --> Z[(Node 3)]
```

There is no failover, since no node is special. Conflicts are possible here too. Apache Cassandra is a well-known example.

## When is a write "saved"?

Suppose a leader has one follower. When should it tell the user "saved"?

| Choice | The leader answers... | Good | Bad |
| --- | --- | --- | --- |
| **Synchronous** | After the follower confirms | The write survives if the leader dies | Every write waits, and a stuck follower blocks writes |
| **Asynchronous** | Immediately | Fast | If the leader dies before copying, a write that the user was told is saved is **lost** |

With several followers there is a middle way: wait for one of them, or for a majority, and let the rest catch up. This is often called **semi-synchronous**.

The delay before a follower catches up is **replication lag**. It is usually under a second, but can grow to minutes under heavy load. What users see during that delay is the subject of the [next page](05-Consistency.md).

## Quorums: overlapping groups

Without a leader, how does a reader avoid the replicas that missed a write? By asking enough of them.

With 3 replicas, let each write wait for 2 confirmations, and each read ask 2 replicas:

| Node | Received the write? | Asked by the reader? |
| --- | --- | --- |
| 1 | Yes | No |
| 2 | **Yes** | **Yes** |
| 3 | Not yet | Yes |

Two out of three and two out of three **must share at least one node**, here node 2. The reader gets an old answer and a new one, and a version number shows which is newer. One node can be down, and both reads and writes still work.

The group that must respond is a **quorum**. For $N$ replicas, $W$ write confirmations, and $R$ replicas read, the groups are certain to overlap when

$$
R + W > N
$$

In the example, $2 + 2 > 3$.

**A caution:** overlap alone does not make the system behave like a single copy. While a write is still in progress, one reader may get the new value and a later reader the old one. Failed writes that reached only some replicas cause similar surprises.

## Resolving conflicts

If two replicas accept different changes to the same item, something must decide:

| Method | Drawback |
| --- | --- |
| **Avoid it:** always send one item's writes to the same leader | Needs re-routing when that leader fails |
| **Last write wins:** keep the one with the latest timestamp | Silently discards data, and depends on clocks ([page 3](03-Time-and-Ordering.md)) |
| **Keep both,** and let the application or user choose | More work |
| **Merge automatically** with a data type designed for it (a CRDT) | Works only for suitable data. See [Agreement by merging](../../decentralized-systems/docs/05-Agreement-Without-an-Authority.md#agreement-by-merging-crdts) |

## Replication is not backup

Replication copies mistakes too. If someone deletes a table, every replica deletes it within moments. Keep separate, tested backups.
