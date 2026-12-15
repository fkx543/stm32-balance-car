# STM32 + FreeRTOS 双轮自平衡小车

![STM32F103](https://img.shields.io/badge/STM32F103-C8T6-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-6C4AB6?style=flat-square)
![Keil MDK](https://img.shields.io/badge/Keil%20MDK-5-1B4D8C?style=flat-square)
[![Release](https://img.shields.io/github/v/release/fkx543/stm32-balance-car?style=flat-square)](https://github.com/fkx543/stm32-balance-car/releases)

基于 STM32F103C8T6 的双轮自平衡小车实时控制系统，使用 HAL 库 + FreeRTOS 实现。

## 主要功能

- **三环串级 PID**：平衡环 PD、速度环 PI、转向环 PD，完成参数整定并抑制抖动与超调；
- **姿态感知**：MPU6050 内置 DMP，6 轴姿态融合，姿态更新率 200 Hz；
- **实时任务调度**：FreeRTOS 抢占式多任务，最高优先级任务周期 5 ms（200 Hz），使用任务通知 / 信号量同步；
- **电机驱动**：TIM3 四路硬件 PWM + L298N 驱动；
- **蓝牙遥控**：DMA + 串口 IDLE 中断接收蓝牙数据；
- **超声波避障 / 跟随**：一阶低通滤波处理测距，误差 ≤ 3%，有效范围 20–500 mm；
- **安全保护**：倾角超限、蓝牙失联、电机堵转三重保护，OLED 状态显示。

## 目录结构

```text
stm32-balance-car/
├─ 32.ioc                     # STM32CubeMX 工程配置
├─ .mxproject
├─ Src/                       # 应用源码（CAR_APP 下为控制、姿态、OLED、蓝牙等模块）
├─ Inc/                       # 头文件
├─ Drivers/                   # CubeMX 生成的 CMSIS / STM32F1xx HAL（仅保留必要部分）
├─ Middlewares/Third_Party/   # FreeRTOS
└─ MDK-ARM/                   # Keil MDK 工程文件
```

## 编译运行

1. 使用 Keil MDK 5 打开 `MDK-ARM/32.uvprojx`，编译并下载到 STM32F103C8T6 开发板；
2. 如提示 HAL / CMSIS 版本不一致，可用 STM32CubeMX 打开 `32.ioc` 重新生成 `Drivers/` 与 `Middlewares/`（生成前备份 `Src/CAR_APP` 等用户代码）；
3. 上电后小车自动进入平衡控制，可通过蓝牙发送指令进行遥控 / 切换避障模式。

## 说明

- 本项目基于 HFbalancecar 开源资料包（立创开源平台）移植修改，用于个人学习与课程实践；公开发布前请保留原作者署名并确认原项目的开源许可。
- 原开源工程参考：<https://oshwhub.com/fsxqn/banlancecar_copy>
- 代码中的故障保护阈值、PID 参数需根据电机型号与车体结构重新整定。