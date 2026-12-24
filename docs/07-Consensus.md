[← Distributed Systems](../README.md) | [Previous: Partitioning](06-Partitioning.md) | [Next: Transactions across services →](08-Transactions-Across-Services.md)

# Consensus

> **In short:** a group of nodes can make safe decisions if every decision needs more than half of them, because two majorities always share a member.

**Consensus** means getting several nodes to agree on one value, and never change their minds, even though some may fail. Choosing a leader, ordering writes, and granting a lock are all the same problem underneath.

This page assumes nodes may crash but do not lie. For nodes that lie, see [Agreement without an authority](../../decentralized-systems/docs/05-Agreement-Without-an-Authority.md).

## Why a majority

The usual rule: a decision counts once **more than half** of the nodes accept it. It works because **any two majorities share at least one node**. In a cluster of 5, two groups of 3 must overlap. That shared node remembers the first decision and prevents a conflicting one.

It also makes network partitions safe. If 5 nodes split 2 and 3, only the side with 3 can decide. The side with 2 must stop.

To survive $f$ crashed nodes you need $2f + 1$ in total:

| Nodes | Majority | Failures survived |
| --- | --- | --- |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Four nodes survive no more failures than three, so clusters normally have an odd number. More nodes also make decisions slower, because more confirmations are needed. Three or five is typical.

## Raft, step by step

**Raft** is a consensus algorithm designed to be understandable. Its nodes keep identical copies of a **log**, an ordered list of commands. If every node applies the same commands in the same order, all reach the same state. This is **state machine replication**.

Each node is a **leader**, a **follower**, or a **candidate**.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: no heartbeat, timeout
    Candidate --> Leader: votes from a majority
    Candidate --> Candidate: split vote, try again
    Candidate --> Follower: another leader found
    Leader --> Follower: sees a higher term
```

### Electing a leader

1. Time is divided into numbered **terms**. The leader sends regular heartbeats.
2. A follower that hears nothing for a while increases the term and asks for votes.
3. Each node votes **at most once per term**, so two candidates cannot both get a majority.
4. Timeouts are **random**, so usually one node starts first and wins before others try.
5. A node refuses to vote for a candidate whose log is less up to date than its own. This keeps confirmed entries from being lost.

### Replicating a write

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: set x = 5
    L->>L: Add to own log
    L->>F1: Append "x = 5"
    L->>F2: Append "x = 5"
    F1-->>L: Saved
    Note over L: 2 of 3 have it: committed
    L-->>C: OK
    F2-->>L: Saved (later)
```

Once a majority has stored the leader's new entry, it is **committed**: it will survive as long as a majority of nodes does. The slow follower did not delay the client.

### When the leader fails

- **It crashes before a majority has the entry.** The client got no confirmation, and the entry may or may not survive.
- **It crashes after a majority has the entry.** The entry is safe. A new leader needs votes from a majority, and any majority includes at least one node that has the entry. By rule 5, that node refuses to vote for a candidate that lacks it. So only a node that *has* the entry can win.

In either case the client may see only a timeout and not know which happened. That is why [idempotency keys](02-Communication-and-Failure.md#idempotency-making-retries-safe) still matter.

## Split brain and fencing

**Split brain** is when two nodes both believe they are the leader. Majority voting ensures that only one can commit *inside* the cluster. The danger is when a leader acts on something **outside** it, such as a file store:

1. Leader A holds a **lease**, a lock that expires after 10 seconds.
2. A freezes for 15 seconds, perhaps because its runtime stops everything to free memory (a **garbage collection** pause).
3. The lease expires. B becomes leader and writes.
4. A wakes up, does not know that time has passed, and also writes.

A cannot protect against this by checking first, because it could freeze right after the check. The *storage* must do the checking. A **fencing token** is a number that increases with every new lease, and the storage rejects any number lower than one it has already seen:

```csharp
var storage = new Storage();

Console.WriteLine(storage.Write(token: 34, "from new leader B"));
Console.WriteLine(storage.Write(token: 33, "from old leader A, just back from a pause"));
Console.WriteLine($"Stored: {storage.Value}");

class Storage
{
    private long _highestToken;
    public string Value { get; private set; } = "";

    public string Write(long token, string value)
    {
        if (token < _highestToken)
            return $"token {token}: rejected (already saw {_highestToken})";

        _highestToken = token;
        Value = value;
        return $"token {token}: accepted";
    }
}

// Output:
// token 34: accepted
// token 33: rejected (already saw 34)
// Stored: from new leader B
```

## The FLP result

*Theory, and optional on a first read.*

Fischer, Lynch, and Paterson proved that in a fully **asynchronous** network (one with no limit on delays), no algorithm that makes no random choices can *guarantee* that consensus will finish if even one node may crash. The reason is familiar: a crashed node and a slow one cannot be told apart.

This does not make consensus impractical. Real algorithms keep **safety** always, and make progress whenever the network behaves reasonably. Raft's random timeouts make endless split votes very unlikely.

## Using it in practice

- **Do not write your own.** Use a proven system such as etcd, ZooKeeper, or Consul, or a database with consensus built in.
- **Keep it for small, vital data:** who the leader is, configuration, locks, and which node owns which partition. Every write costs a majority round trip.
- **Place nodes in separate failure domains.** Three nodes in one rack survive one machine failure, but not a rack failure. To survive the loss of a whole site, use three sites. With only two, one site holds at least half of the nodes, so losing it leaves no majority.
- **Avoid it where you can.** Work that is idempotent, mergeable, or owned by a single node needs no agreement.
