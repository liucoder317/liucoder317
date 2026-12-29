<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="liucoder317 · 嵌入式软件工程师（电机控制与具身机器人关节伺服），深圳，3 年机器人关节及工业伺服/步进驱动器研发背景。STM32G431 电流环 14 点片内扫频带宽 604.2 Hz，相位裕度 83.9°。" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://liucoder317.github.io/"><b>🌐 在线工程作品集（含波形与排障案例）</b></a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo">foc-joint-servo</a> ·
  <a href="https://github.com/liucoder317/can-motion-hub">can-motion-hub</a> ·
  <a href="https://liucoder317.github.io/demos/foc-svpwm-timing-lab.html">FOC 时序交互台</a> ·
  <a href="https://liucoder317.github.io/demos/can-3board-review.html">三板 3D 拓扑评审</a>
</p>

![liucoder317 核心工程实测速览](assets/kpi-strip.svg)

> [!IMPORTANT]
> **工程画像**：**3 年机器人关节及工业伺服/步进驱动器量产研发**（深圳，STM32 / C / FreeRTOS）。擅长将**手写底层实时控制算法**（20 kHz FOC / 参数辨识 / 齿槽抑振）与**多轴实时总线安全架构**（FreeRTOS 调度 / CAN 高负载急停 / 跨板互锁）用仪器数据与自动化单测做实闭环。

---

## 核心公开工程（单轴算法深水区 × 多轴系统安全架构）

### 1. [foc-joint-servo](https://github.com/liucoder317/foc-joint-servo) · 具身机器人单关节 PMSM 伺服驱动器

<img src="assets/badge-arch.svg" alt="架构规划" height="19" valign="middle"> 脱离 ST MCSDK 在 `STM32G431` 上手写 **`20 kHz 裸机电流环 + 1 kHz 速度/位置三环 FOC`**；控制律、状态机与 CAN 协议零 HAL 解耦，主机端 **325/325 项 GCC Mock 单测 + Cppcheck 零告警 + Keil 0E/0W**。

<img src="assets/badge-risk.svg" alt="风险收敛" height="19" valign="middle"> 以 **`指令电流死区前馈`** 消除过零负阻自激、实测 R/L 与离散模型重整定 PI；整圈辨识 256 点 **`齿槽/库仑摩擦前馈`** 回填 Flash；反汇编清理热点迁入 **`CCMRAM`** 稳定 20 kHz 节拍。

<img src="assets/badge-res.svg" alt="量化验收" height="19" valign="middle"> 24 V 台架实测电流环带宽 **604.2 Hz（PM 83.9°）**、+1 A 超调 **12.58% → 3.47%**、速度周期 RMS 降 **71.55% / 74.67%**、BEMF Kt **0.028368 N·m/A（R² = 0.9999992）**、CAN 200 Hz 20 轮误差 **≤ 0.010 rad（0 丢帧）**。

🔗 [查看仓库](https://github.com/liucoder317/foc-joint-servo) · [完整台架日志](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md) · [FOC 时序实验台](https://liucoder317.github.io/demos/foc-svpwm-timing-lab.html) · [3D 装机评审](https://liucoder317.github.io/demos/foc-joint-review.html)

---

### 2. [can-motion-hub](https://github.com/liucoder317/can-motion-hub) · 异构多轴 CAN 运动控制与安全联锁中枢

<img src="assets/badge-arch.svg" alt="架构规划" height="19" valign="middle"> `STM32G0B1`（**`FreeRTOS 三任务`**）主站统一编排旋转 FOC 关节（`G431`）与隔离 **`闭环步进滑台`**（`F405`），双仓逐字节共用 `common/can_proto/` 协议与精简六态机；**9 套主机单测 + Cppcheck 零告警 + 双板 0W**。

<img src="assets/badge-risk.svg" alt="风险收敛" height="19" valign="middle"> **`FDCAN TX Queue`** 为 `0x000` 急停广播预留专用发送槽；引入单调故障代次 `fault_gen` 与极短临界区**防 ABA 误启动**，急停恢复落实两步解锁；全网支持单节点断电双向互锁与主站停跳独立停机。

<img src="assets/badge-res.svg" alt="量化验收" height="19" valign="middle"> 三板 **75～80% 高负载 100/100 轮双轴功能急停 ≤ 400.2 / 380.2 µs**（≤ 1 ms，0 错帧 0 跳号）；同步实采 G431 **399 万拍全 ISR 峰值 28.08 µs（0 超时）**；主站掉电冷重启 **6 ms** 内同步全网锁存不自启。

🔗 [查看仓库](https://github.com/liucoder317/can-motion-hub) · [三板实测日志](https://github.com/liucoder317/can-motion-hub/blob/main/docs/test-log.md) · [三板 3D 拓扑评审](https://liucoder317.github.io/demos/can-3board-review.html)

---

## 量产工程背景与核心能力栈

<img src="assets/badge-work.svg" alt="量产履历" height="19" valign="middle"> **3 年机器人关节及工业伺服/步进驱动器研发**：独立负责故障保护状态机、磁编码器零位校准与总线状态字映射；借助示波器与逻辑分析仪消除开关毛刺误报、排查高速失步与限位反接；参与 **`CANopen（CiA 402）`** / **`EtherCAT`** 主从联调与试产 **`EOL 自检门禁`** 导入。

| 能力维度 | 核心技术关键词（均对应源码、台架日志或量产经验） |
| --- | --- |
| **电机与运控** | 手写有感三环 FOC（Clarke / Park / SVPWM）、R/L/死区辨识、齿槽谐波前馈、片内 FRA 扫频建模、闭环步进 |
| **MCU 与实时** | `STM32（G4 / F4 / G0 / F1）`、20 kHz 裸机快环中断、`FreeRTOS` 确定性调度、零 HAL 分层、`CCMRAM` 与栈深审计 |
| **工业总线与安全** | `Classic CAN 500 kbps` 高负载急停抢占、跨节点双向互锁、防 ABA 状态机、`CANopen / EtherCAT` 主从联调 |
| **排障与工程化** | 示波器 / 逻辑分析仪波形根因定位（[查看 4 个实机排障案例 →](https://liucoder317.github.io/#cases)）、GCC Mock 单测、Cppcheck、Python 复算、EOL 产测 |
