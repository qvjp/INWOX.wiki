> 本篇复制于本人之前的Blog：https://blog.inlow.online/2019/01/05/Hello-World/

----------

这篇博客记录INWOX的第一次实践，即简单的在屏幕上输出一串字母 --- Hello World。

首先要说明的是，INWOX不是从头开发，是站在巨人的肩膀上，它没有自己实现一个编程语言、编译器，也没有自己写bootloader，这里用到的技术有：
- GNU Compiler Collection（GCC）来编译高级语言到汇编。
- GNU Assembler 来将汇编代码汇编成机器码。
- GNU Linker 来将各个机器码链接成最终的内核。
- C语言作为内核的开发语言。
- GRUB作为bootloader，来加载32位内核。
- ELF作为可执行格式，使可以控制内核的位置和加载方式。

### 构建交叉编译器
---------
第一步是构建自己的交叉编译环境，这一部分在前边的文章[构建交叉编译器](/2019/01/04/GCC-Cross-Compiler/)中具体说过，这里不赘述。

### 概览
------
首先看一下INWOX当前的工程目录结构
```bash
.
|-- LICENSE
|-- Makefile
|-- README.md
|-- build-config
|   |-- config.mk
|   `-- install-toolchains.sh
`-- kernel
    |-- Makefile
    |-- linker.ld
    `-- src
        |-- arch
        |   `-- i686
        |       `-- loader.s
        `-- kernel.cpp

5 directories, 9 files
```
其中核心文件有3个，分别是：
- loader.s 设置内核入口，让bootloader能找得到INWOX，并设置处理器环境。
- kernel.cpp 内核主文件。
- linker.ld 告诉编译器怎样组织链接内核。

### 实施之前
开始写代码之前，先理一下电脑开机到操作系统被加载的过程。
- BIOS，计算机通电后，便是去主板上执行这段固定的程序，BIOS是基本输入输出系统的缩写。
 - 硬件自检，BIOS首先进行硬件自检，若没有问题，则进行下一步。
 - 启动顺序，这里BIOS需要知道下一步要执行的程序在哪，所以涉及到启动顺序，下图是我笔记本的启动顺序选项卡。
- 主引导记录（MBR），BIOS按照启动顺序找到第一个存储设备，读取该设备第一个扇区，也就是最开始的512字节。如果这512个字节最后两个字节是0x55和0xAA，说明这个设备是可以用来启动的，若不是，则去找下一个设备。而最前边这512个字节，就叫做主引导记录（MBR）。
 - 主引导记录结构，主引导记录分为3部分，首先1-446字节是调用下一步的机器码，447-510字节是分区表，511-512是0x55和0xAA。
 - 分区表，分区表的长度是64个字节，每项16字节，所以只能有4项，这就是一个硬盘之能有4个主分区的原因。而每个项中又由6部分组成，这里不详细展开，但这里要知道的是这4个分区只能有一个是激活分区。
- 硬盘启动，到这里根据上边的流程，把控制权交给了某个设备的某个分区，但具体启动又分为下边三种可能：
 - 卷引导记录，上边说过，四个分区只能有一个是激活的，计算机会读取这个激活的分区的第一个扇区，也就是卷引导记录（Volume boot record）。VBR会告诉计算机操作系统在分区里的位置，这样就可以加载操作系统了。
 - 扩展分区和逻辑分区，硬盘越来越大，四个主分区已经不够了，这就发明了扩展分区。规定4个分区中仅有1个可以被定义为扩展分区，扩展分区中又分为多个分区，这些分区被称为逻辑分区，逻辑分区中还可以包含逻辑分区，理论上是没有上限的。但很少有操作系统安装在扩展分区。
 - 启动管理器，这种情况下，计算机读取MBR前446个字节机器码后，不再把控制权交给某个分区，而是运行事先安装的bootloader，通常是GRUB。bootloader可以去找到操作系统，然后加载。
- 操作系统，操作系统接管硬件控制权。

