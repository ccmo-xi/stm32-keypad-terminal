# STM32 矩阵键盘与串口终端

4×4 矩阵键盘扫描，经消抖后把 0–F 发送至 USART1 虚拟终端。原交付记录显示 Keil 编译 0 错误、0 警告，54 项离线连线断言通过。Proteus 8.8 中逐键验证 0–F，覆盖长按去重和松开重按。

## 构建与仿真

1. 用 Keil MDK 打开 `firmware/MDK-ARM/keypad.uvprojx`。所需 STM32F1 器件包和编译器由本机 Keil 提供。
2. 在 Proteus 8.8 打开 `simulation/circuit.pdsprj`，从 MCU 属性把 Program File 指向同目录 `simulation/keypad.hex`，或指向自行重新编译的 HEX。切换电脑后按此步骤重新指定文件。
3. 启动仿真并操作按键。`firmware/keypad.ioc` 保留 CubeMX 引脚配置，应用逻辑见 `firmware/Src/main.c`。

验证范围为本地编译和仿真。`Drivers` 和启动代码保留 STM/CMSIS 生成代码的许可声明。

![Proteus 仿真记录](docs/demo.png)
