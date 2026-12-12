<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="liucoder317 · 电机控制 / 嵌入式软件工程师。求职中。STM32G431 纯 C 手写 FOC，电流环闭环带宽 604 Hz 台架实测。" src="assets/header-light.svg" width="100%">
</picture>

<p align="center"><b>STM32G431 纯 C FOC</b> · 24 V 锁轴电流环实测 604 Hz · 速度环开发中 · <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md">实测日志</a></p>

<p align="center">
  <a href="https://liucoder317.github.io"><img alt="作品集 liucoder317.github.io" src="https://img.shields.io/badge/%E4%BD%9C%E5%93%81%E9%9B%86-liucoder317.github.io-2E7479?style=flat-square&logo=githubpages&logoColor=white&labelColor=1F2328"></a>
  <a href="https://github.com/liucoder317/foc-joint-servo"><img alt="项目 foc-joint-servo" src="https://img.shields.io/badge/%E9%A1%B9%E7%9B%AE-foc--joint--servo-3B6FA8?style=flat-square&logo=github&logoColor=white&labelColor=1F2328"></a>
  <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md"><img alt="测试日志" src="https://img.shields.io/badge/%E6%B5%8B%E8%AF%95%E6%97%A5%E5%BF%97-test--log.md-A65E0A?style=flat-square&logo=markdown&logoColor=white&labelColor=1F2328"></a>
</p>

<!-- 填好后取消注释：
<p align="center">联系：<a href="mailto:your_email@example.com">your_email@example.com</a> · 所在城市</p>
-->

#### 台架实测 · 24 V 锁轴

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-dark.svg">
  <img alt="台架实测：电流环带宽 604 Hz；1 A 阶跃超调 12.6% 降到 3.5%；快环耗时 17.2 µs 降到 7.95 µs（阶跃测试），全工况峰值 9.92 µs；+6 A 硬件过流封波" src="assets/kpi-light.svg" width="100%">
</picture>

#### 项目 · [foc-joint-servo](https://github.com/liucoder317/foc-joint-servo)

STM32G431 驱动 42EM64 永磁同步电机（24 V，4 对极），做一个能通过 CAN 接收指令的单关节伺服驱动器。FOC 算法、保护状态机和 CAN 协议库都用纯 C 编写，不依赖 HAL 的部分可以在电脑上跑单元测试。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-dark.svg">
  <img alt="里程碑：M0 到 M3 已完成，M4 有感速度环进行中，M5 位置环和 CAN、M6 扩展计划中" src="assets/roadmap-light.svg" width="100%">
</picture>

<table>
<tr>
<td valign="top" width="58%">

**调试记录**

- **死区补偿引起零点自激**：按实测电流判断补偿方向，在过零处形成约 -3.7 Ω 负阻。改为指令电流前馈，零点稳态 ±0.01 A。
- **快环 17.2 µs → 7.95 µs（阶跃测试）**：中断里直接读写寄存器，限幅去掉 `hypotf`，快环放进 CCMRAM。开死区补偿和扫频时峰值 9.92 µs，在 10 µs 预算内；主栈峰值 808 B / 2 KB。
- **片内测伯德图**：快环里注入 14 个频点做正交解调，不用外部频响仪，实测 604 Hz，与模型偏差 -5.7%。

只在电脑上验证、还没上板：CAN 帧编解码和 CiA 402 状态机。

</td>
<td valign="top" width="42%">

**技术栈**

<img alt="C11" src="https://img.shields.io/badge/C11-00599C?style=flat-square&logo=c&logoColor=white"> <img alt="STM32G4" src="https://img.shields.io/badge/STM32G4-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white"> <img alt="FOC" src="https://img.shields.io/badge/FOC-2E7479?style=flat-square"> <img alt="Classic CAN" src="https://img.shields.io/badge/Classic%20CAN-3B6FA8?style=flat-square">

<img alt="Keil MDK" src="https://img.shields.io/badge/Keil%20MDK-1F2328?style=flat-square&logo=arm&logoColor=white"> <img alt="STM32CubeMX" src="https://img.shields.io/badge/STM32CubeMX-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white"> <img alt="GCC 单测" src="https://img.shields.io/badge/GCC%20%E5%8D%95%E6%B5%8B-A42E2B?style=flat-square&logo=gnu&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">

外设：TIM1 互补 PWM · ADC 注入组 · 片内运放 · 比较器 + DAC 过流 · ABZ / SPI 编码器 · UART

仪器：逻辑分析仪 · PCAN-USB · 可调限流电源

</td>
</tr>
</table>

<!-- 新项目公开后按此格式追加：
#### 项目 · [项目名](https://github.com/liucoder317/仓库名)
一句话说明功能和实测指标。
-->
