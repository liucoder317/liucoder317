<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="liucoder317 · 嵌入式软件工程师（电机控制与具身机器人关节伺服），深圳，3 年机器人关节及工业伺服/步进驱动器研发背景。STM32G431 电流环 14 点片内扫频带宽 604.2 Hz，相位裕度 83.9°。" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://liucoder317.github.io/">工程作品集站点</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo">foc-joint-servo</a> ·
  <a href="https://github.com/liucoder317/can-motion-hub">can-motion-hub</a> ·
  <a href="https://liucoder317.github.io/demos/foc-svpwm-timing-lab.html">FOC 时序交互台</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md">FOC 实测日志</a> ·
  <a href="https://github.com/liucoder317/can-motion-hub/blob/main/docs/test-log.md">三板 CAN 日志</a>
</p>

## 核心实测摘要

| 指标 | 实测结果 | 工况与边界 |
| --- | --- | --- |
| 电流环带宽 | **604.2 Hz** / PM **83.9°** | 24 V 锁轴 14 点片内扫频（分段 ZOH 模型 636.0 Hz，RMSE 0.17 dB） |
| 电流阶跃 | 超调 **3.47%** / 上升 **0.55 ms** | +1 A 阶跃，死区前馈 + 实测 R/L 后从 12.58% 降到 3.47% |
| 中断与快环 | 全 ISR **max 28.08 µs** / 快环 **14.51 µs** | PB9 399 万拍 0 超时（`< 50 µs`）；TRGO2→CCR 余量 `8.69 µs` |
| 高负载急停 | G431 **400.2 µs** / F405 **380.2 µs** | 三板 75～80% 负载 100/100 轮（`≤ 1 ms`，0 错帧 0 跳号） |

## 公开工程

### [foc-joint-servo](https://github.com/liucoder317/foc-joint-servo) · 具身机器人单关节 PMSM 伺服驱动器（v1.0 已实测）

- **定位与架构**：面向单关节伺服原型的 `STM32G431` 手写纯 C 固件（不依赖 ST MCSDK），20 kHz 裸机电流环 + 1 kHz 速度/位置串级闭环，算法与协议层与外设解耦，主机端 `138/138` GCC 单测 + Cppcheck 零告警。
- **风险收敛与实测**：指令电流死区前馈消除过零自激，实测参数重算 PI 将 +1 A 超调压至 **3.47%**；快环迁入 CCMRAM 压缩耗时；24 V 裸轴 CAN 500 kbps / 200 Hz 20 轮往返误差 **≤ 0.010 rad**（自身编码器反馈，0 丢帧）。
- **边界与入口**：当前为 24 V 裸轴空载实测，带载惯量与 v2.0 双法 Kt 标定 / MIT 阻抗待测；[完整日志](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md) · [FOC 时序交互台](https://liucoder317.github.io/demos/foc-svpwm-timing-lab.html) · [3D 装机模型（方案示意）](https://liucoder317.github.io/demos/foc-joint-review.html)。

### [can-motion-hub](https://github.com/liucoder317/can-motion-hub) · 异构多轴 CAN 运动控制与安全联锁中枢（三板联调已实测）

- **定位与架构**：`STM32G0B1`（FreeRTOS 三任务）主站统一调度旋转关节伺服（`G431`）与隔离闭环步进滑台（`F405`），两仓逐字节共用 `common/can_proto/` 协议与精简六态机；9 套主机 C 测试、Cppcheck 23 单元与双板 Keil `0E/0W` 全过。
- **风险收敛与实测**：发送槽给 `0x000` 急停留专用位并配合 `fault_gen` 与 `rx_order_seq` 杜绝残留使能误启；75～80% 负载 100/100 轮双轴急停 `≤ 400.2 / 380.2 µs`；双向断电跨板锁存、主站停跳独立 `0x0C` 与冷重启 `6 ms` 同步锁存全过。
- **边界与入口**：功能级急停（非 SIL/PL STO），三板共 24 V 分线器按共参考地（`1.3 Ω`）记录，受控 Bus-Off 短接延后至限能夹具；[三板日志](https://github.com/liucoder317/can-motion-hub/blob/main/docs/test-log.md) · [3D 拓扑模型（方案示意）](https://liucoder317.github.io/demos/can-3board-review.html)。

## 排障案例与工业背景

- **4 个实机排障案例**：死区负阻自激、反汇编查热点迁 CCMRAM、42EM64 齿槽与 40 Hz 振荡、FDCAN 拔线残留旧帧与防 ABA 误启动，详见 [工程作品集 · 实机排障案例](https://liucoder317.github.io/#cases)。
- **工业背景（3 年）**：深圳，3 年机器人关节及工业伺服/步进驱动器研发（STM32 / C / FreeRTOS）；独立负责故障保护与报警状态机、磁编码器零位校准与总线状态字映射，参与功率级毛刺/失步排障、CANopen（CiA 402）/ EtherCAT 联调及试产 EOL 自检导入。
- **常用工具**：C11、Keil MDK、CubeMX、GCC 单测、Cppcheck、Python 复算绘图、逻辑分析仪、示波器、PCAN-USB 与 VOFA+。