上边所说其实也只是一种情况，UEFI和GPT又是另一种思路了。但这里写这些的目的只是要明白，我们的内核是要被bootloader所识别并加载的，即BIOS\->Bootloader\->Kernel。所以如何让bootloader识别内核是我们要做的第一件事。

### 正式开始
------
#### 让bootloader找到内核
如上边冗长的叙述，要让bootloadser（GRUB）找到我们，具体来说这段代码写在loader.s文件中。
```c
/*
 * 声明multiboot header所用到的内容
 *
 * grub在加载内核之前需要知道内核的基本信息，这里给grub的信息是标准的“Multiboot”。
 * 这里定义的“Multiboot header”通过硬编码来实现的。grub就是通过这些信息来确定内核可以
 * 被加载。
 */
.set MB_ALIGN,      1<<0                    /* 在页面边界上对齐加载的模块 */
.set MB_MEMINFO,    1<<1                    /* 提供内存map */
.set MB_MAGIC,      0x1BADB002              /* 这个魔法常量（magic number）让grub可以找到*/
.set MB_FLAGS,      MB_ALIGN | MB_MEMINFO   /* 这是Multiboot的“flag” */
.set MB_CHECKSUM,   - (MB_MAGIC + MB_FLAGS) /* 校验上边的常量，提供Multiboot */

/*
 * 这个section包含标记为内核的Multiboot header
 *
 * 这些魔法数字都是grub的multiboot标准定义的，按照标准作就可以。
 * grub将在内核最开始的8 KiB内，以32位边界对齐来搜索这个魔法数字。
 */
.section .multiboot
    .align 4
    .long MB_MAGIC
    .long MB_FLAGS
    .long MB_CHECKSUM
```
#### 从找到内核到把控制权交给C程序
GRUB找到Multiboot后，控制权交到我们手上，这时候要定义程序的入口、初始化处理器、调用高级别语言编写的内核部分等，loader.s剩下的部分如下：
```c
/* 
 * 这个段包含的数据在内核加载时会被初始化为0
 *
 * 内核是用CPP写的，CPP运行需要栈，所以这里申请4096 bytes（4 KiB）的空间给栈。
 */
.section .bss
    .align 16
    stack_bottom:
        .skip 4096
    stack_top:

/*
 * 这个段包含真正要运行的代码
 *
 * linker脚本指定_start为内核的入口，所以grub会在内核加载后跳到这个地方开始执行。
 * 这里没有返回值的原因是grub在加载好内核后就不运行了。
 */
.section .text
    _start:
        /*
         * grub把内核加载到32位保护模式运行，中断被关闭，分页被关闭，处理器的
         * 状态由Multiboot标准定义。内核有对机器的完全控制权。内核只能使用硬件
         * 提供的功能，其他功能都得自己实现，例如不能使用printf函数，除非内核
         * 自己实现了stdio.h的功能。现在没有任何安全限制，没有保护措施，不能
         * Debug，所有东西都要自己提供，但是令人兴奋的是，现在我们拥有至高无
         * 上的权限。
         */

        /*
         * 设置栈，将栈指针寄存器(esp)指向栈顶（x86系统栈是向下增长）。这里必须
         * 用汇编设置好，否则依靠栈的语言（这里特指C）将不能使用。
         */
        mov $stack_top, %esp

        /*
         * 在高级别内核被调用前初始化好处理器状态是很有必要的，这里已经做了
         * 最小化的初始化工作，但要注意的是，并没有完全初始化，例如GDT没有
         * 被加载，分页没有开启等。
         */

        /*
         * 进入高级别内核。
         * ABI要求在调用指令时栈是32位对齐（然后返回32位的指针）。栈一开
         * 始就是32位对齐，并且到目前为止没有向栈对push任何内容，所以，调用高级
         * 语言编写的函数吧！
         */
        call kernel_main

        /*
         * 如果系统没任何其他要做的事，从高级语言return了，就让系统陷入死循话，来
         * 做这些事：
         * 1. 关闭中断（在eflags中清除中断开启状态）。在这里其实在grub中已经关
         * 闭了中断，所以这一步是多余的，这里设置是为了将来开启了中断忘了关闭：）
         * 2. 等待下一个中断（hlt）到达，因为已经关闭了中断，所以这将锁定计算机。
         * 3. 如果因为某些奇怪的原因在上边的指令后还没有关闭计算机，跳到1再执行一次。
         */
        hang:
            cli
            hlt
            jmp hang

/*
 * 用_start保存当前位置减去它开始的位置的大小，后边用的着。
 */
.size _start, . - _start
```
这时候可以汇编一下上边的代码：
```bash
i686-elf-as loader.s -o loader.o
```
#### 高级语言实现内核
到现在为止，用汇编写了启动代码，并设置了处理器，是时候用高级语言编写了。
##### 两种运行环境
在构建交叉编译器一章知道了C运行有两种环境，一种是Freestanding，另一种是Hosted，前者表示没有C标准库可用，任何东西都要自己提供。而后者就是经常编写的用户态程序，有标准库和各种有用的运行时特性。
然而，有些头文件不是C标准库的一部分，而是编译器所提供的。因此在Freestanding模式下也是可用的，比如下边用到的<stdint.h>和<stddef.h>分别提供了intx\_t、uintx\_t和size\_t。
另外编译器提供的头文件还有<float.h>、<iso646.h>、<limits.h>、<stdarg.h>等，具体可以查看交叉编译器的如下目录：
```bash
cross/lib/gcc/i686-elf/8.2.0/include
```
##### 开始C语言内核
下边将用C写一个最简单的内核，将在VGA的文本模式下输出一串字符。
```c
/**
 * GCC提供的头文件
 */
#include <stddef.h> /* size_t */
#include <stdint.h> /* uint8_t */

void kernel_main()
{
    /* 0xB8000是x86的VGA文本模式缓存地址，要显示文字，向这个内存地址写数据即可 */
    uint8_t *video = (uint8_t*)0xB8000;
    const char *hello = "Hello World! From INWOX";

    /* 初始化终端，将其设置为灰色背景 */

    /*
     * 每个VGA buffer都是BBBBFFFFCCCCCCCC的结构
     * B是背景色
     * F是前景色
     * C是ASCII字符
     */

    /**
     * 文本模式颜色常量
     *
     * BLACK = 0,
     * BLUE = 1,
     * GREEN = 2,
     * CYAN = 3,
     * RED = 4,
     * MAGENTA = 5,
     * BROWN = 6,
     * LIGHT_GREY = 7,
     * DARK_GREY = 8,
     * LIGHT_BLUE = 9,
     * LIGHT_GREEN = 10,
     * LIGHT_CYAN = 11,
     * LIGHT_RED = 12,
     * LIGHT_MAGENTA = 13,
     * LIGHT_BROWN = 14,
     * WHITE = 15,
     */
    for (size_t i = 0; i < 25; i++)
        for (size_t j =0; j < 80; j++)
        {
            video[2 * (80 * i + j)] = ' ';
            video[2 * (80 * i + j) + 1] = 0x77;
        }

    /* 字符串长度23是硬编码了，后边这里会重构 */
    for (size_t i = 0; i < 23; i++)
    {
        video[2 * i] = hello[i];
        /* 灰底蓝字 */
        video[2 * i + 1] = 0x79;
    }
}
```
真好，虽然简单，但是还是打出了Hello Wrold的最强音😂。下边编译一下这个C文件：
```bash
i686-elf-gcc -c kernel.c -o kernel.o -std=gnu99 -ffreestanding -O2 -Wall -Wextra
```
由于在for循环中定义了循环变量，所以要C99支持。

