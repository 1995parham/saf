# saf

<p align="center">
<img alt="saf: a message queue on NATS JetStream. Three pandas wait in a queue, and the first one hands an envelope to a robot behind a counter." src=".github/assets/banner.webp" width="100%">
</p>

[![ci](https://img.shields.io/github/actions/workflow/status/1995parham/saf/ci.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=ci)](https://github.com/1995parham/saf/actions/workflows/ci.yml)
[![coverage](https://img.shields.io/codecov/c/gh/1995parham/saf?style=flat-square&logo=codecov&logoColor=white)](https://codecov.io/gh/1995parham/saf)
[![Go version](https://img.shields.io/github/go-mod/go-version/1995parham/saf?style=flat-square&logo=go&logoColor=white&color=00ADD8)](go.mod)
[![slides: nats101](https://img.shields.io/badge/slides-nats101-F59E0B?style=flat-square&logo=revealdotjs&logoColor=white)](https://1995parham-teaching.github.io/ie-lecture/lectures/nats101/#/1)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-F472B6?style=flat-square)](LICENSE)

Saf (صف) means queue in Persian. It is a small service that shows how [NATS JetStream](https://docs.nats.io/nats-concepts/jetstream) works as a message queue, in the place where many teams run RabbitMQ: one side takes events over HTTP, the other side processes them.

- 📮 **Nothing is lost while the consumer is away.** JetStream keeps the events in memory for an hour, and the consumer catches up when it is back.
- 🚨 **The sender knows when it failed.** If NATS cannot take an event, the API answers with an error instead of losing it silently.
- 🪞 **No duplicates.** Send the same `id` twice, and the consumer gets it once.
- 🔭 **One trace for the whole trip**, from the HTTP request to the consumer, in Jaeger. Prometheus metrics are there too.
- 🔌 **Outputs you can add.** An event goes to the log or to MQTT, and a new output is one small interface.

## Quick start

**1. Start everything.** You need Docker and [just](https://just.systems). This runs NATS, Jaeger, an MQTT broker, and both sides of Saf.

```bash
git clone https://github.com/1995parham/saf.git
cd saf
just dev up
```

**2. Send an event.** The payload is Base64; this one says `Hello World`.

```bash
curl -X POST http://127.0.0.1:1378/api/event \
  -H 'Content-Type: application/json' \
  -d '{"subject": "hello", "service": "OfferService", "id": "1", "payload": "SGVsbG8gV29ybGQ="}'
```

**3. See it arrive.** Send it a second time, and the log still shows one event, because the `id` is the same.

```bash
just dev logs saf-consumer
```

The traces are in Jaeger, at <http://127.0.0.1:16686>. By default Saf keeps one trace in ten.

## How it works

```mermaid
flowchart LR
    C(["your service"]) -->|"POST /api/event"| P["producer"]
    P -->|publish| J[("NATS JetStream<br/>keeps events for 1 hour")]
    J -->|pull, then ack| S["consumer"]
    S --> L["printer"]
    S --> M["MQTT"]

    classDef app fill:#F59E0B,stroke:#92400E,color:#1F1300
    classDef nats fill:#14B8A6,stroke:#0F5F56,color:#04211D
    classDef out fill:#F472B6,stroke:#9D174D,color:#3B0420
    class P,S app
    class J nats
    class L,M out
```

`saf producer` and `saf consumer` are two commands of one program. The consumer creates the stream when it starts, and it acknowledges an event only after it has handed it to the outputs.

## The API

`POST /api/event` takes this JSON:

| Field | Required | What it is |
| --- | --- | --- |
| `subject` | yes | the kind of event, letters and digits only |
| `service` | yes | who sends it: `OfferService`, `RideLifeCycleService` or `PromotionService` |
| `id` | no | the same `id` is delivered once |
| `payload` | no | the data, in Base64 |

It answers `200` when NATS has the event, `400` when the request is wrong, and `503` when NATS did not take it. `GET /healthz` answers `204`.

## Settings

Saf reads `config.toml` from the folder it runs in, and then environment variables that start with `saf_`, with two underscores between levels:

```bash
saf_nats__url=nats://127.0.0.1:4222 ./saf producer
```

There are examples for [MQTT](configs/config-with-mqtt.toml) and for [NATS with a password](configs/config-with-nats-auth.toml).

<details>
<summary><b>Add an output of your own</b></summary>

An output is called a channel. It gets its settings and a Go channel of events, and it runs until the program stops:

```go
type Channel interface {
	Init(logger *zap.Logger, tracer trace.Tracer, config any, eventChan <-chan TracedEvent)
	Run()
	Name() string
}
```

[`printer`](internal/infra/output/printer/printer.go) is the shortest example. Its name is the key under `channels.configurations` that turns it on.

</details>

<details>
<summary><b>Run it on Kubernetes</b></summary>

`charts/` has a Helm chart for each side, and `deployments/k8s/` has values for the official [NATS chart](https://github.com/nats-io/k8s).

```bash
helm install saf-producer ./charts/saf-producer
helm install saf-consumer ./charts/saf-consumer
```

</details>

## Should you replace RabbitMQ with it?

I started Saf to find out, because RabbitMQ on a cloud gave us trouble with CPU load and split brain. Our tests in real projects were not good, and RabbitMQ has become better at home in the cloud since newer Erlang releases. So measure with your own load before you move.

[docs/nats.md](docs/nats.md) has what I learned about JetStream on the way: clusters, super-clusters, and turning on passwords without downtime.

## Development

```bash
just build  # the saf program
just test   # the tests; starts the Docker services first
just lint   # golangci-lint
```

## License

[GPL-3.0](LICENSE). The illustration in the banner was made with an image model.
