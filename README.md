# HEIMAN Matter Custom Specification

[English specifications](docs/en/README.md) · [中文协议规范](docs/zh-CN/README.md)

This repository documents HEIMAN manufacturer-specific Matter clusters for controller developers and integration partners. HEIMAN's vendor ID is `0x120B` (4619).

## Table of contents

- [Cluster specifications](#cluster-specifications)
  - [Legacy cluster](#legacy-cluster)
- [Integration guidance](#integration-guidance)
- [Specification status](#specification-status)
- [About HEIMAN and Matter](#about-heiman-and-matter)
- [Community collaboration](#community-collaboration)
- [Resources](#resources)
- [Licensing](#licensing)

## Cluster specifications

For new integrations, use standard Matter clusters wherever they cover the required functionality. For additional HEIMAN features, choose the relevant cluster below and verify support on the device.

| Cluster ID | Cluster | English | 中文 |
| --- | --- | --- | --- |
| `0x120BFE90` | TemperatureHumidity | [Temperature and humidity](docs/en/TemperatureHumidityCluster.md) | [温湿度](docs/zh-CN/TemperatureHumidityCluster.md) |
| `0x120BFE91` | SmokeCO | [Smoke and carbon monoxide](docs/en/SmokeCOCluster.md) | [烟雾与一氧化碳](docs/zh-CN/SmokeCOCluster.md) |
| `0x120BFE92` | VisualIndicator | [Visual indicators](docs/en/VisualIndicatorCluster.md) | [视觉指示](docs/zh-CN/VisualIndicatorCluster.md) |
| `0x120BFE93` | Sound | [Sound](docs/en/SoundCluster.md) | [声音](docs/zh-CN/SoundCluster.md) |
| `0x120BFEFF` | SystemSettings | [System settings](docs/en/SystemSettingsCluster.md) | [系统设置](docs/zh-CN/SystemSettingsCluster.md) |

The [English guide](docs/en/README.md) and [中文指南](docs/zh-CN/README.md) explain attribute tables, access permissions, and conformance rules. The Chinese documents are the primary specifications.

### Legacy cluster

**[HEIMAN Custom Cluster (`0x120BFC01`)](legcy/heiman-custom-cluster-fc01.md) is retained for compatibility with existing devices. We do not recommend it for new development.**

The FC01 reference is based on a community controller implementation and still requires firmware validation. For existing integrations, check which clusters the device advertises before switching to a newer interface.

## Integration guidance

1. Commission the device through a normal Matter flow and read the Basic Information and Descriptor clusters.
2. Identify the relevant endpoint and verify that it advertises the target HEIMAN cluster in its `ServerList`.
3. Read the cluster's `AttributeList`, `AcceptedCommandList`, and other available global attributes to determine actual capabilities.
4. Check the model and firmware against any documented compatibility limits.
5. Use the specified Matter interaction (Read, Subscribe, Write, or Invoke), with appropriate access permissions.
6. Handle unsupported attributes, commands, and values gracefully. Keep all standard Matter functions working even when custom extensions are unavailable.

For safety-related products, the physical device remains authoritative. A controller must not assume that a successful command has changed the underlying hazard state or that remote mute/siren functions may override mandatory alarms.

## Specification status

These extensions are specific to HEIMAN. Support varies by product, firmware, and controller. Verify details marked *TBD* or *to be confirmed* against the target firmware before relying on them.

## About HEIMAN and Matter

HEIMAN is among the early device manufacturers to invest in Matter, with development work dating back to 2021. As a manufacturer specializing in connected safety devices, we have also advocated for broader Matter support for smoke and carbon monoxide (CO) alarms. Support for the Smoke CO Alarm device type was introduced in **Matter 1.2**, released in October 2023, and HEIMAN was among the early manufacturers to certify Matter smoke and CO alarm products.

For historical context, see the [Matter 1.2 announcement from the Connectivity Standards Alliance](https://csa-iot.org/newsroom/matter-1-2-arrives-with-nine-new-device-types-improvements-across-the-board/) and [HEIMAN's Matter 1.2 smoke and CO alarm announcement](https://www.heimantech.com/news/exclusive-heiman-smoke-alarm-and-carbon-monoxide-alarm-among-the-first-globally-to-obtain-matter-12-certification).

## Community collaboration

Developers of Matter ecosystems, open-source controllers, and connected-home applications are welcome to use these documents as integration references and provide feedback through repository issues or pull requests when access is available.

Useful contributions include verified device behavior, integration examples, documentation corrections, and reports of cross-platform compatibility issues. Please include the product model, firmware version, Matter controller or SDK version, endpoint, cluster/member ID, and reproduction steps where relevant. Remove credentials, pairing codes, network identifiers, and personal information from logs.

## Resources

- [HEIMAN official website](https://www.heimantech.com/)
- [Matter SDK (connectedhomeip)](https://github.com/project-chip/connectedhomeip)
- [Matter manufacturer-specific extension guide (Google Home)](https://developers.home.google.com/matter/extensions/sample-cluster)
- [Community controller-side HEIMAN cluster model](https://github.com/matter-js/matterjs-server/blob/main/packages/custom-clusters/src/clusters/heiman.ts)

## Licensing

HEIMAN welcomes developers to consult these specifications when building and testing Matter integrations. You can link to a cluster document or a specific section from your project. For a reference that stays tied to the version you tested, use a link to the relevant commit.

**Reusing documentation and artwork**

HEIMAN has not published a general license to copy, adapt, or redistribute the documentation or artwork in this repository. To request permission to reproduce a table, publish a translation, or include the HEIMAN logo in your project, contact [HEIMAN](https://www.heimantech.com/). Include the file or section, the changes you plan to make, and where you intend to distribute the material.

**Third-party materials**

For linked Matter specifications, SDK code, and community implementations, consult the license or terms published by each source. The [legacy FC01 reference](legcy/heiman-custom-cluster-fc01.md#9-references) lists the sources used for that cluster.
