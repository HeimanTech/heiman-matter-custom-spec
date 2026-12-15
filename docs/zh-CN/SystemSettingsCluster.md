# 系统设置 Cluster

[首页](../../README.md) · [Cluster 索引](README.md) · [English](../en/SystemSettingsCluster.md)

## 目录

- [1 概述](#1-概述)
- [2 Cluster ID](#2-cluster-id)
- [3 修订历史](#3-修订历史)
- [4 Features](#4-features)
- [5 数据类型](#5-数据类型)
  - [5.1 DoNotDisturbScheduleStruct](#51-donotdisturbschedulestruct)
- [6 属性](#6-属性)
  - [6.1 DoNotDisturbEnabled 属性](#61-donotdisturbenabled-属性)
  - [6.2 DoNotDisturbSchedule 属性](#62-donotdisturbschedule-属性)
  - [6.3 DiagnosticsEnable 属性](#63-diagnosticsenable-属性)
- [7 命令](#7-命令)
  - [7.1 PermitChildDeviceJoin 命令](#71-permitchilddevicejoin-命令)
- [8 事件](#8-事件)

## 1 概述

本 Cluster 定义整机设置相关的厂商扩展能力。

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFEFF | SystemSettings |

## 3 修订历史

| Revision | 说明 |
| --- | --- |
| 0x01 | 初始版本。 |

## 4 Features

本版本的 `FeatureMap` 值为 `0`。

| Bit | Code | Feature | Conformance | 说明 |
| --- | --- | --- | --- | --- |

## 5 数据类型

### 5.1 DoNotDisturbScheduleStruct

该结构体定义每日免打扰时段。开始和结束时间均以设备本地午夜起经过的分钟数表示。

| ID | Name | Type | Constraint | Conformance | 说明 |
| --- | --- | --- | --- | --- | --- |
| 0 | StartMinute | uint16 | 0 to 1439 | M | 开始时间，包含此时刻。 |
| 1 | EndMinute | uint16 | 0 to 1439 | M | 结束时间，到此时刻退出免打扰。 |

## 6 属性

字段和符号含义见 [README](README.md)。

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | DoNotDisturbEnabled | boolean | all | N | false | RW VM | M |
| 0x0001 | DoNotDisturbSchedule | DoNotDisturbScheduleStruct | desc | N | MS | RW VM | M |
| 0x0002 | DiagnosticsEnable | boolean | all | N | false | RW VM | O |

### 6.1 DoNotDisturbEnabled 属性

本属性用于读取和设置每日免打扰时段的使能状态。设为 `true` 时，设备按 `DoNotDisturbSchedule` 判断当前是否处于免打扰时段。设为 `false` 时，设备退出免打扰，并保留已设置的时段。出厂默认值为 `false`。

免打扰生效时，设备应抑制产品规定纳入免打扰的声音和闪灯提示。产品应明确受影响的提示和报警输出。设备自身检测触发的报警按对应报警功能的规则处理。

### 6.2 DoNotDisturbSchedule 属性

本属性用于读取和设置每日免打扰时段。客户端应在一次属性写入中提供完整的 `StartMinute` 和 `EndMinute`。任一字段超出范围或两个字段相等时，设备应拒绝写入并保留原时段。

`StartMinute` 小于 `EndMinute` 时，时段在同一天内结束。`StartMinute` 大于 `EndMinute` 时，时段跨午夜，至次日 `EndMinute` 结束。例如，`{1200, 480}` 表示每天 20:00 开始，次日 08:00 结束。出厂默认时段为 `{1200, 480}`，Fallback 由产品定义。

设备应在相关属性写入或本地时间更新后，按当前配置重新判断免打扰是否生效。本地时间不可用时，设备保留配置，取得有效本地时间后再执行时段。设备可使用 [Matter Time Synchronization 的 LocalTime](https://github.com/project-chip/connectedhomeip/blob/v1.6.1.0/data_model/1.6.1/clusters/TimeSync.xml) 作为本地时间来源。

### 6.3 DiagnosticsEnable 属性

本属性用于读取和设置设备的诊断日志上传开关。`true` 允许设备按产品定义的条件和渠道上传诊断数据。`false` 禁止上传，设备应停止发送后续诊断数据。

出厂默认值和 Fallback 均为 `false`。设备重启后保留已设置的值。

## 7 命令

在 Access 列中，`A` 表示 Administer 权限。

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
| 0x00 | PermitChildDeviceJoin | client → server | Y | A | O |

### 7.1 PermitChildDeviceJoin 命令

本命令用于打开或关闭网关管理的子设备入网窗口。产品应明确适用的子设备网络和允许的最长开窗时间。客户端可通过 `AcceptedCommandList` 判断网关是否支持本命令。

| ID | Name | Type | Constraint | Conformance | 说明 |
| --- | --- | --- | --- | --- | --- |
| 0 | Duration | uint8_t | desc | M | 开窗时长，单位为秒。`0` 表示关闭窗口，`1`～`254` 表示定时开窗，且不得超过产品支持的最长时长。 |

使用有效的正值开窗时，网关从命令成功执行时开始计时。窗口已打开时，新的开窗命令以本次时长重新计时。计时到期或网关重启时关闭窗口。窗口已关闭时，关窗请求返回成功。

网关通过状态响应返回开窗或关窗的执行结果。子设备加入的结果由其入网流程确定。

当Duration为255时，表示一直打开窗口，设置为0时关闭。目前暂不支持设置为255。

## 8 事件

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
