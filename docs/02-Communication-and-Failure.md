[← Distributed Systems](../README.md) | [Previous: What makes it hard](01-What-Makes-It-Hard.md) | [Next: Time and ordering →](03-Time-and-Ordering.md)

# Communication and failure

> **In short:** never wait forever, retry with care, and make every operation safe to repeat. These three habits prevent a large share of real problems.

Nodes can only send messages, and any message may go unanswered. This page covers how to call another node safely.

## Two styles of communication

| | Request and response | Messaging |
| --- | --- | --- |
| How it works | The caller waits for an answer (HTTP, gRPC) | The sender leaves a message in a **queue** or **log**, and the receiver handles it later |
| If the receiver is down | The call fails | The message waits |
| Good for | "I need the answer now" | "This must get done" |
| Watch out for | Failures that spread to callers | Delay, duplicates, and queues that grow without limit |

## Timeouts

A **timeout** is how long you wait before giving up. It is a guess, because a slow node and a dead one look the same:

- **Too short:** healthy but slow calls are abandoned and repeated, adding load.
- **Too long:** callers pile up waiting, and may run out of threads or connections.

Base it on measurements. If 99.9% of calls finish within 200 ms, a timeout a little above that gives up on roughly 1 healthy call in 1,000. Never leave a remote call without one.

## Retries

Many failures pass quickly, so trying again often works. Careless retries can turn a small problem into an outage, though.

**Retries multiply.** If three layers each make up to 3 attempts, one user request can become $3 \times 3 \times 3 = 27$ calls to the bottom layer, just when it is struggling. Retry at **one** layer.

**Retries synchronize.** If 1,000 clients fail together and all wait exactly one second, they all return together. The remedy has two parts:

- **Exponential backoff:** wait longer after each failure, for example up to 1, 2, 4, then 8 seconds, with a maximum.
- **Jitter:** choose a *random* time within that limit, so that clients spread out.

**Not every failure deserves a retry.** Retry timeouts and "temporarily unavailable". Do not retry "invalid card number", since the answer will not change.

## Idempotency: making retries safe

An operation is **idempotent** if doing it twice has the same effect as doing it once. "Set the address to X" is idempotent. "Add 25.00 to the bill" is not.

An **idempotency key** makes the second kind safe. The client creates a unique ID for the *intention* and sends the same ID with each retry. The server remembers the result for each ID.

```csharp
var service = new PaymentService();

// The client sends one charge, times out, and retries with the SAME key.
var key = "order-1001-payment";
Console.WriteLine(service.Charge(key, 25.00m));
Console.WriteLine(service.Charge(key, 25.00m));
Console.WriteLine($"Total charged: {service.TotalCharged}");

class PaymentService
{
    private readonly Dictionary<string, string> _results = [];
    public decimal TotalCharged { get; private set; }

    public string Charge(string idempotencyKey, decimal amount)
    {
        if (_results.TryGetValue(idempotencyKey, out var saved))
            return $"{saved} (replayed)";

        TotalCharged += amount;
        return _results[idempotencyKey] = $"receipt-{_results.Count + 1}";
    }
}

// Output:
// receipt-1
// receipt-1 (replayed)
// Total charged: 25.00
```

This solves the shop's problem from the [README](../README.md): when in doubt, retry with the same key.

The example keeps everything in memory. A real service needs more:

- **Save the key and the change together,** in one database transaction (all of it is saved, or none). Otherwise a crash between the two brings the problem back.
- **Pass the key on.** If the money is really moved by an outside card company, your database transaction cannot include it. Send that company an idempotency key too. Many payment APIs accept one.
- **Handle two requests at once.** Let the database refuse a second row with the same key (a **unique constraint**).
- **Reject a reused key with different details,** such as another amount. That is a bug in the client.

## Delivery guarantees

| Guarantee | How | Risk |
| --- | --- | --- |
| **At most once** | Send, never retry | Loss |
| **At least once** | Retry until acknowledged | Duplicates |
| **Exactly once** | Not possible for delivery alone, because a lost reply looks like a lost message | n/a |

What is achievable is **exactly-once *effect***: deliver at least once, and make the receiver ignore duplicates. When a product advertises "exactly once", this is generally what it means, and usually only inside that product. An email sent or a card charged elsewhere still needs its own protection.

## Detecting failure

Nodes send regular **heartbeats**, small "I am alive" messages. After several are missed, the node is *suspected* of having failed.

Suspected is the right word. In an asynchronous network, no detector can be both always right and guaranteed to notice every failure. A system must therefore remain safe **even when it wrongly declares a node dead**. [Page 7](07-Consensus.md) shows how.

## Protecting against overload

One slow service can bring down everything that calls it. This is a **cascading failure**.

```mermaid
flowchart LR
    A[Web app] --> B[Orders]
    B --> C[Payments: slow]
    C -. "threads fill up" .-> B
    B -. "threads fill up" .-> A
```

| Technique | What it does |
| --- | --- |
| **Circuit breaker** | After repeated failures, stop calling for a while and fail at once. Then test with a few calls |
| **Bulkhead** | Give each dependency its own limited pool of threads or connections, so one cannot use them all |
| **Load shedding** | Reject extra requests early, so that accepted ones succeed |
| **Backpressure** | Tell the sender to slow down, instead of queuing without limit |
| **Deadline propagation** | Pass on the time remaining, so nobody works on a request the user has abandoned |

A **circuit breaker** is named after the electrical one, and works similarly: it cuts the connection to limit damage. The difference is that the software version tests by itself whether it can reconnect.
