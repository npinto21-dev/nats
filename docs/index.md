---
title: Getting started
order: 1
---
`nats` is a NATS client with JetStream, which stores messages and delivers each
one at least once. It does not depend on the `micro` framework: any Pinto21
program can use it.

Add the import, then run `p21c mod tidy .` to download the package and pin its
version in `p21.lock`. `OWNER` is the GitHub account that hosts it. The server
must run with JetStream enabled (`nats-server -js`).

```p21
use p21.async
use p21@OWNER/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("ORDERS", ["orders.>"])
    bus.Subscribe("orders.created", "billing", 30000, 5, 8,
        func(subject: string, headers: map[string]string, data: u8[], attempt: int) : int {
            @"received %1", data#string
            return nats.ACK
        })
    bus.Publish("orders.created", "order-1", {}, "{\"id\":1}"#u8[])
    async.Sleep(1000)
    bus.Close()
}
```

Errors have the kind `nats`, or `timeout` when the server does not answer in time.
