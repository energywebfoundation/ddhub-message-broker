<p align="center">
  <img src="assets/banner.png" alt="EWDS Message Broker" width="100%" />
</p>

<h1 align="center">EWDS Message Broker</h1>

<p align="center">
  <img src="https://img.shields.io/github/v/tag/energywebfoundation/ddhub-message-broker?label=release&color=1f6feb" alt="release" />
  <img src="https://img.shields.io/badge/Java-11-f89820" alt="java" />
  <img src="https://img.shields.io/badge/Quarkus-2.16-4695eb" alt="quarkus" />
  <img src="https://img.shields.io/badge/NATS-JetStream-27aae1" alt="nats" />
  <img src="https://img.shields.io/badge/MongoDB-Panache-47a248" alt="mongodb" />
  <img src="https://img.shields.io/badge/licence-AGPL--3.0-8a8a8a" alt="licence" />
</p>

<p align="center">
  <b>The shared backbone that routes credential-governed data between EWDS Client Gateways, delivering each message only to participants holding the required role credentials.</b>
</p>

<p align="center">
  <code>ddhub-message-broker</code> · Main EWDS repository · Public · Backend
</p>

---

## Brief Description

The **Energy Web Digital Spine (EWDS)** is Energy Web's decentralised, credential-governed and privacy-preserving data exchange for multi-party markets. It provides a blockchain-enhanced, event-driven communication backbone through which each participating organisation (a *participant*) exchanges data securely and interoperably with its counterparts. Instead of maintaining point-to-point integrations, each participant connects once and reaches every authorised counterparty. No central authority holds or controls all business-critical data: each participant manages and takes responsibility for the data it sends and receives, so there is no single point of risk or failure.

EWDS consists of two main repositories, the EWDS Client Gateway and the EWDS Message Broker, supported by an authentication proxy, operational tooling and the Energy Web SSI-Hub. The Energy Web SSI-Hub issues W3C Decentralised Identifiers (DIDs) and Verifiable Credentials (VCs), so that each participant's access to topics and channels is governed by cryptographically provable roles rather than a central user directory.

The **EWDS Message Broker (EWDS MB)** is the second main EWDS repository and the shared backbone through which EWDS Client Gateways exchange data. Built on NATS JetStream, it manages topic governance, payload delivery and secured channel routing, so data published on a channel reaches only the participants holding the required role credentials. Access is governed by verifiable role credentials rather than broker-managed user accounts: the broker is never called directly, and each request first passes through EWDS Authentication (`did-auth-proxy`), which verifies the caller's DID and role credentials. The broker does not process the payloads it carries and retains them only as long as needed to enable at-least-once delivery (24 hours by default). Gateways use it to:

- **Govern topics**: create, version and retire the payload schemas that messages are sent against.
- **Deliver messages**: publish to one or more recipient DIDs, then fetch and acknowledge them on the recipient's side.
- **Transfer files**: upload and download files that travel to recipients as messages.
- **Exchange keys**: pass encrypted symmetric keys between gateways on a dedicated keys stream, so payloads can be encrypted end to end.

> **On naming.** The code still carries the product's earlier name, DDHub (and DSB on the gateway side). The Java package is `org.energyweb.ddhub`, the container image is `ddhub-messagebroker`, the Swagger UI title defaults to `DDHub Message Broker`, and recipients are passed in fields called `fqcn` and `fqcns` even though they hold DIDs. In the EWDS Client Gateway, the broker URL is set with `DSB_BASE_URL`. This README uses the EWDS names for components and the code names for anything you type.

## EWDS Architecture and Role of EWDS Message Broker

```mermaid
flowchart LR
  subgraph PA["Participant A"]
    CGWA["EWDS Client Gateway<br/>ddhub-client-gateway"]
  end

  subgraph PB["Participant B"]
    CGWB["EWDS Client Gateway<br/>ddhub-client-gateway"]
  end

  AUTH["EWDS Authentication<br/>did-auth-proxy"]
  HUB["Energy Web SSI-Hub<br/>ssi-hub"]
  CHAIN["Energy Web Chain<br/>EWC and Volta"]

  subgraph MB["EWDS Message Broker (this repository)"]
    direction TB
    API["REST API<br/>Quarkus and Apache Camel"]
    NATS[("NATS JetStream<br/>one stream per DID")]
    MONGO[("MongoDB<br/>topics, channels, roles, file records")]
    BLOB[("Azure Blob Storage<br/>file contents")]
  end

  CGWA -- "DID login, then API calls with JWT" --> AUTH
  CGWB -- "DID login, then API calls with JWT" --> AUTH
  AUTH -- "Role lookup" --> HUB
  AUTH -- "Forwards authorised calls" --> API
  API --- NATS
  API --- MONGO
  API --- BLOB
  HUB -- "Indexes" --> CHAIN
```

