<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="liucoder317 · 求职方向为嵌入式软件与电机控制。STM32G431 纯 C FOC，24 V 裸轴 500 rpm 速度阶跃实测。" src="assets/header-light.svg" width="100%">
</picture>

<p align="center"><b>STM32G431 · 纯 C FOC</b> · 20 kHz 电流环与 1 kHz 速度环已通过台架验证</p>

<p align="center">
  <a href="https://liucoder317.github.io/">工程作品集</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo">项目源码</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md">实测日志</a> ·
  <a href="https://github.com/liucoder317/foc-joint-servo/blob/main/docs/assets/m4_speed_step_500rpm.csv">速度阶跃 CSV</a>
</p>

## 单关节 FOC 伺服驱动器

我用 STM32G431 驱动 42EM64 永磁同步电机，手写电流环、速度环和故障保护逻辑。启动时通过 SPI 读取 KTH7823 的绝对角度，运行时用同一编码器的 ABZ 信号反馈位置和转速。

**24 V 裸轴实测**中，速度指令从 0 变到 500 rpm，超调 **7.33%**。串口导出的 256 帧记录无故障、无丢帧。[查看转速、电流和母线电压波形](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m4_3_speed_step_500rpm.svg)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-dark.svg">
  <img alt="锁轴电流环带宽 604.2 Hz，+1 A 超调 3.47%。裸轴速度闭环与再生测试控制链峰值 13.82 µs，1000 rpm 减速至停止时母线峰值 26.79 V。" src="assets/kpi-light.svg" width="100%">
</picture>

### 两次调试记录

- **电流过零时自激。** 按实测电流选择死区补偿方向，零电流指令下出现 −0.17 A 偏差。改为指令电流前馈，再按辨识得到的电阻和电感重整定 PI，锁轴 +1 A 阶跃超调从 12.58% 降到 3.47%。[阶跃波形](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_step_dt_comp.svg) · [扫频伯德图](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/images/m3_current_bode.svg)
- **速度闭环超过时序预算。** 从链接映射和反汇编定位到 Flash 跨区调用。合并正余弦计算，把关键函数移入 CCMRAM 后，200 rpm 下从 ADC 触发到写完三路 CCR 的峰值从 15.75 µs 降到 13.48 µs。包含再生限流的整轮测试峰值为 13.82 µs，超时 0 次。完整中断耗时另计。

### 工程进度

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-dark.svg">
  <img alt="M0 至 M4 已验证，速度环实测限于 24 V 裸轴。M5 位置环和经典 CAN 正在集成，M6 扩展待定。" src="assets/roadmap-light.svg" width="100%">
</picture>

正在集成位置环和 500 kbps 经典 CAN。帧编解码与 CiA 402 状态迁移已有主机单测，三板联调和带载制动仍待验证。

### 开发与验证

- C11、STM32CubeMX、Keil MDK、GCC、Cppcheck。控制算法与协议库可在主机上独立测试，M4.3 记录的 91 项主机测试全部通过。
- 用逻辑分析仪核对 PWM 和采样时序，用 UART 导出录波，用 Python 复核阶跃超调、母线峰值和时序数据。
