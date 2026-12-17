# 烟雾与 CO Cluster

[首页](../../README.md) · [Cluster 索引](README.md) · [English](../en/SmokeCOCluster.md)

## 目录

- [1 概述](#1-概述)
- [2 Cluster ID](#2-cluster-id)
- [3 修订历史](#3-修订历史)
- [4 Features](#4-features)
- [5 数据类型](#5-数据类型)
  - [5.1 SmokeParticleTypeEnum](#51-smokeparticletypeenum)
- [6 属性](#6-属性)
  - [6.1 SmokeRawValue 属性](#61-smokerawvalue-属性)
  - [6.2 SmokeParticleType 属性](#62-smokeparticletype-属性)
- [7 命令](#7-命令)
- [8 事件](#8-事件)
- [9 标准接口参考](#9-标准接口参考)

## 1 概述

本 Cluster 定义烟雾和 CO 检测的厂商扩展能力。

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE91 | SmokeCO |

## 3 修订历史

| Revision | 说明 |
| --- | --- |
| 0x01 | 初始版本 |

## 4 Features

| Bit | Code | Feature | Conformance | 说明 |
| --- | --- | --- | --- | --- |
| 0 | SMOKE | Smoke Alarm | O.a+ | Supports Smoke Alarm |
| 1 | CO | CO Alarm | O.a+ | Supports CO Alarm |

## 5 数据类型

### 5.1 SmokeParticleTypeEnum

基于 enum8，表示烟雾传感器识别的颗粒类型。

| Value | Name | 说明 |
| --- | --- | --- |
| 0 | Normal | 正常（默认值） |
| 1 | WaterMist | 水雾 |
| 2 | CookingFumes | 油烟 |
| 3 | Wood | 木材 |
| 4 | Foam | 泡沫 |

## 6 属性

字段和符号含义见 [README](README.md)。

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | SmokeRawValue | octstr | max 512 | X | null | R V | O |
| 0x0001 | SmokeParticleType | SmokeParticleTypeEnum | 0 to 4 | X | null | R V | O |

### 6.1 SmokeRawValue 属性

本属性表示烟雾传感器的原始采样数据，采用变长字节串表示，最大长度为 512 字节。数据格式及各字节的含义由产品定义。无法获得有效采样数据时返回 `null`。

### 6.2 SmokeParticleType 属性

本属性表示烟雾传感器识别的颗粒类型，取值见 `SmokeParticleTypeEnum`。无法确定颗粒类型时返回 `null`。

颗粒类型不直接决定烟雾报警状态。

## 7 命令

本版本未定义命令。

## 8 事件

本版本未定义事件。

## 9 标准接口参考

- [Smoke CO Alarm Cluster 定义](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/smoke-co-alarm-cluster.xml)。
- [浓度测量模型及 provisional 烟雾浓度定义](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/concentration-measurement-cluster.xml)。
