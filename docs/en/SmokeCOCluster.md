# Smoke and Carbon Monoxide Cluster

[Home](../../README.md) · [Cluster index](README.md)

## Table of contents

- [1 Overview](#1-overview)
- [2 Cluster ID](#2-cluster-id)
- [3 Revision History](#3-revision-history)
- [4 Features](#4-features)
- [5 Data Types](#5-data-types)
  - [5.1 SmokeParticleTypeEnum](#51-smokeparticletypeenum)
- [6 Attributes](#6-attributes)
  - [6.1 SmokeRawValue Attribute](#61-smokerawvalue-attribute)
  - [6.2 SmokeParticleType Attribute](#62-smokeparticletype-attribute)
- [7 Commands](#7-commands)
- [8 Events](#8-events)
- [9 Standard Interface References](#9-standard-interface-references)

## 1 Overview

This cluster defines manufacturer-specific capabilities for smoke and carbon monoxide detection.

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE91 | SmokeCO |

## 3 Revision History

| Revision | Description |
| --- | --- |
| 0x01 | Initial revision. |

## 4 Features

| Bit | Code | Feature | Conformance | Description |
| --- | --- | --- | --- | --- |
| 0 | SMOKE | Smoke Alarm | O.a+ | Supports Smoke Alarm |
| 1 | CO | CO Alarm | O.a+ | Supports CO Alarm |

## 5 Data Types

### 5.1 SmokeParticleTypeEnum

This enum8 type represents the particle type identified by the smoke sensor.

| Value | Name | Description |
| --- | --- | --- |
| 0 | Normal | Normal (default) |
| 1 | WaterMist | Water mist |
| 2 | CookingFumes | Cooking fumes |
| 3 | Wood | Wood |
| 4 | Foam | Foam |

## 6 Attributes

Field names and symbols follow the [repository conventions](README.md).

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | SmokeRawValue | octstr | max 512 | X | null | R V | O |
| 0x0001 | SmokeParticleType | SmokeParticleTypeEnum | 0 to 4 | X | null | R V | O |

### 6.1 SmokeRawValue Attribute

This attribute contains raw smoke sensor data encoded as a variable-length octet string of up to 512 bytes. The product defines the data format and the meaning of each byte. The device returns `null` when valid sample data is unavailable.

### 6.2 SmokeParticleType Attribute

This attribute reports the particle type identified by the smoke sensor, as defined by `SmokeParticleTypeEnum`. The device returns `null` when it cannot determine the particle type.

The particle type does not directly determine the smoke alarm state.

## 7 Commands

This revision defines no commands.

## 8 Events

This revision defines no events.

## 9 Standard Interface References

- [Smoke CO Alarm cluster definition](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/smoke-co-alarm-cluster.xml).
- [Concentration measurement model and provisional smoke concentration definition](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/concentration-measurement-cluster.xml).
