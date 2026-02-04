# mpsc-completion

> An abstract multi-producer single-receiver sequencing-protocol for converging / synchronizing multiple processes as `completed`

## Protocol

The objective of this protocol is to allow a receiver of messages to know when every participant has `completed` their work.

0. The receiever ought make available an idempotent `mpsc-completion-hello` message and a `mpsc-completion-done` that consumers can easily send.
   - An optional `name` attribute may be provided to identify the participant. if the name is heirarchical, colon separation is recommended.
1. Each client transmits a `mpsc-completion-hello` message when it begins it's process, at an early opportunity.
2. Clients send data or do work as usual.
3. Clients send a `mpsc-completion-done` message when they terminate
4. Receiever knows to expect no new messages if it has the same number of `mpsc-completion-hello` messages as `mpsc-completion-done` messages.

### Notes:

- Supervisor processes that can spawn producing processes should fire a `mpsc-completion-hello` if they wish to keep the channel open.

## Other `completion` related mentions

- [`ExtendableEvent#waitUntil`](https://developer.mozilla.org/en-US/docs/Web/API/ExtendableEvent/waitUntil) in `ServiceWorkers` allows multiple event listeners to signal when they are done processing an event, allowing for long running execution before the event is fully processed / consumed.
