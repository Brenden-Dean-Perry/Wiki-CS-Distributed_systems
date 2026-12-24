[← Distributed Systems](../README.md) | [Previous: Communication and failure](02-Communication-and-Failure.md) | [Next: Replication →](04-Replication.md)

# Time and ordering

> **In short:** clocks on different machines disagree, so timestamps cannot be trusted to show what came first. Counters passed along with messages can.

"Which happened first?" sounds simple. Across machines, often there is no reliable answer from a clock, and sometimes there is no answer at all.

## Why clocks mislead

Every computer has a quartz clock that runs slightly fast or slow. The **Network Time Protocol** (NTP) corrects it regularly, but machines still differ, typically by milliseconds and occasionally by much more. A correction can even move a clock **backwards**.

See what happens when a database keeps the write with the latest timestamp, a rule called **last write wins**. Node B's clock is 50 ms behind:

| Real order | Node | Action | Timestamp recorded |
| --- | --- | --- | --- |
| 1st | A | Set name to "Ann" | 10:00:00.100 |
| 2nd, 20 ms later | B | Set name to "Anna" | 10:00:00.070 |

The second write is newer, but has the smaller timestamp. The database keeps "Ann", and the user's correction vanishes without an error.

### Two kinds of clock

| Clock | Answers | Use it for |
| --- | --- | --- |
| **Wall clock** (time of day) | "What time is it?" | Showing dates to people |
| **Monotonic clock** (never goes back) | "How long did that take?" | Timeouts and durations |

In C#, `DateTime.UtcNow` reads the wall clock and `Stopwatch` is monotonic. Monotonic values from two different machines cannot be compared.

## Happened-before

Leslie Lamport's insight was that we rarely need the *time*. We need to know whether one event **could have influenced** another. Event *a* **happened before** event *b* if:

1. they are on the same node and *a* came first, or
2. *a* is the sending of a message and *b* is its receipt, or
3. a chain of these steps connects them.

If neither happened before the other, they are **concurrent**. That does not mean "at the same instant". It means **neither could have known about the other**.

For example, Ana posts a question, Ben reads it, and Ben replies. The question *happened before* the reply. Meanwhile Cara, who has seen neither, posts a photo. Her photo is *concurrent* with both, whatever the clock on the wall said.

The next two sections turn this idea into numbers. If you only need the practical advice, skip to the [rules at the end](#practical-rules).

## Lamport clocks

A **Lamport clock** is a counter on each node:

- Add 1 for each local event or send, and attach the counter to every message.
- On receipt, set the counter to $\max(\text{own}, \text{received}) + 1$.

```mermaid
sequenceDiagram
    participant A as Node A
    participant B as Node B
    Note over A: event, clock = 1
    A->>B: send, clock = 2
    Note over B: was 0, now max(0, 2) + 1 = 3
    Note over B: event, clock = 4
    B->>A: send, clock = 5
    Note over A: was 2, now max(2, 5) + 1 = 6
```

If *a* happened before *b*, then *a*'s number is smaller. **The reverse does not hold:** a smaller number does not prove that it came first. So Lamport clocks can put all events in one consistent order (using node IDs to break ties), but they cannot detect concurrency.

## Vector clocks

Sometimes you must know whether two changes conflict. A **vector clock** keeps one counter *per node*. Comparing two of them shows whether one came first or they are concurrent:

- If *y* is ahead in at least one place and behind in none, *x* happened before *y*.
- If each is ahead somewhere, they are concurrent.

In the example, the three positions count the updates seen from nodes A, B, and C:

```csharp
int[] a = [2, 0, 0];   // node A made two updates
int[] b = [2, 1, 0];   // node B saw both of A's updates, then made one
int[] c = [2, 0, 1];   // node C also saw A's updates, but not B's

Console.WriteLine($"a vs b: {Compare(a, b)}");
Console.WriteLine($"b vs c: {Compare(b, c)}");

static string Compare(int[] x, int[] y)
{
    bool xAhead = x.Zip(y).Any(p => p.First > p.Second);
    bool yAhead = x.Zip(y).Any(p => p.First < p.Second);

    return (xAhead, yAhead) switch
    {
        (true, true)   => "concurrent (a conflict)",
        (true, false)  => "first happened after second",
        (false, true)  => "first happened before second",
        (false, false) => "same version"
    };
}

// Output:
// a vs b: first happened before second
// b vs c: concurrent (a conflict)
```

B and C edited the same version without seeing each other's change. That is a real **conflict**, and the system knows it, instead of silently dropping one edit.

| | Lamport clock | Vector clock |
| --- | --- | --- |
| Size | One number | One number per node |
| Gives one total order | Yes, with a tie-break | No |
| Detects concurrency | No | Yes |

## Other approaches

- **One node assigns the order.** A leader or sequencer numbers events 1, 2, 3. This is the simplest and most common method. See [Consensus](07-Consensus.md).
- **Hybrid logical clocks** combine wall-clock time with a counter, so timestamps stay close to real time *and* respect happened-before.
- **Clocks with known error.** Google's Spanner database uses special hardware to know the *maximum* possible clock error, then waits that long before confirming a write, so that timestamp order matches real order.

## Practical rules

- Never use wall-clock timestamps alone to decide which write survives, unless losing one is acceptable.
- Use a monotonic clock to measure durations.
- When order matters, give one node the job of assigning it.
