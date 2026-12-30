# nats

NATS client for Pinto21, with JetStream: stored messages, at-least-once delivery,
automatic reconnection and a dead letter queue.

```p21
use p21@OWNER/nats@v0

func main() {
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("ORDERS", ["orders.>"])
    bus.Publish("orders.created", "order-1", {}, "{\"id\":1}"#u8[])
    bus.Close()
}
```

`OWNER` is the GitHub account that hosts this repository. `p21c mod tidy .`
downloads the package and pins its version.

- [Getting started](docs/index.md)
- [Full reference](docs/reference.md)
- [Changelog](CHANGELOG.md)
