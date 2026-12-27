# P1 接入 ArduPilot

先核对[焊盘和接线](使用说明.md)。根据 S2 的状态选择一种通信方式。

## 飞控参数配置

### DroneCAN 接入
<div class="product-note">
  <strong>S2 短接时，使用 DroneCAN 接口。</strong><br>
</div>

<div class="product-note">
  <strong>注意： 电流计仅支持经典 CAN，不支持 CAN FD 模式</strong><br>
</div>

* 启用电压电流检测需配置 P1分电板相关的控制器参数。将控制器连接至MissionPlanner地面站，在全部参数表中设置以下参数，写入后重启控制器：

![1787474019634](image/配置指南（AP）/1787474019634.png)

![1787474060717](image/配置指南（AP）/1787474060717.png)

![1787474176551](image/配置指南（AP）/1787474176551.png)

```
CAN_P1_DRIVER=1 (接CAN总线1)
CAN_P2_DRIVER=1 (接CAN总线2)
BATTx_MONITOR=8 (DroneCAN-BatteryInfo)
BATTx_OPTIONS=1
```
### I²C 接入

<div class="product-note">
  <strong>S2 断开时，使用 I²C 接口。</strong><br>
</div>

![1787800960796](image/配置指南（AP）/1787800960796.png)

<div class="product-note">
  <strong>先写入 BATTx_MONITOR = 21 并重启飞控，再设置总线和地址。</strong><br>
</div>

![1787801050136](image/配置指南（AP）/1787801050136.png)

```
BATTx_MONITOR=21 (INA22X-BatteryInfo)
BATT_I2C_BUS=1
BATT_I2C_ADDR=0
```

## 分电板参数配置
### 电池参数配置


电流计默认参数适合监测6S标压lipro电池，其他节数的电池需要修改参数，操作如下：

1. 将控制器连接至 MissionPlanner 地面站。
2. 进入配置 > 可选硬件 > Dronecan/UAVCAN 设置界面。
3. 点击“mavlink-can1”，找到设备信息栏。
4. 点击[menu]，再点击paramters,将显示出电流计的参数列表
可更改的参数如下：
```
BAT_SERIAL_NUM 电池节数
BATT_CAPACITY 电池容量，单位：mAh

```

![1787802827409](image/配置指南（AP）/1787802827409.png)


 找到需修改的参数并设置，修改参数点击写入参数，即完成配置。


![1787802974539](image/配置指南（AP）/1787802974539.png)
