### liucoder317 · 电机控制 / 嵌入式软件

从零手写 STM32 单关节 FOC 伺服驱动，不用 MCSDK。电流环已在 24 V 永磁同步电机上完成实测验收，目前在做速度环。正在找嵌入式软件或电机控制岗位。

作品集（调试案例、伯德图和测试数据）：**[liucoder317.github.io](https://liucoder317.github.io)**

<!-- 填好后取消注释：
联系：<a href="mailto:your_email@example.com">your_email@example.com</a> · 所在城市
-->

#### 项目：[foc-joint-servo](https://github.com/liucoder317/foc-joint-servo)

STM32G431 + 42EM64 永磁同步电机（24 V，4 对极）。FOC 算法、保护状态机和 CAN 协议库用纯 C 编写，不依赖 HAL 的部分可以在电脑上跑单元测试。

| 进度 | 内容 |
| --- | --- |
| 已完成 M0～M3 | 20 kHz 互补 PWM 和死区、ADC 同步采样、母线和两级过流保护、开环 VF、锁轴电流环 |
| 进行中 M4 | 有感速度环：编码器接线和方向已实测，编码器模块和旋转电流环代码已完成，待上板 |
| 计划 M5～M6 | 位置环、CiA 402 状态机、CAN 指令和超时保护 |

台架实测数据（24 V 锁轴）：

- 电流环闭环带宽 **604 Hz**，离散模型预测 641 Hz；相位裕度 84°。用片内注入 14 个频点测出，没有外部频响仪。
- 1 A 电流阶跃：死区补偿和重新整定后，超调从 12.6% 降到 **3.5%**，上升时间从 1.55 ms 降到 0.55 ms。
- 20 kHz 快环耗时从 17.2 µs 降到 **8.0 µs**；主栈峰值 808 B / 2 KB。
- 比较器 +6 A 硬件封波，软件 ±3 A 兜底，故障锁存。

只在电脑上验证、还没上板的部分：CAN 帧编解码和 CiA 402 状态机（单元测试通过）。

完整记录见 [测试日志](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md)。

#### 技术栈

- C11 · STM32G4 / F4 / F1 · Python（数据处理和画图）
- TIM1 互补 PWM · ADC 注入组 · 片内运放 · 比较器 + DAC 过流 · 正交编码器 · SPI 编码器 · Classic CAN · UART
- Keil MDK · STM32CubeMX · GCC 主机单测 · Cppcheck · Git · 逻辑分析仪 · PCAN-USB

<!-- 新项目公开后按此格式追加：
#### 项目：[项目名](https://github.com/liucoder317/仓库名)
一句话说明功能和实测指标。
-->
