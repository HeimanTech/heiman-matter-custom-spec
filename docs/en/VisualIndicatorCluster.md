# Visual Indicator Cluster

[中文](../zh-CN/VisualIndicatorCluster.md)

## 1 Overview

This cluster defines manufacturer-specific controls for visual indicators.

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE92 | VisualIndicator |

## 3 Revision History

| Revision | Description |
| --- | --- |
| 0x01 | Initial revision. |

## 4 Features

| Bit | Code | Feature | Conformance | Description |
| --- | --- | --- | --- | --- |

## 5 Data Types

## 6 Attributes

Field names and symbols follow the [repository conventions](README.md).

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | IndicatorLightOnOffControl | boolean | True/False | N | MS | RW VM | M |
| 0x0001 | IndicatorLightLevelControl | uint8 | 0 to 255 | N | MS | RW VM | M |

### 6.1 IndicatorLightOnOffControl Attribute

This attribute controls the master switch for the device's routine indicator lights. When the value is `false`, the device turns off those indicators and retains the brightness setting in `IndicatorLightLevelControl`. When the value is `true`, indicators follow the device's indication logic at the configured brightness. A brightness level of `0` keeps the indicators off.

The device retains the written switch setting across reboots. The fallback is product-defined.

### 6.2 IndicatorLightLevelControl Attribute

This attribute controls the brightness level of all indicator lights. Encoded values from `0` to `255` map linearly to brightness levels from `0%` to `100%`. A value of `0` turns the indicators off. Devices that only support on and off treat any nonzero value as on.

The device retains the written brightness level across reboots. The fallback is product-defined.

## 7 Commands

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |

## 8 Events

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
