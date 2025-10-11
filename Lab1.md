# Lab1 实验报告

## 一、基本练习问题解答

### 练习1：理解内核启动中的程序入口操作

> 阅读 kern/init/entry.S内容代码，结合操作系统内核启动流程，说明指令 la sp, bootstacktop 完成了什么操作，目的是什么？ tail kern_init 完成了什么操作，目的是什么？

**解答：**

- `la sp, bootstacktop` 将 bootstacktop 的地址加载到栈指针寄存器 sp 。`.space KSTACKSIZE` 在.data段里分配了栈空间，`la sp, bootstacktop` 把该栈顶的地址装入 sp ，从而完成栈指针的初始化。

- `tail kern_init`  用尾调用调用 kern_init ，即直接跳到 kern_init 去执行，不保存返回地址。一旦进入 kern_init ，通常不会返回到汇编入口，使用尾调用可以减少栈与寄存器开销。

### 练习2: 使用GDB验证启动流程

> 为了熟悉使用 QEMU 和 GDB 的调试方法，请使用 GDB 跟踪 QEMU 模拟的 RISC-V 从加电开始，直到执行内核第一条指令（跳转到 0x80200000）的整个过程。通过调试，请思考并回答：RISC-V 硬件加电后最初执行的几条指令位于什么地址？它们主要完成了哪些功能？请在报告中简要记录你的调试过程、观察结果和问题的答案。

**解答：**

- 输入tmux进入终端复用会话，然后将窗格垂直分割，在左边输入`make debug`启动`QEMU`，在右窗格输入`make gdb`，与`QEMU`进行连接。

- 首先输入`x/10i $pc`，观察最初几条指令的地址和内容，可知加电后最初执行的指令地址（复位地址）：0x1000。复位代码实现了系统初始化准备与控制权转移，从复位地址跳转到 OpenSBI。

  ```bash
  => 0x1000:      auipc   t0,0x0
     0x1004:      addi    a1,t0,32
     0x1008:      csrr    a0,mhartid
     0x100c:      ld      t0,24(t0)
     0x1010:      jr      t0
     0x1014:      unimp
     0x1016:      unimp
     0x1018:      unimp
     0x101a:      .insn   2, 0x8000
     0x101c:      unimp
  ```

  输入`i r`，观察此时各个寄存器的值，此时大部分寄存器的值都为0。

  ```bash
  ra             0x0      0x0
  sp             0x0      0x0
  gp             0x0      0x0
  tp             0x0      0x0
  t0             0x0      0
  t1             0x0      0
  t2             0x0      0
  fp             0x0      0x0
  s1             0x0      0
  a0             0x0      0
  a1             0x0      0
  a2             0x0      0
  a3             0x0      0
  a4             0x0      0
  a5             0x0      0
  a6             0x0      0
  a7             0x0      0
  s2             0x0      0
  s3             0x0      0
  s4             0x0      0
  s5             0x0      0
  s6             0x0      0
  s7             0x0      0
  s8             0x0      0
  s9             0x0      0
  s10            0x0      0
  s11            0x0      0
  t3             0x0      0
  t4             0x0      0
  t5             0x0      0
  t6             0x0      0
  pc             0x1000   0x1000
  ```

- 之后，连续输入`si`跳转至`0x0000000080000000`，这便是OpenSBI被加载到的地址，同样地，观察此时的寄存器状态，栈区尚未开始分配。

  ```bash
  (gdb) si
  0x0000000080000000 in ?? ()
  (gdb) i r
  ra             0x0      0x0
  sp             0x0      0x0
  gp             0x0      0x0
  tp             0x0      0x0
  t0             0x80000000       2147483648
  t1             0x0      0
  t2             0x0      0
  fp             0x0      0x0
  s1             0x0      0
  a0             0x0      0
  a1             0x1020   4128
  a2             0x0      0
  a3             0x0      0
  a4             0x0      0
  a5             0x0      0
  a6             0x0      0
  a7             0x0      0
  s2             0x0      0
  s3             0x0      0
  s4             0x0      0
  s5             0x0      0
  s6             0x0      0
  s7             0x0      0
  s8             0x0      0
  s9             0x0      0
  s10            0x0      0
  s11            0x0      0
  t3             0x0      0
  t4             0x0      0
  t5             0x0      0
  t6             0x0      0
  pc             0x80000000       0x80000000
  ```

