# CST8917 – Assignment 2: Serverless Service Alternatives Report

**Course:** CST8917 – Serverless Applications  
**Name:** Aryan Rudani 


---


## 1. Azure Functions

### Equivalents
| Cloud | Service |
|-------|---------|
| Azure | Azure Functions |
| AWS | AWS Lambda |
| GCP | Google Cloud Functions (2nd gen) |

### Overview
- **Azure Functions** – Microsoft's FaaS platform. Unique for its declarative binding system that handles input/output wiring automatically, removing integration boilerplate.
- **AWS Lambda** – Amazon's FaaS platform. Broadest trigger ecosystem of the three. No binding abstraction — integrations are wired manually via SDK or event source mappings.
- **GCP Cloud Functions (2nd gen)** – Google's FaaS platform. Built on Cloud Run internally, so it inherits container-level flexibility and longer timeouts than 1st gen.

### Core Features

| Feature | Azure Functions | AWS Lambda | GCP Cloud Functions |
|---------|----------------|------------|---------------------|
| Runtimes | C#, Python, JS, Java, PowerShell, Go | Node, Python, Java, Go, Ruby, C#, custom | Node, Python, Go, Java, Ruby, PHP |
| Max timeout | 10 min (Consumption), unlimited (Premium) | 15 min (hard limit) | 60 min (2nd gen) |
| Input/output bindings | Yes | No | No |
| Cold start mitigation | Premium plan / Flex Consumption | Provisioned Concurrency | Min instances |
| Key triggers | HTTP, Timer, Blob, Queue, Service Bus, Event Grid, Cosmos DB, Event Hubs | HTTP, S3, DynamoDB, SQS, SNS, Kinesis, EventBridge, Cognito, ALB | HTTP, Pub/Sub, Cloud Storage, Firestore, Eventarc |

### Integration Options
- **Azure Functions** integrates natively with Azure API Management, Key Vault (via references), Service Bus, and Cosmos DB. CI/CD via Azure DevOps or GitHub Actions. IaC via Terraform or Bicep.
- **Lambda** connects to API Gateway, ALB, Step Functions, and virtually every AWS service. Supported in SAM, CDK, CloudFormation, and Terraform.
- **GCP Cloud Functions** integrates with Firebase, BigQuery, and Eventarc. CI/CD via Cloud Build or GitHub Actions. IaC via Terraform.

### Monitoring & Observability
| | Azure Functions | AWS Lambda | GCP Cloud Functions |
|--|----------------|------------|---------------------|
| Native tool | Application Insights | CloudWatch Logs & Metrics | Cloud Logging + Cloud Monitoring |
| Distributed tracing | App Insights (end-to-end) | AWS X-Ray | Cloud Trace |
| Live metrics | Yes (App Insights Live Metrics) | Near real-time via CloudWatch | Near real-time via Cloud Monitoring |

### Pricing Model
| | Azure Functions (Consumption) | AWS Lambda | GCP Cloud Functions (1st gen) |
|--|-------------------------------|------------|-------------------------------|
| Free tier | 1M executions + 400,000 GB-s/month | 1M requests + 400,000 GB-s/month | 2M invocations + 400,000 GB-s/month |
| Per execution | $0.20/million | $0.20/million | $0.40/million |
| Compute | $0.000016/GB-s | $0.0000166667/GB-s (x86) | $0.0000025/GB-s (Tier 1 regions) |


### Strengths & Weaknesses
| | Strengths | Weaknesses |
|--|-----------|------------|
| **Azure Functions** | Bindings reduce integration boilerplate significantly; App Insights best-in-class; deep Azure ecosystem integration | Premium plan costs scale up; binding abstraction can hide errors that are hard to trace |
| **AWS Lambda** | Widest trigger ecosystem; most battle-tested FaaS at scale; best third-party tooling | No bindings — more glue code required; CloudWatch UX is dated; 15-min hard cap |
| **GCP Cloud Functions** | Cloud Run foundation allows more flexibility and longer timeouts; competitive compute pricing | Smaller trigger ecosystem; 1st gen vs 2nd gen split creates confusion; less mature tooling |

