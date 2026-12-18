# Data: The Heart of Technology

> **A quick pocket guide to 26 technology domains, their data lifecycles, and interview questions.**

Data is created, transmitted, transformed, stored, secured, analyzed, and ultimately turned into useful outcomes. This guide connects that lifecycle to **Amazon, YouTube, GitHub, Google Maps, Netflix, and wearable technology**. It is intended for interview preparation and quick revision; examples are simplified, not claims about any company's private implementation.

## Contents

- [The data lifecycle](#the-data-lifecycle)
- [Six application examples](#six-application-examples)
- [Quick code examples](#quick-code-examples)
- [26 domains: interview questions and answers](#26-domains-interview-questions-and-answers)
  1. [Devices and hardware](#1-devices-and-hardware)
  2. [Operating systems](#2-operating-systems)
  3. [Application ecosystem](#3-application-ecosystem)
  4. [Frontend engineering](#4-frontend-engineering)
  5. [Backend engineering](#5-backend-engineering)
  6. [Database and storage](#6-database-and-storage)
  7. [Infrastructure](#7-infrastructure)
  8. [Cloud computing](#8-cloud-computing)
  9. [AI and machine learning](#9-ai-and-machine-learning)
  10. [Quantum computing](#10-quantum-computing)
  11. [DevOps and platform engineering](#11-devops-and-platform-engineering)
  12. [Cybersecurity and privacy](#12-cybersecurity-and-privacy)
  13. [Networking and communication](#13-networking-and-communication)
  14. [Data engineering](#14-data-engineering)
  15. [Analytics and business intelligence](#15-analytics-and-business-intelligence)
  16. [Multimedia and digital content](#16-multimedia-and-digital-content)
  17. [Software testing and quality](#17-software-testing-and-quality)
  18. [Observability and monitoring](#18-observability-and-monitoring)
  19. [Distributed systems](#19-distributed-systems)
  20. [Software architecture](#20-software-architecture)
  21. [Automation and robotics](#21-automation-and-robotics)
  22. [Blockchain and Web3](#22-blockchain-and-web3)
  23. [Digital business and e-commerce](#23-digital-business-and-e-commerce)
  24. [Research and emerging technology](#24-research-and-emerging-technology)
  25. [Healthcare](#25-healthcare)
  26. [Banking and finance](#26-banking-and-finance)
- [Reference links](#reference-links)

## The data lifecycle

The same high-level pattern applies whether the data is a product listing, a video view, a code commit, a map location, a playback event, or a wearable sensor reading.

```mermaid
flowchart LR
    A[Create: devices and apps] --> B[Transmit: networks and APIs]
    B --> C[Validate and transform]
    C --> D[Store: databases and object storage]
    D --> E[Secure: identity, policy, encryption]
    D --> F[Analyze: streams, warehouse, ML]
    F --> G[Act: product features and operations]
    G --> H[Observe: logs, metrics, traces]
    H --> C
```

**Interview framing:** explain what data is produced, its owner and quality rules, how it moves, where it is stored, who may access it, how quickly it must be processed, and what measurable outcome it supports.

## Six application examples

| Example | Data in and through the system | Useful interview angles |
|---|---|---|
| **Amazon-style commerce** | Catalog, inventory, searches, carts, orders, payments, delivery events | Consistency, inventory accuracy, idempotent checkout, recommendations, fraud controls |
| **YouTube-style video** | Uploads, metadata, transcoded media, views, likes, comments, playback quality | Object storage, encoding pipelines, CDN delivery, event analytics, content safety |
| **GitHub-style collaboration** | Repositories, commits, issues, pull requests, actions and audit events | Versioned data, authorization, webhooks, CI/CD, search and activity feeds |
| **Google Maps-style mapping** | Road and place data, device location, routes, traffic observations | Geospatial indexing, freshness, privacy, streaming updates, routing latency |
| **Netflix-style streaming** | Media assets, profiles, viewing history, playback telemetry | Adaptive bitrate, CDN, recommendation signals, availability and experimentation |
| **Wearable technology** | Time-series sensor readings, device status, user settings and alerts | Edge processing, battery/network limits, signal quality, consent and regulated data |

These are **generic learning examples**. Real systems are more complex, proprietary designs vary, and regulated or safety-critical decisions need domain-specific review.

## Quick code examples

### Store a commerce order with a transaction

This simplified SQL demonstrates a key principle: related changes should either commit together or not commit at all.

```sql
BEGIN;

UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = :product_id
  AND quantity > 0;

-- The application checks that exactly one inventory row was updated.
-- If no row was updated, it rolls back and does not create an order.
INSERT INTO orders (order_id, customer_id, product_id, status)
VALUES (:order_id, :customer_id, :product_id, 'placed');

COMMIT;
```

In production, also address transaction rollback, payment authorization, idempotency, retries, and order-state recovery.

### Validate a sensor event before accepting it

```python
from datetime import datetime, timezone

def validate_reading(reading: dict) -> bool:
    required = {"device_id", "measured_at", "heart_rate_bpm"}
    if not required.issubset(reading):
        return False

    bpm = reading["heart_rate_bpm"]
    if not isinstance(bpm, (int, float)) or not 25 <= bpm <= 240:
        return False

    try:
        measured_at = datetime.fromisoformat(
            reading["measured_at"].replace("Z", "+00:00")
        )
    except (TypeError, ValueError):
        return False

    return (
        measured_at.tzinfo is not None
        and measured_at <= datetime.now(timezone.utc)
    )
```

Validation ranges must be selected for the device, population, and intended use; this example is not medical advice or a diagnostic rule.

## 26 domains: interview questions and answers

### 1. Devices and hardware

1. **What is an embedded device?** A computer built into a larger product to perform a focused task, often with limited memory, power, and connectivity.
2. **How do sensors produce data?** They convert physical measurements—such as motion, temperature, or location—into electrical or digital signals.
3. **What is edge computing?** Processing data near the device or data source to reduce latency, bandwidth use, or dependence on a remote service.
4. **How do you choose a sensor?** Match its accuracy, range, sampling rate, power use, interface, environment, and cost to the use case.
5. **What is a sampling rate?** The number of measurements captured per unit of time; higher rates can capture detail but consume more energy and storage.
6. **How do devices communicate?** Common options include Wi-Fi, Bluetooth Low Energy, cellular, Ethernet, and specialized low-power protocols.
7. **What is firmware?** Software stored on hardware that controls device behavior and often manages sensor, network, and update functions.
8. **How should devices be updated?** Use authenticated, integrity-checked updates, staged rollout, recovery mechanisms, and support for security fixes.
9. **How can device data quality be improved?** Calibrate sensors, validate readings, track device/software versions, and flag missing or implausible values.
10. **Give an application example.** A wearable captures motion locally, batches readings to save battery, and sends them to a phone for user-authorized sync.

### 2. Operating systems

1. **What does an operating system do?** It manages hardware resources and provides services such as processes, files, memory, networking, and security.
2. **What is a process?** A running program with its own execution state and resources; an OS schedules it alongside other processes.
3. **What is a thread?** A unit of execution within a process; threads share process memory and require careful synchronization.
4. **What is virtual memory?** An abstraction that gives processes address spaces and lets the OS manage physical memory and storage-backed pages.
5. **What is a system call?** A controlled interface through which an application requests a service from the operating-system kernel.
6. **How do real-time operating systems differ?** They prioritize predictable response deadlines, which matter in control systems and some embedded devices.
7. **What is a container?** An isolated process environment that shares the host kernel while packaging an application and its dependencies.
8. **How does the OS contribute to security?** Through permissions, process isolation, secure boot, patching, encryption support, and access controls.
9. **Why do applications behave differently across OSes?** APIs, hardware, permission models, filesystems, and supported libraries differ.
10. **Give an application example.** A mobile mapping app uses the OS location permission and background-execution rules to obtain location responsibly.

### 3. Application ecosystem

1. **What is a software application?** A program or service that helps users or organizations complete a task.
2. **How do web and mobile applications differ?** Web apps run through browsers; mobile apps can integrate more deeply with device capabilities and platform stores.
3. **What is SaaS?** Software delivered as a service, typically operated by a provider and accessed over a network.
4. **What is an API?** A defined interface that lets software systems exchange requests and data.
5. **What is a product requirement?** A statement of user need and expected behavior, ideally paired with acceptance criteria and measurable outcomes.
6. **What is multi-tenancy?** Serving multiple customers from a shared system while isolating their data and configuration.
7. **How do applications use data?** They capture user or system events, validate them, persist relevant state, and present or act on results.
8. **What is accessibility?** Designing an application so people with varied abilities can use it, including with assistive technology.
9. **How can application performance be measured?** Track user-facing latency, error rates, task completion, availability, and resource consumption.
10. **Give an application example.** An e-commerce application combines a product catalog, cart, checkout, payment, and order tracking into a coherent user journey.

### 4. Frontend engineering

1. **What is frontend engineering?** Building the user-facing interface and client-side behavior of an application.
2. **What are HTML, CSS, and JavaScript for?** HTML structures content, CSS styles it, and JavaScript adds behavior.
3. **What is a component?** A reusable UI unit that encapsulates a piece of rendering and interaction.
4. **What is responsive design?** Adapting layout and interaction to different screen sizes and input methods.
5. **What is accessibility testing?** Checking that content and controls work with keyboard, screen readers, contrast settings, and other assistive needs.
6. **What is client-side state?** Data held in the UI runtime, such as a selected tab or unsent form value.
7. **Why validate on both client and server?** Client checks improve usability, while server checks are authoritative because clients cannot be trusted.
8. **How can frontend performance improve?** Reduce unnecessary JavaScript, optimize images, cache carefully, and render critical content promptly.
9. **What is progressive enhancement?** Delivering core functionality broadly, then adding richer capabilities where supported.
10. **Give an application example.** A video page can prioritize playback controls and captions while loading secondary recommendations progressively.

### 5. Backend engineering

1. **What is backend engineering?** Building server-side services, business rules, integrations, and data access for applications.
2. **What is a REST API?** An HTTP interface that models resources and uses standard methods and status codes.
3. **What is authentication?** Verifying who or what is making a request.
4. **What is authorization?** Determining which actions an authenticated identity is allowed to perform.
5. **What is idempotency?** Repeating an operation with the same key or input has no additional effect after the first successful execution.
6. **Why use a message queue?** To decouple producers and consumers, absorb bursts, and process work asynchronously.
7. **What is input validation?** Checking data shape, type, range, and business constraints before it affects application state.
8. **How should a service handle failures?** Use explicit errors, bounded retries with backoff, timeouts, and safe recovery paths.
9. **What is API versioning?** Managing interface evolution so existing clients continue to work during change.
10. **Give an application example.** A checkout service can accept an idempotency key so a network retry does not create duplicate orders.

### 6. Database and storage

1. **What is a relational database?** A database that stores structured data in related tables and commonly supports SQL and transactions.
2. **What is a document database?** A database that stores records as flexible documents, often useful when entity structures vary.
3. **What is a primary key?** A value that uniquely identifies a row or record.
4. **What is an index?** An auxiliary structure that speeds selected queries at the cost of extra storage and write work.
5. **What is normalization?** Organizing relational data to reduce duplication and update anomalies.
6. **What is a transaction?** A group of operations treated as one unit, commonly described by ACID properties.
7. **When would you use object storage?** For large unstructured objects such as images, video, backups, and raw data files.
8. **What is a cache?** A faster, temporary copy of data used to reduce repeated computation or database reads.
9. **What is a data warehouse?** A store optimized for structured analytical queries across historical data.
10. **Give an application example.** Store order and payment state transactionally, while storing product images in object storage and serving cached copies.

### 7. Infrastructure

1. **What is infrastructure?** The compute, storage, network, and operational foundation on which software runs.
2. **What is a server?** A physical or virtual computer that provides resources or services to other systems.
3. **What is virtualization?** Abstracting hardware into isolated virtual machines that can run separate operating systems.
4. **What is a container runtime?** Software that runs container images as isolated processes on a host.
5. **What is a load balancer?** A component that distributes requests across multiple service instances.
6. **What is infrastructure as code?** Declarative or scripted definitions used to provision and manage infrastructure repeatably.
7. **Why use redundancy?** To reduce the chance that one component failure makes a service unavailable.
8. **What is capacity planning?** Estimating future resource needs from demand patterns, growth, and service objectives.
9. **How can infrastructure costs be controlled?** Right-size resources, remove unused capacity, use autoscaling appropriately, and monitor unit costs.
10. **Give an application example.** A streaming service may distribute application servers across zones and media through edge caches to handle demand.

### 8. Cloud computing

1. **What is cloud computing?** On-demand access to shared computing resources, often with usage-based pricing and managed services.
2. **What are IaaS, PaaS, and SaaS?** Infrastructure, platform, and complete software services, respectively, with different management responsibilities.
3. **What is a public cloud?** Cloud infrastructure offered to multiple customers over the internet with logical isolation.
4. **What is a private cloud?** Cloud-like infrastructure dedicated to one organization, operated privately or by a provider.
5. **What is serverless computing?** A model where a provider manages server provisioning and scaling while customers deploy functions or services.
6. **What is autoscaling?** Automatically adjusting service capacity in response to configured demand or resource signals.
7. **What is a cloud region?** A geographic area containing cloud infrastructure; regions often contain multiple availability zones.
8. **What is the shared-responsibility model?** Security duties are divided between provider and customer, with the exact boundary depending on the service.
9. **How should cloud data be protected?** Apply least privilege, encryption, backups, retention policies, and regional/legal requirements.
10. **Give an application example.** A video platform can place media in cloud object storage and use managed queues to coordinate encoding jobs.

### 9. AI and machine learning

1. **What is machine learning?** Methods that learn patterns from data to make predictions, classifications, rankings, or generated outputs.
2. **What is supervised learning?** Training from examples paired with target labels.
3. **What is unsupervised learning?** Finding structure in data without a supplied target label, such as clusters or representations.
4. **What is a feature?** An input variable used by a model to make a prediction.
5. **What is overfitting?** When a model learns training-specific patterns that do not generalize well to new data.
6. **How do you evaluate a model?** Use metrics aligned to the task, a representative held-out set, and checks for bias, drift, and real-world impact.
7. **What is a recommendation system?** A system that ranks candidate items for a user or context using signals such as history, content, and popularity.
8. **What is model drift?** A decline in model quality as input data, user behavior, or the underlying environment changes.
9. **What is generative AI?** Models that produce new content such as text, images, audio, or code based on learned patterns and prompts.
10. **Give an application example.** A streaming service could rank titles using viewing context, but should measure satisfaction and diversity, not only clicks.

### 10. Quantum computing

1. **What is a qubit?** A quantum information unit that can be represented as a superposition of basis states until measured.
2. **How does a qubit differ from a classical bit?** A classical bit is 0 or 1; a qubit uses quantum states whose measurement outcomes are probabilistic.
3. **What is superposition?** A quantum state represented as a combination of basis states.
4. **What is entanglement?** A correlation between quantum systems that cannot be described as independent states.
5. **What is a quantum gate?** An operation that transforms one or more qubits.
6. **What is a quantum algorithm?** A procedure designed to use quantum operations for a particular computation.
7. **What is a quantum simulator?** Software or hardware that models quantum system behavior or runs quantum circuits approximately.
8. **What is a major practical challenge?** Noise and decoherence can corrupt qubit states, making error correction and scale difficult.
9. **Will quantum computers replace classical computers?** No; they are specialized research tools expected to complement classical systems for suitable problems.
10. **Give a data-related example.** Quantum optimization is being researched for certain scheduling and materials problems; it is not a drop-in solution for ordinary web search.

### 11. DevOps and platform engineering

1. **What is DevOps?** A culture and set of practices that improve collaboration and automate software delivery and operations.
2. **What is CI?** Continuous integration: frequently merging changes and automatically building and testing them.
3. **What is CD?** Continuous delivery/deployment: automating the path from validated changes to release or production.
4. **What is a deployment pipeline?** A sequence of automated checks and delivery steps that moves an artifact toward users.
5. **What is a rollback?** Returning to a known-good version or state after a problematic release.
6. **What is Kubernetes?** A platform for orchestrating containerized workloads, including scheduling, service discovery, and rollout management.
7. **What is a platform team?** A team that provides reusable infrastructure and workflows to help product teams deliver safely.
8. **What is a canary release?** Gradually exposing a new version to a small portion of traffic before wider rollout.
9. **How does Git support delivery?** It records changes, enables collaboration, and triggers automated checks through repository workflows.
10. **Give an application example.** A repository host can run CI tests for a pull request and deploy only after required checks and approvals pass.

### 12. Cybersecurity and privacy

1. **What is the CIA triad?** Confidentiality, integrity, and availability: three foundational security objectives.
2. **What is least privilege?** Giving each identity only the minimum permissions required for its task.
3. **What is encryption at rest?** Protecting stored data so it is unreadable without appropriate keys.
4. **What is encryption in transit?** Protecting data as it moves between systems, commonly with TLS.
5. **What is multi-factor authentication?** Requiring more than one type of evidence to verify an identity.
6. **What is threat modeling?** Identifying assets, trust boundaries, threats, and mitigations before or during system design.
7. **What is data minimization?** Collecting and retaining only the data needed for a clearly defined purpose.
8. **What is an audit log?** A protected record of security-relevant actions that supports investigation and accountability.
9. **How should a breach be handled?** Contain and investigate it, preserve evidence, follow response plans, and meet applicable notification obligations.
10. **Give an application example.** A wearable app should request only needed health permissions, explain their use, and protect data in transit and at rest.

### 13. Networking and communication

1. **What is an IP address?** A network-layer address used to identify an interface for routing traffic.
2. **What does DNS do?** Resolves domain names to records such as IP addresses.
3. **What is TCP?** A transport protocol that provides reliable, ordered byte streams between endpoints.
4. **What is UDP?** A connectionless transport protocol with lower overhead but no built-in delivery guarantee.
5. **What is HTTP?** An application protocol used for requests and responses between clients and servers.
6. **What is TLS?** A protocol that provides encrypted communication and server authentication, and optionally client authentication.
7. **What is a CDN?** A distributed network that serves cached content closer to users.
8. **What is latency?** The time taken for data or a request to travel between endpoints and be processed.
9. **How can network reliability improve?** Use timeouts, bounded retries, redundancy, health checks, and clear failure handling.
10. **Give an application example.** A streaming app uses a CDN for media segments while its API retrieves account and playback metadata.

### 14. Data engineering

1. **What is data engineering?** Designing systems that reliably collect, transform, validate, and deliver data for applications and analysis.
2. **What is ETL?** Extract, transform, load: transform data before loading it to the target.
3. **What is ELT?** Extract, load, transform: load raw data first and transform it in the target environment.
4. **What is a data pipeline?** A sequence of operations that moves and transforms data from source to destination.
5. **What is stream processing?** Processing events continuously or in small time windows as they arrive.
6. **What is batch processing?** Processing accumulated data on a schedule or in larger groups.
7. **What is data quality?** How well data meets expectations for validity, completeness, consistency, timeliness, and accuracy.
8. **What is schema evolution?** Managing changes to data structure while maintaining compatibility across producers and consumers.
9. **What is a data lake?** A store that can hold large amounts of raw and curated data in varied formats.
10. **Give an application example.** Video playback events can be validated, streamed to operational metrics, and later aggregated for product analysis.

### 15. Analytics and business intelligence

1. **What is business intelligence?** Tools and practices for turning organizational data into reports and decision support.
2. **What is a KPI?** A key performance indicator: a metric linked to an important objective.
3. **What is a dashboard?** A visual summary of selected measures, trends, and operational status.
4. **What is a dimension?** A descriptive attribute used to group or filter measures, such as date, region, or product.
5. **What is a fact table?** A table that records measurable events or quantities for analytical use.
6. **What is cohort analysis?** Comparing groups that share a starting event or characteristic over time.
7. **What is an experiment?** A controlled comparison, such as an A/B test, used to estimate the effect of a change.
8. **Why define metric semantics?** Shared definitions prevent teams from comparing numbers that count different things.
9. **What is data lineage?** Information about where data came from and how it was transformed.
10. **Give an application example.** An online store can track conversion by acquisition cohort while ensuring each step in the funnel has a consistent definition.

### 16. Multimedia and digital content

1. **What is a codec?** A method for encoding and decoding audio or video.
2. **What is transcoding?** Converting media into another format, resolution, bitrate, or codec.
3. **What is adaptive bitrate streaming?** Adjusting media quality to current network and device conditions.
4. **What is a media container?** A file format that packages streams and metadata, such as video, audio, and subtitles.
5. **Why create thumbnails?** They provide compact visual previews and can improve discovery and browsing.
6. **What is a content delivery network used for?** Delivering cached media close to viewers to improve startup time and reduce origin load.
7. **What is a digital rights management system?** Technology that enforces defined rules for accessing protected media.
8. **How can accessibility be supported?** Provide captions, transcripts, audio descriptions, keyboard controls, and accessible players.
9. **What is a content moderation pipeline?** A combination of automated and human review processes to identify policy violations.
10. **Give an application example.** A video upload may be stored once, transcoded into several renditions, and delivered through a CDN.

### 17. Software testing and quality

1. **What is unit testing?** Testing a small unit of code in isolation.
2. **What is integration testing?** Testing that multiple components work together through their interfaces.
3. **What is end-to-end testing?** Testing a user workflow across the system as a whole.
4. **What is regression testing?** Rechecking existing behavior after changes to detect unintended breakage.
5. **What is a test fixture?** Prepared data or environment used to make a test repeatable.
6. **What is property-based testing?** Testing general properties over many generated inputs rather than only fixed examples.
7. **What is performance testing?** Measuring behavior under defined load, stress, or duration conditions.
8. **What is a flaky test?** A test whose outcome varies without a relevant code change, often due to timing or shared state.
9. **How do tests help data quality?** They check schemas, constraints, transformations, and critical expectations before incorrect data propagates.
10. **Give an application example.** A checkout test should cover successful payment, rejected payment, duplicate retry, and inventory conflict.

### 18. Observability and monitoring

1. **What is observability?** The ability to infer a system's internal state from its emitted telemetry.
2. **What are the three common telemetry types?** Logs, metrics, and traces.
3. **What is a log?** A timestamped record of an event, ideally structured and contextualized.
4. **What is a metric?** A numeric measurement tracked over time, such as request rate or error percentage.
5. **What is a distributed trace?** A linked record of work across services for one request or operation.
6. **What is an alert?** A notification triggered when a meaningful condition needs investigation or action.
7. **What is an SLI?** A service-level indicator: a measured signal of service behavior, such as successful request rate.
8. **What is an SLO?** A service-level objective: a target for an SLI over a defined period.
9. **How should telemetry protect privacy?** Avoid sensitive payloads, minimize identifiers, restrict access, and define retention.
10. **Give an application example.** A playback trace can connect the app request, entitlement check, manifest fetch, and media delivery failure.

### 19. Distributed systems

1. **What is a distributed system?** A system whose components run on multiple networked computers and coordinate to provide a service.
2. **What is replication?** Keeping copies of data or services on multiple nodes for availability or performance.
3. **What is partitioning?** Splitting data or workload across nodes, often by key or range.
4. **What is eventual consistency?** Replicas may temporarily differ but converge if updates stop and communication recovers.
5. **What is a quorum?** A minimum set of participants whose agreement or responses are required for an operation.
6. **What is a message broker?** Infrastructure that routes or stores messages between producers and consumers.
7. **Why are distributed transactions difficult?** Network failures, independent services, and partial success complicate atomic updates across boundaries.
8. **What is the saga pattern?** A sequence of local transactions with compensating actions to handle workflow failure.
9. **What is backpressure?** A mechanism that slows producers or limits work when consumers cannot keep up.
10. **Give an application example.** An order workflow can use events to coordinate payment, inventory, and delivery while tracking compensations.

### 20. Software architecture

1. **What is software architecture?** The system's major components, responsibilities, relationships, and important design decisions.
2. **What is a monolith?** An application deployed as one unit, often simpler to develop and operate initially.
3. **What is a microservice?** A separately deployable service organized around a bounded capability, with added operational complexity.
4. **What is a design pattern?** A reusable approach to a recurring design problem, applied in context rather than mechanically.
5. **What is domain-driven design?** An approach that aligns software models and boundaries with domain concepts and language.
6. **What is loose coupling?** Designing components so changes in one have limited impact on others.
7. **What is high cohesion?** Keeping closely related responsibilities together within a component.
8. **How do you select an architecture?** Balance requirements, team skills, scale, reliability, security, cost, and operational capability.
9. **What is an architecture decision record?** A short record of a significant design decision, its context, and its consequences.
10. **Give an application example.** A small commerce product may start as a modular monolith and split services only when clear scaling or ownership needs appear.

### 21. Automation and robotics

1. **What is automation?** Using software or machines to perform repeatable tasks with reduced manual intervention.
2. **What is RPA?** Robotic process automation: software that automates repetitive interactions with digital systems.
3. **What is an industrial robot?** A programmable machine used to perform physical tasks in manufacturing or other environments.
4. **What is a control loop?** A process that measures system state, compares it with a target, and applies corrective action.
5. **What is a digital twin?** A digital representation of a physical asset or process that can use operational data for monitoring or simulation.
6. **Why is latency important in robotics?** Delayed sensing or control can reduce responsiveness and, in safety-critical settings, create hazards.
7. **How do robots use data?** Sensors provide observations; controllers or planning software use them to select actions.
8. **What is a safety interlock?** A mechanism that prevents or stops operation under unsafe conditions.
9. **How should automation failures be handled?** Detect faults, move to a safe state, log relevant context, and provide controlled recovery.
10. **Give an application example.** A warehouse robot can use local sensors for obstacle response and send status events to fleet software.

### 22. Blockchain and Web3

1. **What is a blockchain?** A replicated ledger where records are grouped into blocks linked by cryptographic hashes.
2. **What is a distributed ledger?** A shared record maintained across multiple participants under an agreed protocol.
3. **What is a consensus mechanism?** A protocol participants use to agree on ledger state and transaction ordering.
4. **What is a smart contract?** Code executed by a blockchain platform according to its rules and inputs.
5. **What is a digital asset?** A digitally represented item or claim, whose legal meaning depends on its context and governing rules.
6. **What is a wallet?** Software or hardware that manages keys used to authorize blockchain transactions.
7. **Why are private keys important?** Control of a key can grant control over assets or permissions, so key loss or exposure can be serious.
8. **What is an immutable record?** A record designed to resist alteration; this does not guarantee that the recorded information was correct.
9. **When might a blockchain be unsuitable?** When a trusted operator, ordinary database, privacy requirement, or low-cost high-throughput design is more appropriate.
10. **Give an application example.** Supply-chain participants might evaluate a shared ledger for provenance, while still validating the accuracy of data entered.

### 23. Digital business and e-commerce

1. **What is e-commerce?** Buying and selling products or services through digital systems.
2. **What is a product catalog?** Structured product information such as descriptions, price, attributes, and availability.
3. **What is inventory management?** Tracking stock levels and coordinating reservations, replenishment, and fulfillment.
4. **What is a payment gateway?** A service that securely routes payment information between a merchant and payment processors.
5. **What is cart abandonment?** When a shopper adds items to a cart but does not complete the purchase.
6. **How can an e-commerce system prevent overselling?** Use atomic reservations or conditional updates and reconcile inventory changes.
7. **What is order fulfillment?** The process of picking, packing, shipping, and tracking purchased items.
8. **How can recommendations help commerce?** They can rank relevant items, subject to quality, fairness, privacy, and business constraints.
9. **Why is idempotency important in checkout?** Retries should not accidentally create duplicate charges or orders.
10. **Give an application example.** An Amazon-style order flow connects search, catalog, cart, inventory, payment, shipment, and customer updates.

### 24. Research and emerging technology

1. **What is edge computing?** Processing data near where it is produced rather than sending all work to a central cloud.
2. **What is spatial computing?** Computing that understands or presents information in relation to 3D space and the physical environment.
3. **What is bioinformatics?** Applying computational methods to biological data, such as genomic sequences.
4. **What is a digital twin used for?** Monitoring, analyzing, or simulating a physical asset or process using a digital model and data.
5. **How should emerging technology be evaluated?** Define a problem, test assumptions with a limited proof of concept, and measure costs, benefits, risks, and readiness.
6. **What is a proof of concept?** A small experiment that tests whether an approach is technically feasible.
7. **What is technology readiness?** An assessment of how mature a technology is for reliable real-world deployment.
8. **Why is data governance relevant to research?** It helps ensure data is usable, traceable, protected, and collected with appropriate permissions.
9. **How can research results be reproducible?** Record data sources, methods, code versions, assumptions, and evaluation procedures.
10. **Give an application example.** A city could test edge processing for traffic sensors before deciding whether latency or bandwidth gains justify rollout.

### 25. Healthcare

1. **What is an electronic health record?** A digital record of a patient's clinical and administrative information.
2. **Why is interoperability important?** Authorized care teams need to exchange understandable information across systems.
3. **What is a medical imaging workflow?** Acquiring, storing, viewing, and interpreting images with associated clinical metadata.
4. **What is clinical decision support?** Software that presents relevant information or recommendations to support, not replace, clinical judgment.
5. **Why is healthcare data sensitive?** It can reveal highly personal information and is subject to strict ethical, legal, and security requirements.
6. **What is consent management?** Recording and enforcing a person's permissions for specified uses of their data.
7. **How should healthcare data quality be maintained?** Use validation, provenance, terminology standards, reconciliation, and clear correction workflows.
8. **What is de-identification?** Removing or transforming identifiers to reduce the ability to link data to a person; residual re-identification risk may remain.
9. **What extra care is needed for wearable health data?** Clearly communicate intended use, uncertainty, data sharing, and escalation limits; avoid presenting unvalidated readings as diagnosis.
10. **Give an application example.** A wearable may share a user-authorized activity summary with a health app, using secure transfer and clear retention controls.

### 26. Banking and finance

1. **What is a financial transaction?** A recorded event that changes or represents balances, obligations, or ownership.
2. **What is a ledger?** An ordered record of financial entries used to track account activity and support reconciliation.
3. **What is double-entry bookkeeping?** Recording each transaction with balancing debits and credits across accounts.
4. **What is reconciliation?** Comparing records from different systems or sources to identify and resolve discrepancies.
5. **What is fraud detection?** Identifying suspicious patterns or transactions for review or appropriate controls.
6. **What is credit scoring?** Estimating credit risk from relevant data under applicable rules and fairness requirements.
7. **Why is auditability important?** Financial decisions and changes need traceable records for investigation, compliance, and accountability.
8. **What is a payment authorization?** A decision by a payment network or issuer to approve or decline a proposed transaction.
9. **How should financial data be protected?** Apply strong identity controls, encryption, monitoring, data minimization, and applicable regulatory safeguards.
10. **Give an application example.** A banking app can show a transaction only after validating identity, checking account permissions, and retrieving an authorized ledger view.

## Reference links

### General technology references

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — cybersecurity risk management guidance.
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework) — privacy risk management guidance.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — common web application security risks.
- [MDN Web Docs](https://developer.mozilla.org/) — web standards, HTML, CSS, JavaScript, and browser APIs.
- [Kubernetes Documentation](https://kubernetes.io/docs/) — container orchestration concepts and operations.
- [PostgreSQL Documentation](https://www.postgresql.org/docs/) — relational database concepts, SQL, and operations.
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/) — event streaming concepts and platform documentation.
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/) — vendor-neutral observability instrumentation.
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/) — accessibility standards and resources.
- [HL7 FHIR](https://www.hl7.org/fhir/) — healthcare interoperability standard.
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) — standards and information on post-quantum cryptography.

### Application documentation

- [Amazon Web Services Architecture Center](https://aws.amazon.com/architecture/) — cloud architecture reference patterns.
- [YouTube Help: Upload videos](https://support.google.com/youtube/answer/57407) — creator-facing upload guidance.
- [GitHub Docs](https://docs.github.com/) — repositories, collaboration, security, and Actions.
- [Google Maps Platform Documentation](https://developers.google.com/maps/documentation) — mapping APIs and platform guides.
- [Netflix TechBlog](https://netflixtechblog.com/) — engineering articles published by Netflix.
- [Bluetooth LE overview](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/) — wireless technology relevant to many wearable devices.

---

**Study tip:** For each answer, connect the concept to a requirement, trade-off, failure mode, or measurable outcome. Strong interview answers explain not only *what* a technology is, but *why* it fits the problem.
