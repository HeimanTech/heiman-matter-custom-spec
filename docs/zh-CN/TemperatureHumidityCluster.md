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

本 Cluster 定义温湿度相关内容。

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE90 | TemperatureHumidity |

## 3 修订历史

| Revision | 说明 |
| --- | --- |
| 0x01 | 初始版本。 |

## 4 Features

| Bit | Code | Feature | Conformance | 说明 |
| --- | --- | --- | --- | --- |

## 5 数据类型

## 6 属性

字段和符号含义见 [README](README.md)。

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

### 6.1 TemperatureOffset 属性

温度补偿偏移，类型为 int16，单位为 0.01 °C。编码范围为 -1500～1500，对应 -15.00～15.00 °C，例如 -50 表示 -0.50 °C。

本属性可读写，初始值和 Fallback 均为 0；

写入后的值跨重启保留。

写入后，需要触发一次温度上报；

### 6.2 HumidityOffset 属性

相对湿度补偿偏移，类型为 int16，单位为 0.01 %RH。编码范围为 -1500～1500，对应 -15.00～15.00 %RH，例如 50 表示 +0.50 %RH。

本属性可读写，初始值和 Fallback 均为 0；

写入后的值跨重启保留。

写入后，需要触发一次湿度上报；

### 6.3 DewPointTemperature 属性

露点温度，类型为 int16。本属性为只读、可为 null；

公式、单位、编码比例和有效范围待定。

### 6.4 DewPointHighThreshold 属性

露点温度上阈值，类型为 int16。

具体范围及判定行为待定。

### 6.5 DewPointLowThreshold 属性

露点温度下阈值，类型为 int16。

具体范围及判定行为待定。

### 6.6 TemperatureHumidityIndex 属性

温湿度指数（THI），类型为 int16。本属性为只读、可为 null；

公式、单位、编码比例和有效范围待定。

### 6.7 THILowThreshold 属性

THI 下阈值，类型为 int16。

具体范围及判定行为待定。

### 6.8 THIHighThreshold 属性

THI 上阈值，类型为 int16。

具体范围及判定行为待定。

### 6.9 HeatIndex 属性

热指数／体感温度，类型为 int16。本属性为只读、可为 null。

公式、单位、编码比例和有效范围待定。

### 6.10 HeatIndexHighThreshold 属性

热指数上阈值，类型为 int16。

具体范围及判定行为待定。

### 6.11 HeatIndexLowThreshold 属性

热指数下阈值，类型为 int16。

具体范围及判定行为待定。

### 6.12 TemperatureHighThreshold 属性

温度上阈值，类型为 int16。

编码比例、有效范围及判定行为待定。

### 6.13 HumidityHighThreshold 属性

相对湿度上阈值，类型为 uint16。

编码比例、有效范围及判定行为待定。

### 6.14 TemperatureLowThreshold 属性

温度下阈值，类型为 int16。

编码比例、有效范围及判定行为待定。

### 6.15 HumidityLowThreshold 属性

相对湿度下阈值，类型为 uint16。

编码比例、有效范围及判定行为待定。

### 6.16 VPD 属性

VPD（Vapor Pressure Deficit），即饱和气压差，类型为 uint16。

具体单位和编码比例待定。

### 6.17 VPDHighThreshold 属性

饱和气压差上阈值，类型为 uint16。

传输单位、允许范围和阈值判定行为待定。

### 6.18 VPDLowThreshold 属性

饱和气压差下阈值，类型为 uint16。

传输单位、允许范围和阈值判定行为待定。

## 7 命令

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |

## 8 事件

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
| 0x00 | 饱和气压差高 | 待定 | 待定 | 待定 | 待定 |
