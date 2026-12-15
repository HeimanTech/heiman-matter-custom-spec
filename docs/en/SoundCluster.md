# Sound Cluster

[Home](../../README.md) · [Cluster index](README.md) · [中文](../zh-CN/SoundCluster.md)

## Table of contents

- [1 Overview](#1-overview)
- [2 Cluster ID](#2-cluster-id)
- [3 Revision History](#3-revision-history)
- [4 Features](#4-features)
- [5 Data Types](#5-data-types)
  - [5.1 SoundBitmap](#51-soundbitmap)
  - [5.2 VolumeLevelEnum](#52-volumelevelenum)
- [6 Attributes](#6-attributes)
  - [6.1 VolumePercent Attribute](#61-volumepercent-attribute)
  - [6.2 VolumeLevel Attribute](#62-volumelevel-attribute)
  - [6.3 SupportedSounds Attribute](#63-supportedsounds-attribute)
- [7 Commands](#7-commands)
  - [7.1 StartSiren Command](#71-startsiren-command)
  - [7.2 StopSiren Command](#72-stopsiren-command)
  - [7.3 Mute Command](#73-mute-command)
- [8 Events](#8-events)

## 1 Overview

This cluster defines manufacturer-specific controls for sound output.

## 2 Cluster ID

| ID | Name |
| --- | --- |
| 0x120BFE93 | Sound |

## 3 Revision History

| Revision | Description |
| --- | --- |
| 0x01 | Initial revision. |

## 4 Features

| Bit | Code | Feature | Conformance | Description |
| --- | --- | --- | --- | --- |

## 5 Data Types

### 5.1 SoundBitmap

This type is based on `map8`. Each bit identifies an optional preset sound.

| Bit | Mask | Name | Description |
| --- | --- | --- | --- |
| 0 | 0x01 | SmokeAlarm | Smoke alarm sound. |
| 1 | 0x02 | COAlarm | Carbon monoxide alarm sound. |
| 2 | 0x04 | Doorbell | Doorbell sound. |
| 3 | 0x08 | Tone110 | 110 siren tone. |
| 4 | 0x10 | Tone119 | 119 siren tone. |
| 5 | 0x20 | Tone120 | 120 siren tone. |
| 6 | 0x40 | Tone911 | 911 siren tone. |

Bit 7 is reserved and shall be set to `0`.

### 5.2 VolumeLevelEnum

This type is based on `enum8` and sets the device-wide volume level.

| Value | Name | Description |
| --- | --- | --- |
| 0x00 | Low | Low volume. |
| 0x01 | Medium | Medium volume. |
| 0x02 | High | High volume. |

The product defines the actual sound output at each level.

## 6 Attributes

Field names and symbols follow the [repository conventions](README.md).

| ID | Name | Type | Constraint | Quality | Fallback | Access | Conformance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | VolumePercent | percent | 0 to 100 | N | MS | RW VM | O.a+ |
| 0x0001 | VolumeLevel | VolumeLevelEnum | all | N | MS | RW VM | O.a+ |
| 0x0002 | SupportedSounds | SoundBitmap | 0x01 to 0x7F | F | MS | R V | M |

A product shall implement at least one of `VolumePercent` and `VolumeLevel`. It may implement both. The gateway can use `AttributeList` to identify the available volume controls. The `Mute` command preserves the configured device-wide volume.

When both attributes are implemented, they control the same device-wide volume. The product defines the mapping between percentages and levels, including the level returned at `0%`. After either attribute is written, the other shall reflect the updated volume according to that mapping.

### 6.1 VolumePercent Attribute

This attribute controls the device-wide volume in steps of `1%`. A value of `0` mutes the sound, and `100` selects maximum volume. The factory default is `100`. The device retains the written setting across reboots. The fallback is product-defined.

Writing `0` mutes sound outputs governed by this setting. The applicable alarm logic continues to govern alarm state.

### 6.2 VolumeLevel Attribute

This attribute controls the device-wide volume level. Values `0x00`, `0x01`, and `0x02` represent low, medium, and high volume, respectively, as defined by `VolumeLevelEnum`. The device retains the written setting across reboots. The product defines the factory default level and fallback.

### 6.3 SupportedSounds Attribute

This attribute identifies the sounds the device can play. Each sound has its own bit, and at least one valid bit shall be set. For example, `0x17` indicates support for the smoke alarm sound, carbon monoxide alarm sound, doorbell sound, and 119 siren tone.

## 7 Commands

| ID | Name | Direction | Response | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
| 0x00 | StartSiren | client → server | Y | O | M |
| 0x01 | StopSiren | client → server | Y | O | M |
| 0x02 | Mute | client → server | Y | O | O |

These commands return their execution result through a status response.

### 7.1 StartSiren Command

This command requests playback of the selected sound at the current device-wide volume. Playback stops when the specified duration expires. If playback started by `StartSiren` is already active, the new request replaces it and restarts the timer.

| ID | Name | Type | Constraint | Conformance | Description |
| --- | --- | --- | --- | --- | --- |
| 1 | Sound | SoundBitmap | desc | M | Sound to play. Exactly one bit shall be set, and that bit shall also be set in `SupportedSounds`. |
| 2 | Duration | uint32 | min 1 | M | Playback duration in seconds. |

### 7.2 StopSiren Command

This command stops playback started by `StartSiren` and ends its timer. The device returns success if no such playback is active. This command has no fields.

### 7.3 Mute Command

When muting is enabled, the device silences eligible sound outputs for the specified duration. When muting expires or is canceled, sound output resumes at the configured volume. The corresponding alarm function determines whether each alarm output can be muted.

| ID | Name | Type | Constraint | Conformance | Description |
| --- | --- | --- | --- | --- | --- |
| 0 | Muted | boolean | all | M | `true` enables muting. `false` cancels muting. |
| 1 | Duration | uint16 | desc | M | Mute duration in seconds, encoded in 16 bits (2 bytes). Use `1` to `65535` when `Muted` is `true`, and `0` when it is `false`. |

## 8 Events

| ID | Name | Priority | Quality | Access | Conformance |
| --- | --- | --- | --- | --- | --- |
