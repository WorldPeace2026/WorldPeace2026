# 👋 欢迎来到 WorldPeace2026 的开源项目仓库

这里整理了我自己独立动手写的 **9 个软硬件与工具项目**。不堆晦涩术语、不讲空话套话，下面按 **三大类别** 做好了分类导览，方便你 30 秒内找到感兴趣的内容，看明白 **每个项目实现了什么功能、我在里面做了什么、解决了什么具体麻烦**。

---

## 🧭 按方向快速导览（你想看哪块内容？）

- 🖥️ **想看 C# 上位机 / 桌面界面 / 数据库开发** 👉 推荐先看 **[STM32-CSharp-Modbus-RTU](https://github.com/WorldPeace2026/STM32-CSharp-Modbus-RTU)**、**[QQSimulation](https://github.com/WorldPeace2026/QQSimulation)**
- 🔌 **想看 STM32 单片机底层 / 固件升级 / 硬件画板** 👉 推荐先看 **[STM32-W25Q64-OTA-Bootloader](https://github.com/WorldPeace2026/STM32-W25Q64-OTA-Bootloader)**、**[STM32-Register-PWM-FFT](https://github.com/WorldPeace2026/STM32-Register-PWM-FFT)**、**[MCU-Waveform-Meter-Hardware](https://github.com/WorldPeace2026/MCU-Waveform-Meter-Hardware)**
- 📡 **想看网络协议防粘包 / 进程通信 / 实用小工具** 👉 推荐先看 **[TLV-TcpCLient](https://github.com/WorldPeace2026/TLV-TcpCLient)** + **[配套服务端](https://github.com/WorldPeace2026/Socket1_Server_Base_demo_Begin_Program)**、**[ASS-Danmaku-Density-Player](https://github.com/WorldPeace2026/ASS-Danmaku-Density-Player)**

---

## 📂 一、嵌入式固件与硬件电路（4 个项目）

> 这一类主要是围绕单片机（STM32 / 51）、外挂存储芯片、电路板设计（Altium / 立创 EDA）和 FPGA 数字电路做的软硬件项目。

| 项目仓库 | 这个项目实现了什么功能 | 我的角色与解决的关键问题 | 主要技术 |
| :--- | :--- | :--- | :--- |
| **[STM32-W25Q64-OTA-Bootloader](https://github.com/WorldPeace2026/STM32-W25Q64-OTA-Bootloader)** | 单片机开机升级引导程序：不用插烧录器，连串口就能传新程序，还能在外部闪存里存 9 个版本随时切换 | **独立开发**：复用外部闪存末尾空间存升级记录（省掉一颗外挂存储芯片）；加入分包校验与跳转前内存合法性检查，防止传错包导致机器变砖 | `C` · `STM32F103` · `SPI Flash` · `串口 DMA` |
| **[STM32-Register-PWM-FFT](https://github.com/WorldPeace2026/STM32-Register-PWM-FFT)** | 在单块 STM32 上同时发出阶梯波、测量波形频率与占空比，并实时算出频谱发给电脑画图 | **独立开发**：全程不调官方 HAL 封装库，直接翻芯片手册配底层寄存器；用定时器硬件触发采样和 DMA 自动搬数，不占 CPU 就能稳定跑完 256 点频谱计算 | `纯寄存器 C` · `STM32F103` · `ADC+DMA` · `FFT` |
| **[MCU-Waveform-Meter-Hardware](https://github.com/WorldPeace2026/MCU-Waveform-Meter-Hardware)** | 测量外部输入电压波形的峰峰值、平均值、有效值和波形因数并显示在屏幕上 | **独立完成软硬件**：在没有浮点单元的低配单片机上用“整数放大法”算准小数且不卡顿；同时画好了 Altium 与立创两套原理图/PCB、BOM 清单和仿真电路 | `单片机 C` · `Altium` · `立创 EDA` · `Proteus` |
| **[FPGA-VHDL-Sync-Stack](https://github.com/WorldPeace2026/FPGA-VHDL-Sync-Stack)** | 在 FPGA 芯片里用纯数字电路搭出来的 32 层×8 位高速“后进先出”硬件数据栈 | **独立设计**：用硬件栈指针实时生成空栈和满栈保护信号，栈满自动锁死写入、栈空自动拦截读取，防止数据写爆溢出 | `VHDL` · `Quartus II` · `数字逻辑电路` |

---

## 📂 二、工业协议与网络底层通信（3 个项目）

> 这一类专注于解决“两台设备连上线以后，怎么保证发过去的数据不错位、不粘包、断了网能自动发现并清理”。

| 项目仓库 | 这个项目实现了什么功能 | 我的角色与解决的关键问题 | 主要技术 |
| :--- | :--- | :--- | :--- |
| **[STM32-CSharp-Modbus-RTU](https://github.com/WorldPeace2026/STM32-CSharp-Modbus-RTU)** | 电脑端 C# 监控上位机 + 单片机采集端全套串口通信：电脑上直接读取单片机的实时电压和按键状态，也能远程改参数 | **独立完成上下位机**：电脑端用查表法快速算校验码并按帧间静默时间切分完整报文；单片机端把采集到的小数电压拆成两个寄存器传给电脑无损还原 | `C# WinForms` · `STM32` · `Modbus-RTU` · `Proteus` |
| **[TLV-TcpCLient](https://github.com/WorldPeace2026/TLV-TcpCLient)** | 支持高频发文字、收文件且自带心跳保活的 C# 网络通信客户端 | **独立开发**：自己定了“1字节类型 + 4字节长度 + 内容”的打包规则，在接收区按长度循环切包，彻底解决了连续发消息粘成一团或大文件被截成两半的问题 | `C# WinForms` · `TCP Socket` · `自定义协议` |
| **[Socket1_Server_Base_demo_Begin_Program](https://github.com/WorldPeace2026/Socket1_Server_Base_demo_Begin_Program)** | 配套的多客户端管理服务端：同时接多台客户端、定向发消息和下发文件 | **独立开发**：维护在线客户端列表，并在后台加了定时巡检器——客户端一旦拔网线或强退超过时间没发心跳，服务端就自动清理掉死连接释放资源 | `C# WinForms` · `多线程 TCP 服务端` · `死链清理` |

---

## 📂 三、桌面软件与日常效率工具（2 个项目）

> 这一类是带完整图形界面的桌面端软件和解决自己日常痛点的小工具。

| 项目仓库 | 这个项目实现了什么功能 | 我的角色与解决的关键问题 | 主要技术 |
| :--- | :--- | :--- | :--- |
| **[QQSimulation](https://github.com/WorldPeace2026/QQSimulation)** | 带注册登录、好友列表加载和自适应输入框的桌面聊天软件（含客户端和服务端） | **独立开发**：把数据库查询全部封装成参数化防注入写法并对密码做哈希加密；用事件通知把后台收消息线程和界面窗口隔开，避免收发消息卡死界面 | `C# WinForms` · `SunnyUI` · `MySQL` · `TCP` |
| **[ASS-Danmaku-Density-Player](https://github.com/WorldPeace2026/ASS-Danmaku-Density-Player)** | 看本地视频配 `.ass` 弹幕太密挡画面时，边看边拖滑条就能当场把弹幕变稀的播放器工具 | **独立开发**：按“同一时刻屏幕上最多允许几条”智能抽稀（弹幕少的地方不误删）；通过进程管道直接通知 `mpv` 播放器实时刷新字幕，不用关掉重开视频 | `Python` · `Tkinter` · `MPV 进程通信` |

---

## 🛠️ 平时常用的开发工具

- **编程语言**：`C#`（WinForms / WPF / .NET）、`C`（STM32 嵌入式）、`Python`、`SQL`
- **硬件与调试**：`Keil MDK`、`STM32CubeMX`、`立创 EDA`、`Altium Designer`、`Proteus`、`Quartus II`、`VOFA+`、`Wireshark`
