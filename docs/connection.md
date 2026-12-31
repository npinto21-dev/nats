---
title: Connection
order: 2
---
One connection serves the whole program and can be used from many tasks at once.
When it drops, it reconnects by itself, waiting from 100 ms up to about 13 seconds
between attempts, and receives again. While it is down, `Publish` and `Request`
fail with the kind `nats`.

## Connect

Connects and authenticates. It tries the addresses in order and fails when none
answers within 5 seconds.

- `urls` — one address, or several of the same cluster separated by commas.

| Address | Meaning |
|---|---|
| `nats://host:4222` | plain, or TLS when the server requires it |
| `tls://host:4222` | always TLS, with the certificate verified |
| `nats://user:password@host:4222` | user and password |
| `nats://token@host:4222` | token |

NKEY, JWT and client certificates are not supported.

### Example: An address that does not answer

With several addresses, the ones that fail are skipped.

```p21
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:1,nats://127.0.0.1:4222")
    @bus.Ready()
    bus.Close()

    _, err := nats.Connect("nats://127.0.0.1:1")
    @err.kind
}
```

```output
true
nats
```

## Conn

The connection.

- `Log` — receives the text of each connection problem. It writes to standard error unless replaced.

### Example: Problems in the logs of the program

Without this, they go to the error output.

```p21
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Log = func(text: string) { @"broker: %text" }
    @"connected"
    bus.Close()
}
```

```output
connected
```

## Conn.Ready

Tells whether the connection is up at this moment.

### Example: Saying that the broker is down

`Ready` answers at once. It does not ask the server.

```p21
use p21@npinto21-dev/nats@v0

func state(bus: *nats.Conn) : string {
    if (bus.Ready()) { return "connected" }
    return "reconnecting"
}

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    @state(bus)
    bus.Close()
}
```

```output
connected
```

## Conn.Close

Stops receiving, waits for the handlers in progress and disconnects. A message that
arrives meanwhile is returned to the server, for another replica.

### Example: Finishing what was started

The handler takes half a second, and `Close` waits for it.

```p21
use p21.async
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("DOC_CLOSE", ["doc.close"])
    bus.Subscribe("doc.close", "doc-close", 30000, 5, 1,
        func(subject: string, headers: map[string]string, data: u8[], attempt: int) : int {
            @"starting"
            async.Sleep(500)
            @"finished"
            return nats.ACK
        })
    bus.Publish("doc.close", "", {}, []#u8[])
    async.Sleep(300)
    bus.Close()
    @"closed"
}
```

```output
starting
finished
closed
```
