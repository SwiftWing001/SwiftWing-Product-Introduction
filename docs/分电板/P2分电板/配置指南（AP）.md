# P2 接入 ArduPilot

<div class="p2-guide"></div>

在 Mission Planner 中配置前，先检查 [S2 焊盘和接口线序](使用说明.md)。**S2 短接走 DroneCAN，断开走 I²C**。只需完成对应的一组设置。

下文以第一块电池为例。若 P2 对应第二块电池，使用 `BATT2_` 开头的参数。电池编号和 CAN 端口编号相互独立。

## DroneCAN 接入

### 选择实际连接的 CAN 端口

P2 使用经典 CAN，不支持 CAN FD。在 Mission Planner 的「配置 → 全部参数表」中，按实际接线选择一行。以下示例使用驱动 1。

| 接线 | 飞控参数 | 设置值 |
| --- | --- | --- |
| CAN1 | `CAN_P1_DRIVER` | 1 |
| CAN2 | `CAN_P2_DRIVER` | 1 |

确认 `CAN_D1_PROTOCOL` 为 DroneCAN。若驱动已分配给其他设备，先核对原有配置。写入参数后重启飞控。

### 启用电池监测

将 `BATT_MONITOR` 设为 **8（DroneCAN BatteryInfo）**。如需由飞控自行估算剩余电量，在 `BATT_OPTIONS` 中勾选第 0 位「Ignore DroneCAN SoC」。只启用这一项时数值为 1，已有其他选项时请保留原勾选。

![Mission Planner 中第一块电池的监测方式和选项](image/配置指南（AP）/1787474176551.png)

写入并重启飞控。回到地面站查看电池电压和电流，再检查 P2 节点的电池参数。

### 设置 P2 节点的电池串数和容量

1. 打开「配置 → 可选硬件 → DroneCAN/UAVCAN」。
2. 选择对应总线，例如 CAN1 选择 `MAVLink-CAN1`。在设备列表找到 P2，打开「Menu → Parameters」。
3. 按实际电池修改下表参数，写入后重新读取，确认设置已保存。

![从 DroneCAN 设备列表打开分电板参数](image/配置指南（AP）/1787802849446.png)

| P2 节点参数 | 填写方法 |
| --- | --- |
| `BATT_SERIAL_NUM` | 4S 填 4，5S 填 5，6S 填 6，默认按 6S 配置 |
| `BATT_CAPACITY` | 按电池标称容量填写，单位 mAh，例如 10 Ah 填 10000 |

![P2 节点参数写入界面](image/配置指南（AP）/1787802938943.png)

## I²C 接入

确认 S2 已断开，所用固件支持 INA228。I²C 模式下无需在 DroneCAN 设备列表中查找 P2。

1. 将 `BATT_MONITOR` 设为 **21（INA2XX）**，写入并重启飞控。
2. 重新打开参数表。按飞控端口对应的总线设置 `BATT_I2C_BUS`。原接线示例使用总线 1，`BATT_I2C_ADDR` 为 0。
3. 写入并重启，核对所选电池的读数。下图使用第二块电池，因此参数以 `BATT2_` 开头。

![第二块电池的 I²C 总线和地址示例](image/配置指南（AP）/1787801050136.png)

## 检查读数

- **找不到 CAN 节点**　检查红灯是否常亮，核对 CANH、CANL、驱动编号和协议。
- **有节点但无电压**　确认当前查看的电池与设置的监测实例一致，并检查写入后是否重启。
- **电流几乎不变**　保持电机停转，开启一台由 P2 供电的外设，观察整机电流变化。电压明显偏离实测值时先断电检查。

参数名称和选项可查阅 [ArduPilot 参数表](https://ardupilot.org/plane/docs/parameters.html)。
