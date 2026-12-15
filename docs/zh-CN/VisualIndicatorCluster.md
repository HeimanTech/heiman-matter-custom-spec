# 视觉指示 Cluster

[首页](../../README.md) · [Cluster 索引](README.md) · [English](../en/VisualIndicatorCluster.md)

## 目录

- [1 概述](#1-概述)
- [2 Cluster ID](#2-cluster-id)
- [3 修订历史](#3-修订历史)
- [4 Features](#4-features)
- [5 数据类型](#5-数据类型)
- [6 属性](#6-属性)
  - [6.1 IndicatorLightOnOffControl 属性](#61-indicatorlightonoffcontrol-属性)
  - [6.2 IndicatorLightLevelControl 属性](#62-indicatorlightlevelcontrol-属性)
- [7 命令](#7-命令)
- [8 事件](#8-事件)

## 1 概述

本 Cluster 定义视觉指示相关的厂商扩展能力。

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE92 | VisualIndicator |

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
| 0x0000 | IndicatorLightOnOffControl | boolean | True/False | N | MS | RW VM | M |
| 0x0001 | IndicatorLightLevelControl | uint8 | 0 to 255 | N | MS | RW VM | M |

### 6.1 IndicatorLightOnOffControl 属性

本属性用于读取和设置设备的日常指示灯总开关。设为 `false` 时，设备关闭日常指示灯，并保留 `IndicatorLightLevelControl` 的亮度设置。设为 `true` 时，设备按自身的指示逻辑亮灯，并使用当前亮度设置。亮度为 `0` 时，指示灯保持熄灭。

写入的开关设置在设备重启后保留。Fallback 由产品定义。

### 6.2 IndicatorLightLevelControl 属性

本属性用于读取和设置所有的指示灯的亮度等级。编码范围为 `0`～`255`，线性对应 `0%`～`100%` 的亮度等级。`0` 表示熄灭。仅支持亮灭的设备将非零值视为点亮。

写入的亮度等级在设备重启后保留。Fallback 由产品定义。

## 7 命令

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |

## 8 事件

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
