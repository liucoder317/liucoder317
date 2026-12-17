<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="liucoder317 · 社招 · 深圳 · 电机驱动 FOC / 关节伺服 / 具身底层运控。STM32G431 纯 C 三环 FOC 与经典 CAN 500 kbps 已通过 24 V 裸轴台架验收。" src="assets/header-light.svg" width="100%">
</picture>

<p align="center"><b>社招 · 深圳 · 电机驱动 FOC / 关节伺服 / 具身底层运控</b></p>

<p align="center">
  <a href="https://liucoder317.github.io/">工程作品集站点</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo">项目一：单关节 FOC 伺服</a> ·
  <a href="https://github.com/liucoder317/can-motion-hub">项目二：多轴 CAN 运动中枢</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md">完整实测日志</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-dark.svg">
  <img alt="锁轴电流环带宽 604.2 Hz，20 轮 CAN 往返误差不超过 0.010 rad，三环加 CAN 快环峰值 14.51 µs，121 项主机单测全绿。" src="assets/kpi-light.svg" width="100%">
</picture>

## 核心公开工程

| 项目 | 硬件与架构 | 当前状态与硬核证据 |
| --- | --- | --- |
| [**foc-joint-servo**](https://github.com/liucoder317/foc-joint-servo) | `STM32G431CBU6`（170 MHz）+ `42EM64` PMSM + `KTH7823`（SPI/ABZ）+ `SIT1050T` 经典 CAN；零 HAL 纯 C 算法与协议库 | **台架实测（24 V 裸轴 v1.0 已收官）**：20 kHz 电流环（**604.2 Hz** / **83.9°**）+ 1 kHz 速度/位置串级闭环 + 500 kbps / 200 Hz 经典 CAN；连续 20 轮 `0 ↔ +12.566 rad` 往返稳态误差 **≤ 0.010 rad**、极差 **≤ 0.008 rad**、0 丢帧；拔线锁存 `0x0C` 零自动重启；**121/121** 主机单测 + AC6 **0 Error** |
| [**can-motion-hub**](https://github.com/liucoder317/can-motion-hub) | `STM32G0B1CBT6`（FreeRTOS 主站，`FDCAN1 TX Queue`）+ `STM32G431`（FOC 从站）+ `STM32F405`（真隔离步进从站）；与上仓共享 `common/can_proto/` | **已建仓 · 验证中**：G0B1 FreeRTOS + FDCAN1 TX Queue 基础工程已编译通过（AC6 **0 Error / 0 Warning**）；下一阶段台架验证 **70～80% 真实总线负载下 `N ≥ 1000` 次急停延迟分布（目标 `≤ 1 ms`）** 与全项物理故障注入矩阵 |

## 四个代表性实机调试案例

1. **死区补偿导致零电流自激**：初版按实测电流决定补偿方向，在过零斜坡区等效引入负电阻引发自激（偏差 `-0.17 A`）。改为指令电流纯前馈并按阶跃积分辨识相电感（实测 `350 µH` vs 标称 `80 µH`）重整定 PI，锁轴 +1 A 超调由 **12.58%** 降至 **3.47%**。[阶跃波形](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_step_dt_comp.svg) · [扫频伯德图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_current_bode.svg)
2. **反汇编定位快环超时，CCMRAM 压回预算**：接入速度环后 `TRGO2 → CCR` 峰值升至 `15.75 µs`。查 `.map` 与反汇编定位 Flash 跨区调用与 64 位软除法，合并单次 Cody-Waite 正余弦并将热路径迁入零等待 CCMRAM，速度闭环峰值降至 **13.48 µs**；接入位置环与 CAN 满载后仍稳守 **14.06～14.51 µs**（硬线 `< 23.2 µs`，超时 **0 次**）。
3. **42EM64 齿槽效应与 40 Hz 极限环四轮整定**：裸轴齿槽与静摩擦吃掉 `0.22～0.25 A`，软刚度会卡滞弹射，拉高刚度后在贴近 `35.66 Hz` 速度低通处激发 `40 Hz` 微幅极限环。经四轮系统整定后，连续 20 轮往返误差收敛至 **0.008～0.010 rad**、极差 **0.006～0.008 rad**。[20 轮误差图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m5_pos_repeat_20cycles.svg)
4. **FDCAN 硬件 TX FIFO 滞留帧与原子急停顺序戳**：物理拔线测试中发现 STM32G4 3 槽硬件 TX FIFO 自动重传会在重连首窗先吐出 3 帧断线前旧帧，且高优安全帧先消费时可能被积压旧使能逆序覆写。在固件侧引入独立 `0x000` 原子槽与全局接收顺序戳（`rx_order_seq`），彻底阻断旧帧跨安全边界生效并实测拔线 2 s 零自动重启。

## 工程路线与下一阶段

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-dark.svg">
  <img alt="M0 至 M5 已完成 24 V 裸轴台架验证，下一阶段推进双法 Kt 标定、20 kHz MIT 阻抗与三板 CAN 联调。" src="assets/roadmap-light.svg" width="100%">
</picture>

- **已收官（v1.0）**：`foc-joint-servo` 20 kHz 电流环、1 kHz 速度/位置串级闭环、500 kbps 经典 CAN、急停/拔线锁存与 121 项主机单测。
- **下一阶段（进行中）**：① `foc-joint-servo` v2.0 双向匀速扫描作差 + 反电动势双方法 $K_t$ 标定（目标偏差 `≤ 5%`）、Flash 齿槽/摩擦补偿表、20 kHz ABZ-PLL + 力矩域 MIT 阻抗与重力补偿；② `can-motion-hub` 三板（G0B1 + G431 + F405）70～80% 负载急停延迟分布与故障注入矩阵。

## 工具链与验证方法

- **固件与主机测试**：C11、STM32CubeMX、Keil MDK (AC6)、MinGW GCC 主机单测、Cppcheck 静态分析、FreeRTOS。
- **台架采证**：24 MHz 逻辑分析仪核对 PWM/死区/ADC 采样与中断时序，PCAN-USB + Python 自动化脚本复核重复定位、超时与故障锁存，UART 录波与离散模型对标。
