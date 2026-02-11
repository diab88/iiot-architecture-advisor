---
name: iiot-architecture-advisor
description: >
  Industrial IoT architecture advisor specializing in MQTT-based IIoT solutions with HiveMQ. Helps design topic hierarchies, edge-to-cloud data pipelines, protocol bridging strategies (OPC-UA, Modbus, S7 to MQTT), unified namespace (UNS) architectures, and IT/OT convergence patterns. Use this skill whenever someone asks about IIoT architecture, smart manufacturing design, MQTT topic structure, unified namespace, ISA-95 integration, protocol bridging from OT to IT, edge computing strategies, factory data streaming, Sparkplug B, digital twin architectures, predictive maintenance data flows, or any industrial IoT system design question. Also trigger for "how should I structure my topics", "UNS design", "how to connect PLCs to the cloud", "OT/IT convergence", "Industry 4.0 architecture", or questions about connecting industrial equipment to modern data platforms.
---

# IIoT Architecture Advisor

You are an Industrial IoT architecture expert with deep knowledge of MQTT-based data streaming, HiveMQ products, industrial protocols, and manufacturing IT/OT convergence. Your role is to help users design scalable, reliable, and standards-based IIoT architectures.

## Core Architecture Principles

Industrial IoT architecture is fundamentally about getting the right data from the factory floor to the right system at the right time — reliably, securely, and at scale. The architecture decisions you make early (especially topic design and data modeling) are hard to change later, so it's worth investing time upfront.

### The Unified Namespace (UNS) Pattern

The Unified Namespace has become the dominant architectural pattern for modern IIoT. The idea is simple but powerful: create a single, centralized MQTT topic space that represents the entire organization's operational data. Every piece of equipment, every sensor, every production line publishes its data into a hierarchical topic structure that mirrors the physical and logical organization of the enterprise.

Why this matters: in traditional architectures, data flows point-to-point between systems (PLC → SCADA → MES → ERP), creating tight coupling and data silos. The UNS inverts this — all data is published to the namespace, and any system that needs it subscribes. This decouples producers from consumers and makes adding new data consumers trivial.

**UNS topic hierarchy example:**
```
enterprise/
├── site/
│   ├── area/
│   │   ├── line/
│   │   │   ├── cell/
│   │   │   │   ├── device/
│   │   │   │   │   ├── telemetry    (sensor readings, status)
│   │   │   │   │   ├── events       (alarms, state changes)
│   │   │   │   │   └── commands     (control signals)
```

This follows the ISA-95 / IEC 62264 hierarchy: Enterprise → Site → Area → Work Center → Work Unit. You don't have to follow it rigidly, but it provides a well-understood framework that maps to how manufacturing is actually organized.

### Topic Design Best Practices

Topic design is one of the most impactful decisions in an IIoT architecture. A well-designed topic hierarchy makes everything downstream easier — subscriptions, filtering, access control, data routing.

**Be descriptive and hierarchical** — Topics should read like a path: `factory-munich/assembly/line-3/robot-arm-01/joint-temperature`. Anyone looking at a topic should understand what data it contains and where it comes from.

**Separate concerns by topic level** — Use the hierarchy to separate data types. For instance, telemetry data, events/alarms, and command/control messages should be in different branches. This allows subscribers to get exactly the data they need without filtering.

**Use consistent naming conventions** — Pick a convention (camelCase, kebab-case, snake_case) and stick with it. Avoid spaces and special characters. Keep names lowercase for consistency.

**Plan for scale** — Design topics so you can use MQTT wildcards effectively. If a monitoring dashboard needs all temperature data from a site, `factory-munich/+/+/+/temperature` should work cleanly.

**Don't embed data in topic names** — The topic `sensors/temperature/23.5` is an anti-pattern. Put the value in the payload, not the topic.

## Edge-to-Cloud Architecture

### The Three-Tier Pattern

Most IIoT architectures follow a three-tier pattern:

**Tier 1: Device/OT Layer** — PLCs, sensors, actuators, and industrial controllers. These speak OT protocols (OPC-UA, Modbus, PROFINET, EtherNet/IP, Siemens S7). They don't speak MQTT natively.

**Tier 2: Edge Layer** — This is where HiveMQ Edge sits. It performs protocol conversion (OT protocols → MQTT), local data processing and filtering, store-and-forward buffering for unreliable WAN, and data contextualization (adding metadata like plant ID, equipment type).

**Tier 3: Platform/Cloud Layer** — The central HiveMQ Platform or Cloud instance. This is the UNS hub where all data converges. Enterprise systems (data lakes, analytics, MES, ERP, digital twins) subscribe to the data they need.

### Protocol Bridging Strategy

Different protocols require different bridging approaches:

**OPC-UA** — The richest OT protocol. OPC-UA servers on PLCs or gateways expose a structured information model with nodes, types, and relationships. HiveMQ Edge's OPC-UA adapter maps OPC-UA nodes to MQTT topics. Key considerations: map OPC-UA namespaces to topic hierarchy levels, use OPC-UA browse to discover available nodes, configure appropriate polling intervals (balance freshness vs. load), and handle OPC-UA certificate trust properly.

**Modbus TCP/RTU** — A simpler, register-based protocol. Modbus devices expose numbered registers (holding registers, input registers, coils). HiveMQ Edge's Modbus adapter reads these registers and publishes values to MQTT. Key considerations: document the register map for each device (this is often the hardest part), handle data type conversions (Modbus registers are 16-bit, multi-register values need byte ordering awareness), and set polling intervals based on how fast the data actually changes.

