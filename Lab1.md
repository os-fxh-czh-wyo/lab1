# Lab1

## 练习一

### la sp, bootstacktop
将bootstacktop的地址加载到栈指针寄存器sp。
.space KSTACKSIZE在.data段里分配了栈空间，la sp, bootstacktop把该栈顶的地址装入sp，从而完成栈指针的初始化。

### tail kern_init
用尾调用调用kern_init，即直接跳到kern_init去执行，不保存返回地址。
一旦进入kern_init，通常不会返回到汇编入口，使用尾调用可以减少栈与寄存器开销。