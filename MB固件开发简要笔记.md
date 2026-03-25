通过分析你提供的这个链接器脚本 ([STM32F303VCTx_FLASH_BL.ld](code-assist-path:/home/jack/gitlab/MotherBoard_FW/MCU/Motherboard/STM32F303VCTx_FLASH_BL.ld))，可以非常清楚地看出这是一个搭配 Bootloader (引导程序) 一起使用的应用程序 (App) 工程。

以下是该项目的 Flash 分配和使用情况的详细解析：











### 1. 总体 Flash 空间划分
STM32F303VCTx 芯片自带的总物理 Flash 大小为 256KB。 但在 MEMORY 块的定义中，Flash 并没有从默认的 0x08000000 开始，也没有占满 256KB：
MEMORY
```
{
  ...
  FLASH (rx) : ORIGIN = 0x8005800, LENGTH = 234K  /* with bootloader*/
}
```
这意味着：
Bootloader 占用区 (22KB)：从 0x08000000 到 0x080057FF 的这 22KB 空间被预留给了你的 Bootloader 固件。
Application 固件区 (234KB)：本工程编译出来的代码将从 0x08005800 地址开始存放，最大允许长度为 234KB。
### 2. App 固件区内部的具体分配
在你这 234KB 的可用 Flash 空间内（0x08005800 开始），链接器会按照 SECTIONS 的顺序依次装载以下内容：
1. .isr_vector (中断向量表)
位置：排在最前面，即固定的 0x08005800 位置。
作用：存放栈顶指针 (_estack = 0x2000A000) 以及所有中断函数的入口地址。Bootloader 运行结束后，必须跳转到这个地址才能正常启动 App。
2. .text 及相关代码段
位置：紧跟在中断向量表之后。
作用：存放所有的程序可执行代码、C/C++库的启动和结束代码 (.init, .fini)、以及 ARM 指令集互相调用的胶水代码 (.glue_7, .glue_7t)。
3. .rodata (只读数据段)
作用：存放代码中的全局常量（如用 const 修饰的变量）和字符串字面量（比如 printf("Hello"); 里的 "Hello"）。
ARM 扩展及 C++ 构造相关段
包含 .ARM.extab, .ARM（用于堆栈回溯和异常处理），以及 .preinit_array, .init_array, .fini_array（C++的全局对象构造和析构函数指针）。
4. .data 的初始值存放区 (LMA)
作用：全局或静态变量如果被赋予了非零的初始值（例如 int state = 1;），它们的运行地址在 RAM 中，但这初始值 1 需要永久保存在 Flash 中。这部分就是为了在断电重启时，提供可以复制到 RAM 的源数据 (_sidata)。
5. .ccmram 的初始值存放区 (LMA)
作用：与 .data 类似，只不过这里的值在启动时会被复制到 CCMRAM (核心耦合内存，起始于 0x10000000)。

<img width="800" height="600" alt="Selection_569" src="https://github.com/user-attachments/assets/c25ca83d-afde-4455-95d7-fa120974c3cf" />
