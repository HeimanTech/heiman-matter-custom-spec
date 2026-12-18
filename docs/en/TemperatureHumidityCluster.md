# Temperature and Humidity Cluster

[Home](../../README.md) · [Cluster index](README.md)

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

This cluster defines temperature and humidity calibration offsets, dew point temperature, the temperature-humidity index (THI), heat index, vapor pressure deficit (VPD), and related alarm thresholds.

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE90 | TemperatureHumidity |

## 3 Revision History

| Revision | Description |
| --- | --- |
| 0x01 | Initial revision. |

## 4 Features

This revision defines no features. `FeatureMap` is `0`.

## 5 Data Types

This revision defines no custom data types.

## 6 Attributes

Field names and symbols follow the [repository conventions](README.md). All attributes are optional. Clients can use `AttributeList` to discover which attributes a device supports.

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | TemperatureOffset | int16 | -1500 to 1500 | N | 0 | RW VM | O |
| 0x0001 | HumidityOffset | int16 | -1500 to 1500 | N | 0 | RW VM | O |
| 0x0002 | DewPointTemperature | int16 | desc | X | null | R V | O |
| 0x0003 | DewPointHighThreshold | int16 | -5000 to 5000 | N | MS | RW VM | O |
| 0x0004 | DewPointLowThreshold | int16 | -5000 to 5000 | N | MS | RW VM | O |
| 0x0005 | TemperatureHumidityIndex | int16 | desc | X | null | R V | O |
| 0x0006 | THILowThreshold | int16 | 40 to 100 | N | MS | RW VM | O |
| 0x0007 | THIHighThreshold | int16 | 40 to 100 | N | MS | RW VM | O |
| 0x0008 | HeatIndex | int16 | desc | X | null | R V | O |
| 0x0009 | HeatIndexHighThreshold | int16 | -1000 to 5000 | N | MS | RW VM | O |
| 0x000A | HeatIndexLowThreshold | int16 | -1000 to 5000 | N | MS | RW VM | O |
| 0x000B | TemperatureHighThreshold | int16 | -1000 to 5500 | N | MS | RW VM | O |
| 0x000C | HumidityHighThreshold | uint16 | 100 to 9900 | N | MS | RW VM | O |
| 0x000D | TemperatureLowThreshold | int16 | -1000 to 5500 | N | MS | RW VM | O |
| 0x000E | HumidityLowThreshold | uint16 | 100 to 9900 | N | MS | RW VM | O |
| 0x000F | VPD | uint16 | min 0 | X | null | R V | O |
| 0x0010 | VPDHighThreshold | uint16 | 10 to 1000 | N | MS | RW VM | O |
| 0x0011 | VPDLowThreshold | uint16 | 10 to 1000 | N | MS | RW VM | O |

Each threshold uses the same unit and scale as its corresponding measurement. The threshold limits are inclusive and apply only to alarm settings. Products may restrict writes to a narrower range and shall specify the supported write range, step size, and measurement range. A product may implement either threshold independently. When both are implemented, the low threshold shall be less than the high threshold.

### 6.1 TemperatureOffset Attribute

The temperature compensation offset is an int16 in units of 0.01 °C. Encoded values from −1500 to 1500 represent offsets from −15.00 °C to 15.00 °C. For example, −50 represents −0.50 °C.

The attribute is readable and writable. Its initial value and fallback are both 0. The device retains the written value across reboots. A write shall trigger one temperature report.

### 6.2 HumidityOffset Attribute

The relative humidity compensation offset is an int16 in units of 0.01 %RH. Encoded values from −1500 to 1500 represent offsets from −15.00 %RH to 15.00 %RH. For example, 50 represents +0.50 %RH.

The attribute is readable and writable. Its initial value and fallback are both 0. The device retains the written value across reboots. A write shall trigger one humidity report.

### 6.3 DewPointTemperature Attribute

The dew point temperature is expressed in units of 0.01 °C. For example, `2350` represents 23.50 °C. The device returns `null` when relative humidity is 0 %RH or a valid dew point temperature is unavailable.

### 6.4 DewPointHighThreshold Attribute

The upper dew point alarm threshold is expressed in units of 0.01 °C. The range is -50.00 to 50.00 °C.

### 6.5 DewPointLowThreshold Attribute

The lower dew point alarm threshold is expressed in units of 0.01 °C. The range is -50.00 to 50.00 °C.

### 6.6 TemperatureHumidityIndex Attribute

This attribute reports the current temperature-humidity index (THI). The index is unitless and has a resolution of 1. The device returns `null` when a valid index is unavailable.

### 6.7 THILowThreshold Attribute

The lower THI alarm threshold uses the same encoding as `TemperatureHumidityIndex`. The range is 40 to 100.

### 6.8 THIHighThreshold Attribute

The upper THI alarm threshold uses the same encoding as `TemperatureHumidityIndex`. The range is 40 to 100.

### 6.9 HeatIndex Attribute

The apparent temperature is expressed in units of 0.01 °C. For example, `2650` represents 26.50 °C. The device returns `null` when a valid apparent temperature is unavailable.

### 6.10 HeatIndexHighThreshold Attribute

The upper apparent temperature alarm threshold is expressed in units of 0.01 °C. The range is -10.00 to 50.00 °C.

### 6.11 HeatIndexLowThreshold Attribute

The lower apparent temperature alarm threshold is expressed in units of 0.01 °C. The range is -10.00 to 50.00 °C.

### 6.12 TemperatureHighThreshold Attribute

The upper air temperature alarm threshold is expressed in units of 0.01 °C. The range is -10.00 to 55.00 °C.

### 6.13 HumidityHighThreshold Attribute

The upper relative humidity alarm threshold is expressed in units of 0.01 %RH. The range is 1.00 to 99.00 %RH. For example, `8500` represents 85.00 %RH.

### 6.14 TemperatureLowThreshold Attribute

The lower air temperature alarm threshold is expressed in units of 0.01 °C. The range is -10.00 to 55.00 °C.

### 6.15 HumidityLowThreshold Attribute

The lower relative humidity alarm threshold is expressed in units of 0.01 %RH. The range is 1.00 to 99.00 %RH.

### 6.16 VPD Attribute

Vapor pressure deficit (VPD) is the difference between the saturation vapor pressure at the current air temperature and the actual vapor pressure. It is expressed in units of 0.01 kPa. For example, `125` represents 1.25 kPa. The device returns `0` at 100 %RH and `null` when a valid value is unavailable.

### 6.17 VPDHighThreshold Attribute

The upper VPD alarm threshold is expressed in units of 0.01 kPa. The range is 0.10 to 10.00 kPa. For example, `110` represents 1.10 kPa.

### 6.18 VPDLowThreshold Attribute

The lower VPD alarm threshold is expressed in units of 0.01 kPa. The range is 0.10 to 10.00 kPa. For example, `60` represents 0.60 kPa.

## 7 Commands

This revision defines no commands.

## 8 Events

This revision defines no events.
