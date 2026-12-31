<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-v2-dark.svg">
    <img alt="liucoder317 · 嵌入式软件工程师（电机控制与具身机器人关节伺服），深圳，3 年量产电驱研发。STM32G431 电流环 14 点片内扫频带宽 604.2 Hz，相位裕度 83.9°。" src="assets/header-v2-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://liucoder317.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-portfolio-dark.svg"><img src="assets/nav-portfolio-light.svg" alt="工程作品集 · 波形与排障" width="23.5%"></picture></a>
  <a href="https://github.com/liucoder317/foc-joint-servo"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-foc-dark.svg"><img src="assets/nav-foc-light.svg" alt="单关节 FOC 伺服仓库" width="23.5%"></picture></a>
  <a href="https://github.com/liucoder317/can-motion-hub"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-can-dark.svg"><img src="assets/nav-can-light.svg" alt="多轴 CAN 中枢仓库" width="23.5%"></picture></a>
  <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-log-dark.svg"><img src="assets/nav-log-light.svg" alt="台架原始实测日志" width="23.5%"></picture></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-v2-dark.svg">
    <img alt="liucoder317 核心工程实测速览：3 年量产电驱研发、604.2 Hz FOC 带宽、28.08 µs 399 万拍零超时、≤ 400.2 µs 高负载双轴急停。" src="assets/kpi-v2-light.svg" width="100%">
  </picture>
</p>

## 核心公开工程

<p align="center">
  <a href="https://github.com/liucoder317/foc-joint-servo"><img src="assets/card-foc.svg" alt="foc-joint-servo · 单关节 FOC 伺服驱动器" width="49%"></a>
  <a href="https://github.com/liucoder317/can-motion-hub"><img src="assets/card-can.svg" alt="can-motion-hub · 异构多轴 CAN 安全中枢" width="49%"></a>
</p>

<table>
<tr>
<td width="50%" valign="top">

