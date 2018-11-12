# 第7章。工具链


编译v解释程序


### 编译程序

到目前为止，我们已经讨论了如何将程序加载到虚拟内存中，作为操作系统跟踪并通过系统调用与之交互的进程启动。


可以直接加载到内存中的程序需要采用直接的二进制格式。将用C等语言编写的源代码转换为二进制文件以便执行的过程称为编译。毫不奇怪，这个过程是由编译器完成的;最普遍的例子是gcc。


### 解释程序

编译程序对于现代软件开发有一些缺点。每当开发人员进行更改时，必须调用编译器重新创建可执行文件。它是一个逻辑扩展，可以设计一个编译程序，它可以读取另一个程序列表并逐行执行代码。


我们称这种类型的编译程序为解释器，因为它解释输入文件的每一行，并将其作为代码执行。这样，程序就不需要编译，并且在解释器下一次运行代码时将看到任何更改。


为了方便起见，解释程序的运行速度通常比编译程序慢。程序每次读取和解释代码时的开销仅在编译程序中遇到一次，而解释程序每次运行时都遇到一次。


但是解释语言有很多积极的方面。许多解释语言实际上是在从底层硬件抽象出来的虚拟机上运行的。Python和Perl 6是实现解释代码运行的虚拟机的语言。


### 虚拟机

编译后的程序完全依赖于它所编译的机器的硬件，因为它必须能够简单地复制到内存中并执行。虚拟机是将硬件抽象为软件。


例如，Java是一种混合语言，部分编译，部分解释。Java代码被编译成运行在Java虚拟机或更通常称为JVM中的程序。这意味着编译后的程序可以在任何为其编写JVM的硬件上运行;所谓写一个，到处跑。

## 构建可执行文件

当我们讨论编译器时，实际上涉及到创建可执行文件的三个独立步骤。


1。编译

2。组装

3.链接


这个过程中涉及的组件统称为工具链，因为工具将其中一个的输出链到另一个的输入，以创建最终的输出。


链中的每个链接使源代码逐渐接近适合执行的二进制代码。


## 编译


编译过程


将源文件编译为可执行文件的第一步是将代码从高级的、可理解的语言转换为汇编代码。从前几章我们知道汇编代码直接与处理器提供的指令和寄存器工作。


由于许多原因，编译器是过程中最复杂的步骤。首先，人类是非常不可预测的，他们的源代码有很多不同的形式。编译器只对实际代码感兴趣，但是人们需要注释和空格(空格、制表符、缩进等)来理解代码。编译器将人工编写的源代码转换为其内部表示的过程称为解析。


###  C代码

对于C代码，在解析被称为预处理程序的源代码之前实际上有一个步骤。预处理程序的核心是文本替换程序。例如，任何声明为#define变量文本的变量都将被替换为文本。然后将这些经过预处理的代码传递给编译器。


### 语法

任何计算语言都有描述语言规则的特定语法。您和编译器都知道语法规则，一切顺利的话，您就会相互理解。人类，就像他们一样，经常忘记或打破规则，导致编译器无法理解你的意图。例如，如果要在if条件外保留右括号，编译器就不知道实际的条件在哪里。


语法通常用Backus-Naur形式(BNF)[21]来描述，[21]是一种可以用来描述语言的语言!

### 组装的一代

编译器的工作是将高级语言转换成适合编译目标的汇编代码。显然，每个不同的体系结构都有不同的指令集、不同的寄存器数量和不同的正确操作规则。


### 对齐


> 图7.1。对齐