- 最后输入 `b *0x80200000`，在`0x80200000`处设置断点，输入`c`运行至断点处，此时便即将执行内核第一条指令。

  ```bash
  Continuing.
  
  Breakpoint 1, kern_entry () at kern/init/entry.S:7
  7           la sp, bootstacktop
  ```

  再次输入`i r`，观察此时各个寄存器的值，此时观察到了栈区的分配，但易知这里的栈是 OpenSBI 在跳转到内核前为自己准备的栈。

  ```bash
  ra             0x80000a02       0x80000a02
  sp             0x8001bd80       0x8001bd80
  gp             0x0      0x0
  tp             0x8001be00       0x8001be00
  t0             0x80200000       2149580800
  t1             0x1      1
  t2             0x1      1
  fp             0x8001bd90       0x8001bd90
  s1             0x8001be00       2147597824
  a0             0x0      0
  a1             0x82200000       2183135232
  a2             0x80200000       2149580800
  a3             0x1      1
  a4             0x800    2048
  a5             0x1      1
  a6             0x82200000       2183135232
  a7             0x80200000       2149580800
  s2             0x800095c0       2147521984
  s3             0x0      0
  s4             0x0      0
  s5             0x0      0
  s6             0x0      0
  s7             0x8      8
  s8             0x2000   8192
  s9             0x0      0
  s10            0x0      0
  s11            0x0      0
  t3             0x0      0
  t4             0x0      0
  t5             0x0      0
  t6             0x82200000       2183135232
  pc             0x80200000       0x80200000 <kern_entry>
  ```

- 观察分析后得出结论如下：

  - `RISC-V`加电后最初执行的指令地址：**0x1000**，此后的指令每次增加4字节，执行到 **0x1010** 后便会跳转到。
  - 最初执行的指令完成的功能有：
    1. **硬件初始化**：设置基本的 CPU 状态
    2. **设置引导参数**：为内核启动准备必要的环境信息
    3. **跳转到内核加载地址**：最终跳转到 0x80200000（内核入口点）
   
- 此外，在实验中我们还通过调试对`cprintf`的运行逻辑做了一定的探索。可以发现当我们在程序进入`cprintf`指令时，其内部嵌套了预先封装的下层函数：

```bash
=> 0x80200056 <cprintf+2>:      addi    t1,sp,40
   0x8020005a <cprintf+6>:      sd      a1,40(sp)
   0x8020005c <cprintf+8>:      sd      a2,48(sp)
   0x8020005e <cprintf+10>:     sd      a3,56(sp)
   0x80200060 <cprintf+12>:     mv      a2,a0
   0x80200062 <cprintf+14>:     addi    a1,sp,4
   0x80200064 <cprintf+16>:     auipc   a0,0x0
   0x80200068 <cprintf+20>:     addi    a0,a0,-40
   0x8020006c <cprintf+24>:     mv      a3,t1
   0x8020006e <cprintf+26>:     sd      ra,24(sp)
   0x80200070 <cprintf+28>:     sd      a4,64(sp)
   0x80200072 <cprintf+30>:     sd      a5,72(sp)
   0x80200074 <cprintf+32>:     sd      a6,80(sp)
   0x80200076 <cprintf+34>:     sd      a7,88(sp)
   0x80200078 <cprintf+36>:     sw      zero,4(sp)
   0x8020007a <cprintf+38>:     sd      t1,8(sp)
   0x8020007c <cprintf+40>:     jal     0x802000f4 <vprintfmt>
   0x80200080 <cprintf+44>:     ld      ra,24(sp)
   0x80200082 <cprintf+46>:     lw      a0,4(sp)
   0x80200084 <cprintf+48>:     addi    sp,sp,96
   0x80200086 <cprintf+50>:     ret
   0x80200088 <cons_putc>:      zext.b  a0,a0
   0x8020008c <cons_putc+4>:    j       0x8020045a <sbi_console_putchar>
   0x8020008e <printnum>:       addi    sp,sp,-48
   0x80200090 <printnum+2>:     slli    a6,a3,0x20
   0x80200094 <printnum+6>:     sd      s0,32(sp)
   0x80200096 <printnum+8>:     sd      s1,24(sp)
   0x80200098 <printnum+10>:    sd      s2,16(sp)
   0x8020009a <printnum+12>:    sd      s4,0(sp)
   0x8020009c <printnum+14>:    srli    a6,a6,0x20
```

