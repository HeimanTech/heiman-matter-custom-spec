# Matter Manufacturer-Specific Clusters

[Home](../../README.md)

Use the cluster index to jump directly to a section of each specification.

## Table of contents

- [1 Cluster List](#1-cluster-list)
- [2 Attribute Table Columns](#2-attribute-table-columns)
- [3 Constraint Notation](#3-constraint-notation)
- [4 Quality Notation](#4-quality-notation)
- [5 Fallback Notation](#5-fallback-notation)
- [6 Access Notation](#6-access-notation)
- [7 Conformance Notation](#7-conformance-notation)
- [8 References](#8-references)

## 1 Cluster List

| Cluster ID | Cluster | Features | Data Types | Attributes | Commands | Events |
| --- | --- | --- | --- | --- | --- | --- |
| `0x120BFE90` | [Temperature and Humidity](TemperatureHumidityCluster.md) | [Features](TemperatureHumidityCluster.md#4-features) | [Data Types](TemperatureHumidityCluster.md#5-data-types) | [Attributes](TemperatureHumidityCluster.md#6-attributes) | [Commands](TemperatureHumidityCluster.md#7-commands) | [Events](TemperatureHumidityCluster.md#8-events) |
| `0x120BFE91` | [Smoke and Carbon Monoxide](SmokeCOCluster.md) | [Features](SmokeCOCluster.md#4-features) | [Data Types](SmokeCOCluster.md#5-data-types) | [Attributes](SmokeCOCluster.md#6-attributes) | [Commands](SmokeCOCluster.md#7-commands) | [Events](SmokeCOCluster.md#8-events) |
| `0x120BFE92` | [Visual Indicator](VisualIndicatorCluster.md) | [Features](VisualIndicatorCluster.md#4-features) | [Data Types](VisualIndicatorCluster.md#5-data-types) | [Attributes](VisualIndicatorCluster.md#6-attributes) | [Commands](VisualIndicatorCluster.md#7-commands) | [Events](VisualIndicatorCluster.md#8-events) |
| `0x120BFE93` | [Sound](SoundCluster.md) | [Features](SoundCluster.md#4-features) | [Data Types](SoundCluster.md#5-data-types) | [Attributes](SoundCluster.md#6-attributes) | [Commands](SoundCluster.md#7-commands) | [Events](SoundCluster.md#8-events) |
| `0x120BFEFF` | [System Settings](SystemSettingsCluster.md) | [Features](SystemSettingsCluster.md#4-features) | [Data Types](SystemSettingsCluster.md#5-data-types) | [Attributes](SystemSettingsCluster.md#6-attributes) | [Commands](SystemSettingsCluster.md#7-commands) | [Events](SystemSettingsCluster.md#8-events) |

## 2 Attribute Table Columns

| Column | Meaning |
| --- | --- |
| ID | The attribute's unique identifier within its cluster. |
| Name | The English name of the attribute. |
| Type | The data type, such as int16 or uint16. The attribute description specifies units and scaling. |
| Constraint | The permitted value range, length, or other limits. The type's bit width defines its encoding capacity. The constraint defines the permitted values for the attribute. |
| Quality | A property of the data, such as whether it persists across reboots or allows null. |
| Fallback | The value used to satisfy a dependency when the field is absent or its value is unavailable. Factory defaults are specified separately. |
| Access | The supported read and write operations and the privilege required for each operation. |
| Conformance | Whether support is mandatory, optional, or conditional on a feature. |

## 3 Constraint Notation

| Notation | Meaning |
| --- | --- |
| -1500 to 1500 | Inclusive minimum and maximum, expressed as encoded values. |
| min 0 / max 10000 | Specifies a lower bound or an upper bound. |
| all | All valid values of the type. |
| desc | Constraints are specified in the attribute description. |
| TBD | The constraint is pending. |

For example, with a unit of 0.01 °C, the range −15.00 °C to 15.00 °C is written as `-1500 to 1500`.

## 4 Quality Notation

| Symbol | Meaning |
| --- | --- |
| N | Non-Volatile. The value persists across reboots. Factory reset and upgrade migration rules are specified separately. |
| X | Nullable. The definition specifies when the field may return null. |
| F | Fixed. The value is read-only and changes only when the firmware image changes. |
| P | Reportable. Applies to the corresponding reporting mechanism. Ordinary Matter subscriptions work without this flag. |
| — | No additional quality applies. Pending values are marked TBD. |

`X` allows null as a value. The Conformance column determines whether the field must be implemented.

## 5 Fallback Notation

| Notation | Meaning |
| --- | --- |
| Literal value such as 0 | The literal fallback value for the type. |
| null | The fallback is null when no valid value is available. The field must allow null. |
| MS | Manufacturer Specific. The product defines a fallback within the valid range and documents it in the product definition. |

A fallback may cover an absent optional field, compatibility across versions, or a value that is unavailable before application startup or during operation.

The factory default, a value restored from persistent storage, and the fallback are defined separately. They may have the same value.

## 6 Access Notation

| Notation | Meaning |
| --- | --- |
| R V | Readable with View privilege. |
| RW VO | Readable with View privilege and writable with Operate privilege. |
| RW VM | Readable with View privilege and writable with Manage privilege. |
| R[W] VM | Read access must be supported and requires View privilege. Optional write access requires Manage privilege. |

`R` means read and `W` means write. `V`, `O`, `M`, and `A` mean View, Operate, Manage, and Administer, respectively. Matter access control rules govern actual access.

## 7 Conformance Notation

| Symbol | Meaning |
| --- | --- |
| M | Mandatory. Support is required. |
| O | Optional. An implementation that supports the entry must follow its definition. |
| O.a | A member of choice group a. The implementation must support exactly one member of the group. |
| O.a+ | A member of choice group a. The implementation must support at least one member of the group and may support more than one. |

Command and struct fields have their own conformance requirements. A sender shall include each field marked `M` when sending the command or encoding the struct. For example, `PermitChildDeviceJoin` is optional, but every invocation requires `Duration`.

In `O.a+`, `O` means optional, `.a` identifies choice group a, and `+` allows more than one selection. Entries with the same letter belong to the same group.

For example, when SMOKE and CO are both marked `O.a+`, the implementation may support SMOKE, CO, or both, and must support at least one of them.

Each cluster defines the conformance conditions for its features. In an Access entry, `M` means Manage. In a Conformance entry, `M` means Mandatory.

Product endpoint configurations must satisfy the choice group requirements. ZAP 2026.8.24 generated code in a test with every member of an `O.a+` group disabled, so check the selected features or attributes in the endpoint configuration.

## 8 References

- For Conformance, Access, and Other Qualities, see the [Matter Core Specification R1.3, Sections 7.3, 7.6, and 7.7](https://csa-iot.org/wp-content/uploads/2024/05/matter-1-3-core-specification.pdf).
- For the Fallback column, see the [Matter Core Specification R1.5, Section 7.18.4 (mirror)](https://www.scribd.com/document/1046397521/23-27349-009-Matter-1-5-Core-Specification).
