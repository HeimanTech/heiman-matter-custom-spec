# 烟雾与 CO Cluster

[English](../en/SmokeCOCluster.md)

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

### 5.1 SmokeWaterMistStateEnum

基于 enum8，表示水雾检测状态。

| Value | Name | 说明 |
| --- | --- | --- |
| 0 | Normal | 未检测到水雾。 |
| 1 | WaterMistDetected | 检测到水雾。 |

## 6 属性

字段和符号含义见 [README](README.md)。

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | SmokeADValue | list[uint8] | 待定 | X | null | R V | O |
| 0x0001 | SmokeWaterMistState | SmokeWaterMistStateEnum | 0 to 1 | X | null | R V | O |

### 6.0 SmokeADValue 属性

烟雾传感器的 AD 采样数值，类型为 list[uint8]，单位为 ADC 计数。

### 6.1 SmokeWaterMistState 属性

水雾检测状态，取值见 SmokeWaterMistStateEnum。0 表示未检测到水雾，1 表示检测到水雾；null 表示当前无法确定状态。

本属性只表达水雾检测结果，不据此直接覆盖真实烟雾报警状态。水雾与烟雾同时存在时的判定策略后续确定。

## 7 标准接口参考

- [Smoke CO Alarm Cluster 定义](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/smoke-co-alarm-cluster.xml)。
- [浓度测量模型及 provisional 烟雾浓度定义](https://github.com/project-chip/connectedhomeip/blob/v1.6.0.0/src/app/zap-templates/zcl/data-model/chip/concentration-measurement-cluster.xml)。
