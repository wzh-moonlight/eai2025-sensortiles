# eai2025-sensortiles
本项目是一个基于Sensortile.box进行数据采集和相关模型训练的项目。通过本项目中的设计，可以实现对updown、leftright、wave这三种姿势的准确判断。通过在 Sensortile.box 上部署模型，可以在设备本地进行数据处理和决策，而不必将所有数据发送到云端。这使得系统可以更快速地响应实时数据，减少延迟，提高处理效率。
## 传感器和目标部署设备
采集数据为accX[mg]	accY[mg]	accZ[mg]，所使用的传感器为LSM6DSOX。