The broker relies on EWDS Authentication to verify every token. It reads the caller's `did` and `roles` claims from the forwarded JWT without checking the token's signature again, then applies its own role rules to each endpoint. Deploy it so that it is reachable only through EWDS Authentication, never directly.

### EWDS Supporting Services and Infrastructure

| Component | Repository | What it does for the broker |
|-----------|------------|-----------------------------|
| **EWDS Client Gateway** | [`ddhub-client-gateway`](https://github.com/energywebfoundation/ddhub-client-gateway) | The participant-hosted gateway and the broker's only intended client. It initialises the participant's channel, manages topics, publishes and fetches messages and files, and exchanges keys with other gateways. Payload encryption and signing happen in the gateway, so the broker carries only what it is given. |
| **EWDS Authentication** | [`did-auth-proxy`](https://github.com/energywebfoundation/did-auth-proxy) | An Nginx-based gateway in front of the broker. It exchanges a gateway's signed DID token for a pair of JWTs, then validates the token on every call before forwarding it to the broker. |
| **Energy Web SSI-Hub** | [`ssi-hub`](https://github.com/energywebfoundation/ssi-hub) | The identity backend. It indexes DID documents and the ENS namespaces for organisations, applications and roles, and is where EWDS Authentication checks a DID's role credentials. |
| **SSI-Hub DID Authentication Library** | [`passport-did-auth`](https://github.com/energywebfoundation/passport-did-auth) | The Passport.js strategy that EWDS Authentication uses to verify a gateway's DID login. |
| **SSI-Hub Switchboard** | [`switchboard-dapp`](https://github.com/energywebfoundation/switchboard-dapp) | The web interface where organisations govern their namespaces, applications and roles, including the roles the broker's rules check, and where issuers approve role requests. |
| **Energy Web Credentials** and **DID Registry** | [`ew-credentials`](https://github.com/energywebfoundation/ew-credentials), [`ew-did-registry`](https://github.com/energywebfoundation/ew-did-registry) | Core libraries and smart contracts for DIDs, claims, revocation and credential verification. |
| **Energy Web Chain** | Not a repository | EWC mainnet and the Volta testnet, where the ENS registry and identity contracts are deployed and indexed by the SSI-Hub. Multi-chain infrastructure interoperability development is under way. |

## How A Request Is Authorised

```mermaid
sequenceDiagram
  autonumber
  participant CGW as EWDS Client Gateway
  participant Auth as EWDS Authentication
  participant Hub as Energy Web SSI-Hub
  participant MB as EWDS Message Broker

  CGW->>Auth: Log in with a signed DID token
  Auth->>Hub: Check the DID's role credentials
  Auth-->>CGW: Access and refresh JWTs
  CGW->>Auth: Broker API call with JWT
  Auth->>Auth: Validate the JWT
  Auth->>MB: Forward the authorised request
  MB->>MB: Read the did and roles claims
  MB->>MB: Match the method and path to a rule set and check the roles
  MB-->>Auth: Response, or 403 Forbidden access
  Auth-->>CGW: Response
```

Each endpoint has a rule set in [`rules.properties`](src/main/resources/rules.properties): an HTTP method, a path and a list of role patterns in which `*` matches any text. Every pattern in the list must be matched, each by a different role in the token. A token without a `did` or `roles` claim, or a request to a path without a rule set, is refused with `403`.

| Rule set | Variable | Default patterns | Used for |
|----------|----------|------------------|----------|
| User | `RULES_USER` | `user.roles.*.apps.*energyweb.*.ewc` | Channels, client IDs, messages, keys, files, topic reads, role queries and `/config` |
| Topic creator | `RULES_TOPICCREATOR` | `topiccreator.roles.ddhub.apps.*energyweb.*.ewc`, `user.roles.*.apps.*energyweb.*.ewc`, `topiccreator.roles.*.apps.*.*.ewc` | Creating, updating and deleting topics and topic versions |
| Admin | `RULES_ADMIN` | `admin.roles.*.apps.*energyweb.*.ewc` | Maintenance: creating indexes, reindexing, re-creating channel streams and seeding the topic monitor |

On top of the rule sets, a caller that creates or updates a topic, or deletes a topic version, must hold a role defined under the topic's `owner` namespace.

## How Data Moves

```mermaid
sequenceDiagram
  autonumber
  participant A as Sender gateway
  participant MB as EWDS Message Broker
  participant JS as NATS JetStream
  participant B as Recipient gateway

  A->>MB: POST /channel/initExtChannel (once per gateway)
  B->>MB: POST /channel/initExtChannel (once per gateway)
  MB->>JS: Create each DID's message stream and keys stream
  A->>MB: POST /messages/internal (AES key wrapped for B)
  MB->>JS: Append to B's keys stream
  A->>MB: POST /messages (recipient DIDs, topic, version, payload, signature)
  MB->>MB: Check the topic version and each recipient's channel
  MB->>JS: Append the message to each recipient's stream, under the topic's subject
  MB-->>A: Status and message ID per recipient
  B->>MB: POST /messages/internal/search
  MB-->>B: Keys sent to B
  B->>MB: POST /messages/search (topics, senders, client ID)
  MB->>JS: Pull from B's stream with the client ID's durable consumer
  MB-->>B: Messages with sender, signature and timestamps
  B->>MB: POST /messages/ack (message IDs)
  MB->>JS: Acknowledge
```

For clarity the diagram leaves out EWDS Authentication, which sits in front of every broker call.

Each message is stored on the recipient's stream as JSON with its `messageId`, `sender`, `signature`, `payload`, `payloadEncryption`, `topicVersion`, `transactionId`, `clientGatewayMessageId`, `timestampNanos` and `isFile`, plus `initiatingMessageId`, `initiatingTransactionId` and `topicRestrictions` when the sender supplies them. A message that is fetched but not acknowledged is delivered again, which gives at-least-once delivery.

Files take the same route. `POST /messages/upload` (or `/messages/uploadc` for chunked uploads) stores the file in Azure Blob Storage, records it in MongoDB and publishes a message whose payload carries the `fileId`. Recipients then call `GET /messages/download?fileId=...`.

## Core Concepts

| Concept | Description |
|---------|------------|
| **Channel** | A participant's inbox on the broker: a JetStream stream named after its DID, with one subject per topic, and a second `keys_` stream for symmetric keys. It is created by `POST /channel/initExtChannel`, which also records the caller's roles. A broker channel is not the same thing as a Client Gateway channel, which is a local configuration on the gateway. |
| **Topic** | A versioned payload schema stored in MongoDB. Each topic has a name, an `owner` application namespace ending in `.ewc`, tags and semantic versions. Schema types are JSON Schema (`JSD7`), XML Schema (`XSD6`), `XML`, `CSV` and `TSV`. Deleting a topic or version is a soft delete. |
| **Message** | A payload published on one topic version to one or more recipient DIDs. The broker appends a copy to each recipient's stream and reports success or failure per recipient. |
| **Transaction ID** | An optional sender-supplied ID that becomes the JetStream message ID. A repeated `transactionId` within `DUPLICATE_WINDOW` (120 seconds by default) is rejected as a duplicate. |
| **Client ID** | Names the durable JetStream consumer that a search or acknowledgement uses (`mb-default` if none is given). Each client ID reads the recipient's stream independently, and a `from` timestamp starts it at a point in time. A search acknowledges, for that client ID, any message whose sender or topic is outside the search, so use a separate client ID for each distinct filter. |
| **Anonymous recipient** | An extra stream a DID can register through `anonymousKeys` on `initExtChannel`, so it can receive messages under an identifier other than its DID. Up to 25 anonymous recipients can be named in one publish. |
| **Keys stream** | The `keys_` stream of each channel. Gateways publish encrypted symmetric keys to a recipient with `POST /messages/internal` and read their own with `POST /messages/internal/search`, under the `INTERNAL_TOPIC` subject. |
| **Role owners** | The roles each DID presented when it initialised its channel. `GET /roles/list` returns the DIDs holding any or all of a set of roles, and `GET /roles/check` tells whether one DID holds them. |
| **Topic monitor** | When the topics and topic versions of each owner namespace last changed. `GET /topics/topicUpdatesMonitor?namespaceList=...` lets gateways refresh only the namespaces that changed. |

## Interfaces

### REST

Every call carries `Authorization: Bearer {JWT}`, and an `X-Request-Id` header, when present, is written to the logs. The full, authoritative reference is the Swagger UI at `{MB_HOST}/swagger-ui`, and the OpenAPI document is at `{MB_HOST}/q/openapi`.

```
Channels      POST /channel/initExtChannel, GET and DELETE /channel/clientIds,
              DELETE /channel/stream/{name}
Messages      POST /messages, /messages/search, /messages/ack
Keys          POST /messages/internal, /messages/internal/search
Files         POST /messages/upload, /messages/uploadc, GET /messages/download
Topics        GET and POST /topics, PUT and DELETE /topics/{id}, GET /topics/search, /topics/count,
              GET /topics/{id}/versions, GET, PUT and DELETE /topics/{id}/versions/{versionNumber},
              GET /topics/topicUpdatesMonitor
Roles         GET /roles/check, /roles/list
Operations    GET /config (message expiry, message and file size limits, client ID limit)
Maintenance   POST /channel/reinitExtChannel, /channel/reinitExtChannelKeys, /channel/clientdIdsUpdateWait,
              GET /topics/createindex, /topics/reindex, /topics/populateMonitorBase
```

### Health, Metrics And Tracing

| Interface | Where |
|-----------|-------|
| Health checks (SmallRye Health, including Camel checks) | `/health`, `/health/live`, `/health/ready` |
| Metrics (SmallRye Metrics, with a counter and a timer per endpoint tagged `ddhub=...`) | `/q/metrics` |
| Traces (OpenTelemetry over OTLP) | Exported to `OTEL_TRACER_EXPORTER_URL` when `OTEL_ENABLED=true` |
| JMX | Port `9098` in the JVM container image |

## Security Model

- **Authentication happens in front of the broker.** EWDS Authentication verifies the DID login and every JWT. The broker parses the token's claims without verifying its signature, so it must be reachable only through EWDS Authentication.
- **Every endpoint has a role rule.** Requests are allowed only when the token's roles match the endpoint's rule set, and anything without a rule set is refused.
- **Topics belong to namespaces.** Only a caller holding a role under a topic's owner namespace can create or change it, or delete one of its versions.
- **Payloads are opaque.** Gateways encrypt payloads (a fresh AES-256 key per message, wrapped for each recipient with its RSA public key) and sign them. The broker stores and forwards them byte for byte. The optional check enabled by `PAYLOAD_VALIDATION_ENABLED` (off by default) validates unencrypted JSON Schema (`JSD7`) payloads and never changes them.
- **Each recipient reads its own stream.** Searches and acknowledgements read the stream of the DID in the caller's token, or an anonymous recipient named in the request.
- **Retention is short.** Messages expire from streams after `NATS_MAX_AGE` (24 hours by default). File records past their expiry are refused, and the lifetime of file contents is set on the Blob Storage account.
- **Input is validated.** Request bodies are checked for hexadecimal topic IDs, semantic versions, length limits and safe characters before they reach NATS or MongoDB.

## Tech Stack

| Layer | Choice |
|-------|--------|
| Runtime | Java 11 (Amazon Corretto 11 in the container image) |
| Framework | Quarkus 2.16: RESTEasy with JSON-B, Hibernate Validator, SmallRye JWT, OpenAPI, Health and Metrics, Caffeine cache |
| Integration | Apache Camel Quarkus: Azure Storage Blob, Netty HTTP, NATS and direct routes |
| Messaging | NATS JetStream through `jnats` 2.15 |
| Database | MongoDB through Quarkus MongoDB with Panache |
| File storage | Azure Blob Storage |
| Payload validation | everit JSON Schema (draft 7) |
| Observability | OpenTelemetry (OTLP), SmallRye Metrics, SmallRye Health, JMX, optional GELF logging |
| Build | Maven wrapper (`./mvnw`), Lombok |
| Testing | JUnit 5, REST Assured, Mockito, Testcontainers (NATS and MongoDB), JaCoCo |

## Repository Layout

```
src/main/java/org/energyweb/ddhub/
  Channel.java            /channel: participant streams, client IDs and stream maintenance
  Message.java            /messages: publish, search, acknowledge, keys, file upload and download
  SchemaTopic.java        /topics: topic schemas, versions and the topic monitor
  Role.java               /roles: DIDs by role
  Config.java             /config: limits advertised to gateways
  Routes.java             Camel routes for Azure Blob Storage upload and download
  dto/                    request and response models with their validation rules
  model/                  MongoDB documents (channels, topics, versions, files, role owners)
  repository/             Panache repositories
  filter/                 JWT claim parsing, the role rules filter and request logging
  exception/              exception mappers that turn errors into API responses
  helper/                 response types, payload validation and date handling
src/main/resources/
  application.properties  service configuration and defaults
  rules.properties        role rules per endpoint
src/main/docker/          Dockerfiles (JVM, legacy JAR, native, native distroless)
src/test/                 Quarkus tests with Testcontainers for NATS and MongoDB
infrastructure/
  compose.yml             local three-node NATS JetStream cluster, MongoDB and mongo-express
  ot/                     local OpenTelemetry collector, Jaeger, Prometheus and Grafana
  natcli-script/          NATS CLI scripts that update replicas or delete streams in bulk
  ewf/server.conf         example NATS server configuration
.github/workflows/        CI: build and test, security scan, image builds
```

## Quick Start

### Prerequisites

- JDK 11 (the Maven wrapper downloads Maven)
- Docker with Docker Compose, for the local dependencies and the tests
- An Azure Storage account and container, if you want to use file transfer

### Local Dependencies

```bash
# Three-node NATS JetStream cluster (client ports 4222 to 4224, monitoring on 8222),
# MongoDB on 27017 and mongo-express on 8081
docker compose -f infrastructure/compose.yml up -d

# Optional: OpenTelemetry collector, Jaeger (16686), Prometheus (9090) and Grafana (3000)
docker compose -f infrastructure/ot/docker-compose.yml up -d
```

### Run The Packaged Application

```bash
./mvnw package -DskipTests
# Produces target/quarkus-app/quarkus-run.jar. It is not an über-jar:
# the dependencies are copied into target/quarkus-app/lib/.

NATS_JS_URL=nats://localhost:4222 \
MONGODB_USER_NAME=root \
MONGODB_USER_PWD=example \
MONGODB_QUERY='localhost:27017/?authSource=admin' \
BLOB_STORAGE_ACCOUNT_NAME=your-account \
BLOB_STORAGE_ACCESS_KEY=your-access-key \
BLOB_CONTAINER_NAME=your-container \
java -jar target/quarkus-app/quarkus-run.jar
# API on http://localhost:9000, Swagger UI on http://localhost:9000/swagger-ui
```

The MongoDB values above match the local `compose.yml`. The default `NATS_REPLICAS_SIZE` of `3` matches the local three-node cluster; set it to `1` against a single NATS server.

### Development Mode

```bash
./mvnw compile quarkus:dev
# Live coding on http://localhost:9000, Dev UI on http://localhost:9000/q/dev/
```

The `%dev` profile in `application.properties` sets its own MongoDB, Blob Storage and tracing values. To point development mode at your local services, override them with `%dev`-prefixed settings, for example in a local `.env` file as `_DEV_QUARKUS_MONGODB_CONNECTION_STRING=mongodb://root:example@localhost:27017/?authSource=admin`.

### Container Image

```bash
./mvnw package -DskipTests
docker build -f src/main/docker/Dockerfile.jvm -t ddhub-messagebroker .
docker run -p 9000:9000 --env-file broker.env ddhub-messagebroker
```

`broker.env` holds the variables described under Configuration. A native build is available with `./mvnw package -Dnative` and `src/main/docker/Dockerfile.native`.

## Configuration

The service reads its configuration from [`application.properties`](src/main/resources/application.properties) and [`rules.properties`](src/main/resources/rules.properties), and every value below can be set with an environment variable.

| Variable | Purpose |
|----------|---------|
| `PORT` | HTTP port (`9000`) |
| `NATS_JS_URL` | NATS server URL |
| `NATS_MAX_AGE` | How long streams keep messages, in milliseconds (`86400000`, 24 hours) |
| `NATS_MAX_SIZE` | Maximum message size in bytes (`8388608`, 8 MiB) |
| `NATS_REPLICAS_SIZE` | Replicas for each stream (`3`) |
| `NATS_MAX_CLIENT_ID` | Client ID limit advertised to gateways through `/config` (`200`) |
| `DUPLICATE_WINDOW` | De-duplication window for transaction IDs, in seconds (`120`) |
| `MONGODB_USER_NAME`, `MONGODB_USER_PWD`, `MONGODB_QUERY` | Parts of the MongoDB connection string `mongodb://{user}:{password}@{query}` |
| `MONGODB_DB_NAME` | MongoDB database (`ddhub`) |
| `MONGODB_POOL_SIZE_MIN`, `MONGODB_POOL_SIZE_MAX` | MongoDB connection pool size (`1` and `2`) |
| `BLOB_STORAGE_ACCOUNT_NAME`, `BLOB_STORAGE_ACCESS_KEY`, `BLOB_CONTAINER_NAME` | Azure Blob Storage account, access key and container for files |
| `HTTP_BODY_SIZE_MAX` | Maximum request body, which also caps file uploads (`512000k`) |
| `CORS_ORIGINS` | Allowed CORS origins |
| `RULES_USER`, `RULES_TOPICCREATOR`, `RULES_ADMIN` | Role patterns for each rule set (see How A Request Is Authorised) |
| `PAYLOAD_VALIDATION_ENABLED` | Validate unencrypted `JSD7` payloads against the topic schema (`false`) |
| `INTERNAL_TOPIC` | Subject used on the keys streams (`internal`) |
| `OTEL_ENABLED`, `OTEL_APPNAME`, `OTEL_TRACER_ENABLED`, `OTEL_TRACER_EXPORTER_URL` | OpenTelemetry tracing (off by default) |
| `SWAGGER_TITLE`, `SWAGGER_THEME` | Swagger UI title and theme |

Several defaults point at Energy Web development services, so set the NATS, MongoDB and Blob Storage values, and review the rest, for every target environment.

## Testing

| Suite | Command |
|-------|---------|
| All tests | `./mvnw test` (starts NATS and MongoDB with Testcontainers, so Docker must be running) |
| One test class | `./mvnw test -Dtest=TopicTest` (or `ChannelTest`, `DDhubTest`, `ExceptionMapperTest`, `PayloadValidationFlagTest`) |
| Coverage | `./mvnw test`, then open the JaCoCo report in `target/jacoco-report` |

## Branches And Releases

| Branch | CI |
|--------|----|
| `dev` | Default branch and the target for pull requests. Pushes build the `ddhub-messagebroker` image, tag it `canary` and `{id}`, and deploy it to the development environment. A security scan runs on every push. |
| `master` | Releases. A semantic version tag is derived from the commit messages, then the image is built and tagged with that version and `latest`. |
| Pull requests | `./mvnw package` builds the service and runs the tests. A security scan (Semgrep for SAST, Trivy for dependencies) runs on every pull request. |

## Documentation

| Document | Covers |
|----------|--------|
| `{MB_HOST}/swagger-ui` | Swagger UI for the REST API |
| `{MB_HOST}/q/openapi` | OpenAPI document |
| [rules.properties](src/main/resources/rules.properties) | Role rules per endpoint |
| [application.properties](src/main/resources/application.properties) | Configuration and defaults |
| [EWDS Client Gateway](https://github.com/energywebfoundation/ddhub-client-gateway) | The participant side: channels, encryption, signing and integration APIs |

## What This Is Not

- **Not the gateway.** Participants do not integrate with the broker directly. They run an EWDS Client Gateway, which handles schemas, channels, encryption, signing and the interfaces to their own systems.
- **Not an identity or authentication service.** DIDs and roles come from the Energy Web SSI-Hub and are verified by EWDS Authentication. The broker only applies its role rules to the claims it is given.
- **Not a payload processor.** It does not decrypt, transform or interpret payloads. The optional schema check only validates unencrypted payloads and never changes them.
- **Not a data archive.** Messages expire from streams after `NATS_MAX_AGE` (24 hours by default). Participants keep their records in their own systems.

## Contributing

Pull requests are welcome. Branch from `dev` and target `dev` with your pull request. For major changes, please open an issue first to discuss what you would like to change. Please add or update tests with your change, and use Conventional Commits for your commit messages, since release versions are derived from them.

## Licence

Owned by Energy Web AG. Licensed under the GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
