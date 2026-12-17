# Visual Indicator Cluster

[Home](../../README.md) · [Cluster index](README.md)

## Table of contents

- [1 Overview](#1-overview)
- [2 Cluster ID](#2-cluster-id)
- [3 Revision History](#3-revision-history)
- [4 Features](#4-features)
- [5 Data Types](#5-data-types)
- [6 Attributes](#6-attributes)
  - [6.1 IndicatorLightOnOffControl Attribute](#61-indicatorlightonoffcontrol-attribute)
  - [6.2 IndicatorLightLevelControl Attribute](#62-indicatorlightlevelcontrol-attribute)
- [7 Commands](#7-commands)
- [8 Events](#8-events)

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

This revision defines no features. `FeatureMap` is `0`.

## 5 Data Types

This revision defines no custom data types.

## 6 Attributes

Field names and symbols follow the [repository conventions](README.md).

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | IndicatorLightOnOffControl | boolean | True/False | N | MS | RW VM | O |
| 0x0001 | IndicatorLightLevelControl | uint8 | 0 to 255 | N | MS | RW VM | O |

### 6.1 IndicatorLightOnOffControl Attribute

This attribute controls the master switch for the device's routine indicator lights. When the value is `false`, the device turns off those indicators and retains any configured brightness setting. When the value is `true`, indicators follow the device's indication logic at the configured brightness. If the device does not implement brightness control, it uses the product’s preset brightness.

The device retains the written switch setting across reboots. The fallback is product-defined.

### 6.2 IndicatorLightLevelControl Attribute

This attribute controls the brightness level of routine indicator lights. Encoded values from `0` to `255` map linearly to brightness levels from `0%` to `100%`. A value of `0` turns the indicators off. Writing a nonzero level while the master switch is off does not turn on the indicators. If the device has no master switch, it uses the configured brightness according to its indication logic. Devices that only support on and off treat any nonzero value as on.

The device retains the written brightness level across reboots. The fallback is product-defined.

## 7 Commands

This revision defines no commands.

## 8 Events

This revision defines no events.
