# HEIMAN Custom Cluster (`0x120BFC01`)

> **Legacy cluster.** FC01 is retained for compatibility with existing devices and is not recommended for new development. See the [current cluster specifications](../README.md#cluster-specifications).

[Home](../README.md) · [Cluster index](../README.md#cluster-specifications)

## Table of contents

- [1. Scope](#1-scope)
  - [1.1 Identifier conventions](#11-identifier-conventions)
- [2. Attributes](#2-attributes)
  - [2.1 Required metadata before declaring an attribute stable](#21-required-metadata-before-declaring-an-attribute-stable)
- [3. Commands](#3-commands)
  - [3.1 `mutingSensor` — command `0x00`](#31-mutingsensor--command-0x00)
  - [3.2 `sirenActivate` — command `0x01`](#32-sirenactivate--command-0x01)
- [4. Discovery and interaction](#4-discovery-and-interaction)
- [5. Safety, privacy, and security](#5-safety-privacy-and-security)
- [6. Product and firmware support matrix](#6-product-and-firmware-support-matrix)
- [7. Compatibility and versioning](#7-compatibility-and-versioning)
- [8. Validation checklist for a stable release](#8-validation-checklist-for-a-stable-release)
- [9. References](#9-references)

| Property | Value |
| --- | --- |
| Specification status | **Draft / pending HEIMAN firmware validation** |
| Document revision | `0.1.0-draft` |
| Last updated | 2026-11-09 |
| Vendor | Shenzhen Heiman Technology Co., Ltd. (HEIMAN) |
| Vendor ID | `0x120B` (4619) |
| Matter manufacturer-specific cluster ID | `0x120BFC01` |
| Cluster role | Auxiliary sensor status and device controls |
| Endpoint | Product-dependent; discover from the Descriptor cluster |
| Applicable products / firmware | **To be published by HEIMAN** |

> **Implementation status:** The member identifiers and types below are derived from the publicly available Matter Server community definition linked under [References](#9-references). They are a starting point for HEIMAN's own specification, not proof of support on every product. Enumerated values, physical units, reporting behavior, authorization requirements, and firmware coverage remain subject to device-side confirmation unless explicitly stated.

## 1. Scope

The HEIMAN Custom Cluster provides a manufacturer-specific extension for capabilities that complement standard Matter clusters. A product may implement only a subset of the attributes and commands listed below.

This cluster must not replace or weaken the behavior of standard Matter safety functions. Smoke, carbon monoxide, and other hazard detection remain governed by the device's certified local behavior and any applicable standard Matter clusters.

### 1.1 Identifier conventions

Matter uses 32-bit manufacturer extension identifiers (MEIs). The HEIMAN vendor prefix is `0x120B`; the private cluster code in this definition is `0xFC01`.

The table below lists the **local member codes** used by the current matter.js model (`@attribute(0x....)` and `@command(0x..)`). Legacy Python controller models have represented some attributes with a vendor-prefixed MEI such as `0x120B0010`. Controller APIs may expose IDs in different forms. Integrators must use the form required by their Matter SDK and confirm the actual advertised attribute/command lists on the device; a local code is not automatically a drop-in replacement for a full attribute path.

## 2. Attributes

The following access modes and data types reflect the current public matter.js definition. `R` means readable; `RW` means readable and writable. `uint8` means an unsigned 8-bit integer. A question mark in the source model indicates that the attribute is not necessarily present on every device.

| Local code | Attribute | Type | Access | Description / current knowledge |
| --- | --- | --- | --- | --- |
| `0x0010` | `tamperAlarm` | `uint8` | R | Device tamper-related state; exact value mapping **TBD**. |
| `0x0011` | `preheatingState` | `uint8` | R | Sensor preheating-related state; exact value mapping **TBD**. |
| `0x0012` | `noDisturbingState` | `uint8` | R | Device disturbance / do-not-disturb state; exact behavior **TBD**. |
| `0x0013` | `sensorType` | `uint8` | R | Sensor type indicator; enumeration **TBD**. |
| `0x0014` | `sirenActive` | `uint8` | RW | Siren-related state/control; accepted values and interaction with the command **TBD**. |
| `0x0015` | `alarmMute` | `uint8` | RW | Alarm mute-related state/control; meaning, permissions, and reset behavior **TBD**. |
| `0x0016` | `lowPowerMode` | `uint8` | RW | Low-power mode-related state/control; value mapping **TBD**. |
| `0x1004` | `indicatorEnable` | `uint8` | RW | Device indicator enablement; accepted values and exemptions for mandatory warning indicators **TBD**. |

**Important:** The names suggest their intended purpose, but precise enumerations, default values, state transitions, and model-specific availability must be confirmed against the HEIMAN device firmware before production use. Do not assume every `uint8` is a Boolean or that writing `1` has the same meaning across attributes.

### 2.1 Required metadata before declaring an attribute stable

For each attribute, the final manufacturer specification will define its supported models/firmware, exact enumeration or numeric range, nullability, default and reset behavior, persistence across reboot, side effects, and change-reporting/subscription behavior.

## 3. Commands

### 3.1 `mutingSensor` — command `0x00`

Requests a time-bounded mute action in an alarm-related context, subject to device and safety constraints.

| Payload field | TLV context tag | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `mutingTime` | `0` | `uint16` | Yes | Requested muting interval. **Unit, valid range, and rejection rules TBD.** |

**Behavior:** The controller should issue this command only after an explicit, informed user action where appropriate. The firmware determines whether muting is permitted for the current alarm class and state. The command must not be treated as confirmation that a hazardous condition has cleared.

**Open items:** Physical unit (for example, seconds or another unit), handling of zero and maximum values, whether repeat requests extend or replace an existing mute interval, command response/status, and which alert types may be muted.

### 3.2 `sirenActivate` — command `0x01`

Requests activation or stopping of the device siren, with a selectable siren type, volume setting, and duration.

| Payload field | TLV context tag | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `sirenType` | `0` | `uint8` | Yes | Siren sound category; values below. |
| `volume` | `1` | `uint8` | Yes | Requested volume, nominal range `0`–`100`. Devices without volume control may ignore this value. |
| `duration` | `2` | `uint16` | Yes | `0` = stop; `1`–`0xFFFE` = sound for the indicated duration; `0xFFFF` = sound until explicitly stopped. **Duration unit TBD.** |

#### Siren type values

| Value | Meaning |
| --- | --- |
| `0` | Default |
| `1` | Smoke |
| `2` | Carbon monoxide (CO) |
| `3` | Gas |
| `4` | Doorbell |
| `5` | Heat alarm |

Other `sirenType` values are not defined by the current public controller model. Controllers should avoid sending unspecified values.

**Illustrative logical command request** (not a literal JSON-on-wire protocol):

```json
{
  "endpoint": "<endpoint advertising 0x120BFC01>",
  "clusterId": "0x120BFC01",
  "commandId": "0x01",
  "payload": {
    "sirenType": 1,
    "volume": 50,
    "duration": 60
  }
}
```

The `duration` value above deliberately carries **no claimed time unit**: the unit must be confirmed from firmware. The actual Matter Invoke request uses the SDK's Matter TLV encoding and the context tags shown above.

**Behavioral safeguards:** Remote siren control is an auxiliary function. The firmware must arbitrate it against active life-safety alarms, local user interaction, hardware limits, and regulatory/certification requirements. A controller must not assume that `duration: 0` can stop a mandatory hazard alarm.

## 4. Discovery and interaction

1. Commission the product and read the standard Basic Information and Descriptor clusters.
2. For each relevant endpoint, verify that `0x120BFC01` is advertised in `ServerList`.
3. Obtain the supported attribute and accepted-command lists from the endpoint when available.
4. Use Read or Subscribe for readable state. Write only attributes actually advertised as writable; use Invoke for commands.
5. Enforce appropriate Matter ACL privileges and handle standard Interaction Model error statuses, busy conditions, and unsupported functionality.
6. Confirm the resulting state through a fresh Read/Subscribe update or observable device behavior when the action requires confirmation; do not infer successful physical execution from a transport acknowledgement alone.

Controllers should not manufacture missing attributes or extrapolate a device's capability solely from its HEIMAN Vendor ID.

## 5. Safety, privacy, and security

- **Safety priority:** Local alarm detection and mandatory occupant notifications retain priority over optional remote functions.
- **No safety bypass:** Indicator or mute controls must not be interpreted as authorization to disable legally required visual or audible warnings.
- **Least privilege:** Use standard Matter authentication and access control. Do not introduce undocumented network endpoints, bypasses, or special trust assumptions.
- **User intent:** Mute and siren actions should be clearly attributed to a user or an explicitly configured automation. Interfaces should warn when a command can cause an audible alert.
- **Fail-safe handling:** If a device rejects a request, times out, or disconnects, the controller must preserve the last verified state and avoid claiming the operation succeeded.
- **Event logging:** If logging safety-related controls, protect sensitive household information and do not log Matter credentials or pairing secrets.

## 6. Product and firmware support matrix

No product support matrix has been validated for this draft. HEIMAN should populate this table only after testing the relevant firmware.

| Product model | Firmware version | Endpoint | Supported attributes | Supported commands | Verified on |
| --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD | TBD |

## 7. Compatibility and versioning

Published fields should retain their identifiers, types, and semantics across compatible revisions. A future revision may add optional attributes, commands, or events without requiring support from all older products. A breaking change must be explicitly identified and accompanied by firmware applicability and a migration strategy.

A successful decode in a third-party controller does not, by itself, establish that a behavior is specified or supported by HEIMAN for all devices. The manufacturer-validated profile and implementation tests take precedence once available.

## 8. Validation checklist for a stable release

- [ ] Verify each attribute's exact on-wire ID with a real device and at least one independent controller.
- [ ] Confirm data type, access control, allowed values, units, defaults, and persistence.
- [ ] Confirm TLV field tags and integer widths for both commands.
- [ ] Confirm `mutingTime` and `duration` units, limits, and exact state behavior.
- [ ] Verify remote-siren interactions during ordinary operation and during an actual device alarm state under controlled laboratory conditions.
- [ ] Verify `indicatorEnable` cannot disable mandatory hazard indicators.
- [ ] Define command error responses and conflict resolution with standard Matter clusters.
- [ ] Publish model/firmware/endpoint support and any feature-dependent behavior.
- [ ] Run read/write/subscribe/invoke interoperability checks on supported Matter controllers.

## 9. References

- [HEIMAN custom cluster model in OHF Matter(.js) Server](https://github.com/matter-js/matterjs-server/blob/main/packages/custom-clusters/src/clusters/heiman.ts) — member identifiers, types, writable flags, commands, TLV tags, and siren type definitions.
- [Heiman siren command contribution, PR #1157](https://github.com/matter-js/matterjs-server/pull/1157) — integration motivation and explicit command field tags.
- [Legacy Python Matter Server custom-cluster definitions](https://github.com/matter-js/python-matter-server/blob/main/matter_server/common/custom_clusters.py) — earlier HEIMAN attribute identifier representation; repository archived in June 2026.
- [Google Home: manufacturer-specific Matter extension guide](https://developers.home.google.com/matter/extensions/sample-cluster) — general Matter extension conventions.

---

*This document is an interoperability draft. The validated HEIMAN product specification will supersede any values marked TBD.*
