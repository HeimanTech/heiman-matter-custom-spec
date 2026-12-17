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

本版本未定义 Feature，`FeatureMap` 为 `0`。

## 5 数据类型

本版本未定义自定义数据类型。

## 6 属性

字段和符号含义见 [README](README.md)。

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | IndicatorLightOnOffControl | boolean | True/False | N | MS | RW VM | O |
| 0x0001 | IndicatorLightLevelControl | uint8 | 0 to 255 | N | MS | RW VM | O |

### 6.1 IndicatorLightOnOffControl 属性

本属性用于读取和设置设备的日常指示灯总开关。设为 `false` 时关闭日常指示灯，保留已有的亮度设置。设为 `true` 时，设备按自身的指示逻辑使用当前亮度，未实现亮度属性时使用产品预设亮度。

写入的开关设置在设备重启后保留。Fallback 由产品定义。

### 6.2 IndicatorLightLevelControl 属性

本属性用于读取和设置日常指示灯的亮度等级。编码范围为 `0`～`255`，线性对应 `0%`～`100%` 的亮度等级。`0` 表示熄灭。总开关关闭时，写入非零亮度不会点亮指示灯。未实现总开关时，设备按自身的指示逻辑使用设置的亮度。仅支持亮灭的设备将非零值视为开启。

写入的亮度等级在设备重启后保留。Fallback 由产品定义。

## 7 命令

本版本未定义命令。

## 8 事件

本版本未定义事件。
