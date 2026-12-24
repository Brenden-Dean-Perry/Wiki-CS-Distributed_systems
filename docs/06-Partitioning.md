[← Distributed Systems](../README.md) | [Previous: Consistency](05-Consistency.md) | [Next: Consensus →](07-Consensus.md)

# Partitioning

> **In short:** when the data is too big or too busy for one machine, split it by a key. Choosing that key well is the most important decision, and one that is hard to reverse.

Replication puts the *same* data on several nodes. **Partitioning** (also called **sharding**) puts *different* data on each, so that total size and write load can exceed what one machine handles.

Do not confuse it with a *network partition*, which is a fault. This partitioning is deliberate.

The two are normally combined. Each partition has several replicas:

| | Node 1 | Node 2 | Node 3 |
| --- | --- | --- | --- |
| Customers A–H | **Leader** | Follower | Follower |
| Customers I–P | Follower | **Leader** | Follower |
| Customers Q–Z | Follower | Follower | **Leader** |

## Choosing which data goes where

The **partition key** is the value that decides where a record lives.

| Method | How | Strength | Weakness |
| --- | --- | --- | --- |
| **Range** | Neighboring keys stay together: A–H, I–P | Efficient range queries | Hot spots, for example when all of today's data goes to one partition |
| **Hash** | A hash of the key decides | Spreads keys evenly | Range queries must ask every partition |
| **Directory** | A lookup table records each location | Flexible | The table must be highly available |

A useful combination is to hash one part and sort by another. Partitioning messages by `hash(conversation_id)` and sorting by time keeps each conversation together and in order, while spreading conversations evenly.

## Adding a node: the modulo problem

The obvious rule is `hash(key) % number_of_nodes`. It spreads keys well, until the number of nodes changes. For a key whose hash is 13:

- With 4 nodes: 13 % 4 = **1**
- With 5 nodes: 13 % 5 = **3**

It moves, and so does nearly everything else.

### Consistent hashing

Place both nodes and keys on a **ring** of hash values. A key belongs to the first node found going clockwise.

```mermaid
flowchart LR
    A((Node A<br/>at 100)) -->|"keys 101 to 400"| B((Node B<br/>at 400))
    B -->|"keys 401 to 800"| C((Node C<br/>at 800))
    C -->|"keys 801 to 999, then 0 to 100"| A
```

If node D joins at 600, it takes only keys 401 to 600 from C. Nothing else moves.

With few nodes, the gaps on the ring are uneven. So each server gets many positions, called **virtual nodes**, which evens out the load and spreads the work of joining across all servers.

This program compares the methods when a fifth node joins four:

```csharp
using System.Security.Cryptography;
using System.Text;

string[] keys = [.. Enumerable.Range(0, 10_000).Select(i => $"user-{i}")];

// Method 1: hash(key) % number of nodes
int movedByModulo = keys.Count(k => Hash(k) % 4 != Hash(k) % 5);

// Method 2: a hash ring with 200 virtual nodes per server
var before = BuildRing(4);
var after = BuildRing(5);
int movedByRing = keys.Count(k => Owner(before, k) != Owner(after, k));

Console.WriteLine($"Modulo: {movedByModulo * 100.0 / keys.Length:F1}% of keys moved");
Console.WriteLine($"Ring:   {movedByRing * 100.0 / keys.Length:F1}% of keys moved");

static uint Hash(string s) =>
    BitConverter.ToUInt32(SHA256.HashData(Encoding.UTF8.GetBytes(s)));

static (uint Position, int Node)[] BuildRing(int nodes) =>
[
    .. from node in Enumerable.Range(0, nodes)
       from replica in Enumerable.Range(0, 200)
       let position = Hash($"node-{node}#{replica}")
       orderby position
       select (position, node)
];

// The owner is the first point at or after the key, wrapping around to the start.
static int Owner((uint Position, int Node)[] ring, string key)
{
    uint h = Hash(key);
    foreach (var point in ring)
        if (point.Position >= h) return point.Node;
    return ring[0].Node;
}

// Output:
// Modulo: 79.7% of keys moved
// Ring:   22.0% of keys moved
```

A fifth node should ideally receive one-fifth of the keys (20%). The ring comes close. Modulo moves about four times as many, all crossing the network at once.

A simpler alternative that many databases use is to create a **fixed number of partitions** at the start, such as 1,024, far more than there are nodes. Keys never change partition. Whole partitions move between nodes.

## Hot spots

Even distribution of *keys* does not mean even distribution of *load*. If one celebrity account gets a million requests, its partition is overloaded and the others sit idle. Options:

- **Cache** the hot item: keep its answer in fast storage in front of the database.
- **Split the key:** write to `celebrity#0` through `celebrity#9` at random, and read all ten to combine. Writes spread out, and reads cost more.
- Give that customer a **dedicated partition**.

## What partitioning takes away

- **Queries without the partition key** must ask every partition (**scatter-gather**). Then the slowest one sets the speed. If each has a 1% chance of being slow, a query to 100 partitions has a $1 - 0.99^{100} \approx 0.63$ chance (63%) of being slow.
- **Joins** (queries that combine tables) between partitions need data to cross the network.
- **Transactions** across partitions need coordination. See [page 8](08-Transactions-Across-Services.md).
- **Unique values** other than the partition key are hard to enforce.

## Choosing a partition key

A good key:

1. Has many distinct values
2. Spreads load evenly, not just rows
3. Appears in most queries
4. Keeps data that changes together in the same partition

For a business application, `customer_id` often satisfies all four. `country` fails the first two, and `created_date` creates a hot spot on today.

Partition late. It is hard to undo, and indexes, caching, read replicas, and a larger machine often solve the problem first.
