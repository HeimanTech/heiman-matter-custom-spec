# Smoke and Carbon Monoxide Cluster

[中文](../zh-CN/SmokeCOCluster.md)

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

### 5.1 SmokeWaterMistStateEnum

This enum8 type represents the water mist detection state.

| Value | Name | Description |
| --- | --- | --- |
| 0 | Normal | No water mist detected. |
| 1 | WaterMistDetected | Water mist detected. |

## 6 Attributes

Field names and symbols follow the [repository conventions](README.md).

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | SmokeADValue | list[uint8] | TBD | X | null | R V | O |
| 0x0001 | SmokeWaterMistState | SmokeWaterMistStateEnum | 0 to 1 | X | null | R V | O |

### 6.0 SmokeADValue Attribute

The smoke sensor's ADC samples as a list of uint8 values in ADC counts.

### 6.1 SmokeWaterMistState Attribute

The water mist detection state is defined by `SmokeWaterMistStateEnum`. A value of 0 indicates no water mist detected. A value of 1 indicates water mist detected. A null value means the current state is unknown.

This attribute reports the water mist detection result. The actual smoke alarm state remains governed by the smoke alarm logic. The decision policy for simultaneous water mist and smoke is pending.

## 7 Standard Interface References

- [Smoke CO Alarm cluster definition](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/smoke-co-alarm-cluster.xml).
- [Concentration measurement model and provisional smoke concentration definition](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/concentration-measurement-cluster.xml).
