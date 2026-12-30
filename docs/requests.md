---
title: Request and reply
order: 5
---
Plain NATS, without JetStream: a question to whoever is listening, with no storage
and no second delivery.

## Conn.Request

Publishes a message and waits for one answer.

- `subject` — the subject.
- `headers` — extra headers, or `{}`.
- `data` — the body.
- `timeoutMs` — how long to wait. Then it fails with the kind `timeout`.

```p21
m, err := bus.Request("prices.get", {}, "pen"#u8[], 1000)
if (err != null) { error(err) }
if (m.Status == 503) { error("nobody is listening", "unavailable") }
@"%1", m.Data#string
```

## Msg

An answer.

- `Subject` — the subject it arrived on.
- `Reply` — where to answer, or `""`.
- `Headers` — the headers, with names in lower case.
- `Status` — 0 for a normal message, or a code from the server. 503 means that nobody listens on the subject.
- `Data` — the body.
