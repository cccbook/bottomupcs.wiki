# 第1章。通用Unix和高级C语言

Chapter 1. General Unix and Advanced C

## 所有东西都是文件! (Everything is a file!)

类unix系统(如Linux或BSD)经常引用的一个原则是，一切都是文件。

An often-quoted tenet of UNIX-like systems such as Linux or BSD is everything is a file.

想象一个文件在一个熟悉的环境中，比如一个文字处理器。对于这个虚构的字处理文件，我们可以使用两种基本操作:

1。读取它(从文字处理器中保存的现有数据)。
2。写入(来自用户的新数据)。

考虑一些附加到计算机上的常见事物，以及它们如何与我们的基本文件操作相关联:

1。屏幕
2。键盘
3.一台打印机
4所示。一个光盘

Imagine a file in the context of something familiar like a word processor. There are two fundamental operations we could use on this imaginary word processing file:

1. Read it (existing saved data from the word processor).
2. Write to it (new data from the user).

Consider some of the common things attached to a computer and how they relate to our fundamental file operations:

1. The screen
2. The keyboard
3. A printer
4. A CD-ROM


屏幕和打印机都类似于只写的文件，但是信息不是存储在磁盘上，而是显示在屏幕上的点或页面上的行。键盘就像一个只读文件，数据来自用户提供的击键。CD-ROM与此类似，但数据不是随机从用户那里获得的，而是直接存储在磁盘上。

The screen and printer are both like a write-only file, but instead of being stored as bits on a disk the information is displayed as dots on a screen or lines on a page. The keyboard is like a read only file, with the data coming from keystrokes provided by the user. The CD-ROM is similar, but rather than randomly coming from the user the data is stored directly on the disk.

因此，文件的概念是对数据接收器或数据源的良好抽象。因此，它是对所有可能连接到计算机上的设备的完美抽象。这种认识是UNIX的强大功能，在整个平台的设计中都很明显。向程序员提供硬件抽象是操作系统的基本角色之一。


说抽象是支撑所有现代计算的主要概念，这可能并不过分。没有人能够理解从设计现代用户界面到现代CPU的内部工作原理的一切，更不用说自己构建它了。对于程序员来说，抽象是允许我们合作和发明的通用语言。


学习在抽象中导航可以让你更深入地了解如何以最好和最创新的方式使用抽象。在这本书中，我们关注的是底层的抽象;应用程序和操作系统之间，操作系统和硬件之间。在这之上还有更多的层次，每一层都配得上自己的书。随着这些章节的进展，您将有望深入了解现代操作系统所呈现的抽象。

Thus the concept of a file is a good abstraction of either a sink for, or source of, data. As such it is an excellent abstraction of all the devices one might attach to the computer. This realisation is the great power of UNIX and is evident across the design of the entire platform. It is one of the fundamental roles of the operating system to provide this abstraction of the hardware to the programmer.

It is probably not too much of a stretch to say abstraction is the primary concept that underpins all modern computing. No one person can understand everything from designing a modern user-interface to the internal workings of a modern CPU, much less build it all themselves. To programmers, abstractions are the common language that allows us to collaborate and invent.

Learning to navigate across abstractions gives one greater insight into how to use the abstractions in the best and most innovative ways. In this book, we are concerned with abstractions at the lowest layers; between applications and the operating system and the operating system and hardware. Many more layers lie above this, each worthy of their own books. As these chapters progress, you will hopefully gain some insight into the abstractions presented by a modern operating system.

图1.1。抽象 (Figure 1.1. Abstraction)

