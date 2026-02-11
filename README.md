# IIoT Architecture Advisor

An AI skill for designing Industrial IoT architectures with MQTT and [HiveMQ](https://www.hivemq.com/) — covering Unified Namespace (UNS), edge-to-cloud pipelines, protocol bridging, and IT/OT convergence.

## What This Skill Does

When installed, this skill turns your AI agent into an IIoT architecture expert that can:

- **Design Unified Namespace (UNS) architectures** — ISA-95/IEC 62264 topic hierarchies, naming conventions, and scalability patterns
- **Plan edge-to-cloud data pipelines** — three-tier architecture (OT → Edge → Platform/Cloud) with HiveMQ Edge for protocol conversion and store-and-forward buffering
- **Guide protocol bridging** — OPC-UA, Modbus TCP/RTU, Siemens S7, and EtherNet/IP to MQTT conversion strategies with HiveMQ Edge adapters
- **Recommend data modeling** — JSON vs Sparkplug B vs Protobuf payload formats, payload structure best practices, and timestamp/quality handling
- **Design enterprise integrations** — connecting MQTT to data lakes, time-series databases, MES/ERP, Kafka, analytics/ML platforms, and digital twins
- **Apply HiveMQ Data Hub** — schema validation, in-flight transformation, and data quality policy enforcement
- **Architect IIoT security** — network segmentation, defense in depth, OT-specific security concerns, and edge gateway security boundaries
- **Provide reference architectures** — single-site manufacturing, multi-site enterprise, and greenfield smart factory blueprints

## Installation

### Via Smithery CLI

```bash
smithery skills install iiot-architecture-advisor
```

### Manual Installation

Copy the `iiot-architecture-advisor/` directory into your agent's skills folder.

## Use Cases

- "How should I structure my MQTT topics for 20 factories?" → UNS design with ISA-95 hierarchy
- "How do I connect Siemens PLCs to the cloud?" → HiveMQ Edge with S7 adapter, bridge to Platform
- "Should we use Sparkplug B or plain JSON?" → comparison based on interoperability needs and state management
- "Design a predictive maintenance data pipeline" → edge processing → Kafka → ML platform architecture
- "We're building a greenfield factory — what's the ideal IoT architecture?" → full reference architecture with UNS-first approach

## Skill Structure

```
iiot-architecture-advisor/
├── SKILL.md          # Core IIoT architecture knowledge and design patterns
└── references/       # (extensible) Additional reference material
```

## Who Is This For

- **IIoT Solution Architects** designing smart manufacturing platforms
- **OT/IT Convergence Teams** bridging factory floor data to enterprise systems
- **Technical Account Managers / CSMs** advising manufacturing customers on architecture
- **Industrial Automation Engineers** modernizing legacy OT environments with MQTT

## Contributing

Contributions are welcome! If you have IIoT architecture patterns, protocol bridging experiences, or reference architectures not covered here, feel free to open a PR.

## License

MIT
