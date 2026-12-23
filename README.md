<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="liucoder317 · 嵌入式软件工程师（电机控制与机器人关节伺服），深圳，3 年伺服与步进驱动器研发背景。STM32G431 电流环 14 点片内扫频带宽 604.2 Hz，相位裕度 83.9°。" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://liucoder317.github.io/">工程作品集站点</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo">foc-joint-servo</a> ·
  <a href="https://github.com/liucoder317/can-motion-hub">can-motion-hub</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md">FOC 实测日志</a> ·
  <a href="https://github.com/liucoder317/can-motion-hub/blob/main/docs/test-log.md">双板 CAN 日志</a>
</p>

## 核心实测摘要

| 指标 | 实测结果 | 工况与测量口径 |
| --- | --- | --- |
| 电流环闭环带宽 | **604.2 Hz** / PM **83.9°** | 24 V 锁轴 14 点片内扫频；分段 ZOH 模型 636.0 Hz（幅值 RMSE 0.17 dB，相位 RMSE 2.04°） |
| +1 A 电流阶跃超调 | **3.47%**（上升 **0.55 ms**） | 指令电流死区前馈 + 实测 R/L 重算 PI（由 12.58% 降至此，模型 RMSE 0.0184 A） |
| 含慢环全 ISR 脉宽 | **max 28.00 µs**（P99 **25.96 µs**） | 逻辑分析仪采 PB9 884,757 拍（`< 50 µs`，0 超时）；快环 TRGO2 到写 CCR 峰值 **14.51 µs** |
| CAN 20 轮往返定位 | 误差 **≤ 0.010 rad**（第 2 遍 **0.008 rad**） | 24 V 裸轴，500 kbps / 200 Hz，两端极差 **≤ 0.008 rad**，自身编码器反馈，0 丢帧 |
| 双板高负载急停延迟 | **max 383.7 µs**（P50 **237.9 µs**） | G0B1 ↔ G431 75～80% 负载 30/30 轮（`≤ 1 ms`，入槽到 `MOE=0` 上界，0 错帧） |

## 公开工程