#### 链接内核
现在已经有了一个.s汇编文件和一个.cC文件，汇编编译后生成两个.o文件，需要将两个文件链接成最终的可被grub识别的最终内核文件。当在开发用户态程序时，工具链将使用默认的链接脚本来链接程序，然而，这是内核，要自己写这个链接脚本。
```c
/**
 * bootloader在系统镜像中找下边指出的入口
 */
ENTRY(_start)

/**
 * 指定各个段在最终镜像中的位置
 */
SECTIONS {
    /**
     * 从1M处开始放的各种段，因为1M以内是x86保留的，不能用
     */
    . = 1M;

    /**
     * 首先放置multiboot header，因为bootloader只会在最开始的8KiB内找设置好的魔法数字
     * 接着放 .text section
     */
    .text BLOCK(4K) : ALIGN(4K)
    {
        *(.multiboot)
        *(.text)
    }

    /* 只读数据 */
    .rodata BLOCK(4K) : ALIGN(4K)
    {
        *(.rodata)
    }

    /* 可读可写数据（已被初始化）*/
    .data BLOCK(4K) : ALIGN(4K)
    {
        *(.data)
    }

    /* 可读可写数据（未被初始化）和栈 */
    .bss BLOCK(4K) : ALIGN(4K)
    {
        *(COMMON)
        *(.bss)
    }
    /*
     * 编译器可能会生成其他的section，默认情况下，会将它们
     * 放在具有相同名称的段中。 只需根据需要添加内容即可。
     */
}
```
现在，三个文件终于都完成了，可以用它们来构建最终的内核，下边用编译器作为链接器进行链接：
```
i686-elf-gcc -T linker.ld -o INWOX.bin -ffreestanding -O2 -nostdlib loadert.o kernel.o -lgcc
```

