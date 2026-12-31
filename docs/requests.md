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

### Example: Asking when nobody is listening

The server answers by itself with the status 503.

```p21
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    m, err := bus.Request("doc.prices", {}, "pen"#u8[], 1000)
    if (err != null) { error(err) }
    if (m.Status == 503) { @"nobody knows the prices" } else { @m.Data#string }
    bus.Close()
}
```

```output
nobody knows the prices
```

## Msg

An answer.

- `Subject` — the subject it arrived on.
- `Reply` — where to answer, or `""`.
- `Headers` — the headers, with names in lower case.
- `Status` — 0 for a normal message, or a code from the server. 503 means that nobody listens on the subject.
- `Data` — the body.

### Example: Asking the server about itself

JetStream answers questions too, in JSON.

```p21
use p21.json
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    m := bus.Request("$JS.API.INFO", {}, []#u8[], 1000)
    @m.Status
    @json.Parse(m.Data#string).Get("type").Str()
    bus.Close()
}
```

```output
0
io.nats.jetstream.api.v1.account_info_response
```
