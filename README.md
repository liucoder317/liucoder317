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

| 指标 | 实测结果 | 工况要点 |
| --- | --- | --- |
| 电流环带宽 | **604.2 Hz** / PM **83.9°** | 24 V 锁轴 14 点片内扫频；分段 ZOH 模型 636.0 Hz（RMSE 0.17 dB） |
| 电流阶跃 | 超调 **3.47%** / 上升 **0.55 ms** | +1 A 阶跃，死区前馈后从 12.58% 降到 3.47%（模型 RMSE 0.0184 A） |
| 中断脉宽 | 全 ISR **max 28.08 µs** | PB9 399 万拍 0 超时（`< 50 µs`）；快环 TRGO2→CCR **14.51 µs** |
| 位置重复性 | 误差 **≤ 0.010 rad** / 极差 **≤ 0.008 rad** | 24 V 裸轴，CAN 500 kbps / 200 Hz 连跑 20 轮，0 丢帧 |
| 高负载急停 | G431 **max 400.2 µs** / F405 **max 380.2 µs** | 三板 75～80% 负载 100/100 轮（`≤ 1 ms`，0 错帧 0 跳号） |

## 公开工程

### [foc-joint-servo](https://github.com/liucoder317/foc-joint-servo) · 单关节 PMSM 伺服驱动器（v1.0 已实测）