- 在`sbi_console_putchar`对应的位置打好断点，然后继续运行，发现原来应该一次性输出的字符串每输出一个字符就会在这个断点暂停一次。由此可知，`cprintf`函数是由更底层的函数层层封装得到的，而`sbi_console_putchar`能够输出单个字符。

## 二、实验中的重要知识点及其与OS原理的对应关系

#### 1. 系统启动与引导过程 (Bootloader)

**实验知识点：** OpenSBI 作为 Bootloader 负责系统启动

- OpenSBI 运行在 M 模式（Machine Mode），进行硬件初始化
- 将内核加载到物理地址 0x80200000 并跳转执行
- 承担"谁来加载操作系统"的职责

**OS原理对应：** 系统启动过程 (System Bootstrap)

- **联系：** 都解决了操作系统冷启动问题，建立从硬件到OS的桥梁
- **差异：** 传统x86使用BIOS/UEFI+GRUB，而RISC-V使用OpenSBI；OpenSBI更加标准化和简洁
- **理解：** Bootloader是OS启动链中的关键环节，不同架构有不同实现方式

#### 2. 可执行文件格式对比 (ELF vs BIN)

**实验知识点：** ELF文件转换为BIN文件的过程

- ELF包含文件头、段表、符号信息等复杂结构
- BIN是线性的二进制镜像，可直接加载到内存执行
- 在实验中使用objcopy工具进行格式转换

**OS原理对应：** 程序加载与执行 (Program Loading)

- **联系：** 都涉及可执行文件的结构和加载机制
- **差异：** 完整OS可解析ELF格式，但Bootloader只能处理简单的BIN格式
- **理解：** 不同执行环境需要不同的文件格式，体现了系统抽象层次的差异

#### 3. 内存管理与布局 (Memory Layout)

**实验知识点：** 内核内存段划分

- .text 段存放代码，.data 段存放已初始化数据
- .bss 段存放未初始化数据，需要运行时清零
- 链接脚本定义各段的加载地址

**OS原理对应：** 进程地址空间 (Process Address Space)

- **联系：** 都采用段式内存组织，区分代码、数据、栈等区域
- **差异：** 内核空间是物理地址直接映射，用户进程使用虚拟地址空间
- **理解：** 内存布局是程序执行的基础，内核和用户程序有不同的管理方式

#### 4. 特权级与模式切换 (Privilege Levels)

**实验知识点：** RISC-V的M模式和S模式

- OpenSBI运行在M模式（最高特权级）
- 内核运行在S模式（监管者模式）
- 通过ecall指令进行模式间通信

**OS原理对应：** 处理器特权级 (CPU Privilege Levels)

- **联系：** 都使用特权级机制保护系统资源
- **差异：** RISC-V的三级特权(M/S/U)相比x86的四级环(Ring 0-3)更简洁
- **理解：** 特权级是OS安全的硬件基础，不同架构有不同实现

#### 5. 系统调用接口 (System Call Interface)

**实验知识点：** 通过SBI接口实现底层功能

- 使用ecall指令调用SBI服务
- 分层构建：SBI → Console → stdio → cprintf
- 从底层硬件接口到高级API的封装过程

**OS原理对应：** 系统调用 (System Calls)

- **联系：** 都提供用户态到内核态的服务请求机制
- **差异：** SBI是内核到固件的调用，系统调用是用户程序到内核的调用
- **理解：** 系统调用是OS提供服务的标准接口，体现了分层设计思想

## 三、总结

Lab1作为OS实验的起点，主要关注系统的 **冷启动过程** 和 **基础环境搭建**。虽然涉及的功能相对简单，但涵盖了OS底层的关键概念：特权级、内存管理、系统接口等。这些知识点为后续实验中实现更复杂的OS功能（如进程管理、虚拟内存、文件系统等）奠定了基础。

通过Lab1，我们深入理解了从硬件到软件、从底层到高层的抽象过程，体会到了OS作为"硬件抽象层"的本质作用。
