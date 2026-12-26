# P2 分电板配置指南（ArduPilot）
## 飞控参数配置
### 启用电压电流检测(CAN)

<div style="background-color: #ffcccc; color: red; margin: 10px 0; padding: 15px;border: 1px solid #ebccd1; border-radius: 20px ;">
  <strong>注意： 短接S2焊盘需修改</strong><br>
</div>

<div style="background-color: #ffcccc; color: red; margin: 10px 0; padding: 15px;border: 1px solid #ebccd1; border-radius: 20px ;">
  <strong>注意： 电流计仅支持经典 CAN，不支持 CAN FD 模式</strong><br>
</div>

要启用 P2 分电板的电压、电流检测，请将飞控连接至 Mission Planner，打开全部参数表。按分电板实际接入的 CAN 接口选择对应的驱动参数，写入设置后重启飞控。

![1787474019634](image/配置指南（AP）/1787474019634.png)

![1787474060717](image/配置指南（AP）/1787474060717.png)

![1787474176551](image/配置指南（AP）/1787474176551.png)

```
CAN_P1_DRIVER=1 (接CAN总线1)
CAN_P2_DRIVER=1 (接CAN总线2)
BATTx_MONITOR=8 (DroneCAN-BatteryInfo)
BATTx_OPTIONS=1
```
### 启用电压电流检测(IIC)

<div style="background-color: #ffcccc; color: red; margin: 10px 0; padding: 15px;border: 1px solid #ebccd1; border-radius: 20px ;">
  <strong>注意： 未短接S2焊盘需修改</strong><br>
</div>

![1787800960796](image/配置指南（AP）/1787800960796.png)

<div style="background-color: #ffcccc; color: red; margin: 10px 0; padding: 15px;border: 1px solid #ebccd1; border-radius: 20px ;">
  <strong>注意： 需将”BATTx_MONITOR=21“设置写入飞控后重启才可修改下面参数</strong><br>
</div>

![1787801050136](image/配置指南（AP）/1787801050136.png)



```
BATTx_MONITOR=21 (INA22X-BatteryInfo)
BATT _I2C_BUS=1
BATT_I2C_ADDR=0
```

## 分电板参数配置
### 电池参数配置


P2 支持 4–6S 电池，电流计默认按 6S 配置。使用 4S 或 5S 电池时，将分电板的 `BATT_SERIAL_NUM` 分别设为 `4` 或 `5`。

1. 将控制器连接至 MissionPlanner 地面站。
2. 进入配置 > 可选硬件 > Dronecan/UAVCAN 设置界面。
3. 点击“mavlink-can1”，找到设备信息栏。
4. 点击[menu]，再点击paramters,将显示出电流计的参数列表
可更改的参数如下：
```
BATT_SERIAL_NUM 电池串数
BATT_CAPACITY 电池容量，单位：mAh

```

![1787802849446](image/配置指南（AP）/1787802849446.png)

1. 找到需修改的参数并设置，修改参数点击写入参数，即完成配置。

![1787802938943](image/配置指南（AP）/1787802938943.png)