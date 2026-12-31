---
title: Getting started
order: 1
---
`nats` is a NATS client with JetStream, which stores messages and delivers each
one at least once. It does not depend on the `micro` framework: any Pinto21
program can use it.

Add the import, then run `p21c mod tidy .` to download the package and pin its
version in `p21.lock`. The server must run with JetStream enabled (`nats-server -js`).

```p21
use p21.async
use p21@npinto21-dev/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("DOC_HELLO", ["doc.hello"])
    bus.Subscribe("doc.hello", "doc-hello", 30000, 5, 8,
        func(subject: string, headers: map[string]string, data: u8[], attempt: int) : int {
            @"received %1", data#string
            return nats.ACK
        })
    bus.Publish("doc.hello", "", {}, "{\"id\":1}"#u8[])
    async.Sleep(1000)
    bus.Close()
}
```

```output
received {"id":1}
```

Errors have the kind `nats`, or `timeout` when the server does not answer in time.

The examples of this documentation are complete. To try one, save it as `main.p21` in an empty folder and run
`p21c mod tidy .` once. Then use the commands below it, or `p21c run main.p21` when there are none. A line that ends in `&` leaves the program running: wait for it to start before the next line, and
stop it with `kill %1`.
They expect a server on port 4222: `nats-server -js`.
