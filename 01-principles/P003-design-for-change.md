# P003 · Design for Change

> Build so that the inside of a system can change without the outside noticing.

## Why

Software that is used will change: new requirements, new failures, new versions of the platform underneath. What makes a change expensive is rarely the new code itself. It is everything that depends on the old behaviour: clients, other services, scripts, dashboards, people's habits.

Designing for change means deciding early which parts are a promise to others and which parts are free to evolve.

## In practice

- **Treat interfaces as contracts.** APIs, message formats, log messages that others search for: once someone depends on them, they change only on purpose.
- **Isolate what is likely to change.** Hardware, external providers and anything with its own failure modes sit behind a boundary of their own.
- **Reproduce before redesigning.** A failure I cannot trigger on demand is a failure I cannot prove I fixed.
- **Prefer changes that can be switched on gradually.** Per user, per environment, per feature, so a mistake reaches few people and can be undone without a deployment.
- **Keep the old path working until the new one has earned its place.**

## Example: scales that stopped reading every night

An application read weights from several weighing scales over the network. After the early-morning network cuts, the service would hang and stay hung. Every time, the systems team had to restart it by hand.

First I reproduced the failure: a simulated scale and a proxy that dropped connections the way the real network did. With the failure on demand, the cause was clear: reading the scales could block the threads that served the application, and nothing ever tried to reconnect.

Then I redesigned the reading:

- One reader per scale, each in its own thread, so one scale failing does not affect the others.
- Timeouts on every read, and reconnection with increasing waits between attempts.
- No reads on the application server's request threads.

What did not change was just as deliberate. The contract for the clients stayed the same, and so did the log messages, so the searches and dashboards the team already used in Grafana kept working. From the outside, the only visible difference was that nobody had to restart the service any more.

## Trade-offs

- **Not everything needs to be flexible.** Extension points nobody uses are complexity with no return. Design for the changes you can reasonably expect, not for every possible one.
- **Keeping a contract has a cost.** Sometimes the right decision is to break it, but then it is announced, versioned and planned, never a side effect.
- **Gradual rollouts need cleaning up.** Every switch that stays forever is one more path to test.

## Related

- [P001 · Understand Before Coding](P001-understand-before-coding.md)
- [P002 · Simplicity over Cleverness](P002-simplicity-over-cleverness.md)
- P004 · Maintainability First (coming)

## Revision history

| Version | Date | Summary |
| --- | --- | --- |
| 1.0 | 2026-12-24 | First version |
