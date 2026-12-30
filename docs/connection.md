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

```p21
other := nats.Connect("nats://a.example.com:4222,nats://b.example.com:4222")
other.Close()
```

## Conn

The connection.

- `Log` — receives the text of each connection problem. It writes to standard error unless replaced.

```p21
bus.Log = func(text: string) { @"broker: %text" }
```

## Conn.Ready

Tells whether the connection is up at this moment.

```p21
if (not bus.Ready()) { @"reconnecting" }
```

## Conn.Close

Stops receiving, waits for the handlers in progress and disconnects. A message that
arrives meanwhile is returned to the server, for another replica.