### 启动
如果你已经安装了GRUB，你可以用grub-file来检查刚链接好的文件是不是符号Multiboot的标准：
```bash
grub-file --is-x86-multiboot INWOX.bin
```
可以用`echo $?`来查看返回值，如果是0，则表示成功，若是1则失败。

#### 构建可启动的CD镜像
在检查成功后，可以真的启动这个操作系统了，首先需要创建包含GRUB的可启动的CD-ROM镜像，完成这个任务要用到grub-mkrescue和xorriso，具体操作参见Makefile部分内容：
```makefile
$(ISO): $(BUILD_DIR)/$(ARCH)/kernel/kernel.elf
	mkdir iso
	mkdir iso/boot
	mkdir iso/boot/grub
	cp $(BUILD_DIR)/$(ARCH)/kernel/kernel.elf iso/boot/kernel.elf
	echo 'set timeout=0'                   >  iso/boot/grub/grub.cfg
	echo 'set default=0'                   >> iso/boot/grub/grub.cfg
	echo ''                                >> iso/boot/grub/grub.cfg
	echo 'menuentry "INWOX" {'             >> iso/boot/grub/grub.cfg
	echo '    multiboot /boot/kernel.elf'  >> iso/boot/grub/grub.cfg
	echo '    boot'                        >> iso/boot/grub/grub.cfg
	echo '}'                               >> iso/boot/grub/grub.cfg
	grub-mkrescue --output=$(ISO) iso
	rm -rf iso

```
这里要安装xorriso，通过包管理器可以安装。

终于，大功告成！到这里生成了INWOX.iso，这是INWOX的第一步，😌。

#### 使用QEMU来测试系统
先用虚拟机来跑一下，相比其他虚拟机，QEMU更合适作为测试平台，使用下边命令来开始：
```bash
qemu-system-i386 -cdrom INWOX.iso
```
如果不出意外，你也会看到如下效果：
![INWOX](https://inlow.xiaojumao.club/INLOW.png)

#### 使用真机测试系统
只能在虚拟机上玩始终是没什么感觉，在物理机器上跑才更开心，正好grub-mkrescue所产生的ISO文件可以工作在实体机和虚拟机，下边把INWOX.iso写到U盘中，做一个系统盘：
```bash
sudo dd if=myos.iso of=/dev/sdx && sync
```
如果使用Windows系统，推荐使用Rufus来制作启动盘。
现在，只要在BIOS中配置好启动顺序，就可以从U盘启动了。


### 参考资料
-------

[Bare\_Bones](https://wiki.osdev.org/Bare_Bones)