- **硬件与分层**：`STM32G431CBU6` + `FD6288T` + `42EM64` + `KTH7823`（SPI 启动绝对角 + 4096 CPR ABZ）+ `SIT1050T`；手写 FOC（没用 ST MCSDK），`foc/`、`servo/` 和 `can_proto/` 不直接碰芯片外设，电脑上就能跑单测。
- **已测完的部分**：24 V 裸轴完成 20 kHz 电流环、1 kHz 速度/位置串级闭环、500 kbps Classic CAN 和急停/拔线锁存 `0x0C`；电脑端 **138/138** 单元测试通过，Cppcheck 零告警。
- **未测项与链接**：带载惯量与 v2.0 摆臂双法 Kt 标定/MIT 阻抗待测；[完整实测日志](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md) · [3D 装机模型（方案示意）](https://liucoder317.github.io/demos/foc-joint-review.html)。

### [can-motion-hub](https://github.com/liucoder317/can-motion-hub) · 基于 FreeRTOS 的多轴 CAN 运动控制中枢（三板联调已实测）

- **硬件与分层**：`STM32G0B1`（FreeRTOS + `FDCAN1 TX Queue`）主站 + `G431` 伺服从站 + `F405`（`TMC2209` + `MT6701` + 板载隔离 CAN）步进从站，共用 `common/can_proto/` 纯 C 协议代码；9 套主机 C 测试、Cppcheck 23 编译单元与双板 Keil `0E/0W` 全通过。
- **已测完的部分**：三板同时通电联调通过（整线 `60.5 Ω`、F405 `B0505S 5.22 V`、60 s `310 fps` 静默零错帧、双轴 `610 fps` 联动、复触回零与 1000～5000 Hz 闭环误差 `±1～2 step`、堵转 `+187 WARN → +208 0x0A` 封波）；75～80% 负载 **100/100 轮**双轴急停 `G431 MOE=0 max 400.2 µs` / `F405 ENN↑ max 380.2 µs`（`PB9` 399 万拍 `max 28.08 µs`，0 错帧 0 跳号）；双向单节点断电/失联跨板急停、主站停跳双轴独立 `0x0C` + 冷重启 `6 ms` 同步锁存不自启及拔单端 `120 Ω` 短线容错全过。
- **未测项与链接**：配置 A 原厂无 `PB13` 飞线，三板共 24 V 分线器按共参考地（`1.3 Ω`）口径记录；限能夹具受控 Bus-Off 短接、1000 轮长尾与第 5 层机械停稳导出待深化；[三板实测日志](https://github.com/liucoder317/can-motion-hub/blob/main/docs/test-log.md) · [3D 拓扑模型（方案示意）](https://liucoder317.github.io/demos/can-3board-review.html)。

## 四个实机排障案例

1. **死区补偿引起零电流自激，辨识真实电感后重算 PI**：初版按实测相电流方向做死区补偿，在过零斜坡区相当于往电流环里串了约 `-3.7 Ω` 负电阻，给 0 A 时实际电流被拉偏到 `-0.17 A`；按手册 `80 µH` 算出来的 PI 超调也到了 `12.58%`。改成指令电流前馈，再通过 8 点 I-V 拟合和阶跃积分辨识实板参数（`R_eff = 0.317 Ω`、`V_dead = 0.29 V`、`L_eff ≈ 350 µH`）重算 PI 后，零点回到 `±0.01 A`，+1 A 阶跃超调降到 **3.47%**、上升 **0.55 ms**。[阶跃对标图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_step_dt_comp.svg) · [扫频伯德图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_current_bode.svg)
2. **看反汇编找出快环耗时大头，迁进 CCMRAM 压回时间**：接上速度环后，ADC 触发到写完三路 CCR 的峰值涨到 `15.75 µs`。看 `.map` 和反汇编找到 Flash 跨区跳转与 64 位软件除法，改用 Cody-Waite 多项式一次算出正余弦，再把快环核心函数和硬件故障中断迁进零等待的 CCMRAM。速度闭环峰值降到 **13.48 µs**，接上位置环和 CAN 200 Hz 后峰值 **14.51 µs**（`< 23.2 µs`）；双板高负载联调逻辑分析仪采 PB9 含慢环全 ISR 884,757 拍最大 **28.00 µs**（`< 50 µs`，0 超时）。
3. **解决 42EM64 齿槽卡滞和两端 40 Hz 振荡**：裸轴齿槽和静摩擦要吃掉 `0.22～0.25 A`，刚度低时冲过齿槽容易回弹，刚度拉高后环路穿越贴近 `35.66 Hz` 速度滤波相移区，行程两端会起 `40 Hz` 振荡。做了四轮速度 PI 和位置增益整定后消除，20 轮 CAN 往返误差落在 **0.008～0.010 rad**、极差 **≤ 0.008 rad**。[20 轮误差图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m5_pos_repeat_20cycles.svg)
4. **处理 FDCAN 拔线残留旧帧，防止急停后旧使能误启动**：拔线重插后，STM32G4 3 槽硬件发送 FIFO 会吐出 3 帧断线前的旧报文；查代码时也发现安全通道和普通队列缺全局顺序，主站清故障还有残留旧使能引起 ABA 误启动的风险。从站改用 TX Queue 给故障帧留槽，给 `0x000` 急停单独设接收槽并打单调顺序戳（`rx_order_seq`）；主站用单调故障代次（`fault_gen`）配合极短 PRIMASK 关中断临界区。复测拔线重连 2 s 未自动重启，双板高负载 30 轮急停和两步解锁都没出现误放行。

## 阶段进度与下一阶段

- **已实测｜`foc-joint-servo` M0～M5（v1.0）**：20 kHz 电流环、参数辨识与片内扫频、CCMRAM 优化、1 kHz 速度/位置闭环、500 kbps CAN、急停与拔线锁存、138 项单测。
- **已实测｜`can-motion-hub` M1～M2 三板联调**：G0B1 FreeRTOS + TX Queue 主站、F405 闭环步进从站与 G431 伺服三板通电联调通过；75～80% 负载 100/100 轮双轴急停 `G431 max 400.2 µs / F405 max 380.2 µs`（0 错帧 0 跳号）、跨节点断电/失联/主站停跳故障矩阵全过（受控 Bus-Off 短接延后至限能夹具）。
- **下一阶段｜`foc-joint-servo` v2.0（M3～M4）**：双向扫描 + 反电动势双法 Kt 标定（目标偏差 ≤ 5%）、Flash 齿槽/摩擦补偿表、ABZ-PLL 与 `0x211` 力矩域 MIT 阻抗控制。

## 工业背景与验证工具

- **研发背景**：3 年伺服与步进驱动器嵌入式软件研发经验（STM32 / C / FreeRTOS），独立负责故障保护与报警状态机、磁编码器接口与零位校准、串口和总线状态字映射；参与互补 PWM 与功率级保护验证、台架排障、CANopen / EtherCAT 主从站联调，以及试产和量产导入。
- **常用工具**：C11、Keil MDK（AC6 / ARMCC）、STM32CubeMX、MinGW GCC 单测、Cppcheck、Python 复算与绘图脚本、24 MHz 逻辑分析仪、PCAN-USB、VOFA+ 与限流电源。
