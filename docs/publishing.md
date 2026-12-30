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

```p21
bus.Stream("ORDERS", ["orders.>"])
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

```p21
body := json.Object()
body.Set("id", json.Int(1))
_, err := bus.Publish("orders.created", "order-1", {}, json.Stringify(body)#u8[])
if (err != null) { @"not confirmed: %1", err.message }
```