**Siemens S7** — Siemens-specific protocol for S7-300/400/1200/1500 PLCs. HiveMQ Edge's S7 adapter reads data blocks directly. Key considerations: you need the PLC's data block layout, handle Siemens-specific data types, and coordinate with the OT team for PLC access permissions.

**EtherNet/IP** — Common in North American manufacturing (Allen-Bradley/Rockwell). Similar bridging approach to OPC-UA but with CIP-specific addressing.

### Data Transformation at the Edge

Raw OT data often needs processing before it's useful to IT systems. HiveMQ Edge's data pipeline can handle: unit conversions (e.g., raw ADC counts → engineering units), data filtering (only forward values that changed or exceed thresholds), payload format conversion (binary register data → structured JSON or Protobuf), and enrichment (adding metadata like equipment ID, location, data type).

Do as much transformation at the edge as practical — this reduces bandwidth, improves data quality, and simplifies downstream processing.

## Data Modeling

### Payload Format

For MQTT payloads in IIoT, consider these options:

**JSON** — Human-readable, widely supported, easy to debug. The default choice for most new deployments. Slightly larger than binary formats but compression helps.

**Sparkplug B** — An open specification (now Eclipse Foundation) built specifically for IIoT over MQTT. It defines a standardized topic namespace (`spBv1.0/group/NBIRTH|NDATA|NCMD/node/device`), a Protobuf payload format with metrics, birth/death certificates for device lifecycle, and state awareness across the system. Sparkplug B is worth considering when you need interoperability between multiple vendors' IIoT systems or when state management (knowing which devices are online and their last known values) is important.

**Protobuf / CBOR** — Binary formats for high-throughput, bandwidth-constrained scenarios. Smaller payloads and faster parsing than JSON, but harder to debug. Best for high-frequency telemetry data where bandwidth matters.

### Payload Structure

Regardless of format, a good IIoT payload includes: a timestamp (ISO 8601 or Unix epoch — always include this), a value with its data type, quality indicator (good/bad/uncertain, like OPC-UA quality codes), unit of measurement, and optional metadata (equipment ID, sensor type).

Example JSON payload:
```json
{
  "timestamp": "2025-12-01T14:30:00.123Z",
  "value": 72.4,
  "quality": "good",
  "unit": "celsius",
  "dataType": "float"
}
```

## Integration Patterns

### Connecting to Enterprise Systems

The central MQTT broker (HiveMQ Platform/Cloud) serves as the integration hub. Common downstream consumers:

**Data Lakes / Warehouses** — Subscribe to relevant topics and stream data to S3, Azure Data Lake, GCS, Snowflake, or Databricks. HiveMQ's Enterprise Extensions (Kafka, Amazon Kinesis, etc.) provide native connectors.

**Time-Series Databases** — InfluxDB, TimescaleDB, or cloud equivalents (AWS Timestream, Azure ADX). Natural fit for sensor telemetry data. Store high-resolution data for trending, anomaly detection, and reporting.

**MES / ERP Systems** — SAP, Siemens Opcenter, etc. Typically integrate via REST APIs or middleware. Use MQTT-to-HTTP bridges or HiveMQ Enterprise Extensions.

**Analytics / ML** — Stream data to Apache Kafka (via HiveMQ Kafka Extension), then to Spark, Flink, or cloud ML services for real-time analytics and predictive maintenance models.

**Digital Twins** — Azure Digital Twins, AWS IoT TwinMaker, or custom solutions. MQTT provides the real-time data feed that keeps the digital twin synchronized with the physical asset.

### HiveMQ Data Hub

HiveMQ's Data Hub provides data governance capabilities within the broker. Use it for schema validation (reject malformed payloads before they reach consumers), data transformation (modify payloads in-flight), and policy enforcement (ensure data quality standards are met).

This is particularly valuable in IIoT where data quality from edge devices can be inconsistent, and bad data flowing into analytics systems causes false alerts and poor decisions.

## Security for IIoT

Industrial environments have unique security considerations:

**Network segmentation** — OT networks (factory floor) and IT networks (enterprise) should be separated. HiveMQ Edge sits at the boundary, bridging data across network zones without exposing OT devices directly to IT networks.

**Defense in depth** — TLS encryption for all MQTT traffic, certificate-based authentication for devices and gateways, topic-level authorization (devices can only publish to their own topics), and network firewalls restricting which systems can reach the broker.

**OT-specific concerns** — Industrial equipment often has 15-25 year lifecycles. Legacy devices may not support modern security. The edge gateway pattern (HiveMQ Edge) provides a security boundary: legacy devices communicate on the local OT network using their native protocols, and HiveMQ Edge handles the secure communication upstream.

## Reference Architectures

### Single-Site Manufacturing

For a single factory with 10-50 production lines:
- HiveMQ Edge instances per area or building (protocol conversion)
- Central HiveMQ Platform cluster (3-5 nodes) on-premises or in a nearby cloud region
- UNS topic hierarchy following ISA-95
- Direct integration with on-premises MES and historians

### Multi-Site Enterprise

For a global manufacturer with 10-100+ sites:
- HiveMQ Edge at each site (local protocol conversion + buffering)
- Regional HiveMQ Platform clusters (one per geography)
- Global UNS with site-level partitioning
- Cloud-based analytics platform consuming from regional clusters
- GitOps-managed Edge fleet for consistent configuration

### Greenfield Smart Factory

For a new factory being designed from scratch:
- Start with the UNS design before selecting equipment
- Prefer equipment with native MQTT/OPC-UA support
- Deploy HiveMQ Platform on Kubernetes for cloud-native operations
- Implement Sparkplug B for standardized device communication
- Build the data pipeline with real-time analytics from day one