**[`foc-joint-servo`](https://github.com/liucoder317/foc-joint-servo)** · 单关节算法与硬实时深水区 [![Host CI](https://github.com/liucoder317/foc-joint-servo/actions/workflows/ci.yml/badge.svg)](https://github.com/liucoder317/foc-joint-servo/actions/workflows/ci.yml)

<img src="assets/badge-arch.svg" alt="架构规划" height="18" valign="middle"> 脱离 ST MCSDK 在 `STM32G431` 手写 **20 kHz 裸机电流环 + 1 kHz 速位三环 FOC**；算法、状态机与 CAN 协议零 HAL 解耦，主机 **325/325 单测 + Cppcheck 0W**。<br><br>
<img src="assets/badge-risk.svg" alt="风险收敛" height="18" valign="middle"> 指令电流死区前馈消除过零自激，256 点齿槽/摩擦谐波表回填 Flash；反汇编清热点迁入 **CCMRAM** 稳住 20 kHz 节拍。<br><br>
<img src="assets/badge-res.svg" alt="量化验收" height="18" valign="middle"> 电流环 **604.2 Hz（PM 83.9°）**、阶跃超调 **12.58% → 3.47%**、速度周期 RMS 降 **71.55% / 74.67%**、BEMF Kt **0.028368 N·m/A（R² = 0.9999992）**、CAN 20 轮误差 **≤ 0.010 rad**。<br><br>
[查看仓库](https://github.com/liucoder317/foc-joint-servo) · [台架日志](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md) · [时序实验台](https://liucoder317.github.io/demos/foc-svpwm-timing-lab.html) · [3D 装机示意](https://liucoder317.github.io/demos/foc-joint-review.html)

</td>
<td width="50%" valign="top">

**[`can-motion-hub`](https://github.com/liucoder317/can-motion-hub)** · 多轴实时总线与安全联锁架构 [![Host CI](https://github.com/liucoder317/can-motion-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/liucoder317/can-motion-hub/actions/workflows/ci.yml)

<img src="assets/badge-arch.svg" alt="架构规划" height="18" valign="middle"> `STM32G0B1`（**FreeRTOS 三任务**）主站编排旋转 FOC（`G431`）与隔离 **闭环步进**（`F405`），双仓逐字节共用 `common/can_proto/` 协议与精简六态机；**9 套主机单测 + 双板 0W**。<br><br>
<img src="assets/badge-risk.svg" alt="风险收敛" height="18" valign="middle"> `FDCAN TX Queue` 给 `0x000` 急停留专用槽；极短关中断临界区绑定单调故障代次 `fault_gen` **防 ABA 误启**，急停恢复落实两步解锁。<br><br>
<img src="assets/badge-res.svg" alt="量化验收" height="18" valign="middle"> **75～80% 高负载 100/100 轮双轴急停 ≤ 400.2 / 380.2 µs**（0 错帧），同期 G431 **399 万拍全 ISR ≤ 28.08 µs**；断电双向互锁，主站冷重启 **6 ms** 同步锁存不自启。<br><br>
[查看仓库](https://github.com/liucoder317/can-motion-hub) · [真机联动 GIF](https://github.com/liucoder317/can-motion-hub/blob/main/docs/assets/can_3board_demo_preview.gif) · [三板压测日志](https://github.com/liucoder317/can-motion-hub/blob/main/docs/test-log.md) · [共享协议](https://github.com/liucoder317/can-motion-hub/blob/main/docs/can_bus_protocol_v1.md)

</td>
</tr>
</table>

## 四个代表性实机工程实践

<table>
<tr>
<td width="50%" valign="top">

**1. 死区负阻自激根因定位与参数辨识建模**

初版按实测相电流判向做死区补偿在过零区引入负阻导致零点自激，按手册电感整定阶跃超调达 **12.58%**。改用**指令电流死区前馈**并经 8 点 I-V 与阶跃积分辨识实板 R/L 重算 PI，超调压至 **3.47%**（上升 **0.55 ms**），14 点片内扫频与分段 ZOH 模型幅值 RMSE 仅 **0.17 dB**。

[电流阶跃图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_step_dt_comp.svg) · [片内扫频伯德图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_current_bode.svg)

</td>
<td width="50%" valign="top">

**2. 反汇编查快环热点迁入 CCMRAM 压时延**

接入 1 kHz 速度环后快环写 PWM 峰值涨至 **15.75 µs**。查 `.map` 与反汇编剔除 64 位软除法及标准库三角函数 Flash 跨区跳转，改用多项式同算正余弦并将快环与硬件故障中断迁入零等待 **CCMRAM**；三环 + CAN 峰值压回 **14.51 µs**，三板联调 **399 万拍全 ISR 峰值 28.08 µs（0 超时）**。

[399 万拍与急停预算图](https://github.com/liucoder317/can-motion-hub/blob/main/docs/assets/03_estop_and_isr_benchmarks.png) · [实时架构说明](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/architecture.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**3. 256 点齿槽/摩擦前馈与高刚度 40 Hz 抑振**

定位高刚度下两端 40 Hz 振荡源（穿越逼近测速低通相移峰）经四轮整定消除后，进一步整圈辨识库仑摩擦与 **256 点 1～48 阶齿槽谐波表**回填 Flash；A/B 实测速度周期 RMS 降 **71.55% / 74.67%**，CAN 200 Hz 20 轮往返误差 **≤ 0.010 rad（0 丢帧）**。

[齿槽 A/B 抑振图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_cogging_ab_pos.svg) · [摆臂 Kt 拟合图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_kt_swing_fit.svg) · [20 轮定位误差图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m5_pos_repeat_20cycles.svg)

</td>
<td width="50%" valign="top">

**4. 高负载急停硬抢占与防 ABA 跨板联锁**

针对拔线滞留旧帧与清故障瞬间旧使能并发风险，在从站落 `FDCAN TX Queue` + 独立急停槽 + 单调顺序戳，主站以极短临界区绑定单调故障代次 `fault_gen` 并强制两步解锁。75～80% 负载 100/100 轮双轴急停 **≤ 400.2 / 380.2 µs**，冷重启 **6 ms** 同步锁存不自启。

[真机急停联动 GIF](https://github.com/liucoder317/can-motion-hub/blob/main/docs/assets/can_3board_demo_preview.gif) · [实拍三板台架](https://github.com/liucoder317/can-motion-hub/blob/main/docs/assets/can_3board_bench_real_1080p.jpg) · [精简 CiA 402 六态机](https://github.com/liucoder317/can-motion-hub/blob/main/docs/assets/04_cia402_safety_state_machine.png)

</td>
</tr>
</table>

## 工程路线与验证边界

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-v2-dark.svg">
    <img alt="双仓台架验证与演进路线：M1 至三板 100 轮急停 6 大里程碑已实测收官，v2.0 推进 MIT 阻抗与独立计量核校。" src="assets/roadmap-v2-light.svg" width="100%">
  </picture>
</p>

- **已实测交付**：单关节 24 V 裸轴三环 FOC、片内扫频、齿槽前馈、BEMF/摆臂双法 Kt 标定与 325 项主机单测；三板 75～80% 高负载 100 轮双轴急停、399 万拍零超时与双向断电跨板互锁。
- **实测口径与后续深化**：运动与 CAN 闭环为 24 V 裸轴自持编码器读数；总线急停属功能级停机（非 SIL/PL STO），三板共 24 V 分线器按共参考地（1.3 Ω）口径记录；Kt 跨法差（`-4.47%～-6.03%`）独立表计核校、MIT 阻抗、大惯量带载与限能夹具受控 Bus-Off 列入 v2.0。

## 核心技术栈与量产背景

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-v2-dark.svg">
    <img alt="核心技术栈与工程验证矩阵：电机控制与辨识建模、MCU 硬实时与工业总线、量产排障与工程化门禁。" src="assets/stack-v2-light.svg" width="100%">
  </picture>
</p>

<img src="assets/badge-work.svg" alt="量产履历" height="18" valign="middle"> **3 年工业与机器人电驱量产研发（深圳 · STM32 / C / FreeRTOS）**：独立负责故障保护报警状态机、磁编码器零位校准与总线状态字映射；具备示波器/逻辑分析仪功率毛刺与失步排障、`CANopen（CiA 402）/ EtherCAT` 主从联调及试产 `EOL` 自检导入经验。详见 [在线工程作品集 →](https://liucoder317.github.io/)
