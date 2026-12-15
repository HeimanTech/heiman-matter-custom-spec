# Matter 厂商自定义 Cluster

[English](../en/README.md)

各 Cluster 的协议定义在中文 Markdown 中维护，英文对照见下表。

## 1 Cluster 列表

| 类别 | 中文 | English |
| --- | --- | --- |
| 温湿度 | [中文](TemperatureHumidityCluster.md) | [English](../en/TemperatureHumidityCluster.md) |
| 烟雾与一氧化碳 | [中文](SmokeCOCluster.md) | [English](../en/SmokeCOCluster.md) |
| 视觉 | [中文](VisualIndicatorCluster.md) | [English](../en/VisualIndicatorCluster.md) |
| 声音 | [中文](SoundCluster.md) | [English](../en/SoundCluster.md) |
| 系统设置 | [中文](SystemSettingsCluster.md) | [English](../en/SystemSettingsCluster.md) |

## 2 属性表字段

| 列 | 含义 |
| --- | --- |
| ID | 属性在所属 Cluster 内的唯一编号。 |
| Name | 属性的英文名称。 |
| Type | 数据类型，例如 int16、uint16；单位和编码比例在属性正文说明。 |
| Constraint | 有效值范围、长度或其他约束。类型本身的位宽不等于产品允许的业务范围。 |
| Quality | 数据性质，例如是否掉电保存、是否允许 null。 |
| Fallback | 字段缺失或实际值无法确定等情况下，用于补足其他数据或行为依赖的后备值。不是出厂默认值。 |
| Access | 支持的读写操作，以及执行这些操作需要的权限。 |
| Conformance | 对实现方的支持要求，例如必选、可选或由 Feature 决定。 |

## 3 Constraint 写法

| 写法 | 含义 |
| --- | --- |
| -1500 to 1500 | 最小值到最大值，包含两端；填写编码后的数值。 |
| min 0 / max 10000 | 只规定下限或上限。 |
| all | 类型允许的全部有效值。 |
| desc | 约束见该属性正文。 |
| 待定 | 尚未确定，需要继续补充。 |

例如单位为 0.01 °C 时，范围 -15.00～15.00 °C 应写成 `-1500 to 1500`。

## 4 Quality 符号

| 符号 | 含义 |
| --- | --- |
| N | Non-Volatile，属性值在重启后保留。恢复出厂和升级迁移规则另行说明。 |
| X | Nullable，属性可取 null；具体何时返回 null 由正文规定。 |
| F | Fixed，只读固定值，除非程序镜像变化，否则不改变。 |
| P | Reportable，用于相应报告机制；不是普通 Matter Subscribe 的必需标记。 |
| — | 此列没有附加性质；与尚未确定的“待定”不同。 |

`X` 允许属性值为 null，但不表示该属性可以不实现；是否必须实现由 Conformance 决定。

## 5 Fallback 写法

| 写法 | 含义 |
| --- | --- |
| 0 等字面值 | 该类型的具体后备值。 |
| null | 未取得有效值时使用 null，属性须允许 null。 |
| MS | Manufacturer Specific，由产品实现确定有效范围内的后备值，并在产品定义中说明。 |

Fallback 可以用于可选字段缺失、新旧版本兼容、应用启动前或应用暂时无法确定值等情况。

出厂默认值、持久化恢复值与 Fallback 分别定义。三者可以相同。

## 6 Access 写法

| 写法 | 含义 |
| --- | --- |
| R V | 可读；读取需要 View 权限。 |
| RW VO | 可读写；读取需要 View，写入需要 Operate。 |
| RW VM | 可读写；读取需要 View，写入需要 Manage。 |
| R[W] VM | 必须可读，可选支持写入；读取需要 View，若支持写入则需要 Manage。 |

`R`、`W` 分别表示读取、写入。权限符号 `V`、`O`、`M`、`A` 分别表示 View、Operate、Manage、Administer，最终访问仍受 Matter 访问控制规则约束。

## 7 Conformance 写法

| 符号 | 含义 |
| --- | --- |
| M | Mandatory，实现该 Cluster 时必须支持。 |
| O | Optional，实现方可以选择支持；一旦支持，就必须遵循对应定义。 |
| O.a | 属于选择组 a 的可选项。该组必须且只能支持一项。 |
| O.a+ | 属于选择组 a 的可选项；该组至少支持一项，可以支持多项。 |

`O.a+` 中，`O` 表示可选，`.a` 表示属于选择组 a，`+` 表示该组至少支持一项。`a` 是组标识，同组项目使用相同标识。

例如，SMOKE、CO 的 Conformance 均为 `O.a+` 时，可以仅支持 SMOKE、仅支持 CO，或同时支持两者，但不能两者都不支持。

带 Feature 条件的符合性，在各 Cluster 分配 Feature 后具体定义。注意：Access 中的 `M` 是 Manage，Conformance 中的 `M` 是 Mandatory；二者含义不同。

选择组的约束应体现在产品的 endpoint 配置中。实测 ZAP 2026.8.24 在 `O.a+` 组内所有选项关闭时仍能生成代码，配置时需要核对所选的 Feature 或属性。

## 8 参考

- Matter Core Specification 的 Conformance、Access、Other Qualities 定义，见 [R1.3 第 7.3、7.6、7.7 节](https://csa-iot.org/wp-content/uploads/2024/05/matter-1-3-core-specification.pdf)。
- Fallback Column 定义见 Matter Core Specification R1.5 第 7.18.4 节，[规范原文镜像](https://www.scribd.com/document/1046397521/23-27349-009-Matter-1-5-Core-Specification)。
