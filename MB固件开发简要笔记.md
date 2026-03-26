## 固件编译指令解析
目前使用的是SystemWorkbenc IED来编译固件,编译命令是 `arm-none-eabi-objcopy -O binary "${BuildArtifactFileBaseName}.elf" "${BuildArtifactFileBaseName}.bin" && arm-none-eabi-size "${BuildArtifactFileName}" && ${workspace_loc:/${ProjName}}/crcPostBuild.bash`

crcPostBuild.bash的脚本内容:
```
cd ..
rm ./Bootloader/Motherboard_BL.bin 
srec_cat ./Bootloader/Motherboard.bin -bin -offset 0x800 -checksum-pos-l-e 0x0 -length-l-e 0x4 -fill 0xFF 0x8 0x800 -o ./Bootloader/Motherboard_BL.bin -bin
```
crcPostBuild.bash命令解析
- offset 0x800: 将原始的 Motherboard.bin 内容整体向后偏移 2048 (0x800) 字节。这意味着生成的 Motherboard_BL.bin 的前 2KB 是预留给特定数据的（通常是 Header 或 CRC）。
<img width="641" height="42" alt="Selection_570" src="https://github.com/user-attachments/assets/531d8221-8454-4304-86fa-13a79dd2cf59" />

- checksum-pos-l-e 0x0: 在输出文件的 0x00 地址处写入计算出的校验和，采用 小端模式 (Little-endian)。

- length-l-e 0x4: 在输出文件的 0x04 地址处写入固件的长度，同样是小端模式。

- fill 0xFF 0x8 0x800: 在地址 0x08 到 0x7FF 之间填充 0xFF。这解释了为什么你看到的二进制文件中间有大片的 FF。

## Motherboard_BL.bin 二进制文件内容分析
通过观察你提供的 Motherboard_BL.bin 数据，我们可以验证上述逻辑：
<img width="800" height="600" alt="Selection_569" src="https://github.com/user-attachments/assets/c25ca83d-afde-4455-95d7-fa120974c3cf" />

Header 部分 (0x00 - 0x07)
```
0A 0E 87 00 | 8C 46 01 00
-----------   -----------
  校验和        固件长度
```
固件长度: 00 01 46 8C (小端还原) = 83,596 字节。
这里的长度字段 83596 记录的是生成的最终文件总长度，而不是原始文件的长度。

填充部分 (0x08 - 0x7FF)
接着是大量的 FF，直到地址 0x800。

代码起始部分 (0x800 之后)
在数据段的这一行：
... FF FF 00 A0 00 20 DD 51 01 08 ...
这里就是真正的固件起始点（偏移 0x800 处）：

## 关于Motherboard_BL.bin的在Bootloader程序里面的校验具体的代码解析
<img width="1000" height="800" alt="Selection_571" src="https://github.com/user-attachments/assets/343985b8-1760-4316-9e78-675f72ce7584" />

从代码截图可以看出来 Bootloader 在进行校验时，是从 从偏移0x800 地址开始，一直校验到文件的最末尾. (代码里面是Motherboard_BL.bin的文件大小减去0x800,也就是header区部分的2k大小)

***
## OTA
- Motherboard
```
//set baudrate for the device
stty -F /dev/Motherboard 230400
//enter bootloader
sudo bash -c "printf '\xA5\x5A\xA6\x00\x05\x10\x00\x00\x46' > /dev/Motherboard"
//check bootloader mode
stm32flash -b 115200 /dev/Motherboard
```
- Tilt
```
stty -F /dev/AudioAndTilt  115200
sudo bash -c "printf '\xA6\x00\x05\x10\x00\x00\x45' > /dev/AudioAndTilt"
stm32flash -b 115200 /dev/AudioAndTilt
```
- PBled
```
stty -F /dev/PBled  115200
sudo bash -c "printf '\xA5\x00\x05\x10\x00\x00\x46' > /dev/PBled"
stm32flash -b 115200 /dev/PBled
```
- BottomST
```
stty -F /dev/BotomST  115200
sudo bash -c "printf '\xA5\x00\x05\x10\x00\x00\x46' > /dev/BotomST"
stm32flash -b 115200 /dev/BotomST
```
## 固件刷机指令解析
```
stm32flash -b 115200 -e 117 -v -w $INPUT -s 10 -g 0x08005800 /dev/motherboard
```
<img width="1713" height="228" alt="Selection_572" src="https://github.com/user-attachments/assets/50d7555e-1468-4bc0-a855-d2b564ad5a5d" />

1. -s 10: 从第 10 页开始操作（跳过前面的 Bootloader 区域）。
2. -e 117: 从第 10 页往后数，擦除 117 页。
3. -w $INPUT: 写入新的固件。
4. -v: 写入完成后进行校验（Verify）。
5. -g 0x08005800: 烧录完成后，跳转到 0x08005800 地址开始运行程序（Go）。

## STM32F303VCTx_FLASH_BL.ld 文件解析
可以非常清楚地看出这是一个搭配 Bootloader (引导程序) 一起使用的应用程序 (App) 工程。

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
作用：存放所有的程序可执行代码、C/C++库的启动和结束代码 (.init, .fini)
3. .rodata (只读数据段)
作用：存放代码中的全局常量（如用 const 修饰的变量）和字符串字面量（比如 printf("Hello"); 里的 "Hello"）。
4. .data 的初始值存放区 (LMA)
作用：全局或静态变量如果被赋予了非零的初始值（例如 int state = 1;），它们的运行地址在 RAM 中，但这初始值 1 需要永久保存在 Flash 中。这部分就是为了在断电重启时，提供可以复制到 RAM 的源数据 (_sidata)。
