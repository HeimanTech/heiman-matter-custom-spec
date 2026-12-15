# Temperature and Humidity Cluster

[Home](../../README.md) · [Cluster index](README.md) · [中文](../zh-CN/TemperatureHumidityCluster.md)

## Table of contents

- [1 Overview](#1-overview)
- [2 Cluster ID](#2-cluster-id)
- [3 Revision History](#3-revision-history)
- [4 Features](#4-features)
- [5 Data Types](#5-data-types)
- [6 Attributes](#6-attributes)
  - [6.1 TemperatureOffset Attribute](#61-temperatureoffset-attribute)
  - [6.2 HumidityOffset Attribute](#62-humidityoffset-attribute)
  - [6.3 DewPointTemperature Attribute](#63-dewpointtemperature-attribute)
  - [6.4 DewPointHighThreshold Attribute](#64-dewpointhighthreshold-attribute)
  - [6.5 DewPointLowThreshold Attribute](#65-dewpointlowthreshold-attribute)
  - [6.6 TemperatureHumidityIndex Attribute](#66-temperaturehumidityindex-attribute)
  - [6.7 THILowThreshold Attribute](#67-thilowthreshold-attribute)
  - [6.8 THIHighThreshold Attribute](#68-thihighthreshold-attribute)
  - [6.9 HeatIndex Attribute](#69-heatindex-attribute)
  - [6.10 HeatIndexHighThreshold Attribute](#610-heatindexhighthreshold-attribute)
  - [6.11 HeatIndexLowThreshold Attribute](#611-heatindexlowthreshold-attribute)
  - [6.12 TemperatureHighThreshold Attribute](#612-temperaturehighthreshold-attribute)
  - [6.13 HumidityHighThreshold Attribute](#613-humidityhighthreshold-attribute)
  - [6.14 TemperatureLowThreshold Attribute](#614-temperaturelowthreshold-attribute)
  - [6.15 HumidityLowThreshold Attribute](#615-humiditylowthreshold-attribute)
  - [6.16 VPD Attribute](#616-vpd-attribute)
  - [6.17 VPDHighThreshold Attribute](#617-vpdhighthreshold-attribute)
  - [6.18 VPDLowThreshold Attribute](#618-vpdlowthreshold-attribute)
- [7 Commands](#7-commands)
- [8 Events](#8-events)

## 1 Overview

This cluster defines temperature and humidity measurements and settings.

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE90 | TemperatureHumidity |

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
| 0x0000 | TemperatureOffset | int16 | -1500 to 1500 | N | 0 | RW VM | O |
| 0x0001 | HumidityOffset | int16 | -1500 to 1500 | N | 0 | RW VM | O |
| 0x0002 | DewPointTemperature | int16 | desc | X | null | R V | O |
| 0x0003 | DewPointHighThreshold | int16 | desc | N | MS | RW VM | O |
| 0x0004 | DewPointLowThreshold | int16 | desc | N | MS | RW VM | O |
| 0x0005 | TemperatureHumidityIndex | int16 | desc | X | null | R V | O |
| 0x0006 | THILowThreshold | int16 | desc | N | MS | RW VM | O |
| 0x0007 | THIHighThreshold | int16 | desc | N | MS | RW VM | O |
| 0x0008 | HeatIndex | int16 | desc | X | null | R V | O |
| 0x0009 | HeatIndexHighThreshold | int16 | desc | N | MS | RW VM | O |
| 0x000A | HeatIndexLowThreshold | int16 | desc | N | MS | RW VM | O |
| 0x000B | TemperatureHighThreshold | int16 | desc | N | MS | RW VM | O |
| 0x000C | HumidityHighThreshold | uint16 | desc | N | MS | RW VM | O |
| 0x000D | TemperatureLowThreshold | int16 | desc | N | MS | RW VM | O |
| 0x000E | HumidityLowThreshold | uint16 | desc | N | MS | RW VM | O |
| 0x000F | VPD | uint16 | min 0 | X | null | R V | O |
| 0x0010 | VPDHighThreshold | uint16 | desc | N | MS | RW VM | O |
| 0x0011 | VPDLowThreshold | uint16 | desc | N | MS | RW VM | O |

### 6.1 TemperatureOffset Attribute

The temperature compensation offset is an int16 in units of 0.01 °C. Encoded values from −1500 to 1500 represent offsets from −15.00 °C to 15.00 °C. For example, −50 represents −0.50 °C.

The attribute is readable and writable. Its initial value and fallback are both 0. The device retains the written value across reboots. A write shall trigger one temperature report.

### 6.2 HumidityOffset Attribute

The relative humidity compensation offset is an int16 in units of 0.01 %RH. Encoded values from −1500 to 1500 represent offsets from −15.00 %RH to 15.00 %RH. For example, 50 represents +0.50 %RH.

The attribute is readable and writable. Its initial value and fallback are both 0. The device retains the written value across reboots. A write shall trigger one humidity report.

### 6.3 DewPointTemperature Attribute

The dew point temperature is a read-only, nullable int16. The formula, unit, scale, and valid range are pending.

### 6.4 DewPointHighThreshold Attribute

The upper dew point temperature threshold is an int16. The specific range and comparison behavior are pending.

### 6.5 DewPointLowThreshold Attribute

The lower dew point temperature threshold is an int16. The specific range and comparison behavior are pending.

### 6.6 TemperatureHumidityIndex Attribute

The temperature-humidity index (THI) is a read-only, nullable int16. The formula, unit, scale, and valid range are pending.

### 6.7 THILowThreshold Attribute

The lower THI threshold is an int16. The specific range and comparison behavior are pending.

### 6.8 THIHighThreshold Attribute

The upper THI threshold is an int16. The specific range and comparison behavior are pending.

### 6.9 HeatIndex Attribute

The heat index, or apparent temperature, is a read-only, nullable int16. The formula, unit, scale, and valid range are pending.

### 6.10 HeatIndexHighThreshold Attribute

The upper heat index threshold is an int16. The specific range and comparison behavior are pending.

### 6.11 HeatIndexLowThreshold Attribute

The lower heat index threshold is an int16. The specific range and comparison behavior are pending.

### 6.12 TemperatureHighThreshold Attribute

The upper temperature threshold is an int16. The scale, valid range, and comparison behavior are pending.

### 6.13 HumidityHighThreshold Attribute

The upper relative humidity threshold is a uint16. The scale, valid range, and comparison behavior are pending.

### 6.14 TemperatureLowThreshold Attribute

The lower temperature threshold is an int16. The scale, valid range, and comparison behavior are pending.

### 6.15 HumidityLowThreshold Attribute

The lower relative humidity threshold is a uint16. The scale, valid range, and comparison behavior are pending.

### 6.16 VPD Attribute

Vapor pressure deficit (VPD) is a uint16. The unit and scale are pending.

### 6.17 VPDHighThreshold Attribute

The upper VPD threshold is a uint16. The wire unit, permitted range, and threshold comparison behavior are pending.

### 6.18 VPDLowThreshold Attribute

The lower VPD threshold is a uint16. The wire unit, permitted range, and threshold comparison behavior are pending.

## 7 Commands

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |

## 8 Events

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
| 0x00 | High Vapor Pressure Deficit | TBD | TBD | TBD | TBD |
