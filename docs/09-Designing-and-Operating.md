[← Distributed Systems](../README.md) | [Previous: Transactions across services](08-Transactions-Across-Services.md)

# Designing and operating

> **In short:** choose guarantees one operation at a time, make the system visible, and cause failures on purpose before they surprise you.

This page turns the earlier ideas into decisions, using one worked design. It then covers how to see and test what a distributed system is doing.

## A worked design: online shop

| Part | Decision | Reason | Page |
| --- | --- | --- | --- |
| Product pages | Read replicas and cache, eventual consistency | Many reads, and a price a few seconds old is acceptable if it is checked again at checkout | [5](05-Consistency.md) |
| Cart | Available during partitions, merge conflicts | Losing a sale is worse than an extra item in the cart | [5](05-Consistency.md) |
| Stock | Strong consistency, one leader per product | The last item must not be sold twice | [7](07-Consensus.md) |
| Payment | Idempotency key for each order | Retries must not charge twice | [2](02-Communication-and-Failure.md) |
| Order process | Saga | It involves an outside payment company | [8](08-Transactions-Across-Services.md) |
| Confirmation email | Outbox and queue | It may be late, but must not be forgotten | [8](08-Transactions-Across-Services.md) |
| Orders data | Partition by customer, when size requires it | Most queries are "my orders" | [6](06-Partitioning.md) |

One system, several consistency choices. Decide **per operation**, based on what a wrong or missing answer would cost.

## Seeing what is happening

No single machine has the full story, so the evidence must be collected.

| Signal | Answers | Example |
| --- | --- | --- |
| **Metrics** | Is something wrong? | Error rate rose from 0.1% to 4% |
| **Traces** | Where is it wrong? | 900 of 1,000 ms spent in the stock service |
| **Logs** | Why? | "Connection pool exhausted" |

A **trace** follows one request across services. It works by passing a **trace ID** along with every call and message, and recording it in every log line.

### Watch percentiles, not averages

If 99 requests take 10 ms and one takes 2,000 ms, the average is about 30 ms, which describes nobody's experience. **Percentiles** are clearer: **p99** is the time within which 99% of requests finish.

Rare slowness becomes common when requests fan out. With 10 parallel calls that each have a 1% chance of being slow, about 9.6% of user requests are slow ($1 - 0.99^{10} \approx 0.096$). This is **tail latency amplification**.

### Service level objectives

An **SLO** is a measurable target, such as "99.9% of checkouts succeed over 30 days". That allows about 43 minutes of full outage in the period. This allowance is the **error budget**: while some remains, release features. When it is spent, work on reliability.

## Changing a running system

Nodes are never all upgraded at the same instant, so **old and new versions always run together** for a while. Each must understand the other's messages and data.

To rename a database column safely (**expand and contract**):

1. Add the new column.
2. Write to both, read from the old.
3. Copy the existing data.
4. Read from the new.
5. Stop writing to the old, then remove it.

Release to a small share of traffic first (a **canary**), compare it with the rest, and be ready to go back.

## Testing failure

Rare failures are certain at scale, so cause them on purpose while people are watching:

- **Fault injection:** add delays, drop messages, and stop nodes in tests.
- **Chaos engineering:** run controlled failure experiments in realistic environments, with a clear hypothesis and a way to stop.
- **Restore drills:** a backup that has never been restored is only a hope.
- **Failover drills:** switch to the standby or a new leader regularly, so that it is routine.

## Design checklist

**Need**

- [ ] We have shown that one machine plus a standby is not enough.

**Communication**

- [ ] Every remote call has a timeout.
- [ ] Retries happen at one layer, with backoff, jitter, and a limit.
- [ ] Every operation that can be retried is idempotent.
- [ ] Queues and pools have limits, and we know what happens when they fill up.

**Data**

- [ ] The consistency need of each operation is written down.
- [ ] We know how many confirmed writes could be lost if a leader fails.
- [ ] No important decision depends on comparing clocks between machines.
- [ ] Backups exist and have been restored successfully.

**Failure**

- [ ] For each dependency, we know what users see when it is slow, not only when it is down.
- [ ] Replicas are in separate failure domains.
- [ ] Two nodes that both think they are the leader cannot cause damage.

**Operation**

- [ ] One request can be followed across all services.
- [ ] Old and new versions can run side by side.
- [ ] We have practiced failover.
