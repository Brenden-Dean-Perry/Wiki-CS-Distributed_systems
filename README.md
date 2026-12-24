# Distributed Systems

A guide to building many machines that behave like one: why it is hard, and the techniques that make it work.

## What it is

Imagine a restaurant with one cook. Orders are simple: one person knows everything. Now hire ten cooks in three kitchens who can only pass notes to each other. You can serve far more people, and dinner continues if one cook goes home sick. But notes get lost, two cooks may make the same dish, and nobody knows the exact state of every kitchen.

A **distributed system** is a set of independent computers, called **nodes**, that communicate over a network and work together so that users see **one service**. The comparison with kitchens breaks down in one way: a cook can walk next door and look. A node can never look. It has only the messages it receives.

## What problem it solves

| Need | What one machine offers | What many machines offer |
| --- | --- | --- |
| **Capacity** | Limited by the largest machine you can buy | Add more machines |
| **Availability** | Stops when the machine stops | Others take over |
| **Latency** | Far from most users | Copies placed near users |
| **Isolation** | One fault can affect everything | Faults can be contained |

The price is a new kind of failure. A function call inside one program either returns or fails. A call to another machine has a third outcome: **you do not know**.

## Why these systems were created

Early systems were distributed because computers were scarce and in different places. Today the usual reasons are that internet services outgrew any single machine, and that users expect them never to stop. Large clusters of ordinary machines turned out to be cheaper than one giant machine, but only if software could handle constant small failures.

## Words to know first

| Word | Meaning here |
| --- | --- |
| **Node** | One computer (or running program) in the system |
| **Service** | A program that other programs call over the network |
| **Client** | Whoever makes the request. It can be a user's app or another service |
| **Latency** | The delay before an answer arrives |
| **State** | The data a system currently holds |
| **Cluster** | A group of nodes working together as one unit |
| **Replica** | One of several copies of the same data |

Other terms are explained where they first appear.

## A first example

An online shop asks a payment service to charge a customer 25.00:

```mermaid
sequenceDiagram
    participant S as Shop
    participant P as Payment service
    S->>P: Charge 25.00
    P->>P: Charge the card
    P--xS: "Done" (reply lost)
    Note over S: Timeout. Did it work?
```

The shop hears nothing. From its side, these four situations look **identical**:

1. The request never arrived, so there was no charge.
2. The service crashed before charging, so there was no charge.
3. The charge succeeded and the reply was lost.
4. The service is slow, and the charge is about to happen.

If the shop retries, it may charge twice. If it does not, it may never be paid. No choice of timeout removes this doubt. The solution is to make retrying *safe*, which [page 2](docs/02-Communication-and-Failure.md) shows.

Almost everything in this guide follows from that small example.

## Pages

1. [What makes it hard](docs/01-What-Makes-It-Hard.md): why some parts can fail while others carry on
2. [Communication and failure](docs/02-Communication-and-Failure.md): waiting, retrying safely, and surviving overload
3. [Time and ordering](docs/03-Time-and-Ordering.md): why clocks mislead, and what to use instead
4. [Replication](docs/04-Replication.md): keeping several copies of the data
5. [Consistency](docs/05-Consistency.md): what readers may see while the copies differ, including CAP
6. [Partitioning](docs/06-Partitioning.md): splitting data that is too big for one machine
7. [Consensus](docs/07-Consensus.md): how nodes agree, and how a leader is chosen
8. [Transactions across services](docs/08-Transactions-Across-Services.md): changes that must happen together in different places
9. [Designing and operating](docs/09-Designing-and-Operating.md): a full example, monitoring, testing, and a checklist

| If you are... | Read |
| --- | --- |
| New to the topic | 1, 2, 4, and 5, in that order. Then the worked design at the start of 9 |
| Building services that call each other | 2, 8, and 9 |
| Working on data storage | 3 to 7 |

Pages 3 and 7 are the most theoretical. It is fine to come back to them later.

## Related guides

- [Centralized vs. Decentralized vs. Distributed](../centralized-vs-decentralized-vs-distributed/README.md): how this structure compares with others
- [Decentralized Systems](../decentralized-systems/README.md): what changes when no single party is in charge. This guide assumes that one operator runs all the nodes, and that nodes may fail but do not lie

## Further reading

- Van Steen and Tanenbaum, [Distributed Systems, 4th edition](https://www.distributed-systems.net/), a full textbook
- Ongaro and Ousterhout, [In Search of an Understandable Consensus Algorithm](https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro), the Raft paper
- Daniel Abadi, [Consistency Tradeoffs in Modern Distributed Database System Design](https://cs.umd.edu/~abadi/papers/abadi-pacelc.pdf), the PACELC paper
- Martin Kleppmann, [A Critique of the CAP Theorem](https://arxiv.org/abs/1509.05393)
- Amazon Builders' Library, [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter)
