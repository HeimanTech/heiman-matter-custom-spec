# 温湿度 Cluster

[首页](../../README.md) · [Cluster 索引](README.md) · [English](../en/TemperatureHumidityCluster.md)

## 目录

- [1 概述](#1-概述)
- [2 Cluster ID](#2-cluster-id)
- [3 修订历史](#3-修订历史)
- [4 Features](#4-features)
- [5 数据类型](#5-数据类型)
- [6 属性](#6-属性)
  - [6.1 TemperatureOffset 属性](#61-temperatureoffset-属性)
  - [6.2 HumidityOffset 属性](#62-humidityoffset-属性)
  - [6.3 DewPointTemperature 属性](#63-dewpointtemperature-属性)
  - [6.4 DewPointHighThreshold 属性](#64-dewpointhighthreshold-属性)
  - [6.5 DewPointLowThreshold 属性](#65-dewpointlowthreshold-属性)
  - [6.6 TemperatureHumidityIndex 属性](#66-temperaturehumidityindex-属性)
  - [6.7 THILowThreshold 属性](#67-thilowthreshold-属性)
  - [6.8 THIHighThreshold 属性](#68-thihighthreshold-属性)
  - [6.9 HeatIndex 属性](#69-heatindex-属性)
  - [6.10 HeatIndexHighThreshold 属性](#610-heatindexhighthreshold-属性)
  - [6.11 HeatIndexLowThreshold 属性](#611-heatindexlowthreshold-属性)
  - [6.12 TemperatureHighThreshold 属性](#612-temperaturehighthreshold-属性)
  - [6.13 HumidityHighThreshold 属性](#613-humidityhighthreshold-属性)
  - [6.14 TemperatureLowThreshold 属性](#614-temperaturelowthreshold-属性)
  - [6.15 HumidityLowThreshold 属性](#615-humiditylowthreshold-属性)
  - [6.16 VPD 属性](#616-vpd-属性)
  - [6.17 VPDHighThreshold 属性](#617-vpdhighthreshold-属性)
  - [6.18 VPDLowThreshold 属性](#618-vpdlowthreshold-属性)
- [7 命令](#7-命令)
- [8 事件](#8-事件)

## 1 概述

本 Cluster 定义温湿度校准、露点温度、温湿指数（THI）、体感温度、饱和水汽压差（VPD）及相关报警阈值。

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE90 | TemperatureHumidity |

## 3 修订历史

| Revision | 说明 |
| --- | --- |
| 0x01 | 初始版本。 |

## 4 Features

本版本未定义 Feature，`FeatureMap` 为 `0`。

## 5 数据类型

本版本未定义自定义数据类型。

## 6 属性

字段和符号含义见 [README](README.md)。各属性均可选，客户端通过 `AttributeList` 确认设备支持的属性。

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

测量值与对应阈值采用相同的单位和编码比例。表中的阈值范围包含两端，仅约束报警阈值，不限制测量值。产品可在此范围内进一步限制写入值，并应明确实际可写范围、设置步进和测量范围。上、下阈值可独立实现，同时实现时下阈值应小于上阈值。

### 6.1 TemperatureOffset 属性

温度补偿偏移，类型为 int16，单位为 0.01 °C。编码范围为 -1500～1500，对应 -15.00～15.00 °C，例如 -50 表示 -0.50 °C。

本属性可读写，初始值和 Fallback 均为 0。写入的值跨重启保留。写入后触发一次温度上报。

### 6.2 HumidityOffset 属性

相对湿度补偿偏移，类型为 int16，单位为 0.01 %RH。编码范围为 -1500～1500，对应 -15.00～15.00 %RH，例如 50 表示 +0.50 %RH。

本属性可读写，初始值和 Fallback 均为 0。写入的值跨重启保留。写入后触发一次湿度上报。

### 6.3 DewPointTemperature 属性

露点温度，单位为 0.01 °C。例如，`2350` 表示 23.50 °C。相对湿度为 0 %RH 或无法获得有效露点温度时返回 `null`。

### 6.4 DewPointHighThreshold 属性

露点温度报警上阈值，单位为 0.01 °C，范围为 -50.00～50.00 °C。

### 6.5 DewPointLowThreshold 属性

露点温度报警下阈值，单位为 0.01 °C，范围为 -50.00～50.00 °C。

### 6.6 TemperatureHumidityIndex 属性

本属性表示当前温湿指数（THI）。该值无单位，分辨率为 1。无法获得有效指数时返回 `null`。

### 6.7 THILowThreshold 属性

温湿指数报警下阈值，编码方式与 `TemperatureHumidityIndex` 相同，范围为 40～100。

### 6.8 THIHighThreshold 属性

温湿指数报警上阈值，编码方式与 `TemperatureHumidityIndex` 相同，范围为 40～100。

### 6.9 HeatIndex 属性

体感温度，单位为 0.01 °C。例如，`2650` 表示 26.50 °C。无法获得有效体感温度时返回 `null`。

### 6.10 HeatIndexHighThreshold 属性

体感温度报警上阈值，单位为 0.01 °C，范围为 -10.00～50.00 °C。

### 6.11 HeatIndexLowThreshold 属性

体感温度报警下阈值，单位为 0.01 °C，范围为 -10.00～50.00 °C。

### 6.12 TemperatureHighThreshold 属性

空气温度报警上阈值，单位为 0.01 °C，范围为 -10.00～55.00 °C。

### 6.13 HumidityHighThreshold 属性

相对湿度报警上阈值，单位为 0.01 %RH，范围为 1.00～99.00 %RH。例如，`8500` 表示 85.00 %RH。

### 6.14 TemperatureLowThreshold 属性

空气温度报警下阈值，单位为 0.01 °C，范围为 -10.00～55.00 °C。

### 6.15 HumidityLowThreshold 属性

相对湿度报警下阈值，单位为 0.01 %RH，范围为 1.00～99.00 %RH。

### 6.16 VPD 属性

饱和水汽压差（VPD）为当前空气温度下的饱和水汽压与实际水汽压之差，单位为 0.01 kPa。例如，`125` 表示 1.25 kPa。相对湿度为 100 %RH 时返回 `0`。无法获得有效值时返回 `null`。

### 6.17 VPDHighThreshold 属性

饱和水汽压差报警上阈值，单位为 0.01 kPa，范围为 0.10～10.00 kPa。例如，`110` 表示 1.10 kPa。

### 6.18 VPDLowThreshold 属性

饱和水汽压差报警下阈值，单位为 0.01 kPa，范围为 0.10～10.00 kPa。例如，`60` 表示 0.60 kPa。

## 7 命令

本版本未定义命令。

## 8 事件

本版本未定义事件。
