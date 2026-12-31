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

### Example: Two groups, the same messages

`billing` and `stock` each receive every order. Inside a group, each message goes to only one.

```p21
use p21.async
use p21@npinto21-dev/nats@v0

func receive(bus: *nats.Conn, group: string, count: *int) {
    bus.Subscribe("doc.orders.*", group, 30000, 5, 1,
        func(subject: string, headers: map[string]string, data: u8[], attempt: int) : int {
            *count += 1
            return nats.ACK
        })
}

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("DOC_ORDERS", ["doc.orders.>"])
    billing := new(int)
    stock := new(int)
    receive(bus, "doc-billing", billing)
    receive(bus, "doc-stock", stock)
    for (i := 1; i <= 3; i++) { bus.Publish("doc.orders.created", "", {}, $"%i"#u8[]) }
    async.Sleep(500)
    @"billing %1, stock %2", *billing, *stock
    bus.Close()
    free(billing)
    free(stock)
}
```

```output
billing 3, stock 3
```

## ACK, RETRY, DROP

What a handler returns.

| Constant | Value | Effect |
|---|---|---|
| `ACK` | 0 | the message was handled |
| `RETRY` | 1 | deliver it again after 1, 2, 4... seconds, up to a minute |
| `DROP` | 2 | do not repeat it; send it to the `dlq` |

### Example: One message for each answer

The second is delivered again after a second. The third is never repeated.

```p21
use p21.async
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("DOC_ANSWERS", ["doc.answers"])
    bus.Subscribe("doc.answers", "doc-answers", 30000, 5, 1,
        func(subject: string, headers: map[string]string, data: u8[], attempt: int) : int {
            text := data#string
            @"%text, delivery %attempt"
            if (text == "busy" and attempt == 1) { return nats.RETRY }
            if (text == "broken") { return nats.DROP }
            return nats.ACK
        })
    for (text in ["good", "busy", "broken"]) { bus.Publish("doc.answers", "", {}, text#u8[]) }
    async.Sleep(2000)
    bus.Close()
}
```

```output
good, delivery 1
busy, delivery 1
broken, delivery 1
busy, delivery 2
```
