<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Cascadia+Code&weight=700&size=17&color=0078D7&center=true&pause=100000&width=680&lines=Hi,+I'm+liucoder317.+Embedded+%26+Motor+Control+Engineer" alt="Hi, I'm liucoder317" />
  <p>
    <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="26px" height="26px" />
    <strong>专注嵌入式软件与电机控制（STM32 · 纯 C 手写 FOC · CAN），正在寻找嵌入式开发机会。</strong>
  </p>
  <p>
    <code>⚙️ STM32G4 / F4 / F1</code>
    <code>🔄 Pure-C FOC</code>
    <code>🚌 Classic CAN</code>
    <code>🔧 Embedded Software</code>
  </p>
  <p>
    <strong>🌐 个人主页与完整实测作品集：<a href="https://liucoder317.github.io">liucoder317.github.io →</a></strong>
  </p>
  <!-- 可选补充（填好后取消注释即可展示）：
  <p>
    <code>📍 Base in 你的城市</code>
    <strong>📫 Contact: <a href="mailto:your_email@example.com">your_email@example.com</a></strong>
  </p>
  -->
</div>

<table>
<tr>
<td valign="top" width="52%">

#### 🔧 Featured Projects

<p>
<strong><a href="https://github.com/liucoder317/foc-joint-servo">foc-joint-servo</a></strong> -- <code>STM32G431 · 24V PMSM</code> -- <code>M0~M3 阶段 1 闭环</code><br/>
基于 STM32G431 + 24 V PMSM 的单关节 FOC 伺服驱动器，纯 C 手写（不依赖 MCSDK），含三环控制、硬件保护与经典 CAN 指令接口。<br/>
</p>

- ✅ **M0～M2 底座与开环**：20 kHz 互补 PWM + 500 ns 死区、TRGO2 同步采样、过欠压/硬件 Break + 软件两级过流、`Core/bsp/servo/foc` 分层解耦与 24 V 带载 VF 正反转验收
- ✅ **M3 锁轴电流环 + 硬实时/辨识/FRA 伯德图**：20 kHz 快环迁入 CCMRAM 峰值 **`7.89～9.92 µs`**、`BASEPRI` 分级临界区与主栈峰值 **`808 B (39.45%)`**、8 点 I-V + 积分电感辨识与死区前馈补偿（`+1.0 A` 上升 **`0.550 ms`**、超调 **`3.47%`**）、片内 14 频点 FRA 实测闭环 `-3 dB` 带宽 **`604.2 Hz`** / 开环相位裕度 **`83.9°`**、PC 端主机单测 **`53/53`** 全绿
- 🚧 **进行中（M4）**：KTH7823 SPI 绝对角种子 + TIM4 ABZ 有感 1 kHz 速度环闭环与制动能量保护

<!-- 后续完成新项目（如步进电机 / 网关 / BMS）并推送公开仓库后，按下面格式取消注释追加：
<p>
<strong><a href="https://github.com/liucoder317/项目仓库名">项目名称</a></strong> -- <code>MCU / 核心技术</code> -- <code>状态</code><br/>
一句话说明核心功能与实测指标。<br/>
</p>
-->

</td>
<td valign="top" width="48%">

#### ⚡ Tech Stack & Lab

> 📊 [查看 FOC 实测波形与测试日志 →](https://github.com/liucoder317/foc-joint-servo/blob/main/docs/test-log.md)

- 💻 **语言与平台**：C · STM32G4 / F4 / F1
- 🧩 **核心外设**：TIM1 中心对齐互补 PWM & 死区 · ADC 注入组同步采样 · 片内 OPAMP · COMP + DAC 硬件过流保护 · 正交编码器 · Classic CAN · UART / GPIO
- 🛠️ **开发与实测工具**：Keil MDK · STM32CubeMX · VS Code · Git · 逻辑分析仪 · PCAN-USB · 万用表
- 📚 **当前深入方向**：FOC 电流/速度/位置三环 · FreeRTOS · CANopen / CiA 402

</td>
</tr>
</table>

<!--
📊 GitHub 数据统计卡片（同 LofiSu 风格，等公开仓库数量、C 语言占比和 commit 数更饱满后再取消注释启用）：

<table aria-label="GitHub activity">
  <tr>
    <td width="50%">
      <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=liucoder317&amp;theme=tokyonight" alt="liucoder317's GitHub stats" />
    </td>
    <td width="50%">
      <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=liucoder317&amp;theme=tokyonight" alt="liucoder317's top languages by repository count" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=liucoder317&amp;theme=tokyonight" alt="liucoder317's GitHub contribution activity" />
    </td>
  </tr>
</table>
-->
