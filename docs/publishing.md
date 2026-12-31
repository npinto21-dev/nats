---
title: Streams and publishing
order: 3
---
A stream is where JetStream stores the messages of a set of subjects. A subject has
parts separated by dots; `*` stands for one part and a final `>` for all the rest.

## Conn.Stream

Creates a stream, stored on disk, that discards repeated identifiers for 2 minutes.
An existing stream is left exactly as it is, so in production whoever runs NATS
decides its replicas and retention.

- `name` — the stream name, usually in capitals.
- `subjects` — the subjects it stores.

### Example: A subject without a stream

JetStream only keeps the subjects of a stream. The others are refused.

```p21
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("DOC_STREAM", ["doc.stream.>"])
    bus.Publish("doc.stream.created", "", {}, "pen"#u8[])
    @"stored"
    _, err := bus.Publish("doc.nowhere", "", {}, "pen"#u8[])
    @err.kind
    bus.Close()
}
```

```output
stored
nats
```

## Conn.Publish

Publishes a message and returns once JetStream has stored it. It fails when no
stream stores the subject. After a failure the message may or may not be stored:
publish again with the same identifier, which never creates a second copy within
the 2 minutes.

- `subject` — the subject, without wildcards.
- `id` — a unique identifier, or `""` to never discard repetitions.
- `headers` — extra headers, or `{}`.
- `data` — the body.

### Example: Sending the same order twice

The identifier is the same, so the second copy is discarded. It is safe to repeat after a failure.

```p21
use p21.async
use p21.json
use p21.time
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("DOC_PUBLISH", ["doc.publish"])
    bus.Subscribe("doc.publish", "doc-publish", 30000, 5, 1,
        func(subject: string, headers: map[string]string, data: u8[], attempt: int) : int {
            @"received %1", data#string
            return nats.ACK
        })

    order := json.Object()
    order.Set("id", json.Int(1))
    id := $"order-%1", time.NowMs()
    for (i := 0; i < 2; i++) {
        _, err := bus.Publish("doc.publish", id, {}, json.Stringify(order)#u8[])
        if (err != null) { @"not confirmed: %1", err.message }
    }
    async.Sleep(500)
    bus.Close()
}
```

```output
received {"id":1}
```
