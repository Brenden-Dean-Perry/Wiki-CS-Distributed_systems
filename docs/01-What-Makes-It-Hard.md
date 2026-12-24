[← Distributed Systems](../README.md) | [Next: Communication and failure →](02-Communication-and-Failure.md)

# What makes it hard

> **In short:** on one computer, things usually work or fail together. Across a network, one part can fail while the rest carries on without knowing, and nobody can see the whole picture.

Three facts separate distributed systems from ordinary programs. Every technique in this guide responds to at least one of them.

## 1. Partial failure

When one computer fails, usually everything on it stops together. In a distributed system **some parts fail while others keep working**, and the working parts may not know. This is **partial failure**.

It is normal, not exceptional. If each machine has a 0.1% chance of being down at any moment, then the chance that *all* 1,000 machines are up is

$$
0.999^{1000} \approx 0.37
$$

So about 63% of the time, at least one machine is down. The system must be designed to work in that state.

Some failures are worse than a crash. A **gray failure** is a node that is half working: it answers health checks, but handles real requests 50 times slower than normal. Because it looks alive, traffic keeps going to it.

## 2. An unreliable network

A message can be lost, delayed, duplicated, or overtaken by a later one. TCP, the protocol under most internet traffic, hides some of this *within one connection*. It cannot tell you whether the other application **processed** your message before the connection broke.

A **network partition** occurs when nodes are running but some cannot reach others:

```mermaid
flowchart LR
    subgraph L["Side 1"]
        A((A)) --- B((B))
    end
    subgraph R["Side 2"]
        C((C)) --- D((D)) --- E((E))
        C --- E
    end
    B -. "link broken" .- C
```

To A and B, the nodes C, D, and E look dead. To C, D, and E, it is A and B that look dead. Both sides are wrong, and both may try to take over.

## 3. No shared clock or shared memory

Each node has its own clock, and the clocks disagree slightly. Each also has its own memory. By the time a node learns another node's state, that state may have changed. There is no place to stand from which you can see "the system right now".

## Eight false assumptions

A well-known list from engineers at Sun Microsystems, the **fallacies of distributed computing**, names what newcomers tend to assume:

| False assumption | What happens in reality |
| --- | --- |
| The network is reliable | Calls fail, so plan for timeouts and retries |
| Latency is zero | 100 calls of 1 ms each, one after another, take 100 ms |
| Bandwidth is infinite | Large payloads slow everything down |
| The network is secure | Encrypt and authenticate internal traffic too |
| Topology doesn't change | Machines and addresses come and go |
| There is one administrator | Several teams and providers control the path |
| Transport cost is zero | Encoding data uses CPU, and cloud providers charge for traffic |
| The network is homogeneous | Versions, hardware, and speeds are mixed |

## System models

*This section and the next are more theoretical. The terms return on page 7, so you can come back to them then.*

To argue that a design is correct, state what may go wrong. A **system model** is that list of assumptions.

**How can nodes fail?**

| Model | Meaning |
| --- | --- |
| Crash-stop | A node stops, and never returns |
| Crash-recovery | A node may restart, keeping what it saved to disk |
| Byzantine | A node may do anything, including lie |

**How does time behave?**

| Model | Meaning |
| --- | --- |
| Synchronous | Delays have a known upper limit |
| Asynchronous | Delays can be any length, so timeouts prove nothing |
| Partially synchronous | Usually well behaved, but with unpredictable bad periods |

Most practical systems within one organization assume **crash-recovery** with **partial synchrony**.

## Safety and liveness

Two kinds of promise appear throughout this guide:

- **Safety:** nothing bad ever happens. *"Two nodes never hold the same lock."*
- **Liveness:** something good eventually happens. *"Every request eventually gets an answer."*

Good designs protect safety **always**, even in bad network periods, and give up liveness for a while when they must. A bank would rather have a transfer wait than have it happen twice.
