# 声音 Cluster

[首页](../../README.md) · [Cluster 索引](README.md) · [English](../en/SoundCluster.md)

## 目录

- [1 概述](#1-概述)
- [2 Cluster ID](#2-cluster-id)
- [3 修订历史](#3-修订历史)
- [4 Features](#4-features)
- [5 数据类型](#5-数据类型)
  - [5.1 SoundBitmap](#51-soundbitmap)
  - [5.2 VolumeLevelEnum](#52-volumelevelenum)
- [6 属性](#6-属性)
  - [6.1 VolumePercent 属性](#61-volumepercent-属性)
  - [6.2 VolumeLevel 属性](#62-volumelevel-属性)
  - [6.3 SupportedSounds 属性](#63-supportedsounds-属性)
- [7 命令](#7-命令)
  - [7.1 StartSiren 命令](#71-startsiren-命令)
  - [7.2 StopSiren 命令](#72-stopsiren-命令)
  - [7.3 Mute 命令](#73-mute-命令)
- [8 事件](#8-事件)

## 1 概述

本 Cluster 定义声音输出相关的厂商扩展能力。

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE93 | Sound |

## 3 修订历史

| Revision | 说明 |
| --- | --- |
| 0x01 | 初始版本。 |

## 4 Features

| Bit | Code | Feature | Conformance | 说明 |
| --- | --- | --- | --- | --- |

## 5 数据类型

### 5.1 SoundBitmap

该类型基于 `map8`，每个位对应一种可选的预置声音。

| Bit | Mask | Name | 说明 |
| --- | --- | --- | --- |
| 0 | 0x01 | SmokeAlarm | 烟雾报警声。 |
| 1 | 0x02 | COAlarm | CO 报警声。 |
| 2 | 0x04 | Doorbell | 门铃声。 |
| 3 | 0x08 | Tone110 | 110 警号音调。 |
| 4 | 0x10 | Tone119 | 119 警号音调。 |
| 5 | 0x20 | Tone120 | 120 警号音调。 |
| 6 | 0x40 | Tone911 | 911 警号音调。 |

bit 7 保留，置为 `0`。

### 5.2 VolumeLevelEnum

该类型基于 `enum8`，用于设置整机音量档位。

| Value | Name | 说明 |
| --- | --- | --- |
| 0x00 | Low | 低。 |
| 0x01 | Medium | 中。 |
| 0x02 | High | 高。 |

各档位的实际输出由产品定义。

## 6 属性

字段和符号含义见 [README](README.md)。

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | VolumePercent | percent | 0 to 100 | N | MS | RW VM | O.a+ |
| 0x0001 | VolumeLevel | VolumeLevelEnum | all | N | MS | RW VM | O.a+ |
| 0x0002 | SupportedSounds | SoundBitmap | 0x01 to 0x7F | F | MS | R V | M |

产品应至少实现 `VolumePercent` 和 `VolumeLevel` 中的一项，也可以同时实现两项。网关通过 `AttributeList` 确定可用的音量设置。`Mute` 命令保持整机音量设置值。

同时实现两项时，它们控制同一个整机音量。百分比与档位的对应关系由产品定义，包括 `0%` 时的档位读回值。写入任一属性后，另一属性应按该对应关系反映更新后的音量。

### 6.1 VolumePercent 属性

本属性用于读取和设置设备的整机音量百分比，单位为 `1%`。`0` 表示静音，`100` 表示最大音量。出厂默认值为 `100`，写入的设置在设备重启后保留。Fallback 由产品定义。

写入 `0` 时，适用此音量设置的声音输出静音，报警状态维持原有逻辑。

### 6.2 VolumeLevel 属性

本属性用于读取和设置设备的整机音量档位。`0x00`、`0x01`、`0x02` 分别表示低、中、高，取值见 `VolumeLevelEnum`。写入的设置在设备重启后保留。出厂默认档位和 Fallback 由产品定义。

### 6.3 SupportedSounds 属性

本属性表示设备支持播放的声音。每种声音独立置位，且至少设置一个有效位。例如，`0x17` 表示支持烟雾报警声、CO 报警声、门铃声和 119 警号音调。

## 7 命令

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
| 0x00 | StartSiren | client → server | Y | O | M |
| 0x01 | StopSiren | client → server | Y | O | M |
| 0x02 | Mute | client → server | Y | O | O |

以上命令通过状态响应返回执行结果。

### 7.1 StartSiren 命令

请求设备播放指定声音，使用当前的整机音量设置，到达指定时长后停止。已有通过 `StartSiren` 启动的播放时，新请求替换原请求并重新计时。

| ID | Name | Type | Constraint | Conformance | 说明 |
| --- | --- | --- | --- | --- | --- |
| 1 | Sound | SoundBitmap | desc | M | 本次播放的声音。恰好设置一个位，且该位须在 `SupportedSounds` 中置位。 |
| 2 | Duration | uint32 | min 1 | M | 本次播放的持续时间，单位为秒。 |

### 7.2 StopSiren 命令

停止通过 `StartSiren` 启动的声音播放，并结束本次计时。没有此类播放时，设备返回成功。本命令无字段。

### 7.3 Mute 命令

设为静音时，设备对允许静音的声音输出应用指定时长。静音到期或提前取消后，声音输出恢复使用当前音量设置。各类报警输出是否允许静音，由对应报警功能决定。

| ID | Name | Type | Constraint | Conformance | 说明 |
| --- | --- | --- | --- | --- | --- |
| 0 | Muted | boolean | all | M | `true` 静音，`false` 取消静音。 |
| 1 | Duration | uint16 | desc | M | 静音时长，类型宽度为 16 位（2 字节），单位为秒（s）。`Muted` 为 `true` 时取 `1`～`65535`，为 `false` 时填 `0`。 |

## 8 事件

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
