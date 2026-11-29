# infinimesh: the open source device layer for your IoT and AI stack

> infinimesh is an Apache-2.0, self-hosted IoT backend in Go. Device identity, per-customer and per-partner access, shadow state, MQTT 3.1.1/5 and HTTP. Addons stream to Kafka, Postgres, InfluxDB, webhooks and more.

Canonical page: https://infinimesh.org/

Apache-2.0, self-hosted, written in Go.

# The device layer for your IoT and AI stack.

infinimesh handles device identity, access and state. Your data goes to the tools you already use: Kafka, Postgres, InfluxDB, a webhook. No dashboard you have to adopt. The open source core is complete and free. No feature is held back for a paid tier.

- [Run it in 5 commands](https://infinimesh.org/#start)
- [Device examples](https://github.com/infinimesh/docs)
- [Source on GitHub](https://github.com/infinimesh/core)
- [API reference](https://infinimesh.org/api/)

The current release is [v3.4.5](https://github.com/infinimesh/core/releases/tag/v3.4.5) for core, inf-cli, platform-operator and the Helm chart.

## How it works

Devices connect over MQTT 3.1.1 or 5, or send their own JSON over HTTP with `POST /v1/ingest` and a device token. The bridge checks the device certificate and topic. The shadow keeps reported and desired state. Addons read the stream and write it where you want it.

Data flow: devices (ESP32, Pico W, gateways) to the MQTT bridge (3.1.1 / 5, QoS 0-2, TLS 8883) or the HTTP API (REST, gRPC, Connect), then the registry and shadow (identity, permission graph, reported / desired state), then addons, then your stack (Kafka / KafScale, Postgres / Timescale, InfluxDB, webhook, MQTT broker, S3, Snowflake, and more). Desired state goes back to the device.

## Access is the data model

Accounts, namespaces and devices form a graph. Share a namespace with a customer at READ, and with their service partner at MANAGE. Each one sees their devices and nothing past them. This is in the open source core, not a paid tier.

Relevant if you sell connected products in the EU and need to give customers access to their device data under the Data Act. infinimesh gives you the access model. It does not make you compliant by itself.

## Who it is for

### Device makers

You run your own backend and need each customer, and their partners, to see only their devices.

### Teams with a data stack

You already have Kafka, Postgres or a warehouse and want devices to feed it, not a second dashboard.

### Self-hosters

You want the backend on your servers, under Apache-2.0, without a price list per device.

### Stable v1 API

REST under /v1, gRPC and Connect from one proto schema. Breaking changes are checked against the v1.0.0 tag. [Versioning policy](https://github.com/infinimesh/core/blob/main/docs/api-versioning.md), [API reference](https://infinimesh.org/api/).

## When not to use it

### You want an all-in-one UI

No dashboards. Rules and alarms on device state are in core, but charts are up to you. Use Grafana on top of an addon, or ThingsBoard.

### You need OTA inside the core process

Firmware delivery is a separate addon you build: hawkBit, Mender, or a signed webhook. None of them is a published image.

### You need an HA broker cluster now

Bridge sessions can live in Redis, so a restart keeps them. A tested multi-replica broker cluster is not there yet.

## New in 3.4

- **3.4.5: current release.** Security and bugfix release for core, inf-cli, platform-operator and the Helm chart at [v3.4.5](https://github.com/infinimesh/core/releases/tag/v3.4.5). Updates markdown-it, Vitest, minimatch and glob. Local CLI examples use the Compose domain and require a namespace for device creation. MQTT rejection reasons distinguish credentials, authorization and registry failures. Adds a first-device walkthrough (sample template and certificate, TLS MQTT, shadow verification). The OTA addons stay at addons v3.4.2.
- **3.4.4.** Built with Go 1.27.3, which fixes CVE-2026-111943 in crypto/x509. See the [v3.4.4 release](https://github.com/infinimesh/core/releases/tag/v3.4.4).
- **3.4.3: /v3 module path.** Core, inf-cli, platform-operator and the Helm chart shipped at [v3.4.3](https://github.com/infinimesh/core/releases/tag/v3.4.3). The Go module path is `github.com/infinimesh/core/v3`, so Go code imports core with the `/v3` suffix. See the [Go reference](https://pkg.go.dev/github.com/infinimesh/core/v3). The OTA addons stay at addons v3.4.2.
- **3.4.2: OTA addons released.** The hawkBit, Mender and signed webhook addons are released in [addons v3.4.2](https://github.com/infinimesh/addons/releases/tag/v3.4.2). You build them from source. There are no published images. Core 3.4.2 lets the webhook addon token read its namespace webhook URL, so the webhook addon needs core 3.4.2 or newer.
- **3.4.1: OTA requests and a reliable stream.** An account asks for a firmware version and the OTA addon sets the target. On reported state the addon token can write only `reported.ota`, and `inf plugins rotate` replaces it. The shadow stream keeps every update across reconnects, with a 256-event replay window per namespace and a full resync after a larger gap. [Changelog](https://github.com/infinimesh/core/blob/main/CHANGELOG.md).
- **3.4: Rules and alarms.** A CEL condition on device state, such as `reported.temp > 70`, raises an alarm. Ack and clear it in the console, the API or `inf alarms`. Cooldown and repeat stop alarm storms. [Rules docs](https://github.com/infinimesh/core/blob/main/docs/rules.md).
- **3.4: OTA contract.** Core stores the target version per device and the status the device reports back. An OTA addon registers through the plugins API first, then the namespace switch turns on. hawkBit, Mender, and the signed webhook addon do the delivery. You build them. [OTA docs](https://github.com/infinimesh/core/blob/main/docs/ota.md).
- **3.4: Audit and quotas.** Alarm, plugin and OTA actions are logged with who did them. Each namespace can cap devices and messages per second. Zero means no limit.
- **3.4: CoAP and Redis sessions.** A CoAP gateway takes JSON on UDP 5683 for small devices on a private network. `MQTT_SESSION_STORE=redis` keeps bridge sessions across restarts. [CoAP docs](https://github.com/infinimesh/core/blob/main/docs/coap.md).

## Addons

Each addon is a small separate service that reads device state and writes it out. Writing your own is mostly reading one stream: one stream per account or namespace, with device added and removed events, and an event id on every message so retries can drop duplicates. A read-only streaming token lets a long-running addon follow it without a per-device token. [Stream docs](https://github.com/infinimesh/core/blob/main/docs/shadow.md), [addons repo](https://github.com/infinimesh/addons).

All addons ship as source in the [addons repo](https://github.com/infinimesh/addons). You build them yourself. There are no published images and no Helm entries. The latest addons release is [v3.4.2](https://github.com/infinimesh/addons/releases/tag/v3.4.2).

### Data sinks and connectors

- [Kafka / KafScale](https://github.com/infinimesh/addons/blob/main/kafka/README.md): one JSON record per shadow update on a Kafka topic, keyed by device id. Works with Apache Kafka and [KafScale](https://kafscale.io/).
- [Postgres / TimescaleDB](https://github.com/infinimesh/addons/blob/main/postgres/README.md): one row per shadow update in a Postgres table, optionally a TimescaleDB hypertable.
- [InfluxDB 2 and 3](https://github.com/infinimesh/addons/blob/main/influxdb/README.md): one point per shadow update, written with the official v2 client.
- [Webhook](https://github.com/infinimesh/addons/blob/main/webhook/README.md): one HTTP POST with a JSON body per shadow update, with retries and backoff.
- [MQTT bridge](https://github.com/infinimesh/addons/blob/main/mqttbridge/README.md): publishes shadow updates as JSON to an MQTT broker you already run.
- [RedisTimeSeries](https://github.com/infinimesh/addons/blob/main/timeseries/README.md): writes every number in reported state to RedisTimeSeries.
- [Redis stream](https://github.com/infinimesh/addons/blob/main/redisstream/README.md): writes reported state to the Redis stream `objects`, which the Elasticsearch, Snowflake and SAP HANA sinks read.

### OTA addons

Firmware delivery is a separate addon you build: [hawkBit](https://github.com/infinimesh/addons/blob/main/ota-hawkbit/README.md), [Mender](https://github.com/infinimesh/addons/blob/main/ota-mender/README.md), or a [signed webhook](https://github.com/infinimesh/addons/blob/main/ota-webhook/README.md). The signed webhook needs core 3.4.2 or newer. None of them is a published image.

## AI ready

AI agents and LLMs need device data with the same access rules as people. infinimesh has that model already. Device state will be available to AI agents over MCP and to any LLM through addons, scoped by the same permission graph. An agent sees only the devices its token can see.

You can run models locally with vLLM or Ollama, so device data stays on your servers. Hosted APIs work too, if you choose them.

- MCP server (coming soon, not built yet): read device state and set desired state from an AI agent, within the token's permissions.
- LLM addon (coming soon, not built yet): send device state to any OpenAI-compatible API: vLLM, Ollama, Mistral, OpenAI, Anthropic, Gemini.

Neither exists today. Until they ship, use the webhook or MQTT bridge addon to feed your own agent.

## How it compares

| Feature | infinimesh | ThingsBoard CE | Magistrala CE | EMQX |
|---|---|---|---|---|
| License | Apache-2.0, complete core, nothing held back | Apache-2.0, paid PE | Apache-2.0, paid EE | BSL for recent versions |
| Per-customer device access | Graph in core | Customer hierarchy in PE | Yes | No device registry |
| Device shadow | Yes | Attributes | No | No |
| Dashboards and rules | Rules and alarms, no dashboards | Yes | Moved to EE | Rules engine |
| OTA firmware updates | OTA contract in core, delivery through addons you build yourself (hawkBit, Mender, signed webhook) | Built in | Not in core, the separate edge Agent does binary updates | Not a device backend |
| Stack | Go services | Java | Go, many services | Erlang |

Sources: [ThingsBoard CE vs PE](https://thingsboard.io/ce-vs-pe-diff/), [Magistrala CE/EE](https://www.absmach.eu/blog/magistrala-community-edition-enterprise-edition/), [EMQX license](https://www.emqx.com/en/blog/adopting-business-source-license-to-accelerate-mqtt-and-ai-innovation). Checked 2026-10-12. [Magistrala Agent](https://github.com/absmach/agent) and [Magistrala docs](https://absmach.eu/docs/magistrala/) for OTA, checked 2026-10-16.

## Quickstart

One machine with Docker Compose.

```
git clone https://github.com/infinimesh/core.git
cd core
cp .env.example .env
docker compose up -d
```

`.env.example` pins `INFINIMESH_VERSION=v3.4.5`. On Kubernetes, the Helm chart is `helm install infinimesh oci://ghcr.io/infinimesh/charts/infinimesh --version 3.4.5`.

Open http://console.127.0.0.1.nip.io

Log in as `infinimesh` / `infinimesh`. Change the password right away.

CLI:

```
brew tap infinimesh/inf-cli https://github.com/infinimesh/inf-cli
brew install inf
inf login api.127.0.0.1.nip.io:443 infinimesh infinimesh --insecure-skip-verify
```

The local certificate is self-signed, so the CLI skips the check. Use a 3.4 CLI with a 3.4 core. The [CLI guide](https://github.com/infinimesh/docs/blob/main/guides/cli-getting-started.md) covers quotas, rules, OTA and audit.

Then connect a device: [ESP32 over MQTT](https://github.com/infinimesh/docs/tree/main/examples/esp32-mqtt), [ESP32 over HTTP](https://github.com/infinimesh/docs/tree/main/examples/esp32-http), [Pico W](https://github.com/infinimesh/docs/tree/main/examples/picow-mqtt), or [curl](https://github.com/infinimesh/docs/tree/main/examples/curl). Small boards that time out on TLS: read the [small-device TLS guide](https://github.com/infinimesh/docs/blob/main/guides/small-devices-tls.md).

## Docs and machine-readable pages

- [Docs and examples](https://github.com/infinimesh/docs)
- [API reference](https://infinimesh.org/api/) and [API markdown](/api/index.md)
- [llms.txt](https://infinimesh.org/llms.txt)
- [llms-full.txt](https://infinimesh.org/llms-full.txt)

Apache-2.0. [github.com/infinimesh](https://github.com/infinimesh). 2018 to 2026, the infinimesh open source project.

Related open source: [KafScale](https://kafscale.io/), [KafClaw](https://github.com/KafClaw/KafClaw), [Scalytics open source](https://www.scalytics.io/open-source). Initiated by [Alexander Alten](https://www.novatechflow.com/2026/10/infinimesh-34-device-layer.html).

infinimesh is part of [Lascaris](https://www.scalytics.io/lascaris), the governed and supported platform from Scalytics.