| 项目 | 硬件与分层 | 已实测进展与边界 |
| --- | --- | --- |
| [**foc-joint-servo**](https://github.com/liucoder317/foc-joint-servo) | `STM32G431CBU6` + `FD6288T` + `42EM64` + `KTH7823`（SPI + ABZ）+ `SIT1050T`；`foc/`、`servo/` 与 `can_proto/` 零 HAL 纯 C，非 MCSDK | **v1.0 24 V 裸轴验收完成**：20 kHz 电流环、1 kHz 速度/位置串级闭环、500 kbps CAN、急停与拔线锁存 `0x0C`；**138/138** 主机单测 + Cppcheck 0 告警；带载惯量与 v2.0 摆臂 Kt 标定/MIT 阻抗待测。[3D 装配评审（方案模型）](https://liucoder317.github.io/demos/foc-joint-review.html) |
| [**can-motion-hub**](https://github.com/liucoder317/can-motion-hub) | `STM32G0B1`（FreeRTOS + `FDCAN1 TX Queue`）+ `G431` 伺服从站 + `F405`（`TMC2209` + `MT6701` + 隔离 CAN）；共享 `common/can_proto/` | **G0B1 ↔ G431 双板高负载实测通过**：390,297 帧稳态零溢出、编码器故障跨板急停、主站重启 6 ms 同步锁存、75～80% 负载 30 轮急停 max 383.7 µs、**34/34** 主机单测；F405 既有步进闭环（20 mm / 6600 Hz）与早期隔离 CAN 双板（60.1 Ω）已验，新从站接入、三板联调及受控 Bus-Off 待完成。[3D 拓扑评审（方案模型）](https://liucoder317.github.io/demos/can-3board-review.html) |

## 四个实机排障案例

1. **死区补偿引发零电流自激，电感辨识后重算 PI**：初版按实测电流判向做死区补偿，在过零斜坡区向电流环引入约 `-3.7 Ω` 负电阻，导致零指令拉偏 `-0.17 A`；且按手册 `80 µH` 整定超调达 `12.58%`。改为指令电流前馈并通过 8 点 I-V 拟合与阶跃积分辨识实板参数（`R_eff = 0.317 Ω`、`V_dead = 0.29 V`、`L_eff ≈ 350 µH`）重算 PI 后，零点回到 `±0.01 A`，+1 A 阶跃超调降至 **3.47%**、上升 **0.55 ms**。[阶跃对标图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_step_dt_comp.svg) · [扫频伯德图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_current_bode.svg)
2. **反汇编定位快环耗时瓶颈，迁入 CCMRAM 守住预算**：接入速度环后，ADC 触发到写完三路 CCR 峰值涨至 `15.75 µs`。核对 `.map` 与反汇编定位到 Flash 跨区跳转与 64 位软件除法，改用 Cody-Waite 多项式单次同算正余弦并将快环核心函数和硬件 Break 中断迁入零等待 CCMRAM。速度闭环峰值降至 **13.48 µs**，接入位置环与 CAN 200 Hz 后峰值 **14.51 µs**（`< 23.2 µs`）；双板联调逻辑分析仪采 PB9 含慢环全 ISR 884,757 拍最大 **28.00 µs**（`< 50 µs`，0 超时）。
3. **42EM64 齿槽效应与 40 Hz 位置极限环四轮整定**：裸轴齿槽与静摩擦吃掉 `0.22～0.25 A`，低刚度时冲破齿槽后欠阻尼弹射，提高刚度后环路穿越贴近 `35.66 Hz` 速度滤波相移区，在行程两端激发 `40 Hz` 振荡。经四轮调整速度 PI 与位置增益后消除，20 轮 CAN 往返误差收敛至 **0.008～0.010 rad**、极差 **≤ 0.008 rad**。[20 轮误差图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m5_pos_repeat_20cycles.svg)
4. **FDCAN 硬件滞留旧帧、急停顺序戳与故障代次防误启动**：物理拔线重连后，STM32G4 3 槽硬件发送 FIFO 滞留并吐出 3 帧断线前旧帧；软件侧普通队列与安全通道缺少全局先后序，主站清故障还存在残留旧使能指令误启动的 ABA 风险。从站改用 TX Queue 为故障帧留槽，为 `0x000` 急停建独立接收槽并配单调顺序戳（`rx_order_seq`）；主站以单调故障代次（`fault_gen`）绑定极短 PRIMASK 临界区。实测拔线复通 2 s 未自动重启，双板高负载 30 轮急停与两步解锁 0 误放行。

## 阶段进度与下一阶段

| 阶段 | 状态 | 内容 |
| --- | --- | --- |
| `foc-joint-servo` M0～M5（v1.0） | 已实测 | 20 kHz 电流环、参数辨识与片内扫频、CCMRAM 优化、1 kHz 速度/位置闭环、500 kbps CAN、急停与拔线锁存、138 项单测 |
| `can-motion-hub` M1 双板联调 | 已实测 | G0B1 FreeRTOS + TX Queue 主站、39 万帧稳态、跨板急停与冷启动 6 ms 同步锁存、75～80% 负载 30 轮急停 max 383.7 µs、34 项单测 |
| `can-motion-hub` M2 三板接入 | 进行中 | F405 按共享协议净室编写并上板，三板通电联调、100～1000 轮双轴高负载急停分布、限能夹具受控 Bus-Off |
| `foc-joint-servo` v2.0 | 筹备中 | 双向扫描 + 反电动势双法 Kt 标定（目标偏差 ≤ 5%）、Flash 齿槽/摩擦补偿表、ABZ-PLL 与力矩域 MIT 阻抗控制 |

## 工业背景与验证工具

- **研发背景**：3 年伺服与步进驱动器嵌入式软件研发经验（STM32 / C / FreeRTOS），独立负责故障保护与报警状态机、磁编码器接口与零位校准、串口/总线状态字映射；参与互补 PWM 与功率级保护验证、台架排障、CANopen / EtherCAT 主从站联调及试产量产产测导入。
- **工程与采证工具**：C11、Keil MDK（AC6 / ARMCC）、STM32CubeMX、MinGW GCC 主机单测、Cppcheck、Python 数据复算与绘图脚本、24 MHz 逻辑分析仪、PCAN-USB、VOFA+ 与限流电源。