---

## 2. Durable Functions

### Equivalents
| Cloud | Service |
|-------|---------|
| Azure | Durable Functions |
| AWS | AWS Step Functions |
| GCP | GCP Workflows |

### Overview
- **Durable Functions** – Stateful orchestration extension of Azure Functions. Uses a replay-based execution model backed by Azure Storage. Supports chaining, fan-out/fan-in, stateful entities (actor model), and human-in-the-loop patterns.
- **AWS Step Functions** – Managed state machine service using Amazon States Language (JSON). Two modes: Standard (long-running, exactly-once, full history) and Express (high-throughput, at-least-once, up to 5 min).
- **GCP Workflows** – YAML-based orchestration service. Supports sequential and parallel steps, retries, and HTTP calls. Less expressive than the other two for complex logic.

### Core Features

| Feature | Durable Functions | Step Functions | GCP Workflows |
|---------|------------------|----------------|---------------|
| Programming model | Code-first (Python, C#, JS) | JSON state machine (ASL) | YAML syntax |
| Visual graph | No | Yes | Yes |
| Actor/entity model | Yes (Entities) | No | No |
| Fan-out/fan-in | Yes | Yes (Map state) | Yes (parallel branches) |
| Max execution duration | Unlimited | 1 year (Standard), 5 min (Express) | 1 year |
| Sub-orchestrations | Yes | Yes (nested state machines) | Limited |

### Integration Options
- **Durable Functions** – Same deployment as Azure Functions. Orchestrates Activity Functions, integrates with Service Bus and Event Grid via external events. IaC via Terraform or Bicep.
- **Step Functions** – Direct SDK integrations with 220+ AWS services without needing Lambda in the middle. Triggered via API Gateway, EventBridge, or SDK. IaC via CloudFormation, CDK, or Terraform.
- **GCP Workflows** – Calls Cloud Run, Cloud Functions, or any HTTP endpoint. Integrates with Eventarc for event-driven triggering. Google API connectors built in. IaC via Terraform.

### Monitoring & Observability
| | Durable Functions | Step Functions | GCP Workflows |
|--|------------------|----------------|---------------|
| Execution history | App Insights + Storage logs | Built-in per-step history (Standard) | Console execution history |
| Visual debugging | No | Yes — step-by-step replay in console | Basic visual graph |
| Alerting | Azure Monitor | CloudWatch Alarms | Cloud Monitoring |

### Pricing Model
| | Durable Functions | Step Functions (Standard) | GCP Workflows |
|--|------------------|---------------------------|---------------|
| Billing unit | Azure Functions compute + Azure Storage I/O | Per state transition | Per internal step |
| Cost | Functions free tier applies; Storage Task Hub I/O adds up at scale | $0.000025/transition ($0.025/1,000) | $0.01/1,000 steps |
| Free tier | Functions free tier; Storage billed from first operation | 4,000 state transitions/month | 5,000 steps/month |



### Strengths & Weaknesses
| | Strengths | Weaknesses |
|--|-----------|------------|
| **Durable Functions** | Code-first — no DSL or YAML; stateful entity/actor model unique to this service; same deployment as Functions | Replay model is confusing to debug; Task Hub Storage I/O costs grow with load at scale |
| **Step Functions** | Best visual tooling; SDK integrations can skip Lambda; 1-year execution window for Standard; visual console replay | ASL is verbose and hard to maintain; Standard expensive at high frequency; Express loses full history |
| **GCP Workflows** | Clean YAML; built-in retry and error handling; competitive pricing | Not code-first; less expressive for complex orchestration; smallest ecosystem of the three |

---

## 3. Azure Logic Apps

### Equivalents
| Cloud | Service |
|-------|---------|
| Azure | Azure Logic Apps |
| AWS | AWS EventBridge Pipes + Step Functions (Express) |
| GCP | GCP Workflows + Apigee |

### Overview
- **Azure Logic Apps** – Low-code integration platform (iPaaS). 400+ connectors for SaaS, Microsoft services, and enterprise systems. Visual drag-and-drop designer.
- **AWS EventBridge Pipes** – Point-to-point event routing between AWS sources and targets with built-in filtering and enrichment. Not a full iPaaS — limited SaaS connectors. Paired with Step Functions Express for orchestration.
- **GCP Workflows + Apigee** – Workflows handles step-based orchestration; Apigee handles API management and SaaS connectivity. No unified designer — requires more engineering than Logic Apps.

### Core Features

| Feature | Logic Apps | EventBridge Pipes | GCP Workflows |
|---------|-----------|-------------------|---------------|
| SaaS connectors | 400+ | ~35 SaaS partners | Very limited |
| Visual designer | Yes | Partial | No |
| Scheduling | Yes (Recurrence trigger) | EventBridge Scheduler | Cloud Scheduler |
| EDI/B2B support | Yes (Enterprise Integration Pack) | No | No |
| Custom logic | Azure Functions, inline JS | Lambda enrichment | Cloud Functions, Cloud Run |

### Integration Options
- **Logic Apps** – Triggers and actions for Office 365, Teams, SharePoint, Dynamics, Salesforce, SAP, Twilio, and hundreds more. IaC via Terraform or Bicep. CI/CD via Azure DevOps or GitHub Actions.
- **EventBridge Pipes** – Connects SQS, DynamoDB Streams, Kinesis, and other AWS sources to Lambda, Step Functions, or API Gateway targets. IaC via CloudFormation, CDK, or Terraform.
- **GCP Workflows + Apigee** – Workflows calls GCP services and HTTP endpoints. Apigee handles API transformation and external connectivity. IaC via Terraform.

### Monitoring & Observability
| | Logic Apps | EventBridge Pipes | GCP Workflows |
|--|-----------|-------------------|---------------|
| Run history | Full per-action input/output in portal | CloudWatch Logs | Console execution history |
| Alerting | Azure Monitor | CloudWatch Alarms | Cloud Monitoring |
| Debugging | Visual run history per execution | Log-based debugging | Console-based |

### Pricing Model
| | Logic Apps (Consumption) | EventBridge (custom events) | GCP Workflows |
|--|--------------------------|----------------------------|---------------|
| Model | Per action execution | Per event ingested | Per internal step |
| Cost | ~$0.000025/action | $1.00/million custom events | $0.01/1,000 steps |
| Free tier | None | AWS management events free; custom/SaaS events paid | 5,000 steps/month |



### Strengths & Weaknesses
| | Strengths | Weaknesses |
|--|-----------|------------|
| **Logic Apps** | Best connector ecosystem; visual designer accessible to non-devs; deep Microsoft ecosystem integration; EDI/B2B built in | Per-action pricing punishes high volume; complex flows get unreadable in the designer |
| **EventBridge Pipes** | Clean AWS-native event routing; cheap for AWS-internal integrations; Scheduler handles cron cleanly | Not a real iPaaS; fragmented tooling across services; limited SaaS coverage |
| **GCP Workflows + Apigee** | Good API orchestration; Apigee is enterprise-grade for API management | No unified designer; Apigee is expensive for smaller workloads; weakest SaaS connector list |

---

## 4. Azure Service Bus

### Equivalents
| Cloud | Service |
|-------|---------|
| Azure | Azure Service Bus |
| AWS | AWS SQS + SNS |
| GCP | GCP Pub/Sub |

### Overview
- **Azure Service Bus** – Enterprise message broker with queues (point-to-point) and topics with subscriptions (pub/sub). Sessions, transactions, dead-lettering, and message deferral make it the most feature-complete of the three.
- **AWS SQS + SNS** – Two separate services: SQS for queuing, SNS for fan-out pub/sub. Combined they cover what Service Bus offers, but as separately managed services.
- **GCP Pub/Sub** – Fully managed pub/sub messaging. Pull and push delivery. Simpler than Service Bus, auto-scales, but lacks enterprise messaging features.

### Core Features

| Feature | Service Bus | SQS + SNS | GCP Pub/Sub |
|---------|------------|-----------|-------------|
| Queues | Yes | SQS | Via pull subscription |
| Topics + fan-out | Yes (Topics + Subscriptions) | SNS → SQS | Yes |
| Max message size | 256 KB (Standard) / 100 MB (Premium) | 256 KB (or via S3 Extended Client) | 10 MB |
| Exactly-once delivery | Yes (sessions + dedup) | SQS FIFO | Optional (extra cost, regional only) |
| Transactions | Yes (across queues/topics) | No | No |
| Message deferral | Yes | No | No |
| Message retention | Up to 14 days | Up to 14 days | Up to 31 days |

### Integration Options
- **Service Bus** – Native Azure Functions trigger + output bindings. Integrates with Logic Apps, Durable Functions, and Event Grid. IaC via Terraform or Bicep.
- **SQS + SNS** – Lambda event source mapping for SQS. SNS fan-out to Lambda, SQS, HTTP, email, and mobile push. IaC via CloudFormation, CDK, or Terraform.
- **GCP Pub/Sub** – Push subscriptions to Cloud Functions or Cloud Run. Pull by any GCP consumer. BigQuery subscription for direct analytics. Dataflow for stream processing. IaC via Terraform.

### Monitoring & Observability
| | Service Bus | SQS + SNS | GCP Pub/Sub |
|--|------------|-----------|-------------|
| Key metric | Message count, DLQ depth, throttled requests | ApproximateNumberOfMessages, DLQ depth | Oldest unacked message age, subscription backlog |
| Platform | Azure Monitor | CloudWatch | Cloud Monitoring |
| Tracing | App Insights | X-Ray | Cloud Trace (on consumers) |

### Pricing Model
| | Service Bus (Standard) | SQS (Standard) | GCP Pub/Sub |
|--|------------------------|----------------|-------------|
| Free tier | None | 1M requests/month | 10 GiB/month |
| Base cost | ~$10/month base + tiered per-operation | $0.40/million requests | $40/TiB throughput (~$0.04/GB) |
| FIFO/ordering | Sessions included in Standard | $0.50/million (FIFO queues, 25% premium) | Ordering keys free but reduce throughput |
| Premium | Fixed hourly per messaging unit | N/A | Exactly-once delivery costs extra |



### Strengths & Weaknesses
| | Strengths | Weaknesses |
|--|-----------|------------|
| **Service Bus** | Sessions, transactions, deferral, 100 MB messages (Premium) — most enterprise-complete; native Functions bindings | Premium tier expensive; Basic tier lacks topics; no free tier |
| **SQS + SNS** | Simple, proven, no capacity planning; SQS FIFO for ordered/exactly-once; Lambda integration seamless | Two separate services to manage for pub/sub; 256 KB size cap without S3 workaround |
| **GCP Pub/Sub** | Auto-scales; simple volume-based pricing; BigQuery subscription built in; 31-day retention | No FIFO without ordering keys (which hurt throughput); no transactions; exactly-once costs extra |

---

## 5. Azure Event Grid

### Equivalents
| Cloud | Service |
|-------|---------|
| Azure | Azure Event Grid |
| AWS | AWS EventBridge |
| GCP | GCP Eventarc |

### Overview
- **Azure Event Grid** – Reactive event routing across Azure services and custom/partner sources. Push-based delivery via HTTP/webhook to Functions, Logic Apps, Service Bus, and more.
- **AWS EventBridge** – Fully managed event bus. Routes events from 250+ AWS services, custom apps, and 35+ SaaS partners. Includes schema registry, event archive, and replay.
- **GCP Eventarc** – Event routing for GCP. Sources include 60+ GCP services via Cloud Audit Logs and Pub/Sub. Targets are Cloud Run, Cloud Functions (2nd gen), and Workflows.

### Core Features

| Feature | Event Grid | EventBridge | Eventarc |
|---------|-----------|-------------|----------|
| Event schema | CloudEvents 1.0 | AWS-native schema (not CloudEvents) | CloudEvents 1.0 |
| SaaS partners | Auth0, Datadog, SAP, etc. | 35+ (Zendesk, Shopify, PagerDuty, etc.) | Very limited |
| Schema registry | No | Yes (with auto-inference) | No |
| Event replay | No | Yes (archive-based replay) | No |
| Filtering | Event type + subject prefix/suffix | Content-based JSONPath rules | Event type |
| Dead-lettering | Blob Storage | CloudWatch Logs | Pub/Sub dead-letter topic |
| MQTT support | Yes (via Event Grid Namespaces) | No | No |

### Integration Options
- **Event Grid** – Sources: Azure Blob, Resource Manager, IoT Hub, Service Bus, custom/partner topics. Handlers: Functions, Logic Apps, Event Hubs, Service Bus, webhooks. IaC via Terraform or Bicep.
- **EventBridge** – Sources: 250+ AWS services, custom events, SaaS partners. Targets: Lambda, SQS, SNS, Step Functions, API Gateway. IaC via CloudFormation, CDK, or Terraform.
- **Eventarc** – Sources: GCP services via Audit Logs, Pub/Sub, HTTP. Targets: Cloud Run, Cloud Functions 2nd gen, GKE, Workflows. IaC via Terraform.

### Monitoring & Observability
| | Event Grid | EventBridge | Eventarc |
|--|-----------|-------------|----------|
| Delivery metrics | Publish/deliver/drop counts (Azure Monitor) | Invocations, failed invocations (CloudWatch) | Cloud Monitoring |
| Dead-letter tracking | Blob Storage | CloudWatch Logs | Pub/Sub dead-letter topic |
| Tracing | App Insights correlation headers | X-Ray (on Lambda targets) | Cloud Trace (on Cloud Run targets) |

### Pricing Model
| | Event Grid (Basic) | EventBridge | Eventarc |
|--|-------------------|-------------|----------|
| Free tier | First 100,000 operations/month | AWS management events (control plane) free | First 1M events/month |
| Cost | $0.60/million operations (after free tier) | $1.00/million custom or partner events; $1.00/million cross-account deliveries | $0.40/million events |
| 64 KB chunking | Yes (larger events billed in multiples) | Yes | Yes |



### Strengths & Weaknesses
| | Strengths | Weaknesses |
|--|-----------|------------|
| **Event Grid** | Deep Azure service coverage; MQTT support via Namespaces (IoT); CloudEvents standard; lower cost per million | No schema registry; no event replay/archive; smaller SaaS partner list |
| **EventBridge** | Largest SaaS partner ecosystem; schema registry with auto-inference; event replay from archive; EventBridge Scheduler built in | Custom/partner events are paid; not CloudEvents native; content filtering rules have size limits |
| **Eventarc** | Audit log triggers cover any GCP API call without explicit integration; CloudEvents throughout; tight Cloud Run integration | Smallest SaaS partner list; no schema registry; no event replay; least mature |

---

## 6. Azure Event Hubs

### Equivalents
| Cloud | Service |
|-------|---------|
| Azure | Azure Event Hubs |
| AWS | AWS Kinesis Data Streams |
| GCP | GCP Pub/Sub |

### Overview
- **Azure Event Hubs** – High throughput event ingestion. Apache Kafka-compatible. Partitioned consumer model with built-in Capture to blob/data lake. Used for telemetry, logs, and streaming pipelines.
- **AWS Kinesis Data Streams** – Real time data streaming. Shard-based throughput model. Enhanced fan out for per-consumer dedicated read throughput. Pairs with Firehose for managed delivery to storage.
- **GCP Pub/Sub** – Serves double-duty as both messaging and streaming. Auto scales without capacity units. BigQuery subscription streams data directly without consumer code.

### Core Features

| Feature | Event Hubs | Kinesis Data Streams | GCP Pub/Sub |
|---------|-----------|----------------------|-------------|
| Kafka compatibility | Yes (native endpoint, no code changes) | No (MSK is a separate service) | No |
| Retention | Up to 7 days (Standard), 90 days (Premium) | 24 hours default, up to 365 days | 7 days default, up to 31 days |
| Capacity model | Throughput Units (TU) | Shards | Auto-scales |
| Max event size | 1 MB | 1 MB | 10 MB |
| Built-in archiving | Capture → Blob / ADLS (Avro, auto) | Firehose (separate service) | BigQuery subscription (no code needed) |
| Schema registry | Yes (Avro, JSON) | AWS Glue Schema Registry (separate) | Yes (Avro, Protobuf) |

### Integration Options
- **Event Hubs** – Azure Functions trigger, Stream Analytics, Databricks, Synapse. Capture auto-archives to Blob Storage or ADLS in Avro. IaC via Terraform or Bicep.
- **Kinesis Data Streams** – Lambda event source mapping with batching. Kinesis Data Analytics (Apache Flink) for stream processing. Firehose for managed delivery to S3, Redshift, OpenSearch. IaC via CloudFormation, CDK, or Terraform.
- **GCP Pub/Sub** – Push to Cloud Functions or Cloud Run. BigQuery subscription streams without consumer code. Dataflow (Apache Beam) for complex stream processing. IaC via Terraform.

### Monitoring & Observability
| | Event Hubs | Kinesis Data Streams | GCP Pub/Sub |
|--|-----------|----------------------|-------------|
| Consumer lag | Checkpoint offset | `IteratorAgeMilliseconds` in CloudWatch | Oldest unacked message age in Cloud Monitoring |
| Platform | Azure Monitor | CloudWatch | Cloud Monitoring |
| Schema validation | Built-in Schema Registry | AWS Glue Schema Registry | Pub/Sub schema registry |

### Pricing Model
| | Event Hubs (Standard) | Kinesis Data Streams | GCP Pub/Sub |
|--|----------------------|---------------------|-------------|
| Base unit | ~$0.028/TU/hour | ~$0.015/shard/hour | ~$40/TiB (~$0.04/GB) throughput |
| Archiving | Capture: ~$0.028/GB | Firehose: separate service (~$0.029/GB to S3) | BigQuery subscription: free (BigQuery storage costs apply) |
| Extended retention | Additional charge beyond standard | $0.023/shard/hour for extended retention | No extra cost up to 7 days |
| Kafka compatibility | Included, no surcharge | Requires MSK separate, higher cost | Not available |
| Free tier | None | None | 10 GiB/month |

### Strengths & Weaknesses
| | Strengths | Weaknesses |
|--|-----------|------------|
| **Event Hubs** | Kafka-compatible zero migration for existing Kafka workloads; built-in Capture; Schema Registry included | TU model requires capacity planning; Standard tier limited to 7-day retention and 32 partitions |
| **Kinesis Data Streams** | Up to 365-day retention; enhanced fan-out for parallel consumers; on demand mode auto-scales shards | No Kafka support; shard management is operationally complex; Firehose is a separate service |
| **GCP Pub/Sub** | Auto-scales with no capacity units; BigQuery subscription is standout for analytics; simple pricing | Not Kafka compatible; ordering keys reduce throughput; exactly-once costs extra |

---

## Summary

| Azure Service | AWS Equivalent | GCP Equivalent |
|---------------|----------------|----------------|
| Azure Functions | AWS Lambda | Cloud Functions (2nd gen) |
| Durable Functions | AWS Step Functions | GCP Workflows |
| Azure Logic Apps | EventBridge Pipes + Step Functions | GCP Workflows + Apigee |
| Azure Service Bus | AWS SQS + SNS | GCP Pub/Sub |
| Azure Event Grid | AWS EventBridge | GCP Eventarc |
| Azure Event Hubs | AWS Kinesis Data Streams | GCP Pub/Sub |

All three clouds cover the same core serverless problems, but with different priorities.


