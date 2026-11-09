# HEIMAN Matter Custom Specification

**Extending Matter device capabilities through openly documented manufacturer-specific interfaces.**

## About HEIMAN and Matter

HEIMAN is among the early device manufacturers to invest in Matter, with development work dating back to 2021. As a manufacturer specializing in connected safety devices, we have also advocated for broader Matter support for smoke and carbon monoxide (CO) alarms. Support for the Smoke CO Alarm device type was introduced in **Matter 1.2**, released in October 2023, and HEIMAN was among the early manufacturers to certify Matter smoke and CO alarm products.

We see Matter as more than a common way to commission and connect devices. Its long-term value depends on how much of a device's real functionality can be used consistently across different ecosystems.

Standardization is a collaborative process, and expanding a shared specification takes time. In the meantime, products continue to evolve: they may offer additional controls, diagnostics, operating modes, and safety-related status information that do not yet have an appropriate standardized Matter representation.

**We are publishing HEIMAN's manufacturer-specific Matter interface specifications so ecosystem developers can support these capabilities today, without waiting for every feature to be incorporated into a future Matter release.**

Our intention is to make the interfaces understandable, implementable, and verifiable by Matter controller developers, open-source projects, platform providers, and integration partners. By documenting the same on-wire behavior for everyone, we hope to improve compatibility and give users access to more of the functionality already available in their HEIMAN products.

For historical context, see the [Matter 1.2 announcement from the Connectivity Standards Alliance](https://csa-iot.org/newsroom/matter-1-2-arrives-with-nine-new-device-types-improvements-across-the-board/) and [HEIMAN's Matter 1.2 smoke and CO alarm announcement](https://www.heimantech.com/news/exclusive-heiman-smoke-alarm-and-carbon-monoxide-alarm-among-the-first-globally-to-obtain-matter-12-certification).

## Purpose of this repository

This repository provides reference specifications for HEIMAN manufacturer-specific Matter clusters, attributes, commands, and events, including their identifiers, data types, interactions, and expected behavior.

Our approach is based on three commitments:

- **Support the Matter standard.** We prioritize standard device types and clusters when they cover the required functionality, and we remain supportive of bringing broadly useful capabilities into future Matter specifications.
- **Expose practical functionality sooner.** Where current standardized clusters do not cover a supported HEIMAN feature, a documented manufacturer-specific extension can offer an integration path without delaying product development or ecosystem support.
- **Keep interoperability and safety intact.** Custom features must coexist with standard Matter behavior and must not weaken local safety mechanisms, device certification requirements, or the user's ability to operate the device through ordinary Matter interfaces.

These interfaces are **manufacturer-specific extensions, not official Matter standard clusters**. Their publication does not imply endorsement or support by the Connectivity Standards Alliance (CSA) or any individual Matter ecosystem. A specification describes an interface; an ecosystem must still choose to implement it, and each device's actual support depends on its model and firmware.

## Design principles

- **Standard Matter first.** Use the official Matter data model for functionality already covered by applicable standard clusters.
- **Extensions, not replacements.** Additional HEIMAN capabilities should complement standard device behavior without breaking normal Matter interoperability.
- **Documented on-wire behavior.** Publish identifiers, data types, value definitions, access rules, command payloads, and applicable firmware versions.
- **Discoverable and optional.** Controllers should inspect the device's endpoints and supported clusters rather than assuming every HEIMAN device implements every extension.
- **Backward-compatible evolution.** Preserve published wire semantics wherever possible and document any version-specific differences.
- **Safety by design.** Remote operations must respect the device's local safety logic, certification constraints, and user protections.

## Specifications

| Cluster | Cluster ID | Purpose | Documentation status |
| --- | --- | --- | --- |
| HEIMAN Custom Cluster | `0x120BFC01` | Manufacturer-specific sensor state and auxiliary control | [Draft reference](specs/heiman-custom-cluster-fc01.md) |

**HEIMAN Vendor ID:** `0x120B` (4619 decimal).

The initial reference reflects publicly available controller-side definitions. It is **not yet a complete manufacturer-validated wire specification**. The technical document distinguishes confirmed interface declarations from details still requiring device/firmware verification. Additional clusters and product-specific profiles will be added as they are validated.

## What integrators can do

Depending on the device model, firmware version, endpoint, and enabled features, a HEIMAN manufacturer-specific cluster may expose additional status or control capabilities, including:

- Sensor tamper and preheating states.
- Device-specific operating modes.
- Siren-related state and auxiliary control.
- LED indicator settings.
- Other model-specific behavior documented in future revisions.

**Not all features are supported on every product.** Do not infer availability from the manufacturer alone.

## Integration guidance

1. Commission the device through a normal Matter flow and read the Basic Information and Descriptor clusters.
2. Identify the relevant endpoint and verify that it advertises the target HEIMAN cluster in its `ServerList`.
3. Read the cluster's `AttributeList`, `AcceptedCommandList`, and other available global attributes to determine actual capabilities.
4. Match the device's model and firmware version against the applicable specification profile.
5. Use the specified Matter interaction (Read, Subscribe, Write, or Invoke), with appropriate access permissions.
6. Handle unsupported attributes, commands, and values gracefully. Keep all standard Matter functions working even when custom extensions are unavailable.

For safety-related products, the physical device remains authoritative. A controller must not assume that a successful command has changed the underlying hazard state or that remote mute/siren functions may override mandatory alarms.

## Compatibility and release policy

The intent is to publish a stable contract for each supported extension. Each specification should identify its implementation status and document:

- Cluster and member identifiers, types, access permissions, and semantics.
- Optional versus required members and supported device/firmware combinations.
- Accepted ranges, units, defaults, and error behavior.
- Event or reporting behavior and any rate or timing constraints.
- Changes that are backward compatible and changes requiring a new revision.

A cluster definition is not proof that a particular device firmware supports it. Treat the **product and firmware support matrix** in each specification as the source of truth once published.

## Community collaboration

Developers of Matter ecosystems, open-source controllers, and connected-home applications are welcome to use these documents as integration references and provide feedback through repository issues or pull requests when access is available.

Useful contributions include verified device behavior, integration examples, documentation corrections, and reports of cross-platform compatibility issues. Please include the product model, firmware version, Matter controller or SDK version, endpoint, cluster/member ID, and reproduction steps where relevant. Remove credentials, pairing codes, network identifiers, and personal information from logs.

HEIMAN welcomes discussion about moving broadly useful capabilities into future standardized Matter functionality. Maintaining this repository is a way to support interoperability now; it is not intended to compete with or fragment Matter.

## Resources

- [HEIMAN official website](https://www.heimantech.com/)
- [Matter SDK (connectedhomeip)](https://github.com/project-chip/connectedhomeip)
- [Matter manufacturer-specific extension guide (Google Home)](https://developers.home.google.com/matter/extensions/sample-cluster)
- [Community controller-side HEIMAN cluster model](https://github.com/matter-js/matterjs-server/blob/main/packages/custom-clusters/src/clusters/heiman.ts)

## Specification status and licensing

**Status:** Initial public-reference draft, November 2026. Technical details marked *to be confirmed* must be checked against HEIMAN firmware before being treated as a stable implementation contract.

**Licensing:** A reuse license has not yet been selected for this repository. HEIMAN should add a `LICENSE` file before making the repository publicly reusable; public GitHub visibility alone does not grant a general reuse license.

---

**HEIMAN — Extending Matter capabilities, preserving Matter interoperability.**
