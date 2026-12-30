# nats

Cliente NATS com JetStream (entrega garantida) em Pinto21. Não depende da
framework `micro`: serve qualquer programa.

```p21
use p21@OWNER/nats@v0

bus := nats.Connect("nats://127.0.0.1:4222")
bus.Stream("ORDERS", ["orders.>"])
```

`OWNER` é a conta do GitHub onde está este repositório. Depois de escrever o
`use`: `p21c mod tidy .` descarrega a versão e fixa-a no `p21.lock`.

O teste está no repositório `p21-micro` (`tests/nats_test.p21`).