![](http://www.bottomupcs.com/chapter06/figures/alignment.png)

> CPU通常只能在特定的对齐方式下将值从内存加载到寄存器中。未对齐的负载最多会导致性能下降。



内存中变量的对齐是编译器需要考虑的一个重要问题。系统程序员需要知道对齐约束，以帮助编译器创建它能创建的最高效的代码。


cpu通常不能从任意内存位置将值加载到寄存器中。它要求变量在一定的边界上对齐。在上面的示例中，我们可以看到如何将32位(4字节)的值加载到需要对变量进行4字节对齐的机器上的寄存器中。


第一个变量可以直接加载到寄存器中，因为它位于4字节边界之间。然而，第二个变量跨越了4字节边界。这意味着至少需要两次负载才能将变量放入一个寄存器中;首先是下半部分，然后是上半部分。


有些体系结构，比如x86，可以在硬件中处理未对齐的负载，唯一的症状是性能降低，因为硬件要做额外的工作才能将值放入寄存器。其他体系结构不能违反对齐规则，并且会引发一个异常，操作系统通常会捕获该异常，然后不得不手动加载部分寄存器，从而导致更多的开销。


### 结构填充


程序员需要考虑对齐，尤其是在创建结构时。虽然编译器知道它所构建的体系结构的对齐规则，但有时程序员会导致次优行为。


C99标准只是说，结构在内存中按照声明中指定的顺序排列，而在结构数组中，所有元素的大小都相同。


> 7.1的例子。结构体填充例子

```
$ cat struct.c
#include <stdio.h>

struct a_struct {
        char char_one;
        char char_two;
        int int_one;
};

int main(void)
{

        struct a_struct s;

        printf("%p : s.char_one\n" \
               "%p : s.char_two\n" \
               "%p : s.int_one\n", &s.char_one,
               &s.char_two, &s.int_one);

        return 0;

}

$ gcc -o struct struct.c

$ gcc -fpack-struct -o struct-packed struct.c

$ ./struct
0x7fdf6798 : s.char_one
0x7fdf6799 : s.char_two
0x7fdf679c : s.int_one

$ ./struct-packed
0x7fcd2778 : s.char_one
0x7fcd2779 : s.char_two
0x7fcd277a : s.int_one
```


在上面的例子中，我们设计了一个有两个字节(字符后面跟着一个4字节整数)的结构。编译器对结构进行如下填充。


> 图7.2。对齐

![](http://www.bottomupcs.com/chapter06/figures/padding.png)

编译器对结构进行填充，使其在4字节边界上对齐整数。



在另一个示例中，我们指示编译器不要填充结构，相应地，我们可以看到整数在两个字符之后直接开始。


### 高速缓存线对齐

我们之前讨论过缓存中的混叠，以及几个地址如何映射到同一个缓存线。程序员需要确保在编写程序时不会导致缓存线路的反弹。


当程序不断访问映射到同一高速缓存线路的两个内存区域时，就会出现这种情况。这有效地浪费了高速缓存线，因为它被加载，在短时间内使用，然后必须被踢出，而另一条高速缓存线加载到缓存中的相同位置。


显然，如果这种情况重复发生，性能将显著降低。如果以稍微不同的方式组织冲突的数据以避免缓存线冲突，情况将会得到缓解。


检测这种情况的一种可能的方法是剖析。当您分析您的代码时，您要“观察”它，以分析需要哪些代码路径以及它们需要多长时间才能执行。使用配置文件引导优化(PGO)，编译器可以在它构建的第一个二进制文件中添加特殊的额外代码，该二进制文件运行并记录所获取的分支，等等。然后，您可以使用额外的信息重新编译二进制文件，以创建性能更好的二进制文件。否则，程序员可以查看概要文件的输出，并可能检测到诸如缓存线反弹之类的情况。 <!-- (XXX其他地方?) -->


### 空间-速度交换

编译器在上面所做的工作是通过使用一些额外的内存来获得运行代码的速度改进。编译器知道体系结构的规则，并且能够决定最佳的数据对齐方式，可能通过牺牲少量的内存浪费来提高(或者甚至只是纠正)性能。


因此，作为一名程序员，您永远不应该对编译器布局变量和数据的方式做出假设。这样做是不可移植的，因为不同的体系结构可能有不同的规则，编译器可能根据显式命令或优化级别做出不同的决策。


### 做出假设

因此，作为一名C程序员，您需要熟悉关于编译器将要做什么以及什么是变量的假设。C99标准中详细列出了您可以假设和不能假设的具体内容;如果您正在用C编程，那么为了避免编写不可移植的或有bug的代码，熟悉规则当然是值得的。


> 7.2的例子。堆栈对齐的例子

```
$ cat stack.c
#include <stdio.h>

struct a_struct {
        int a;
        int b;
};

int main(void)
{
        int i;
        struct a_struct s;
        printf("%p\n%p\ndiff %ld\n", &i, &s, (unsigned long)&s - (unsigned long)&i);
        return 0;
}
$ gcc-3.3 -Wall -o stack-3.3 ./stack.c
$ gcc-4.0 -o stack-4.0 stack.c

$ ./stack-3.3
0x60000fffffc2b510
0x60000fffffc2b520
diff 16

$ ./stack-4.0
0x60000fffff89b520
0x60000fffff89b524
diff 4
```

在上面的示例中，我们从一台安腾计算机中看到，在gcc版本之间，堆栈的填充和对齐方式发生了很大的变化。这种类型的事情是预期的，并且必须由程序员考虑。


通常，您应该确保不对类型的大小或对齐规则进行假设。


### 带对齐的习惯用法

有一些处理对齐的普通代码序列;一般来说，大多数程序会在某些方面考虑它。在处理以某种形式处理数据块的程序时，您可能会在内核之外的许多地方看到这些“代码习惯用法”，因此值得研究。


我们可以从Linux内核中获得一些例子，Linux内核经常需要处理系统内内存页面的对齐问题。


> 7.3的例子。页面对齐操作

```c
[ include/asm-ia64/page.h ]

/*
 * PAGE_SHIFT determines the actual kernel page size.
 */
#if defined(CONFIG_IA64_PAGE_SIZE_4KB)
# define PAGE_SHIFT     12
#elif defined(CONFIG_IA64_PAGE_SIZE_8KB)
# define PAGE_SHIFT     13
#elif defined(CONFIG_IA64_PAGE_SIZE_16KB)
# define PAGE_SHIFT     14
#elif defined(CONFIG_IA64_PAGE_SIZE_64KB)
# define PAGE_SHIFT     16
#else
# error Unsupported page size!
#endif

#define PAGE_SIZE               (__IA64_UL_CONST(1) << PAGE_SHIFT)
#define PAGE_MASK               (~(PAGE_SIZE - 1))
#define PAGE_ALIGN(addr)        (((addr) + PAGE_SIZE - 1) & PAGE_MASK)
```


在上面的示例中，我们从一台安腾计算机中看到，在gcc版本之间，堆栈的填充和对齐方式发生了很大的变化。这种类型的事情是预期的，并且必须由程序员考虑。


通常，您应该确保不对类型的大小或对齐规则进行假设。


### 带对齐的习惯用法

有一些处理对齐的普通代码序列;一般来说，大多数程序会在某些方面考虑它。在处理以某种形式处理数据块的程序时，您可能会在内核之外的许多地方看到这些“代码习惯用法”，因此值得研究。


我们可以从Linux内核中获得一些例子，Linux内核经常需要处理系统内内存页面的对齐问题。


在上面，我们可以看到内核中有许多不同的页面大小选项，范围从4KB到64KB不等。


PAGE_SIZE宏很容易解释，通过将值1转换为给定的移位数(记住，这相当于说2n，其中n是PAGE_SHIFT)，给出系统中选择的当前页面大小。


接下来是PAGE_MASK的定义。PAGE_MASK允许我们找到当前页面中的那些位，即页面中地址的偏移量。


<!-- XXX继续简短讨论 -->


### 优化

一旦编译器有了代码的内部表示，编译器真正有趣的部分就开始了。编译器希望为给定的输入代码找到最优化的汇编语言输出。这是一个大而复杂的问题，需要从基于计算机科学的高效算法到运行代码的特定处理器的深入知识的所有知识。


在生成输出时，编译器可以查看一些常见的优化。有很多很多的策略来生成最好的代码，并且它总是一个活跃的研究领域。


### 一般优化

编译器常常可以看到某段代码不能被使用，因此将它排除在外，将特定的语言结构优化为具有相同结果的更小的结构。页面对齐操作

### 展开循环

如果代码包含一个循环(例如for循环或while循环)，并且编译器知道它将执行多少次，那么展开循环以便按顺序执行可能会更有效。这意味着，与其在循环内部执行，然后分支回开始执行重复的过程，不如复制内部循环代码，以便再次执行。


虽然这会增加代码的大小，但它可能允许处理器更有效地处理指令，因为分支可能会导致进入处理器的指令管道的低效。


### 内联函数

与展开循环类似，可以在被调用函数中插入被调用函数。程序员可以指定编译器通过在函数定义中内联指定函数来尝试这样做。同样，通过这样做，您可以在代码中按顺序交换代码大小。


### 分支预测

当计算机遇到if语句时，有两种可能的结果;真或假。处理器希望它的输入管道尽可能的满，所以它不能在将代码放入管道之前等待测试的结果。


因此，编译器可以预测测试可能进行的方式。编译器可以使用一些简单的规则来猜测这样的事情，例如如果(val == = -1)可能不是真的，因为-1通常表示错误代码，希望不会太频繁地触发它。


有些编译器实际上可以编译程序，让用户运行它，并记录分支在实际情况下的运行方式。然后，它可以根据所看到的重新编译它。


> [21]实际上最常见的形式是扩展Backus-Naur形式，或EBNF，因为它允许一些额外的规则更适合现代语言。


## 汇编


如果您知道处理器的汇编代码的细节，那么编译器输出的汇编代码仍然是人类可读的形式。开发人员通常会查看程序集输出，以手动检查代码是否得到了最优化，或者发现编译器中的任何错误(这比人们可能认为的更常见，特别是当编译器在进行优化时)。


汇编程序是将汇编代码转换成二进制形式的更机械的过程。从本质上讲，汇编器保存了一个包含每个可能的指令及其二进制对等物的大表(称为操作码的op代码)。它将这些操作码与程序集中指定的寄存器结合起来，以生成一个二进制输出文件。


这个代码称为目标代码，在这个阶段，它是不可执行的。目标代码只是特定输入源代码文件的二进制表示形式。良好的编程实践表明，程序员不应该通过将所有源代码放在一个文件中来“孤注一掷”。


## 链接器

通常在大型程序中，您会将代码分离到多个文件中，以便将相关函数放在一起。这些文件都可以编译成目标代码:但是您的最终目标是创建一个可执行文件!需要以某种方式将这些目标文件组合成单个可执行文件。我们称之为链接。


请注意，即使您的程序确实适合于一个文件，它仍然需要链接到某些系统库才能正确操作。例如，printf调用保存在一个库中，该库必须与可执行文件相结合才能工作。因此，虽然在这种情况下您不必显式地担心链接，但在创建您的可执行文件时，仍然会出现一个链接过程。


在下面的部分中，我们将解释一些理解链接所必需的术语。


### 符号

变量和函数在源代码中都有名称，我们通过这些名称引用它们。声明变量int a的语句的一种方法是告诉编译器“预留一些sizeof(int)的内存，从现在开始当我使用a它将引用这个分配的内存。”类似地，一个函数说“将此代码存储在内存中，当我调用function()时，跳转到并执行此代码”。


在本例中，我们将其称为and函数符号，因为它们是内存区域的符号表示。


符号帮助人们理解编程。可以这样说，编译过程的主要工作是删除符号——处理器不知道a代表什么，它只知道在特定内存地址有一些数据。编译过程需要将a += 2转换为“将内存中的值在0xABCDE上增加2”。

### 符号可见性

在一些C程序中，您可能见过与变量一起使用的术语静态和extern。这些修饰符可以影响我们所说的符号的可见性。


假设您已经将程序分割为两个文件，但是有些函数需要共享一个变量。您只需要共享变量的一个定义(即内存位置)(否则它不会被共享!)，但是两个文件都需要引用它。


为了实现这一点，我们在一个文件中声明变量，然后在另一个文件中声明一个名称相同但前缀为extern的变量。extern代表外在的，对于人类而言，它意味着这个变量被声明在其他地方。


extern对编译器说的是，它不应该在内存中为这个变量分配任何空间，而应该将这个符号留在目标代码中，以供日后修正。编译器不可能知道符号实际上是在哪里定义的，但是linkerdoes知道，因为它的工作是将所有对象文件放在一起，并将它们合并到一个可执行文件中。因此链接器将看到第二个文件中剩余的符号，并说“我以前在文件1中见过这个符号，我知道它引用内存位置0x12345”。因此，它可以将符号值修改为第一个文件中变量的内存值。


静态几乎与extern相反。它对它修改的符号的可见性进行了限制。如果你声明了一个静态变量，告诉编译器“不要在目标代码中留下任何符号”。这意味着当链接器将对象文件链接在一起时，它将永远不会看到那个符号(因此不能使那个“我以前见过这个”连接)。静态有助于分离和减少冲突——通过声明变量静态，您可以在其他文件中重用变量名，而不会导致符号冲突。我们说我们限制了符号的可见性，因为我们不允许链接器看到它。与此形成对比的是，链接器可以看到一个更可见的符号(一个没有声明为static的符号)。


### 链接过程

因此链接过程实际上是两个步骤;将所有目标文件组合成一个可执行文件，然后遍历每个目标文件以解析任何符号。这通常需要两次传球;一个是读取所有符号定义并注意到未解决的符号，另一个是将所有未解决的符号修复到正确的位置。


最终可执行文件应该没有未解决的符号;如果有链接器将失败并出现错误 [22]。


> [22]我们称之为静态链接。动态链接是在可执行运行时执行的类似概念，稍后将对此进行描述。



### 一个实际的例子

我们可以逐步介绍构建一个简单应用程序所采取的步骤。


请注意，当您键入gcc时，它实际上运行一个驱动程序，该程序对您隐藏了大部分步骤。在正常情况下，这正是您想要的，因为在实际系统上使用可执行文件的命令和选项可能非常复杂，并且是特定于体系结构的。


我们将用下面两个示例展示编译过程。这两个都是C源文件，一个为初始程序入口点定义了main()函数，另一个声明了一个helper类型函数。还有一个全局变量，仅供举例。


> 7.4的例子。你好，世界

```c
#include <stdio.h>

/* We need a prototype so the compiler knows what types function() takes */
int function(char *input);

/* Since this is static, we can define it in both hello.c and function.c */
static int i = 100;

/* This is a global variable */
int global = 10;

int main(void)
{
	/* function() should return the value of global */
	int ret = function("Hello, World!");
	exit(ret);
}
```

> 7.5的例子。函数的例子

```c
#include <stdio.h>

static int i = 100;

/* Declard as extern since defined in hello.c */
extern int global;

int function(char *input)
{
	printf("%s\n", input);
	return global;
}
```


### 编译

所有编译器都可以选择只执行编译的第一步。通常这是类似于-S的东西，输出通常被放入与输入文件同名但扩展名为.s的文件中。


因此，我们可以使用gcc -S展示第一步，如下例所示。


> 7.6的例子。编译示例

```
ianw@lime:~/programs/csbu/wk7/code$ gcc -S hello.c
ianw@lime:~/programs/csbu/wk7/code$ gcc -S function.c
ianw@lime:~/programs/csbu/wk7/code$ cat function.s
        .file   "function.c"
        .pred.safe_across_calls p1-p5,p16-p63
        .section        .sdata,"aw",@progbits
        .align 4
        .type   i#, @object
        .size   i#, 4
i:
        data4   100
        .section        .rodata
        .align 8
.LC0:
        stringz "%s\n"
        .text
        .align 16
        .global function#
        .proc function#
function:
        .prologue 14, 33
        .save ar.pfs, r34
        alloc r34 = ar.pfs, 1, 4, 2, 0
        .vframe r35
        mov r35 = r12
        adds r12 = -16, r12
        mov r36 = r1
        .save rp, r33
        mov r33 = b0
        .body
        ;;
        st8 [r35] = r32
        addl r14 = @ltoffx(.LC0), r1
        ;;
        ld8.mov r37 = [r14], .LC0
        ld8 r38 = [r35]
        br.call.sptk.many b0 = printf#
        mov r1 = r36
        ;;
        addl r15 = @ltoffx(global#), r1
        ;;
        ld8.mov r14 = [r15], global#
        ;;
        ld4 r14 = [r14]
        ;;
        mov r8 = r14
        mov ar.pfs = r34
        mov b0 = r33
        .restore sp
        mov r12 = r35
        br.ret.sptk.many b0
        ;;
        .endp function#
        .ident  "GCC: (GNU) 3.3.5 (Debian 1:3.3.5-11)"
```


这个程序集有点复杂，无法完全描述，但是您应该能够看到i被定义为data4(即4字节或32位，int大小)的位置，其中定义了函数(函数:)和对printf()的调用。


我们现在有两个装配文件准备组装成机器代码!


### 组装

装配是一个相当直接的过程。汇编程序通常被称为as，并以与gcc类似的方式接受参数


> 7.7的例子。组装的例子

```
ianw@lime:~/programs/csbu/wk7/code$ as -o function.o function.s
ianw@lime:~/programs/csbu/wk7/code$ as -o hello.o hello.s
ianw@lime:~/programs/csbu/wk7/code$ ls
function.c  function.o  function.s  hello.c  hello.o  hello.s
```


装配完成后，我们就有了目标代码，可以链接到最终的可执行文件中。通过使用-c调用编译器，您通常可以跳过手动使用汇编器，编译器将直接将输入文件转换为目标代码，并将其放入具有相同前缀但扩展名为.o的文件中。


我们不能直接检查对象代码，因为它是二进制格式的(在以后的几周里，我们将学习这种二进制格式)。但是，我们可以使用一些工具来检查对象文件，例如readelf——符号将显示对象文件中的符号。


> 7.8的例子。Readelf例子

```
ianw@lime:~/programs/csbu/wk7/code$ readelf --symbols ./hello.o

Symbol table '.symtab' contains 15 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS hello.c
     2: 0000000000000000     0 SECTION LOCAL  DEFAULT    1
     3: 0000000000000000     0 SECTION LOCAL  DEFAULT    3
     4: 0000000000000000     0 SECTION LOCAL  DEFAULT    4
     5: 0000000000000000     0 SECTION LOCAL  DEFAULT    5
     6: 0000000000000000     4 OBJECT  LOCAL  DEFAULT    5 i
     7: 0000000000000000     0 SECTION LOCAL  DEFAULT    6
     8: 0000000000000000     0 SECTION LOCAL  DEFAULT    7
     9: 0000000000000000     0 SECTION LOCAL  DEFAULT    8
    10: 0000000000000000     0 SECTION LOCAL  DEFAULT   10
    11: 0000000000000004     4 OBJECT  GLOBAL DEFAULT    5 global
    12: 0000000000000000    96 FUNC    GLOBAL DEFAULT    1 main
    13: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND function
    14: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND exit

ianw@lime:~/programs/csbu/wk7/code$ readelf --symbols ./function.o

Symbol table '.symtab' contains 14 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS function.c
     2: 0000000000000000     0 SECTION LOCAL  DEFAULT    1
     3: 0000000000000000     0 SECTION LOCAL  DEFAULT    3
     4: 0000000000000000     0 SECTION LOCAL  DEFAULT    4
     5: 0000000000000000     0 SECTION LOCAL  DEFAULT    5
     6: 0000000000000000     4 OBJECT  LOCAL  DEFAULT    5 i
     7: 0000000000000000     0 SECTION LOCAL  DEFAULT    6
     8: 0000000000000000     0 SECTION LOCAL  DEFAULT    7
     9: 0000000000000000     0 SECTION LOCAL  DEFAULT    8
    10: 0000000000000000     0 SECTION LOCAL  DEFAULT   10
    11: 0000000000000000   128 FUNC    GLOBAL DEFAULT    1 function
    12: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND printf
    13: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND global
```


尽管输出相当复杂(又一次!)，但您应该能够理解其中的大部分内容。例如


在hello的输出中。看看这个名字为i的符号，注意它是如何表示本地的吗?这是因为我们声明它是静态的，因此它被标记为这个对象文件的本地文件。


在相同的输出中，请注意全局变量被定义为全局变量，这意味着它在这个文件之外可见。同样，main()函数在外部可见。


注意，函数符号(用于对函数()的调用)左有一个UND或undefined。这意味着它被留给链接器去查找函数的地址。


看看函数中的符号。c文件，以及它们如何适合输出。


### 链接

实际上，调用名为ld的链接器在实际系统上是一个非常复杂的过程(您已经听腻了吗?)这就是我们将链接过程留给gcc的原因。


但是，当然，我们可以通过-v(详细)标志来监视gcc在幕后的活动。


> 7.9的例子。链接的例子

```
/usr/lib/gcc-lib/ia64-linux/3.3.5/collect2 -static 
/usr/lib/gcc-lib/ia64-linux/3.3.5/../../../crt1.o 
/usr/lib/gcc-lib/ia64-linux/3.3.5/../../../crti.o 
/usr/lib/gcc-lib/ia64-linux/3.3.5/crtbegin.o 
-L/usr/lib/gcc-lib/ia64-linux/3.3.5 
-L/usr/lib/gcc-lib/ia64-linux/3.3.5/../../.. 
hello.o 
function.o 
--start-group 
-lgcc 
-lgcc_eh 
-lunwind 
-lc 
--end-group 
/usr/lib/gcc-lib/ia64-linux/3.3.5/crtend.o 
/usr/lib/gcc-lib/ia64-linux/3.3.5/../../../crtn.o
```


首先您会注意到一个名为collect2的程序正在被调用。这是gcc内部使用的一个简单的ld包装器。


您注意到的下一件事是对象文件，从指定链接器的crt开始。这些函数由gcc和系统库提供，包含启动程序所需的代码。实际上，main()函数不是程序运行时调用的第一个函数，而是crt对象文件中名为_start的函数。这个函数执行一些应用程序程序员不需要担心的通用设置。


路径层次结构相当复杂，但从本质上讲，我们可以看到最后一步是链接一些额外的对象文件，即


* crt1.o:由系统库(libc)提供的这个对象文件包含_start函数，它实际上是程序中调用的第一个函数。
  crti.o : provided by the system libraries
  crtbegin.o
  crtsaveres.o
  crtend.o
  crtn.o

首先您会注意到一个名为collect2的程序正在被调用。这是gcc内部使用的一个简单的ld包装器。


您注意到的下一件事是对象文件，从指定链接器的crt开始。这些函数由gcc和系统库提供，包含启动程序所需的代码。实际上，main()函数不是程序运行时调用的第一个函数，而是crt对象文件中名为_start的函数。这个函数执行一些应用程序程序员不需要担心的通用设置。


路径层次结构相当复杂，但从本质上讲，我们可以看到最后一步是链接一些额外的对象文件，即


* crt1。我们稍后将讨论如何使用它们来启动程序。


接下来您可以看到我们在两个对象文件中链接，hello。o和function.o。然后，我们用-l标志指定一些额外的库。这些库是系统特有的，每个程序都需要。主要的一个是-lc，它引入了C库，它具有所有常见的函数，如printf()。


之后，我们再次链接到更多的系统对象文件中，这些文件在程序退出后进行一些清理。


虽然细节很复杂，但概念是直截了当的。所有的目标文件将被链接到一个单一的可执行文件，准备运行!


### 可执行文件

在不久的将来，我们将深入讨论可执行文件的更多细节，但是我们可以以类似于对象文件的方式进行一些检查，看看发生了什么。


> 7.10的例子。可执行文件的例子

```
ianw@lime:~/programs/csbu/wk7/code$ gcc -o program hello.c function.c
ianw@lime:~/programs/csbu/wk7/code$ readelf --symbols ./program

Symbol table '.dynsym' contains 11 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 6000000000000de0     0 OBJECT  GLOBAL DEFAULT  ABS _DYNAMIC
     2: 0000000000000000   176 FUNC    GLOBAL DEFAULT  UND printf@GLIBC_2.2 (2)
     3: 600000000000109c     0 NOTYPE  GLOBAL DEFAULT  ABS __bss_start
     4: 0000000000000000   704 FUNC    GLOBAL DEFAULT  UND exit@GLIBC_2.2 (2)
     5: 600000000000109c     0 NOTYPE  GLOBAL DEFAULT  ABS _edata
     6: 6000000000000fe8     0 OBJECT  GLOBAL DEFAULT  ABS _GLOBAL_OFFSET_TABLE_     7: 60000000000010b0     0 NOTYPE  GLOBAL DEFAULT  ABS _end
     8: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _Jv_RegisterClasses
     9: 0000000000000000   544 FUNC    GLOBAL DEFAULT  UND __libc_start_main@GLIBC_2.2 (2)
    10: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__

Symbol table '.symtab' contains 127 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 40000000000001c8     0 SECTION LOCAL  DEFAULT    1
     2: 40000000000001e0     0 SECTION LOCAL  DEFAULT    2
     3: 4000000000000200     0 SECTION LOCAL  DEFAULT    3
     4: 4000000000000240     0 SECTION LOCAL  DEFAULT    4
     5: 4000000000000348     0 SECTION LOCAL  DEFAULT    5
     6: 40000000000003d8     0 SECTION LOCAL  DEFAULT    6
     7: 40000000000003f0     0 SECTION LOCAL  DEFAULT    7
     8: 4000000000000410     0 SECTION LOCAL  DEFAULT    8
     9: 4000000000000440     0 SECTION LOCAL  DEFAULT    9
    10: 40000000000004a0     0 SECTION LOCAL  DEFAULT   10
    11: 40000000000004e0     0 SECTION LOCAL  DEFAULT   11
    12: 40000000000005e0     0 SECTION LOCAL  DEFAULT   12
    13: 4000000000000b00     0 SECTION LOCAL  DEFAULT   13
    14: 4000000000000b40     0 SECTION LOCAL  DEFAULT   14
    15: 4000000000000b60     0 SECTION LOCAL  DEFAULT   15
    16: 4000000000000bd0     0 SECTION LOCAL  DEFAULT   16
    17: 4000000000000ce0     0 SECTION LOCAL  DEFAULT   17
    18: 6000000000000db8     0 SECTION LOCAL  DEFAULT   18
    19: 6000000000000dd0     0 SECTION LOCAL  DEFAULT   19
    20: 6000000000000dd8     0 SECTION LOCAL  DEFAULT   20
    21: 6000000000000de0     0 SECTION LOCAL  DEFAULT   21
    22: 6000000000000fc0     0 SECTION LOCAL  DEFAULT   22
    23: 6000000000000fd0     0 SECTION LOCAL  DEFAULT   23
    24: 6000000000000fe0     0 SECTION LOCAL  DEFAULT   24
    25: 6000000000000fe8     0 SECTION LOCAL  DEFAULT   25
    26: 6000000000001040     0 SECTION LOCAL  DEFAULT   26
    27: 6000000000001080     0 SECTION LOCAL  DEFAULT   27
    28: 60000000000010a0     0 SECTION LOCAL  DEFAULT   28
    29: 60000000000010a8     0 SECTION LOCAL  DEFAULT   29
    30: 0000000000000000     0 SECTION LOCAL  DEFAULT   30
    31: 0000000000000000     0 SECTION LOCAL  DEFAULT   31
    32: 0000000000000000     0 SECTION LOCAL  DEFAULT   32
    33: 0000000000000000     0 SECTION LOCAL  DEFAULT   33
    34: 0000000000000000     0 SECTION LOCAL  DEFAULT   34
    35: 0000000000000000     0 SECTION LOCAL  DEFAULT   35
    36: 0000000000000000     0 SECTION LOCAL  DEFAULT   36
    37: 0000000000000000     0 SECTION LOCAL  DEFAULT   37
    38: 0000000000000000     0 SECTION LOCAL  DEFAULT   38
    39: 0000000000000000     0 SECTION LOCAL  DEFAULT   39
    40: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    41: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    42: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    43: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    44: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    45: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    46: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    47: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    48: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    49: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <built-in>
    50: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS abi-note.S
    51: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    52: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS abi-note.S
    53: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    54: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS abi-note.S
    55: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    56: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    57: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    58: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <built-in>
    59: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS abi-note.S
    60: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS init.c
    61: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    62: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    63: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS initfini.c
    64: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    65: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    66: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    67: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    68: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <built-in>
    69: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    70: 4000000000000670   128 FUNC    LOCAL  DEFAULT   12 gmon_initializer
    71: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    72: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    73: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS initfini.c
    74: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    75: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    76: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    77: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    78: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <built-in>
    79: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS /build/buildd/glibc-2.3.2
    80: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS auto-host.h
    81: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    82: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <built-in>
    83: 6000000000000fc0     0 NOTYPE  LOCAL  DEFAULT   22 __CTOR_LIST__
    84: 6000000000000fd0     0 NOTYPE  LOCAL  DEFAULT   23 __DTOR_LIST__
    85: 6000000000000fe0     0 NOTYPE  LOCAL  DEFAULT   24 __JCR_LIST__
    86: 6000000000001088     8 OBJECT  LOCAL  DEFAULT   27 dtor_ptr
    87: 40000000000006f0   128 FUNC    LOCAL  DEFAULT   12 __do_global_dtors_aux    
    88: 4000000000000770   128 FUNC    LOCAL  DEFAULT   12 __do_jv_register_classes
    89: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS hello.c
    90: 6000000000001090     4 OBJECT  LOCAL  DEFAULT   27 i
    91: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS function.c
    92: 6000000000001098     4 OBJECT  LOCAL  DEFAULT   27 i
    93: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS auto-host.h
    94: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <command line>
    95: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS <built-in>
    96: 6000000000000fc8     0 NOTYPE  LOCAL  DEFAULT   22 __CTOR_END__
    97: 6000000000000fd8     0 NOTYPE  LOCAL  DEFAULT   23 __DTOR_END__
    98: 6000000000000fe0     0 NOTYPE  LOCAL  DEFAULT   24 __JCR_END__
    99: 6000000000000de0     0 OBJECT  GLOBAL DEFAULT  ABS _DYNAMIC
   100: 4000000000000a70   144 FUNC    GLOBAL HIDDEN   12 __do_global_ctors_aux
   101: 6000000000000dd8     0 NOTYPE  GLOBAL DEFAULT  ABS __fini_array_end
   102: 60000000000010a8     8 OBJECT  GLOBAL HIDDEN   29 __dso_handle
   103: 40000000000009a0   208 FUNC    GLOBAL DEFAULT   12 __libc_csu_fini
   104: 0000000000000000   176 FUNC    GLOBAL DEFAULT  UND printf@@GLIBC_2.2
   105: 40000000000004a0    32 FUNC    GLOBAL DEFAULT   10 _init
   106: 4000000000000850   128 FUNC    GLOBAL DEFAULT   12 function
   107: 40000000000005e0   144 FUNC    GLOBAL DEFAULT   12 _start
   108: 6000000000001094     4 OBJECT  GLOBAL DEFAULT   27 global
   109: 6000000000000dd0     0 NOTYPE  GLOBAL DEFAULT  ABS __fini_array_start
   110: 40000000000008d0   208 FUNC    GLOBAL DEFAULT   12 __libc_csu_init
   111: 600000000000109c     0 NOTYPE  GLOBAL DEFAULT  ABS __bss_start
   112: 40000000000007f0    96 FUNC    GLOBAL DEFAULT   12 main
   113: 6000000000000dd0     0 NOTYPE  GLOBAL DEFAULT  ABS __init_array_end
   114: 6000000000000dd8     0 NOTYPE  WEAK   DEFAULT   20 data_start
   115: 4000000000000b00    32 FUNC    GLOBAL DEFAULT   13 _fini
   116: 0000000000000000   704 FUNC    GLOBAL DEFAULT  UND exit@@GLIBC_2.2
   117: 600000000000109c     0 NOTYPE  GLOBAL DEFAULT  ABS _edata
   118: 6000000000000fe8     0 OBJECT  GLOBAL DEFAULT  ABS _GLOBAL_OFFSET_TABLE_   
   119: 60000000000010b0     0 NOTYPE  GLOBAL DEFAULT  ABS _end
   120: 6000000000000db8     0 NOTYPE  GLOBAL DEFAULT  ABS __init_array_start
   121: 6000000000001080     4 OBJECT  GLOBAL DEFAULT   27 _IO_stdin_used
   122: 60000000000010a0     8 OBJECT  GLOBAL DEFAULT   28 __libc_ia64_register_back
   123: 6000000000000dd8     0 NOTYPE  GLOBAL DEFAULT   20 __data_start
   124: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _Jv_RegisterClasses
   125: 0000000000000000   544 FUNC    GLOBAL DEFAULT  UND __libc_start_main@@GLIBC_
   126: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__
```

有几点需要注意


* 注意我用“简单”的方式构建了可执行文件!
* 见有两个符号表;dynsym和symtab。我们将很快解释dynsym符号是如何工作的，但是请注意，其中一些符号是用@符号进行版本化的。
* 注意从额外的目标文件中包含的许多符号。其中许多以__开头，以避免与程序员可能选择的任何名称冲突。通读并从目标文件中挑出我们之前提到的符号，看看它们是否有任何变化。
