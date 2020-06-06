> 本篇复制于本人之前的Blog：https://blog.inlow.online/2019/02/27/Malloc-and-Free/

上篇结尾说这篇要实现一个malloc和free，没错，但我们不仅仅要实现一个malloc和free，更要好好说说它的来龙去脉。

malloc和free是libc的stdlib中两个函数，要能更好的理解操作系统的运行机制，我们先来看看什么是libc。
### C标准库
libc是标准C库的简称，它提供了诸如内存操作（stdlib.h）、字符串操作（string.h）、I/O操作（stdio.h）等工具，当然C库提供的是C语言的标准接口，另外还添加了POSIX标准的一些扩展。C++程序也可以使用libc提供的接口，或者是在libc上再进行一次封装。在我们平时写程序时，libc将会自动链接到我们的可执行文件中。
libc是那么的重要，但同样也特别繁杂，所以libc不一定要完全自己实现，事实上有很多开源的C库，我们可以对这些库进行修改以适应于自己的操作系统，下边是几个著名的C/POSIX标准库实现：
- musl
- uClibc
- dietlibc
- glibc
- Google's Bionic

这几个实现各有优劣，如果想详细了解它们的区别，可以参考[这里](http://www.etalabs.net/compare_libcs.html)。
但我还是更喜欢自己从头到尾做一遍，可能很多方面比不上上边成熟的解决方案，但实现的过程中学到的知识是无价的。同时自己实现也有优势，比如可以无缝的与自己的内核集成，不需要中间的移植层，你也可以更好的控制留给应用的接口，总之，自己做，自己就是神。
在我们平时开发程序时，编译器会在本地找依赖的头文件和函数库，比如在
```
/usr/include
/usr/lib
```
中找。这些本机目录当然不能被我们正在开发的OS使用，但我们可以给自己的OS实现一个包含这些文件的目录，比如：
```
/Users/junping/Programming/INLOW-OS/sysroot/usr/include
/Users/junping/Programming/INLOW-OS/sysroot/usr/lib
```
我们的操作系统会假定`/Users/junping/Programming/INLOW-OS/sysroot/`是根目录，也被叫做sysroot。
我们可以想象sysroot就是我们操作系统的根目录，我们的内核、标准库和将来的其他程序都会被构建在这个目录下。

上边一直在说libc，其实还有一个libk，他们是同一个库（实现方法、部分函数可能也不同）的不同版本，libc给用户态使用，libk给内核使用。在构建交叉编译器那章我们就知道程序有两种类别，一个是独立程序（freestanding）另一个是要借助环境支持的程序（hosted），它两个的区别就是独立库（libk）不包含任何在用户态工作的代码，比如系统调用。但现在我们只有内核态，所以接下来的构建，只会构建一个libk，libc敬请期待。

### 开始构建C标准库
我们之前的项目结构是这样
```
.
├── LICENSE
├── Makefile
├── README.md
├── build-config
│   └── config.mk
└── kernel
    ├── Makefile
    ├── include(dir)
    └── src(dir)
```
现在要实现自己的libc，所以我们新建一个libc目录，项目结构变成这样：
```
.
├── LICENSE
├── Makefile
├── README.md
├── build-config
│   └── config.mk
├── kernel
│   ├── Makefile
│   ├── include(dir)
│   └── src(dir)
└── libc
    ├── Makefile
    ├── include(dir)
    └── src(dir)
```
最终编译后要生成sysroot目录，来存放libc/编译后的C标准库。

#### 我们要做什么
malloc要做的是给它一个大小（单位字节）然后它返回一块连续的内存，若失败返回0，就这么简单，但在实现malloc之前，我们可以先实现一个可以分配连续页的方法，这个方法要实现的就是给一个需要的页的数量，然后返回连续页的首地址（虚拟地址）。

#### 实现malloc前的准备工作
如何实现这个功能呢？我们现在手头有的工具（函数）有物理内存的push和pop方法，还有物理内存到虚拟内存的映射方法，其实有这些就足以实现分配连续页的功能了。
假设我们需要分配连续的pages_number个页面，首先我们需要找到这么大的一块物理内存，这个简单，我们只需多次从内存栈中pop出物理页面就可以，比如现在我们用数组physicalAddresses[pages_number]来存放这些物理页，代码如下：
```c
for (size_t i = 0; i < pages_number; i++)
{
    physicalAddresses[i] = PhysicalMemory::popPageFrame();
    if (!physicalAddresses[i])
        return 0;
}
```
有了物理页，我们接着找连续的虚拟页以映射这些物理页，由于现在只有内核空间，还没有用户空间，所以就从页目录的第768个开始找空闲页，我们知道每个页目录项指向一个页表，包含1024个页表项，所以可以写出如下的代码：
```c
for (size_t pdOffset = 0x300; pdOffset < 0x400; pdOffset++)
{
    for (size_t ptOffset = 0; ptOffset < 0x400; ptOffset++)
    {
        size_t pd = pdOffset;
        size_t pt = ptOffset;
        size_t foundPages = 0;

        while (foundPages <= pages_number)
        {
            uintptr_t* pageDirItem = (uintptr_t*)(RECURSIVE_MAPPING + 0x3FF000 + 4 * pd);
            uintptr_t* pageTableItem = (uintptr_t*)(RECURSIVE_MAPPING + 0x1000 * pd + 4 * pt);

            /* 若当前页目录项没有被使用，则直接有4M（1024页）可以使用 */
            if (!*pageDirItem)
            {
                foundPages += 1024;
                pd++;
                pt = 0;
                continue;
            }
            /* 若遇到页表项被使用，则前后不连续，break掉，重新找 */
            if (*pageTableItem)
                break;
            pt++;
            foundPages++;
            if (pt >= 1024)
            {
                pd++;
                pt = 0;
            }
        }
        if (foundPages >= pages_number)
            /* 将pdOffset、ptOffset后的pages_number个页映射到物理地址 */
    }
}
```
通过上边的方法我们找到了足以映射物理地址的虚拟地址，具体映射就好说了，可以使用上一篇[内存管理](https://blog.inlow.online/2019/02/25/Memory-Management/)中实现的mapAt方法。
现在可以分配一个指定大小的虚拟内存了，有分配就要有释放，释放如何实现呢？
其实很直接，我们要先把这块虚拟地址对应的物理地址找到，然后把这个物理地址push回物理内存管理栈，由于虚拟地址是连续的，所以只有知道首地址和这块空间的长度就可以找到整个的这块内存，最后再把虚拟地址和物理地址取消映射就可以了，代码实例如下：
```c
for (size_t i = 0; i < pages_number; i++)
{
    inlow_phy_addr_t physicalAddress = getPhysicalAddress(virtualAddress);
    unMap(virtualAddress);
    PhysicalMemory::pushPageFrame(physicalAddress);
    virtualAddress += 0x1000;
}
```
#### 实现malloc
到此为止，malloc的准备工作做好了，开始实施malloc。在实施之前，再讲一下malloc的详细情况，当然malloc的实现千万种，我这里只说INLOW采用的。
不知道你有没有想过这个问题，每次我们调用free来释放空间时只是简单的传入了一个地址，并没有告诉要清空这块地址到底有多大，但free总是能很聪明的帮我们把内存还给OS，这是为什么呢？不用我多说，你肯定也猜到是malloc-free机制中肯定有一个结构来保存分配的每一块信息的大小，只有这样才能精确的释放正确的空间。这个保存分配大小信息的结构我们称之为内存控制块，结构如下：
```c
typedef struct Mem_Ctrl_Blk
{
    size_t magic;
    size_t size;
    struct Mem_Ctrl_Blk* prev;
    struct Mem_Ctrl_Blk* next;
} Mem_Ctrl_Blk;
```
内存控制块有4中类型，分别是大块（MAGIC_BIG_MCB）、可用块（MAGIC_FREE_MCB）、不可用块（MAGIC_USED_MCB）和大块的结尾块（MAGIC_END_MCB）。每次申请内存都会多申请两个内存控制块的空间，一个放在内存最后一个放在最开始，然后就可以通过指针将这些控制块链接起来，形成一个可用内存的链表，每次调用malloc时都会沿这个链表去找一块足够大的内存返回给用户，如果这块内存比用户所需要的内存加内存控制块还大，那么就把这块内存分为两部分，一块是用户所要的大小，返回给用户，另一块是一个包含内存控制块的结构，再链入空闲内存链表，等待下次分配。这是在空闲链表上找到足够大的内存片段的时候，如果没有足够大的则会去物理内存管理器那里再申请一块足够大的内存，然后链接到上述的空闲链表中，并把用户需要的大小部分返回给用户，由于每次申请物理内存都是按页对齐，最小是4KB，所以返回给用户后还可能有剩余，这些剩余部分就等待下次分配。
现在你可能会有疑惑，明明一个MCB中已经有了两个分别指向前后的指针，已经可以链成链表，为什么每次申请物理内存还要多加两个内存控制块分别放在最开始和最末尾呢？这个问题很好，其实在free释放内存后并不是直接把内存还给OS，而是先放到由malloc-free维护的空闲内存链表，当这个链表足够大（最小4KB）再一次性返回给OS，如何高效的判断何时这个链表够大呢？这里是通过多申请的这个MCB来实现的，就是每次到物理内存管理器申请内存都会在这块内存的开始和结尾放入分别一个MCB，分别标示是一个Big MCB的开头和结尾，然后开头的MCB保存整个这块内存的信息，并把它的next域设为NULL，然后把两个MCB中间的内存返回给内存申请者，并将它们用指针连接，如下图（此图假设每次向物理内存最少申请4个页面）：
![malloc](https://inlow.xiaojumao.club/image/png/malloc.png)
在每次free时，要释放的内存控制块如果能和前后邻接的内存控制块合并则合并，然后判断要释放的内存控制块的prev域是否是NULL，如果是，则说明这个是所在大块的第一块，如果这时候它的next域还是分配大块时的最后一块，那么就说明这整个大块可以被释放了，遂释放。
通过上边的理论，我们的代码实现如下：
```c
void* malloc(size_t size)
{
    if (size == 0)
        size = 16;
    size_t blockSize = sizeof(Mem_Ctrl_Blk);
    /* 16字节对齐 */
    size = ALIGN_UP(size, 16);
    size_t totalSize = blockSize + size;

    __lockHeap();

    Mem_Ctrl_Blk* currentBigBlock = firstBigBlock;
    Mem_Ctrl_Blk* currentBlock = currentBigBlock + 1;

    while (1)
    {
        switch (currentBlock->magic)
        {
            case MAGIC_FREE_MCB:
                if (currentBlock->size >= totalSize)
                {
                    /* 找到需要的块 */
                    if (currentBlock->size > totalSize + blockSize)
                    {
                        __splitBlock(currentBlock, size);
                    }
                    currentBlock->magic = MAGIC_USED_MCB;
                    __unlockHeap();
                    return (void*) (currentBlock + 1);
                }
                else
                {
                    currentBlock = currentBlock->next;
                }
                break;
            case MAGIC_USED_MCB:
                currentBlock = currentBlock->next;
                break;
            case MAGIC_END_MCB:
                /* 若遇到大内存控制块结束，去下一个大内存控制块找，若还没有，则分配新的Big_MCB*/
                if (currentBigBlock->next)
                {
                    currentBigBlock = currentBigBlock->next;
                    currentBlock = currentBigBlock + 1;
                }
                else
                {
                    currentBigBlock = __allocateBigBlock(currentBigBlock, totalSize);
                    currentBlock = currentBigBlock + 1;
                    if (!currentBigBlock)
                    {
                        __unlockHeap();
                        return NULL;
                    }
                }
                break;
            default:
                __unlockHeap();
                return NULL;
        }
    }
}

/* ================================== */

void free(void* addr)
{
    if(addr == NULL)
        return;
    __lockHeap();

    Mem_Ctrl_Blk* block = (Mem_Ctrl_Blk*) addr - 1;
    block->magic = MAGIC_FREE_MCB;

    /* 如果释放的内存可以和前后合并，则合并 */
    if (block->prev && block->prev->magic == MAGIC_FREE_MCB)
    {
        block = __unifyBlocks(block->prev, block);
    }
    if (block->next->magic == MAGIC_FREE_MCB)
    {
        block = __unifyBlocks(block, block->next);
    }
    /* 如果是凑够了一整个大的Block，则返回给OS */
    if (block->prev == NULL && block->next->magic == MAGIC_END_MCB)
    {
        Mem_Ctrl_Blk* bigBlock = block - 1;
        if (bigBlock->prev)
        {
            bigBlock->prev->next = bigBlock->next;
        }
        if (bigBlock->next)
        {
            bigBlock->next->prev = bigBlock->prev;
        }
        unmapPages(bigBlock, bigBlock->size / PAGESIZE);
    }
    __unlockHeap();
}
```

#### malloc到底如何工作
malloc和free的基础知识讲完了，我们来手动运行一次malloc，加深对这个过程的理解。假设现在是第一次运行malloc，也就是空闲内存链表中没有任何可用内存，现在只有一个大块，也就是初始化的空大块，它只有两个内存控制块，一个头，一个尾，中间没有可用内存。我们用另外一个指针firstBigBlock指向它，作为每次遍历空闲内存链表的开始如图：
```
 +----------+
 |//////////+
 +----------+ <------ MAGIC_END_MCB
 |//////////|
 +----------+ <------ MAGIC_BIG_MCB
             \_______firstBigBlock
 ```
现在假如执行了`malloc(sizeof(int))`，malloc会先判断传入的size是否是0，如果是0，则分配默认的16字节，如果不是0，比如这里int是4字节，还是会被向上对齐到16字节，16字节是malloc申请内存的下限，然后再给这个16字节加上一个内存控制块的大小（注意这里加的内存控制块大小不是为大块中前后两个内存控制块加空间，而是为用户需要的这块内存所附加的内存控制块来增加的空间），所以现在的总大小是20字节，然后进入空闲内存列表找是否有足够20字节的空间来返回，找的方法是从最开始设置的firstBigBlock处开始，也就是判断`currentBigBlock + 1`是否是空闲的，由于是最开始，`currentBigBlcok + 1`处其实是最开始的空大块的第二个节点，也就是被标记为MAGIC_END_MCB的节点，所以并没有在空闲内存列表中找到可用内存。下一步是判断当前所找的大块有没有链接到下一个大块，如果有，则进入下个找，这里很明显没有，则去申请更多的内存，我们是通过调用`__allocateBigBlock`方法，这个方法要做的是去申请20字节的大块的连续虚拟空间，再额外申请两个内存控制块，作为大块的开头和结尾，并链在我们刚才最后所找的大块之后，然后返回刚申请的大块起始地址，但要注意的是这里是页对齐的，也就是说不够4K的部分要补足4K，所以这里它一共申请了4K的空间，现在的示意图如下：
```
 +----------+
 |//////////|
 +----------+ <------ MAGIC_END_MCB
 |          |
 |          |
 |          | <------ 4K - 3 * sizeof(MCB)
 |          |
 |          |
 +----------+
 |//////////+
 +----------+ <------ MAGIC_FREE_MCB
 |//////////|
 +----------+ <------ MAGIC_BIG_MCB   <-----+
              \_______返回这里               |
                                            |
                                            |
                                            |
 +----------+                               |
 |//////////+                               |
 +----------+ <------ MAGIC_END_MCB         |
 |//////////|                               |
 +----------+ <------ MAGIC_BIG_MCB   <-----+
             \_______firstBigBlock
```
现在我们继续从返回的位置加1处找内存，发现正好是标为FREE的内存控制块，并且大小足够（我们只要20Bytes，这里有4K），并且4K比所要的20字节再加一个内存控制块的大小还大，所以将这个内存控制块再拆分，前一部分返回给用户，后一部分加个内存控制块然后链入链表，如下图：

```
 +----------+
 |//////////|
 +----------+ <------ MAGIC_END_MCB   <-----+
 |          |                               |
 +----------+                               |
 |//////////|                          /----+
 +----------+ <------ MAGIC_FREE_MCB
 |申请的16字节|                          \____
 +----------+ <------ 返回给用户              |
 |//////////+                               |
 +----------+ <------ MAGIC_USED_MCB   <----+
 |//////////|
 +----------+ <------ MAGIC_BIG_MCB   <-----+
                                            |
                                            |
                                            |
                                            |
 +----------+                               |
 |//////////+                               |
 +----------+ <------ MAGIC_END_MCB         |
 |//////////|                               |
 +----------+ <------ MAGIC_BIG_MCB   <-----+
             \_______firstBigMCB
```

#### 再看free
上边我们完整的模拟了一次malloc的执行过程，再来看free。
假设我们就是在执行完上述malloc后就直接调用free，看看会发生什么。free传进来的是用户所要释放的内存地址，所以只要在这个地址上减去一个内存控制块的大小就可以访问这块内存的信息，因为要释放，所以先把它的类型标为可用（MAGIC_FREE_MCB），然后去和它所在链表前后位置合并（若能合并），我们知道这个内存控制块的前一个内存控制块是标示大块的块，但我们刚才分配内存时并没有把这个指向前一个的指针指向大块，所以`block->prev`为空，不能向前合并；然后看后边，后边是刚才分配剩下的一块被标为FREE的内存控制块，都是FREE，可以合并，遂合并。最后再判断一下合并后的内存控制块是不是组成了一个完整的空闲大块，发现正是，所以直接把整块大块返回给OS，free结束。

今天的任务结束了，明天打算~~可以在INLOW打字~~实现多任务，晚安。


### 参考资料
[C Library](https://wiki.osdev.org/C_Library)
[Creating a C Library](https://wiki.osdev.org/Creating_a_C_Library)
[Meaty Skeleton](https://wiki.osdev.org/Meaty_Skeleton)
[Writing a memory manager](https://wiki.osdev.org/Writing_a_memory_manager)
[malloc和free的实现原理](https://michaelyou.github.io/2015/03/27/malloc%E5%92%8Cfree%E7%9A%84%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86/)