![Figure 1.1. Abstraction](http://www.bottomupcs.com/chapter00/figures/abstraction.png)

## 实现抽象 (Implementing abstraction)

通常，抽象是由通常称为应用程序编程接口(API)的东西实现的。API是一个有点模糊的术语，在各种编程工作的上下文中意味着不同的东西。从根本上说，程序员设计一组函数并记录它们的接口和功能，其原则是提供API的实际实现是不透明的。

例如，许多大型web应用程序提供了通过HTTP访问的API。通过这种方法访问数据肯定会触发许多复杂的远程过程调用、数据库查询和数据传输，所有这些对只接收契约数据的最终用户来说都是不透明的。

熟悉面向对象语言(如Java、Python或c++)的人应该熟悉类提供的抽象。方法为类提供接口，但抽象实现。


In general, abstraction is implemented by what is generically termed an Application Programming Interface (API). API is a somewhat nebulous term that means different things in the context of various programming endeavours. Fundamentally, a programmer designs a set of functions and documents their interface and functionality with the principle that the actual implementation providing the API is opaque.

For example, many large web applications provide an API accessible via HTTP. Accessing data via this method surely triggers many complicated series of remote procedure calls, database queries and data transfers, all of which are opaque to the end user who simply receives the contracted data.

Those familiar with object-oriented languages such as Java, Python or C++ would be familiar with the abstraction provided by classes. Methods provide the interface to the class, but abstract the implementation.

## 用C实现抽象 (Implementing abstraction with C)

在Linux内核和其他大型C代码库中，缺少面向对象的内置概念的一种常用方法是函数指针。学习阅读这个习惯用法是浏览大多数大型C代码库的关键。通过理解如何阅读代码中提供的抽象，可以理解内部API设计。

A common method used in the Linux kernel and other large C code bases, which lack a built-in concept of object-orientation, is function pointers. Learning to read this idiom is key to navigating most large C code bases. By understanding how to read the abstractions provided within the code an understanding of internal API designs can be built.

例1.1。带有函数指针的抽象

Example 1.1. Abstraction with function pointers

```c
#include <stdio.h>

/* The API to implement */
struct greet_api
{
	int (*say_hello)(char *name);
	int (*say_goodbye)(void);
};

/* Our implementation of the hello function */
int say_hello_fn(char *name)
{
	printf("Hello %s\n", name);
	return 0;
}

/* Our implementation of the goodbye function */
int say_goodbye_fn(void)
{
	printf("Goodbye\n");
	return 0;
}

/* A struct implementing the API */
struct greet_api greet_api =
{
	.say_hello = say_hello_fn,
	.say_goodbye = say_goodbye_fn
};

/* main() doesn't need to know anything about how the
 * say_hello/goodbye works, it just knows that it does */
int main(int argc, char *argv[])
{
	greet_api.say_hello(argv[1]);
	greet_api.say_goodbye();

	printf("%p, %p, %p\n", greet_api.say_hello, say_hello_fn, &say_hello_fn);

	exit(0);
}

```

上面的代码是在Linux内核和其他C程序中反复使用的最简单的构造示例。让我们来看看一些具体的元素。


我们从定义API (struct greet_api)的结构开始。名称用指针标记括在括号中的函数描述了一个函数指针[1]。函数指针描述它必须指向的函数的原型;将其指向没有正确返回类型或参数的函数至少会生成编译器警告;如果留在代码中，可能会导致错误的操作或崩溃。


然后是API的实现。通常，对于更复杂的功能，您会看到一个习语，其中API实现函数将仅作为其他函数的包装器，这些函数通常由一个或两个下划线构成(即say_hello_fn()将调用另一个函数_say_hello_function())。这有几个用途;一般来说，它涉及到将更简单和更小的部分(例如，编组或检查参数)与更复杂的实现分离，这通常会简化内部工作中发生重大变化的路径，同时确保API保持不变。然而，我们的实现非常简单，甚至不需要它自己的支持功能。在各种项目中，单下划线、双下划线甚至三下划线的函数前缀意味着不同的含义，但通常它是一个直观的警告，即函数不应该直接从“超越”API调用。

其次，我们在struct greet_api greet_api中填写函数指针。函数的名称是指针;因此，不需要获取函数的地址(即&say_hello_fn)。


最后，我们可以通过main结构调用API函数。


在浏览源代码时，您会经常看到这个习惯用法。下面的小例子来自include/linux/virtio.h 在Linux内核源码中说明:


Code such as the above is the simplest example of constructs used repeatedly throughout the Linux Kernel and other C programs. Let's have a look at some specific elements.

We start out with a structure that defines the API (struct greet_api). The functions whose names are encased in parentheses with a pointer marker describe a function pointer[1]. The function pointer describes the prototype of the function it must point to; pointing it at a function without the correct return type or parameters will generate a compiler warning at least; if left in code will likely lead to incorrect operation or crashes.

We then have our implementation of the API. Often for more complex functionality you will see an idiom where API implementation functions will only be a wrapper around other functions that are conventionally prepended with one or or two underscores[2] (i.e. say_hello_fn() would call another function _say_hello_function()). This has several uses; generally it relates to having simpler and smaller parts of the API (marshalling or checking arguments, for example) separate from more complex implementation, which often eases the path to significant changes in the internal workings whilst ensuring the API remains constant. Our implementation is very simple, however, and doesn't even need it's own support functions. In various projects, single-, double- or even triple-underscore function prefixes will mean different things, but universally it is a visual warning that the function is not supposed to be called directly from "beyond" the API.

Second to last, we fill out the function pointers in struct greet_api greet_api. The name of the function is a pointer; therefore there is no need to take the address of the function (i.e. &say_hello_fn).

Finally we can call the API functions through the structure in main.

You will see this idiom constantly when navigating the source code. The tiny example below is taken from include/linux/virtio.h in the Linux kernel source to illustrate:

例 1.2。在 include/linux/virtio.h 的抽象定義

Example 1.2. Abstraction in include/linux/virtio.h

```c
/**
 * virtio_driver - operations for a virtio I/O driver
 * @driver: underlying device driver (populate name and owner).
 * @id_table: the ids serviced by this driver.
 * @feature_table: an array of feature numbers supported by this driver.
 * @feature_table_size: number of entries in the feature table array.
 * @probe: the function to call when a device is found.  Returns 0 or -errno.
 * @remove: the function to call when a device is removed.
 * @config_changed: optional function to call when the device configuration
 *    changes; may be called in interrupt context.
 */
struct virtio_driver {
        struct device_driver driver;
        const struct virtio_device_id *id_table;
        const unsigned int *feature_table;
        unsigned int feature_table_size;
        int (*probe)(struct virtio_device *dev);
        void (*scan)(struct virtio_device *dev);
        void (*remove)(struct virtio_device *dev);
        void (*config_changed)(struct virtio_device *dev);
#ifdef CONFIG_PM
        int (*freeze)(struct virtio_device *dev);
        int (*restore)(struct virtio_device *dev);
#endif
};
```

只需要模糊地理解这个结构就是虚拟I/O设备的描述。我们可以看到，这个API的用户(设备驱动程序的作者)期望提供一些功能，这些功能将在系统运行期间(探测新硬件时，当硬件被删除时，等等)在各种条件下被调用。它还包含一系列数据;结构中应填入相关数据。

从这样的描述符开始通常是理解各种内核代码层的最简单方法。

It's only necessary to vaguely understand that this structure is a description of a virtual I/O device. We can see the user of this API (the device driver author) is expected to provide a number of functions that will be called under various conditions during system operation (when probing for new hardware, when hardware is removed, etc.). It also contains a range of data; structures which should be filled with relevant data.

Starting with descriptors like this is usually the easiest way to begin understanding the various layers of kernel code.

## 库 (Libraries)

库有两个角色来说明抽象。

允许程序员重用通常访问的代码。

* 充当一个黑盒子，为程序员实现功能。

例如,图书馆在JPEG文件中实现访问原始数据的优势,许多程序要访问图像文件都可以使用相同的库和程序员构建这些程序不需要担心JPEG文件格式的具体细节,但可以集中他们的努力在他们的程序想要做什么形象。


UNIX平台的标准库一般称为libc。它提供了系统的基本接口:基本调用，如read()、write()和printf()。这个API由一个叫做POSIX的规范完整地描述。它可以在线免费获得，并描述了构成标准UNIX API的许多调用。


大多数UNIX平台广泛地遵循POSIX标准，尽管它们之间的差别很小，但有时很重要(因此各种GNU autotools的复杂性，它们常常试图为您抽象这些差异)。Linux有许多POSIX没有指定的接口;编写专门使用它们的应用程序会降低应用程序的可移植性。


库是具有许多细节的基本抽象。后面的章节将更详细地描述库是如何工作的。

Libraries have two roles which illustrate abstraction.

* Allow programmers to reuse commonly accessed code.
* Act as a black box implementing functionality for the programmer.

For example, a library implementing access to the raw data in JPEG files has both the advantage that the many programs that wish to access image files can all use the same library and the programmers building these programs do not need to worry about the exact details of the JPEG file format, but can concentrate their efforts on what their program wants to do with the image.

The standard library of a UNIX platform is generically referred to as libc. It provides the basic interface to the system: fundamental calls such as read(), write() and printf(). This API is described in its entirety by a specification called POSIX. It is freely available online and describes the many calls that make up the standard UNIX API.

Most UNIX platforms broadly follow the POSIX standard, though often differ in small but sometimes important ways (hence the complexity of the various GNU autotools, which often try to abstract away these differences for you). Linux has many interfaces that are not specified by POSIX; writing applications that use them exclusively will make your application less portable.

Libraries are a fundamental abstraction with many details. Later chapters will describe how libraries work in much greater detail.

## 文件描述符 (File Descriptors)

UNIX程序员首先要了解的一件事是，每个运行的程序都从三个已经打开的文件开始:

One of the first things a UNIX programmer learns is that every running program starts with three files already opened:

> 表1.1。Unix提供的标准文件
> Table 1.1. Standard Files Provided by Unix

描述性名称 Descriptive Name |	短名称 Short Name	| 文件号码 File Number	| 描述 Description
-----------------|----------------------|---------------|-------------------
标准輸入 Standard In	 |	stdin	 |	0	 |	从键盘输入 Input from the keyboard
标准輸出 Standard Out	 |	stdout	 |	1	 |	输出到控制台Output to the console
标准錯誤 Standard Error	 |	stderr	 |	2	 | 错误输出到控制台 Error output to the console

图1.2。默认的Unix文件
Figure 1.2. Default Unix Files

![Figure 1.2. Default Unix Files](http://www.bottomupcs.com/chapter00/figures/stdfds.png)

这就提出了一个问题:一个打开的文件代表什么?打开调用返回的值称为文件描述符，本质上是内核保存的打开文件数组的索引。

This raises the question of what an open file represents. The value returned by an open call is termed a file descriptor and is essentially an index into an array of open files kept by the kernel.

图1.3。抽象
Figure 1.3. Abstraction

![Figure 1.3. Abstraction](http://www.bottomupcs.com/chapter00/figures/file-descriptors.png)

>文件描述符是内核存储的文件描述符表的索引。内核创建一个文件描述符以响应一个打开的调用，并将文件描述符与底层类文件对象的抽象相关联，这些对象是实际的硬件设备、文件系统或其他东西。因此，进程的读写调用引用文件描述符被内核路由到正确的位置，从而最终完成一些有用的工作。

简而言之，文件描述符是进入内核底层硬件抽象的网关。物理设备抽象的总体视图如图1.3“抽象”所示。


从最低级别开始，操作系统要求程序员创建一个设备驱动程序，以便能够与硬件设备通信。这个设备驱动程序被编写到内核提供的API中，就像在示例1.2中一样，“包含/linux/virtio.h中的抽象”;设备驱动程序将提供内核根据各种需求调用的一系列函数。在上面的简化示例中，我们可以看到驱动程序提供了一个读写函数，该函数将被调用，以响应文件描述符上的类似操作。设备驱动程序知道如何将这些通用请求转换为特定设备的特定请求或命令。


为了向用户空间提供抽象，内核通过设备层提供了一个文件接口。主机上的物理设备由特殊文件系统(如/dev)中的文件表示。在类unix系统中，所谓的设备节点具有所谓的主节点和次节点，这允许内核将特定的节点与其底层驱动程序关联起来。这些可以通过ls识别，如示例1.3“主和次数字示例”所示。

> File descriptors are an index into a file descriptor table stored by the kernel. The kernel creates a file descriptor in response to an open call and associates the file descriptor with some abstraction of an underlying file-like object, be that an actual hardware device, or a file system or something else entirely. Consequently a process's read or write calls that reference that file descriptor are routed to the correct place by the kernel to ultimately do something useful.

In short, the file descriptor is the gateway into the kernel's abstractions of underlying hardware. An overall view of the abstraction for physical-devices is shown in Figure 1.3, “Abstraction”.

Starting at the lowest level, the operating system requires a programmer to create a device driver to be able to communicate with a hardware device. This device driver is written to an API provided by the kernel just like in Example 1.2, “Abstraction in include/linux/virtio.h”; the device driver will provide a range of functions which are called by the kernel in response to various requirements. In the simplified example above, we can see the drivers provide a read and write function that will be called in response to the analogous operations on the file descriptor. The device driver knows how to convert these generic requests into specific requests or commands for a particular device.

To provide the abstraction to user-space, the kernel provides a file-interface via what is generically termed a device layer. Physical devices on the host are represented by a file in a special file system such as /dev. In UNIX-like systems, so-called device-nodes have what are termed a major and a minor number, which allow the kernel to associate particular nodes with their underlying driver. These can be identified via ls as illustrated in Example 1.3, “Example of major and minor numbers”.

例1.3。大数和小数的例子
Example 1.3. Example of major and minor numbers

```bash
$ ls -l /dev/null /dev/zero /dev/tty
crw-rw-rw- 1 root root 1, 3 Aug 26 13:12 /dev/null
crw-rw-rw- 1 root root 5, 0 Sep  2 15:06 /dev/tty
crw-rw-rw- 1 root root 1, 5 Aug 26 13:12 /dev/zero
```

这将我们带到文件描述符，它是用户空间用来与底层设备通信的句柄。从广义上讲，当文件被打开时，内核使用路径信息将文件描述符映射到提供适当读写API等内容的对象。当此打开针对设备时(上面的/dev/sr0)，打开的设备节点的主节点和次节点提供了内核需要的信息，以找到正确的设备驱动程序并完成映射。然后，内核将知道如何将进一步调用路由到设备驱动程序提供的底层函数，比如read。

非设备文件的操作方式类似，不过中间有更多层。这里的抽象是挂载点;挂载文件系统的双重目的是设置映射，以便文件系统知道提供存储的底层设备，而内核知道在挂载点下打开的文件应该定向到文件系统驱动程序。与设备驱动程序一样，文件系统被写入内核提供的特定通用文件系统API。

在现实生活中，确实有许多其他层次使画面复杂化。例如，内核将竭尽全力从磁盘中缓存尽可能多的数据，以便在其他情况下不受影响的内存中进行缓存;这提供了许多速度优势。它还将尝试以最有效的方式组织设备访问;例如，尝试命令磁盘访问，以确保物理上存储在一起的数据被检索到一起，即使请求不是按顺序到达。此外，许多设备属于更通用的类，比如USB或SCSI设备，它们提供自己的抽象层供写入。因此，文件系统不会直接写到设备上，而是要经过这么多层。理解内核就是理解这些api是如何相互联系和共存的。

This brings us to the file descriptor, which is the handle user-space uses to talk to the underlying device. In a broad sense, what happens when a file is opened is that the kernel is using the path information to map the file descriptor with something that provides an appropriate read and write, etc., API. When this open is for a device (/dev/sr0 above), the major and minor number of the opened device node provides the information the kernel needs to find the correct device driver and complete the mapping. The kernel will then know how to route further calls such as read to the underlying functions provided by the device driver.

A non-device file operates similarly, although there are more layers in between. The abstraction here is the mount point; mounting a file system has the dual purpose of setting up a mapping so the file system knows the underlying device that provides the storage and the kernel knows that files opened under that mount-point should be directed to the file system driver. Like device drivers, file systems are written to a particular generic file system API provided by the kernel.

There are indeed many other layers that complicate the picture in real-life. For example, the kernel will go to great efforts to cache as much data from disks as possible in otherwise-free memory; this provides many speed advantages. It will also try to organise device access in the most efficient ways possible; for example trying to order disk-access to ensure data stored physically close together is retrieved together, even if the requests did not arrive in sequential order. Further, many devices are of a more generic class such as USB or SCSI devices which provide their own abstraction layers to write to. Thus, rather than writing directly to devices, file systems will go through these many layers. Understanding the kernel is to understand how these many APIs interrelate and coexist.

## 外壳 (The Shell)

shell是与操作系统交互的门户。bash、zsh,csh或任何其他的贝壳,它们都从根本上只有一个主要任务——允许您执行程序(你将开始了解壳牌实际上这当我们谈到的一些内部操作系统)。


但是shell不仅仅允许您简单地执行一个程序。它们具有重定向文件、允许您同时执行多个程序和脚本完成程序的强大功能。这些都回到了“一切都是文件”的习惯用法。

The shell is the gateway to interacting with the operating system. Be it bash, zsh, csh or any of the many other shells, they all fundamentally have only one major task — to allow you to execute programs (you will begin to understand how the shell actually does this when we talk about some of the internals of the operating system later).

But shells do much more than allow you to simply execute a program. They have powerful abilities to redirect files, allow you to execute multiple programs simultaneously and script complete programs. These all come back to the everything is a file idiom.

## 重定向 (Redirection)

通常，我们不希望在“文件描述符”一节中提到的标准文件描述符指向它们的默认位置。例如，您可能希望将程序的所有输出捕获到磁盘上的文件中，或者，让它从先前准备的文件中读取命令。另一个有用的任务可能是将一个程序的输出传递给另一个程序的输入。有了操作系统，shell使这一切变得更加容易。

Often we do not want the standard file descriptors mentioned in the section called “File Descriptors” to point to their default places. For example, you may wish to capture all the output of a program into a file on disk or, alternatively, have it read its commands from a file you prepared earlier. Another useful task might like to pass the output of one program to the input of another. With the operating system, the shell facilitates all this and more.

表1.2。标准外壳重定向设备
Table 1.2. Standard Shell Redirection Facilities

名稱 Name	| 命令 Command	| 描述	Description	| 示例 Example
--------|---------------|-----------------------|------------------------------
重定向到文件 Redirect to a file	| 	> filename	| 文件名|从标准输出所有输出并将其放入文件名。注意，使用>>将附加到文件，而不是覆盖它	Take all output from standard out and place it into filename. Note using >> will append to the file, rather than overwrite it.	| 	ls > filename
从文件读取 Read from a file	| 	< filename	| 将文件中的所有数据复制到程序| echo的标准输入	Copy all data from the file to the standard input of the program		| echo < filename
管道 Pipe	| 	program1 `|` program2	| 	从程序1的标准中取出所有东西，并将其传递给程序2 Take everything from standard out of program1 and pass it to standard input of program2	| 	ls `|` more

## 实作管道 Implementing pipe

ls | more的实现只是抽象能力的另一个例子。这里发生的基本情况是，与其将标准输出的文件描述符与某种底层设备(例如控制台，用于输出到终端)关联起来，还不如将描述符指向内核提供的内存缓冲区(通常称为管道)。这里的技巧是，另一个进程可以将其标准输入与相同缓冲区的另一端相关联，并有效地消耗另一个进程的输出。这在图1.4“运行中的管道”中进行了说明。


The implementation of ls | more is just another example of the power of abstraction. What fundamentally happens here is that instead of associating the file descriptor for the standard-output with some sort of underlying device (such as the console, for output to the terminal), the descriptor is pointed to an in-memory buffer provided by the kernel commonly termed a pipe. The trick here is that another process can associate its standard input with the other side of this same buffer and effectively consume the output of the other process. This is illustrated in Figure 1.4, “A pipe in action”.

图1.4。正在使用的管道
Figure 1.4. A pipe in action

![](http://www.bottomupcs.com/chapter00/figures/pipe.png)

> 管道是连接两个进程的内存缓冲区。文件描述符指向管道对象，管道对象缓冲(通过写入)发送给它的数据(通过读取)。

> The pipe is an in-memory buffer that connects two processes together. file descriptors point to the pipe object, which buffers data sent to it (via a write) to be drained (via a read).

----

内核存储对管道的写操作，直到另一端的相应读操作耗尽缓冲区为止。这是一个非常强大的概念，是类unix操作系统中进程间通信或IPC的基本形式之一。管道不仅允许数据传输;它可以作为一个信号通道。如果进程读取空管道，它将默认阻塞或进入休眠状态，直到有一些可用的数据(这在第5章“进程”中有更深入的讨论)。因此，两个进程可以使用管道来通信，通过写入一个字节的数据就可以执行某些操作;与实际数据重要不同的是，管道中任何数据的存在都可能发出一条消息。例如，一个进程请求另一个进程打印一个文件——这需要一些时间。两个进程可以在它们之间建立管道，请求进程在空管道上进行读取;由于为空，调用阻塞，进程不会继续。打印完成后，另一个进程可以向管道中写入消息，从而有效地唤醒请求进程并发出完成工作的信号。

允许进程像这样在彼此之间传递数据，产生了另一种常见的UNIX小工具习惯，即执行某项特定任务。链接这些小工具可以提供单个整体工具无法提供的灵活性。

Writes to the pipe are stored by the kernel until a corresponding read from the other side drains the buffer. This is a very powerful concept and is one of the fundamental forms of inter-process communication or IPC in UNIX-like operating systems. The pipe allows more than just a data transfer; it can act as a signaling channel. If a process reads an empty pipe, it will by default block or be put into hibernation until there is some data available (this is discussed in much greater depth in Chapter 5, The Process). Thus two processes may use a pipe to communicate that some action has been taken just by writing a byte of data; rather than the actual data being important, the mere presence of any data in the pipe can signal a message. Say for example one process requests that another print a file — something that will take some time. The two processes may set up a pipe between themselves where the requesting process does a read on the empty pipe; being empty, that call blocks and the process does not continue. Once the print is done, the other process can write a message into the pipe, which effectively wakes up the requesting process and signals the work is done.

Allowing processes to pass data between each other like this springs another common UNIX idiom of small tools doing one particular thing. Chaining these small tools gives flexibility that a single monolithic tool often can not.