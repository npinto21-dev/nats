---
title: Receiving messages
order: 4
---
Subscribers with the same group name share the messages, so adding replicas adds
capacity. Different groups each receive every message.

Delivery is at least once: save the message identifier with your data, and skip one
already saved. Its header is `nats-msg-id`; header names arrive in lower case.

A message goes to the subject `dlq.<subject>`, in the stream `DLQ`, when the handler
gives up on it or after the last delivery. Nothing reads it for you.

## Conn.Subscribe

Receives the messages of a subject, including those already stored, and returns at
once. A stream must already store the subject.

- `subject` — the subject, which may have wildcards.
- `durable` — the group name. JetStream remembers its position across restarts.
- `ackWaitMs` — how long the server waits for an answer before delivering again. Make it longer than the slowest handler.
- `maxDeliver` — how many deliveries before the message goes to the `dlq`.
- `workers` — how many messages to handle at the same time.
- `h` — the handler. It receives the subject, the headers, the body and the delivery number, starting at 1, and returns `ACK`, `RETRY` or `DROP`. A panic counts as `RETRY`.

```p21
bus.Subscribe("orders.*", "billing", 30000, 5, 8,
    func(subject: string, headers: map[string]string, data: u8[], attempt: int) : int {
        order, err := json.Parse(data#string)
        if (err != null) { return nats.DROP }
        if (order.Get("id").Int() == 0) { return nats.RETRY }
        return nats.ACK
    })
```

## ACK, RETRY, DROP

What a handler returns.

| Constant | Value | Effect |
|---|---|---|
| `ACK` | 0 | the message was handled |
| `RETRY` | 1 | deliver it again after 1, 2, 4... seconds, up to a minute |
| `DROP` | 2 | do not repeat it; send it to the `dlq` |
