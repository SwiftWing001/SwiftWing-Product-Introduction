# P2 接入 PX4

<div class="p2-guide"></div>

先按[安装与接线](使用说明.md)检查 S2。**短接 S2 使用 DroneCAN，断开 S2 使用 I²C**。若不确定飞控固件是否包含 INA228 驱动，建议使用 DroneCAN。

## DroneCAN 接入

确认 P2 红灯常亮，飞控端口使用经典 CAN。P2 不支持 CAN FD。将飞控连接至 QGroundControl（QGC），打开「飞行器设置 → 参数」。

### 1. 启用 CAN 和电池数据订阅

在飞控参数中依次搜索下列两项。保存后重启飞控，再重新连接 QGC。

| 飞控参数 | 选择项 |
| --- | --- |
| `UAVCAN_ENABLE` | Sensors Automatic Config（传感器自动配置） |
| `UAVCAN_SUB_BAT` | Raw data（原始电池数据） |

![QGC 中的 UAVCAN_ENABLE 传感器自动配置](image/配置指南（PX4）/1787470396833.png)

![QGC 中的 UAVCAN_SUB_BAT 原始数据订阅](image/配置指南（PX4）/1787470352320.png)

### 2. 在 P2 组件中设置电池参数

在 QGC 参数列表中展开 **Component + 编号**。重启后编号可能变化，请通过设备信息和下方两个参数确认选中的是 P2。

| P2 组件参数 | 如何填写 |
| --- | --- |
| `BATT_SERIAL_NUM` | 默认按 6S 配置。使用 4S、5S、6S 时分别填 4、5、6 |
| `BATT_CAPACITY` | 电池标称容量，单位 mAh。例如 10 Ah 填 10000 |

![QGC 组件列表中的 P2 电池参数](image/配置指南（PX4）/1787472412365.png)

保存后重新读取，确认串数和容量与电池标签一致。

## I²C 接入

此路径要求飞控固件包含 INA228 驱动。断电后断开 S2，按[接口线序](使用说明.md)连接 I²C，确认飞控供电正常。

在 QGC 中搜索 `SENS_EN_INA228`。若固件提供该项，设为 **Enabled**，保存并重启。若找不到该项，请向飞控厂商确认固件支持情况，或断电后改用 DroneCAN。I²C 模式无需设置上面的 CAN 订阅和组件参数。

## 检查读数

1. 在 QGC 飞行界面查看电池电压，与万用表在电池端测得的电压对照。
2. 保持电机停转，开启一台由 P2 供电的外设，观察电流变化。
3. 若 CAN 模式下无读数，先检查 P2 节点是否出现。没有节点时核对 S2、红灯和 CAN 线序。已有节点时复查电池订阅选项，并确认飞控已经重启。

不同固件可用的参数有所差异，详见 [PX4 参数参考](https://docs.px4.io/main/en/advanced_config/parameter_reference)。
