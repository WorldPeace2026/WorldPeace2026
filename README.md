<div align="center">

# Hi there, welcome to WorldPeace2026 👋

**C# / .NET Industrial Software · STM32 Embedded Firmware · Industrial Protocols & Automation Tooling**

[![C#](https://img.shields.io/badge/C%23-.NET%208%20%7C%20WPF%20%7C%20WinForms-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://github.com/WorldPeace2026)
[![Embedded C](https://img.shields.io/badge/Embedded%20C-STM32F1%20%7C%20STM32F4-00599C?style=flat-square&logo=c&logoColor=white)](https://github.com/WorldPeace2026)
[![Python](https://img.shields.io/badge/Python-PyQt5%20%7C%20Automation-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/WorldPeace2026)
[![Database](https://img.shields.io/badge/Database-SQLite%20%7C%20MySQL%20%7C%20EF%20Core-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://github.com/WorldPeace2026)
[![Protocols](https://img.shields.io/badge/Protocols-Modbus--RTU%20%7C%20TCP%20TLV%20%7C%20Xmodem--CRC-0A66C2?style=flat-square)](https://github.com/WorldPeace2026)

</div>

---

### 🔧 技术方向 (Focus Areas)

- **🖥️ 工业上位机与设备运维软件**：使用 `C# / .NET 8`、`WPF (Prism / DevExpress)`、`WinForms`、`ASP.NET Core` 与 `EF Core / SQLite` 构建实时数据采集、多协议适配器（Adapter 架构）与远程 OTA 升级回滚系统。
- **🔌 STM32 嵌入式固件与硬件协同**：`ARM Cortex-M3/M4` 寄存器级、标准库与 HAL 库开发；双区 `IAP/OTA Bootloader`、`DMA + 空闲中断`、`TIM 触发 ADC 同步采样 + 片上 FFT`、原理图/PCB 设计与板级总线时序（`SPI / I2C / UART / Modbus`）联调。
- **🧪 协议验证与自动化工程工具**：结合 `Wireshark` 帧级抓包、`C#` 与 `Python` 编写仿真测试桩、自定义二进制防粘包通信组件与自动化数据校验工具。

---

### 📦 精选开源项目 (Featured Repositories)

| 项目仓库 | 技术栈 | 核心实现亮点 |
| :--- | :--- | :--- |
| **[STM32-Register-PWM-FFT](https://github.com/WorldPeace2026/STM32-Register-PWM-FFT)** | `Embedded C` · `STM32F103` · `DMA` · `DSP/FFT` | **纯寄存器级固件（零 HAL 依赖）**：`TIM2` 多阶 PWM 发生、`TIM3` 双通道输入捕获测频测占空比、`TIM4 TRGO` 硬件触发 `ADC1 + DMA` 5120Hz 同步采样、256 点基-2 蝶形 FFT 频谱运算与 `VOFA+` 实时波形输出 |
| **[STM32-CSharp-Modbus-RTU](https://github.com/WorldPeace2026/STM32-CSharp-Modbus-RTU)** | `C# WinForms` · `STM32 HAL` · `Modbus-RTU` · `Proteus` | **工业主从通信全栈联调**：包含 C# 串口主站（查表法 `CRC-16`、帧静默超时定界、`0x03/0x06` 报文编解码）与 STM32 从站（`ADC` 电压 `IEEE-754` 双寄存器映射、按键采集与保持寄存器读写） |
| **[TLV-TcpCLient](https://github.com/WorldPeace2026/TLV-TcpCLient)** | `C#` · `TCP Socket` · `Custom TLV` | **自定义二进制帧协议客户端**：采用 `1B Type + 4B Length + Payload` 解决 TCP 粘包与半包问题，内置 `3s` 周期 `0x99` 心跳保活与文件流自动落盘 |
| **[Socket1_Server_Base_demo_Begin_Program](https://github.com/WorldPeace2026/Socket1_Server_Base_demo_Begin_Program)** | `C#` · `TCP Server` · `Session Pool` | **多客户端并发会话与死链回收服务端**：配合 `TLV-TcpCLient` 使用，支持多会话字典路由、定向消息/文件下发及后台 `Reaper Timer` 超时死链自动清理 |
| **[QQSimulation](https://github.com/WorldPeace2026/QQSimulation)** | `C# WinForms` · `SunnyUI` · `MySQL` · `ADO.NET` | **事件驱动 C/S 即时通讯系统**：5 字节定长包头防粘包通信、委托事件解耦底层 Socket 与自适应聊天 UI、封装 `MySqlParameter` 参数化 SQL 数据访问层与 `SHA-256` 密码摘要鉴权 |

---

### 🛠️ 技术栈概览 (Tech Stack)

- **Languages**: `C#` (`.NET Framework` / `.NET 8`), `C` (Embedded C99), `Python`, `SQL`, `PowerShell`
- **Desktop & Backend**: `WPF (Prism MVVM)`, `WinForms (SunnyUI / DevExpress)`, `ASP.NET Core WebAPI`, `EF Core`, `ADO.NET`
- **Embedded & Hardware**: `STM32F103 / STM32F407`, `Keil MDK-ARM`, `STM32CubeMX`, `EDA / PCB`, `Proteus`, `VOFA+`, `FATFS`
- **Networking & Testing**: `TCP/IP Socket`, `HTTP RESTful`, `Modbus-RTU`, `Xmodem-CRC16`, `Wireshark`
