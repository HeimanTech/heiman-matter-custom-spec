# System Settings Cluster

[Home](../../README.md) · [Cluster index](README.md) · [中文](../zh-CN/SystemSettingsCluster.md)

## Table of contents

- [1 Overview](#1-overview)
- [2 Cluster ID](#2-cluster-id)
- [3 Revision History](#3-revision-history)
- [4 Features](#4-features)
- [5 Data Types](#5-data-types)
  - [5.1 DoNotDisturbScheduleStruct](#51-donotdisturbschedulestruct)
- [6 Attributes](#6-attributes)
  - [6.1 DoNotDisturbEnabled Attribute](#61-donotdisturbenabled-attribute)
  - [6.2 DoNotDisturbSchedule Attribute](#62-donotdisturbschedule-attribute)
  - [6.3 DiagnosticsEnable Attribute](#63-diagnosticsenable-attribute)
- [7 Commands](#7-commands)
  - [7.1 PermitChildDeviceJoin Command](#71-permitchilddevicejoin-command)
- [8 Events](#8-events)

## 1 Overview

This cluster defines manufacturer-specific settings that apply to the device as a whole.

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFEFF | SystemSettings |

## 3 Revision History

| Revision | Description |
| --- | --- |
| 0x01 | Initial revision. |

## 4 Features

`FeatureMap` is `0` in this revision.

| Bit | Code | Feature | Conformance | Description |
| --- | --- | --- | --- | --- |

## 5 Data Types

### 5.1 DoNotDisturbScheduleStruct

This struct defines the daily Do Not Disturb interval. Both times are expressed in minutes since local midnight on the device.

| ID | Name | Type | Constraint | Conformance | Description |
| --- | --- | --- | --- | --- | --- |
| 0 | StartMinute | uint16 | 0 to 1439 | M | Start time, inclusive. |
| 1 | EndMinute | uint16 | 0 to 1439 | M | End time, exclusive. |

## 6 Attributes

Field names and symbols follow the [repository conventions](README.md).

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | DoNotDisturbEnabled | boolean | all | N | false | RW VM | M |
| 0x0001 | DoNotDisturbSchedule | DoNotDisturbScheduleStruct | desc | N | MS | RW VM | M |
| 0x0002 | DiagnosticsEnable | boolean | all | N | false | RW VM | O |

### 6.1 DoNotDisturbEnabled Attribute

This attribute controls whether the daily Do Not Disturb schedule is enabled. When set to `true`, the device uses `DoNotDisturbSchedule` to determine whether Do Not Disturb is currently active. When set to `false`, the device exits Do Not Disturb and retains the configured schedule. The factory default is `false`.

While Do Not Disturb is active, the device shall suppress the audible and flashing-light notifications designated by the product. The product shall identify the affected notifications and alarm outputs. Alarms triggered by the device's own detection shall follow the rules of the corresponding alarm function.

### 6.2 DoNotDisturbSchedule Attribute

This attribute stores the daily Do Not Disturb interval. The client shall provide both `StartMinute` and `EndMinute` in a single attribute write. If either field is out of range, or if both fields are equal, the device shall reject the write and retain the previous interval.

If `StartMinute` is less than `EndMinute`, the interval ends on the same day. If `StartMinute` is greater than `EndMinute`, the interval crosses midnight and ends the following day. For example, `{1200, 480}` runs from 20:00 each day until 08:00 the next day. The factory default is `{1200, 480}`. The fallback is product-defined.

The device shall reevaluate whether Do Not Disturb is active after a write to a related attribute or a local time update. If local time is unavailable, the device shall retain the configuration and apply the schedule once valid local time is available. The device may use [LocalTime from the Matter Time Synchronization cluster](https://github.com/project-chip/connectedhomeip/blob/v1.6.1.0/data_model/1.6.1/clusters/TimeSync.xml) as its local time source.

### 6.3 DiagnosticsEnable Attribute

This attribute controls diagnostic log uploads. When set to `true`, the device may upload diagnostic data under the conditions and through the channels defined by the product. When set to `false`, the device shall stop sending further diagnostic data.

Both the factory default and the fallback are `false`. The device retains the configured value across reboots.

## 7 Commands

In the Access column, `A` means Administer privilege.

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
| 0x00 | PermitChildDeviceJoin | client → server | Y | A | O |

### 7.1 PermitChildDeviceJoin Command

This command opens or closes the join window for child devices managed by the gateway. The product shall specify the applicable child-device network and the maximum time the window may be open for a timed request. The client can use `AcceptedCommandList` to determine whether the gateway supports this command.

| ID | Name | Type | Constraint | Conformance | Description |
| --- | --- | --- | --- | --- | --- |
| 0 | Duration | uint8_t | desc | M | Window duration in seconds. `0` closes the window. Values from `1` to `254` open a timed window and shall be within the product's supported maximum. |

For a valid timed request, the gateway shall start the timer when the command succeeds. If the window is already open, the gateway shall restart the timer using the new duration. The gateway shall close the window when the timer expires or when the gateway reboots. A request to close an already closed window returns success.

The gateway returns the result of opening or closing the window through a status response. The child-device joining procedure determines the result of each device's join attempt.

A value of `255` denotes an indefinitely open window, closed with `Duration` set to `0`. This revision accepts only values from `0` to `254`, subject to the product's timed-window limit.

## 8 Events

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
