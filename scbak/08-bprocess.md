# 第八章。后面的过程


## 审查可执行文件

我们知道在内存中运行的程序在代码(由于历史原因也称为文本)和数据中有两个主要组件。然而，我们也知道，一个可执行文件的生命周期并不在内存中，而是在等待加载运行的磁盘上以文件的形式度过。由于文件本质上只是一个连续的位数组，所以所有系统都提出了在文件中组织代码和数据以按需执行的方法。这种文件格式通常称为二进制文件或可执行文件。文件的位和字节通常以一种可直接由处理器硬件解释的格式存储在内存中。


## 表示可执行文件


三个标准段

至少，任何可执行文件格式都需要指定二进制文件中代码和数据的位置。这是可执行文件中的两个主要段。


我们到目前为止还没有提到的另一个组件是未初始化全局变量的存储空间。如果我们声明一个变量并给它一个初始值，这个值需要存储在可执行文件中，以便在程序启动时它可以初始化到正确的值。然而，当程序首次执行时，许多变量是未初始化的(或零)。在可执行文件中为这些文件腾出空间，然后简单地存储0或NULL值是浪费空间，不必要地在磁盘上膨胀可执行文件大小。因此，大多数二进制格式都将额外的BSS段定义为零初始化数据的占位符大小。在程序中加载BSS描述的额外内存可以被分配(并设置为零!)BSS可能表示由Symbol(旧IBM计算机的汇编命令)启动的块;确切的推导过程可能已经被遗忘了。


### 二进制格式

可执行文件是由源代码中的工具链创建的。这个文件需要显式定义的格式，以便编译器可以创建它，操作系统可以识别它并加载到内存中，将它转换为操作系统可以管理的正在运行的进程。这种可执行文件格式可以特定于操作系统，因为我们通常不会期望为一个系统编译的程序会在另一个系统上执行(例如，您不希望您的Windows程序在Linux上运行，或者您的Linux程序在OS X上运行)。


然而，所有可执行文件格式之间的共同线程是，它们包含一个预定义的、标准化的头文件，描述程序代码和数据如何存储在文件的其余段。换句话说，它通常描述为“程序代码从20字节开始进入这个文件，长度为50千字节”。程序数据跟在它后面，长度为20千字节。


最近，一种特定的格式已经成为现代UNIX类型系统可执行表示的实际标准。它被称为可执行和链接器格式，简称ELF;我们很快会更详细地研究它。

### 二进制格式历史


#### a.out

ELF并不总是标准;最初的UNIX系统使用一种称为a.out的文件格式。如果您编译一个没有-o选项来指定输出文件名的程序，我们可以看到这一点的痕迹;可执行文件将以默认名称a.out创建 [23]。


一个 .out 是一种非常简单的头文件格式，只允许一个数据、代码和 BSS 段。正如您将看到的，这对于具有动态库的现代系统来说是不够的。


#### COFF


普通对象文件格式(COFF)是ELF的前身。它的头格式更加灵活，允许文件中有更多(但有限)段。


COFF对共享库的优雅支持也有困难，因此选择ELF作为Linux上的替代实现。


然而，COFF作为可移植的可执行文件或PE格式存在于Microsoft Windows中。PE对于Windows就像ELF对于Linux一样。


实际上是>[23]。输出是链接器的默认输出文件名。编译器通常使用随机生成的文件名作为汇编和目标代码的中间文件。

## ELF



ELF是一种在系统中表示二进制代码的非常灵活的格式。通过遵循ELF标准，您可以像普通可执行程序或系统库一样轻松地表示内核二进制文件。同样的工具可以用于检查和操作所有ELF文件，理解ELF文件格式的开发人员可以将他们的技能应用到大多数现代UNIX系统中。


ELF扩展了COFF，并提供了足够的灵活性来定义任意数量的分段，每个分段都有自己的属性。这有助于更容易的动态链接和调试。


> 图8.1。ELF的概述


![](http://www.bottomupcs.com/chapter07/figures/elf-overview.png)


> ELF概述



### ELF文件头


总的来说，文件有一个文件头，通常描述文件，然后有指向组成文件的各个段的指针。例8.1“ELF头”显示了ELF32(32位ELF形式)API文档中给出的描述。这是定义ELF头的C结构的布局。


> 8.1的例子。ELF头
```
typedef struct {
        unsigned char e_ident[EI_NIDENT];
        Elf32_Half    e_type;
        Elf32_Half    e_machine;
        Elf32_Word    e_version;
        Elf32_Addr    e_entry;
        Elf32_Off     e_phoff;
        Elf32_Off     e_shoff;
        Elf32_Word    e_flags;
        Elf32_Half    e_ehsize;
        Elf32_Half    e_phentsize;
        Elf32_Half    e_phnum;
        Elf32_Half    e_shentsize;
        Elf32_Half    e_shnum;
        Elf32_Half    e_shstrndx;
} Elf32_Ehdr;
```

> Example 8.2. The ELF Header, as shown by readelf 

```
$ readelf --header /bin/ls

ELF Header:
  Magic:   7f 45 4c 46 01 02 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF32
  Data:                              2's complement, big endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           PowerPC
  Version:                           0x1
  Entry point address:               0x10002640
  Start of program headers:          52 (bytes into file)
  Start of section headers:          87460 (bytes into file)
  Flags:                             0x0
  Size of this header:               52 (bytes)
  Size of program headers:           32 (bytes)
  Number of program headers:         8
  Size of section headers:           40 (bytes)
  Number of section headers:         29
  Section header string table index: 28

  [...]
```

例8.2 “ELF报头，如readelf所示” 显示一个人类可读的表单，如readelf程序所示，该程序是GNU binutils的一部分。


e_ident数组是任何ELF文件开头的第一个元素，并且总是以一些“神奇的”字节开始。第一个字节是0x7F，接下来的三个字节是“ELF”。您可以通过使用hexdump命令检查ELF二进制文件来亲自查看。


> 8.3的例子。检查小ELF的魔法号码

```
  1 ianw@mingus:~$ hexdump -C /bin/ls | more
  2 00000000  7f 45 4c 46 01 02 01 00  00 00 00 00 00 00 00 00  |.ELF............|
  3 
  4 ... (rest of the program follows) ...
````

注意开始是0x7F，然后是ASCII编码的“ELF”字符串。看看这个标准，看看数组的其余部分定义了什么，以及二进制中的值是什么。


接下来，我们为这个二进制文件创建的机器类型设置了一些标志。首先我们可以看到ELF定义了不同类型大小的版本，一个为32位版本，一个为64位版本;这里我们检查32位版本。区别主要在于64位机器上的地址显然需要保存在64位变量中。我们可以看到，二进制已经为一个使用2的补码来表示负数的大型endian机器创建好了。略过一点，我们可以看到机器告诉我们这是一个PowerPC二进制文件。


看似无害的入口地址似乎足够直接;这是程序代码开始时内存中的地址。最初的C程序员被告知main()是程序中调用的第一个程序。使用入口点地址，我们可以验证它不是。


> 8.4的例子。调查入口点

```
$ cat test.c
#include <stdio.h>

int main(void)
{
        printf("main is : %p\n", &main);
        return 0;
}

$ gcc -Wall -o test test.c

$ ./test
main is : 0x10000430

$ readelf --headers ./test | grep 'Entry point'
  Entry point address:               0x100002b0

$ objdump --disassemble ./test | grep 100002b0
100002b0 <_start>:
100002b0:       7c 29 0b 78     mr      r9,r1
```

在示例8.4中，“调查入口点”我们可以看到入口点实际上是一个名为_start的函数。我们的程序根本没有定义这个，最重要的下划线表明它在一个单独的命名空间中。我们将在“启动程序”一节中详细分析程序是如何启动的。


之后，头文件包含指向文件中ELF文件开始的其他重要部分的指针，比如目录表。


### 符号和重定位


ELF规范提供了符号表，它只是将字符串(符号)映射到文件中的位置。连接需要符号;例如，为声明为extern int foo的变量赋值;将要求链接器查找foo的地址，这将涉及在符号表中查找“foo”并查找地址。


与符号密切相关的是重定位。重新安置只是留下一个空白的空间，以后再补上。在前面的示例中，在知道foo的地址之前，不能使用它。然而,在32位系统上,我们知道foo的地址必须是一个4字节的值,所以任何时候编译器需要使用这个地址(说,分配一个值),它可以简单地离开4个字节的空白空间,保持搬迁,本质上说链接器”的真正价值”foo”到4字节的地址”。如前所述，这需要解析符号“foo”。“重定位”段包含关于重定位的更多信息。


### 段和段


ELF格式指定了一个ELF文件的两个“视图”——一个用于链接，另一个用于执行。这为系统设计人员提供了很大的灵活性。


我们将讨论目标代码中等待链接到可执行文件的部分。一个或多个部分映射到可执行文件中的一个段。


### 段

正如我们以前所做的那样，在检查较低的层之前，有时更容易查看较高层次的抽象(片段)。


如前所述，ELF文件有一个描述文件总体布局的头文件。ELF报头实际上指向另一组名为程序报头的报头。这些标头向操作系统描述了它将二进制文件加载到内存并执行所需的任何内容。段是由程序头描述的，但是让可执行文件运行还需要一些其他的东西。


> 8.5的例子。程序标题

```
typedef struct {
          Elf32_Word p_type;
          Elf32_Off  p_offset;
          Elf32_Addr p_vaddr;
          Elf32_Addr p_paddr;
          Elf32_Word p_filesz;
          Elf32_Word p_memsz;
          Elf32_Word p_flags;
          Elf32_Word p_align;
}
```


程序头的定义见例8.5“程序头”。你可能已经从上面的ELF头定义中注意到了字段e_phoff, e_phnum和e_phentsize的存在;这些只是程序头开始的文件中的偏移量，有多少程序头，每个程序头有多大。有了这3位信息，您可以很容易地找到和读取程序头。


程序头不仅仅是段。p_type字段只定义程序头定义的内容。例如，如果这个字段是PT_INTERP，则头文件定义为指向二进制文件解释器的字符串指针。我们之前讨论过编译语言和解释语言，并指出编译器构建的二进制代码可以独立运行。为什么需要一个解释器?和往常一样，真实的情况要复杂一些。现代系统在加载可执行文件时需要灵活性有几个原因，要做到这一点，一些信息只能在程序设置为运行时获得。在以后的章节中，我们会看到动态链接。因此，可能需要对二进制文件进行一些小的修改，以使其在运行时正常工作。因此，二进制文件的通常解释器是动态加载器，之所以这么叫它是因为它需要完成可执行文件的加载并准备二进制映像以运行。


在p_type字段中使用PT_LOAD值来描述段。然后，程序头中的其他字段描述每个段。p_offset字段告诉您段数据到磁盘上文件的深度。p_vaddr字段告诉您数据驻留在虚拟内存中的地址(p_addr描述物理地址，这只对不实现虚拟内存的小型嵌入式系统非常有用)。两个标志p_filesz和p_memsz用于告诉您磁盘上的段有多大以及内存中应该有多大。如果内存大小大于磁盘大小，那么重叠部分应该用零填充。通过这种方式，不必为空的全局变量浪费空间，就可以在二进制文件中节省大量空间。最后，p_flags表示段上的权限。可任意组合指定执行、读写权限;例如，代码段应该标记为只读和执行，数据段应该标记为读和写，而不是执行。


在程序标头中定义了一些其他的段类型，它们在标准规范中有更完整的描述。


###  段 Sectioon

正如我们所提到的，分段构成分段。section是将二进制文件组织到逻辑区域的一种方法，用于在编译器和链接器之间通信信息。在一些特殊的二进制文件中，例如Linux内核，段以更特定的方式使用(请参阅“定制段”一节)。


我们已经看到了段最终如何归结为磁盘上文件中的数据团，并描述了应该在哪里加载它以及它拥有哪些权限。section具有类似于segment的头信息，如例8.6所示，“Sections”。


> 8.6的例子。段

```c
typedef struct {
          Elf32_Word sh_name;
          Elf32_Word sh_type;
          Elf32_Word sh_flags;
          Elf32_Addr sh_addr;
          Elf32_Off  sh_offset;
          Elf32_Word sh_size;
          Elf32_Word sh_link;
          Elf32_Word sh_info;
          Elf32_Word sh_addralign;
          Elf32_Word sh_entsize;
}
```

段还有一些为sh_type字段定义的类型;例如，SH_PROGBITS类型的段定义为保存二进制数据供程序使用的部分。其他标志表示，如果这个段是一个符号表(例如链接器或调试器使用)，或者是动态加载器使用的东西。还有更多的属性，例如这个段需要为它分配内存的allocation属性。


下面我们将检查示例8.7中列出的程序，“节”。


> 8.7的例子。段

```c
#include <stdio.h>

int big_big_array[10*1024*1024];

char *a_string = "Hello, World!";

int a_var_with_value = 0x100;

int main(void)
{
	big_big_array[0] = 100;
	printf("%s\n", a_string);
	a_var_with_value += 20;
}
```


例8.8，“section readelf output”显示了readelf的输出，其中一些段的清晰度被剥离。使用这个输出，我们可以分析我们的简单程序的每个段，并看到它在最终的输出二进制文件中结束。


> 8.8的例子。段readelf输出

```
$ readelf --all ./sections
ELF Header:
 ...
  Size of section headers:           40 (bytes)
  Number of section headers:         37
  Section header string table index: 34

Section Headers:
  [Nr] Name              Type            Addr     Off    Size   ES Flg Lk Inf Al
  [ 0]                   NULL            00000000 000000 000000 00      0   0  0
  [ 1] .interp           PROGBITS        10000114 000114 00000d 00   A  0   0  1
  [ 2] .note.ABI-tag     NOTE            10000124 000124 000020 00   A  0   0  4
  [ 3] .hash             HASH            10000144 000144 00002c 04   A  4   0  4
  [ 4] .dynsym           DYNSYM          10000170 000170 000060 10   A  5   1  4
  [ 5] .dynstr           STRTAB          100001d0 0001d0 00005e 00   A  0   0  1
  [ 6] .gnu.version      VERSYM          1000022e 00022e 00000c 02   A  4   0  2
  [ 7] .gnu.version_r    VERNEED         1000023c 00023c 000020 00   A  5   1  4
  [ 8] .rela.dyn         RELA            1000025c 00025c 00000c 0c   A  4   0  4
  [ 9] .rela.plt         RELA            10000268 000268 000018 0c   A  4  25  4
  [10] .init             PROGBITS        10000280 000280 000028 00  AX  0   0  4
  [11] .text             PROGBITS        100002b0 0002b0 000560 00  AX  0   0 16
  [12] .fini             PROGBITS        10000810 000810 000020 00  AX  0   0  4
  [13] .rodata           PROGBITS        10000830 000830 000024 00   A  0   0  4
  [14] .sdata2           PROGBITS        10000854 000854 000000 00   A  0   0  4
  [15] .eh_frame         PROGBITS        10000854 000854 000004 00   A  0   0  4
  [16] .ctors            PROGBITS        10010858 000858 000008 00  WA  0   0  4
  [17] .dtors            PROGBITS        10010860 000860 000008 00  WA  0   0  4
  [18] .jcr              PROGBITS        10010868 000868 000004 00  WA  0   0  4
  [19] .got2             PROGBITS        1001086c 00086c 000010 00  WA  0   0  1
  [20] .dynamic          DYNAMIC         1001087c 00087c 0000c8 08  WA  5   0  4
  [21] .data             PROGBITS        10010944 000944 000008 00  WA  0   0  4
  [22] .got              PROGBITS        1001094c 00094c 000014 04 WAX  0   0  4
  [23] .sdata            PROGBITS        10010960 000960 000008 00  WA  0   0  4
  [24] .sbss             NOBITS          10010968 000968 000000 00  WA  0   0  1
  [25] .plt              NOBITS          10010968 000968 000060 00 WAX  0   0  4
  [26] .bss              NOBITS          100109c8 000968 2800004 00  WA  0   0  4
  [27] .comment          PROGBITS        00000000 000968 00018f 00      0   0  1
  [28] .debug_aranges    PROGBITS        00000000 000af8 000078 00      0   0  8
  [29] .debug_pubnames   PROGBITS        00000000 000b70 000025 00      0   0  1
  [30] .debug_info       PROGBITS        00000000 000b95 0002e5 00      0   0  1
  [31] .debug_abbrev     PROGBITS        00000000 000e7a 000076 00      0   0  1
  [32] .debug_line       PROGBITS        00000000 000ef0 0001de 00      0   0  1
  [33] .debug_str        PROGBITS        00000000 0010ce 0000f0 01  MS  0   0  1
  [34] .shstrtab         STRTAB          00000000 0011be 00013b 00      0   0  1
  [35] .symtab           SYMTAB          00000000 0018c4 000c90 10     36  65  4
  [36] .strtab           STRTAB          00000000 002554 000909 00      0   0  1
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings)
  I (info), L (link order), G (group), x (unknown)
  O (extra OS processing required) o (OS specific), p (processor specific)

There are no section groups in this file.
 ...

Symbol table '.symtab' contains 201 entries:
   Num:    Value  Size Type    Bind   Vis      Ndx Name
...
    99: 100109cc 0x2800000 OBJECT  GLOBAL DEFAULT   26 big_big_array
...
   110: 10010960     4 OBJECT  GLOBAL DEFAULT   23 a_string
...
   130: 10010964     4 OBJECT  GLOBAL DEFAULT   23 a_var_with_value
...
   144: 10000430    96 FUNC    GLOBAL DEFAULT   11 main
```

首先，让我们看看变量big_big_array，顾名思义，它是一个相当大的全局数组。如果我们跳到symbol表，我们可以看到变量位于位置0x100109cc，我们可以将它与列表中的.bss段相关联，因为它从它下面的0x100109c8开始。注意它的大小，以及它有多大。我们提到过BSS是二进制图像的标准段，因为要求磁盘上的二进制文件分配10兆字节的空间是愚蠢的，而所有的空间都是0。注意，本节有一种NOBITS类型，这意味着它在磁盘上没有任何字节。


因此，.bss段是为全局变量定义的，当程序启动时，这些变量的值应该为零。在我们讨论段时，我们已经看到内存大小如何与磁盘上的大小不同;位于.bss段的变量表示在程序启动时它们的值为零。


a_string变量位于.sdata段，它表示小数据。小数据(以及相应的.sbss段)是一些体系结构上可用的部分，数据可以通过某个已知指针的偏移量到达。这意味着可以将固定值添加到基地址，这样就可以更快地获取段中的数据，因为不需要额外的查找和将地址加载到内存中。大多数架构仅限于直接值的大小可以添加到一个寄存器(例如,如果执行指令r1 =添加r2,70,,70是一个直接的价值,而不是说,添加两个值存储在寄存器r1 =添加r2,r3),因此只能抵消一定的“小”距离一个地址。我们还可以看到a_var_with_value位于同一个位置。


然而main位于.text段，正如我们所期望的那样(记住“text”和“code”这两个名字可以互换使用来指代内存中的程序。


### 段和段在一起


> 8.9的例子。段和段

```
$ readelf --segments /bin/ls

Elf file type is EXEC (Executable file)
Entry point 0x100026c0
There are 8 program headers, starting at offset 52

Program Headers:
  Type           Offset   VirtAddr   PhysAddr   FileSiz MemSiz  Flg Align
  PHDR           0x000034 0x10000034 0x10000034 0x00100 0x00100 R E 0x4
  INTERP         0x000154 0x10000154 0x10000154 0x0000d 0x0000d R   0x1
      [Requesting program interpreter: /lib/ld.so.1]
  LOAD           0x000000 0x10000000 0x10000000 0x14d5c 0x14d5c R E 0x10000
  LOAD           0x014d60 0x10024d60 0x10024d60 0x002b0 0x00b7c RWE 0x10000
  DYNAMIC        0x014f00 0x10024f00 0x10024f00 0x000d8 0x000d8 RW  0x4
  NOTE           0x000164 0x10000164 0x10000164 0x00020 0x00020 R   0x4
  GNU_EH_FRAME   0x014d30 0x10014d30 0x10014d30 0x0002c 0x0002c R   0x4
  GNU_STACK      0x000000 0x00000000 0x00000000 0x00000 0x00000 RWE 0x4

 Section to Segment mapping:
  Segment Sections...
   00
   01     .interp
   02     .interp .note.ABI-tag .hash .dynsym .dynstr .gnu.version .gnu.version_ r .rela.dyn .rela.plt .init .text .fini .rodata .eh_frame_hdr
   03     .data .eh_frame .got2 .dynamic .ctors .dtors .jcr .got .sdata .sbss .p lt .bss
   04     .dynamic
   05     .note.ABI-tag
   06     .eh_frame_hdr
   07
```


例8.9，“节和段”展示了readelf是如何在二进制/bin/ls文件中显示段和段映射的


跳到输出的底部，我们可以看到哪些段被移到了哪些段。例如，. INTERP段被放置到INTERP标记的段中。请注意，readelf告诉我们它正在请求解释器/lib/ld.so.1;这是一个动态链接器，运行它是为了准备二进制文件以便执行。


查看这两个加载段，我们可以看到文本和数据之间的区别。注意，第一个只有“读”和“执行”权限，而下一个只有“读”、“写”和“执行”权限。这些描述了代码(r/w)和数据(r/w/e)段。


但是数据不应该是可执行的!实际上，在大多数体系结构(例如，最常见的x86)上，数据段不会被标记为具有可执行数据段。但是，上面的示例输出来自PowerPC机器，它的编程模型略有不同(ABI，见下文)，要求数据段是可执行的[24]。这就是系统程序员的生活，规则就是要被打破的!


另一件有趣的事情是文件大小与代码段的内存大小相同，但是内存大小大于数据段的文件大小。这来自BSS段，它包含0的全局变量。

> [24] For those that are curious, the PowerPC ABI calls stubs for functions in dynamic libraries directly in the GOT, rather than having them bounce through a separate PLT entry. Thus the processor needs execute permissions for the GOT section, which you can see is embedded in the data segment. This should make sense after reading the dynamic linking chapter!

## ELF可执行文件

当然，可执行文件是ELF格式的主要用途之一。二进制文件中包含操作系统按照预期执行代码所需的所有内容。


由于可执行文件被设计成在具有唯一地址空间的进程中运行(参见第6章，虚拟内存)，因此代码可以假设程序的各个段将被加载到内存中。示例8.10“可执行文件的段”显示了使用readelf工具检查可执行文件段的示例。我们可以看到需要放置加载段的虚拟地址。我们可以进一步看到,有一段是代码——它只读取和执行权限,一个是数据,不出所料,读和写权限,但重要的是没有执行权限(没有执行权限,即使缺陷允许攻击者引入任意数据页面支持它不会有执行权限,和大多数处理器会因此不允许任何执行的代码页)。


> 8.10的例子。可执行文件的段

```
$ readelf --segments /bin/ls

Elf file type is EXEC (Executable file)
Entry point 0x100026c0
There are 8 program headers, starting at offset 52

Program Headers:
  Type           Offset   VirtAddr   PhysAddr   FileSiz MemSiz  Flg Align
  PHDR           0x000034 0x10000034 0x10000034 0x00100 0x00100 R E 0x4
  INTERP         0x000154 0x10000154 0x10000154 0x0000d 0x0000d R   0x1
      [Requesting program interpreter: /lib/ld.so.1]
  LOAD           0x000000 0x10000000 0x10000000 0x14d5c 0x14d5c R E 0x10000
  LOAD           0x014d60 0x10024d60 0x10024d60 0x002b0 0x00b7c RWE 0x10000
  DYNAMIC        0x014f00 0x10024f00 0x10024f00 0x000d8 0x000d8 RW  0x4
  NOTE           0x000164 0x10000164 0x10000164 0x00020 0x00020 R   0x4
  GNU_EH_FRAME   0x014d30 0x10014d30 0x10014d30 0x0002c 0x0002c R   0x4
  GNU_STACK      0x000000 0x00000000 0x00000000 0x00000 0x00000 RWE 0x4

 Section to Segment mapping:
  Segment Sections...
   00
   01     .interp
   02     .interp .note.ABI-tag .hash .dynsym .dynstr .gnu.version .gnu.version_ r .rela.dyn .rela.plt .init .text .fini .rodata .eh_frame_hdr
   03     .data .eh_frame .got2 .dynamic .ctors .dtors .jcr .got .sdata .sbss .p lt .bss
   04     .dynamic
   05     .note.ABI-tag
   06     .eh_frame_hdr
   07
```


程序段必须装载在这些地址;链接器的最后一步是解决大多数重定位(称为“符号和重定位”的段)，并用假定的绝对地址对它们进行修补——描述重定位的数据在最后的二进制文件中被丢弃，再也没有找到这些信息的方法。


实际上，可执行程序通常对共享库或在整个系统中抽象和共享的公共代码片段具有外部依赖性——示例8.10“可执行文件的段”中几乎所有令人困惑的段都与共享库的使用有关。图书馆在第9章“动态链接”一节中被称为“图书馆”，即动态图书馆。


## 库

开发人员很快就厌倦了从头开始编写所有东西，因此计算机科学的第一个发明之一就是库。


库仅仅是您可以从程序中调用的函数的集合。显然图书馆有许多优点,不仅仅是,你可以节省很多时间通过重用其他人已经做过的工作,通常更相信它有较少的错误(因为可能很多人使用的库,你受益于他们发现和修复bug)。库与可执行文件完全类似，只是库函数不是直接运行，而是使用可执行文件中的参数调用。


### 静态库

使用库函数最直接的方法是将库中的目标文件直接链接到最终的可执行文件中，就像您自己编译的那些文件一样。这样链接时，库被称为静态库，因为除非重新编译程序，否则库将保持不变。


这是使用库的最直接的方式，因为最终的结果是一个没有依赖关系的简单可执行文件。


### 在静态库中

静态库只是一组对象文件。目标文件保存在存档中，这导致了它们通常的后缀扩展名。您可以将归档看作类似于zip文件，但不进行压缩。


下面我们将介绍基本静态库的创建，并介绍一些使用库的常用工具。


> 8.11的例子。创建和使用静态库

```
$ cat library.c
/* Library Function */
int function(int input)
{
        return input + 10;
}

$ cat library.h
/* Function Definition */
int function(int);

$ cat program.c
#include <stdio.h>
/* Library header file */
#include "library.h"

int main(void)
{
        int d = function(100);

        printf("%d\n", d);
}

$ gcc -c library.c
$ ar rc libtest.a library.o
$ ranlib ./libtest.a
$ nm --print-armap ./libtest.a

Archive index:
function in library.o

library.o:
00000000 T function

$ gcc -L . program.c -ltest -o program

$ ./program
110
```

首先，我们将库编译成一个对象文件，就像我们在前一章看到的那样。


注意，我们在头文件中定义了库API。API由库中函数的函数定义组成;这是为了让编译器知道在构建引用库的对象文件(例如程序)时函数的类型。c，其中#包含头文件)。


我们创建库ar(“archive”的缩写)命令。按照惯例，静态库文件名以lib为前缀，并具有扩展名a。c参数告诉程序创建归档文件，a告诉归档文件将指定的对象文件添加到库文件.[25]中


接下来，我们使用ranlib应用程序在库中使用对象文件内容的符号创建一个头。这有助于编译器快速引用符号;在我们只有一个的情况下，这个步骤看起来有点多余;然而，大型库可能有数千个符号，这意味着索引可以显著加快查找引用的速度。我们使用nm应用程序检查这个新的标头。我们看到函数()函数在偏移为0处的函数符号，正如我们所期望的那样。


然后用-lname向编译器指定库，其中name是库的文件名，没有前缀lib，我们还为库提供了额外的搜索目录，即当前目录(-L .)，因为默认情况下，当前目录不会搜索库。


最后的结果是一个包含新库的可执行文件。


### 静态链接的缺点

静态链接非常直接，但是也有一些缺点。


主要有两个缺点;首先，如果库代码被更新(比如为了修复一个bug)，你必须将你的程序重新编译成一个新的可执行文件;其次，系统中使用该库的每个程序都在其可执行文件中包含一个副本。这是非常低效的(如果您发现一个bug，并且必须重新编译，就像第一点一样)。


例如，C库(glibc)包含在所有程序中，并提供所有常见函数，比如printf。


### 共享库

共享库是解决静态库带来的问题的一种优雅方法。共享库是在运行时为每个需要它的应用程序动态加载的库。


应用程序只留下需要某个库的指针，当进行函数调用时，库被加载到内存中并执行。如果库已经加载到另一个应用程序中，那么可以在这两个应用程序之间共享代码，从而节省大量的资源。


这个过程称为动态链接，是现代操作系统中最复杂的段之一。因此，我们将在下一章研究动态链接过程。

使用ar创建的>[25]档案除了创建静态库外，还会在Linux系统周围的一些不同地方弹出。一个广泛使用的应用程序是deb打包格式，它与Debian、Ubuntu和其他一些Linux系统一起使用就是一个例子。debs使用归档文件将所有应用程序文件保存在一个包文件中。RedHat RPM包使用另一种类似的格式cpio。当然，将文件放在一起的规范应用程序是tar文件，它是分发源代码的通用格式。


##扩展ELF概念


### 调试


传统上，事后调试的主要方法被称为核心转储。“磁芯”一词来源于磁芯存储器原有的物理特性，即利用小磁环的方向来存储状态。


因此，核心转储只是程序在特定时间运行时的完整快照。然后，可以使用调试器检查这个转储并重构程序状态。例8.12“创建核心转储并与gdb一起使用的示例”显示了一个示例程序，该程序写入随机内存位置以强制崩溃。此时将停止进程，并记录当前状态的转储。


> 8.12的例子。创建核心转储并与gdb一起使用的示例

```
$ cat coredump.c
int main(void) {
	char *foo = (char*)0x12345;
	*foo = 'a';

	return 0;
}

$ gcc -Wall -g -o coredump coredump.c

$ ./coredump
Segmentation fault (core dumped)

$ file ./core
./core: ELF 32-bit LSB core file Intel 80386, version 1 (SYSV), SVR4-style, from './coredump'

$ gdb ./coredump
...
(gdb) core core
[New LWP 31614]
Core was generated by `./coredump'.
Program terminated with signal 11, Segmentation fault.
#0  0x080483c4 in main () at coredump.c:3
3		*foo = 'a';
(gdb)
```
因此，核心转储只是另一个ELF文件，调试器可以理解它的各个段，以表示正在运行的程序的各个段。


### 符号和调试信息

如示例8.12“创建核心转储并与gdb一起使用的示例”所示，调试器gdb需要原始可执行文件和核心转储来重新构造调试会话的环境。注意，最初的可执行文件是用-g标记构建的，它指示编译器包含所有调试信息。这些额外的调试信息保存在ELF文件的特殊段中。它详细描述了当前的寄存器值，代码中使用了哪些变量，变量的大小，数组的长度等等。它通常采用标准DWARF格式(几乎是同义词ELF的双关)。


包括调试信息可以使可执行文件和库非常大;虽然这些数据并不需要驻留在内存中以实际运行，但它仍然会占用相当大的磁盘空间。因此，通常的过程是从ELF文件中删除这些信息。虽然可以同时运送剥离文件和未剥离文件，但大多数当前的二进制分发方法都在单独的文件中提供调试信息。objcopy工具可以用来提取调试信息(——保持-调试)，然后在原始可执行文件中添加一个链接到这个剥离的信息(—add-gnu-debuglink)。完成此操作后，原始可执行文件中将出现一个名为.gnu_debuglink的特殊段，它包含一个散列，以便在调试会话启动时，调试器可以确保将正确的调试信息与正确的可执行文件关联起来。


> 8.13的例子。使用objcopy将调试信息剥离到单独的文件中的示例

```
$ gcc -g -shared -o libtest.so libtest.c
$ objcopy --only-keep-debug libtest.so libtest.debug
$ objcopy --add-gnu-debuglink=libtest.debug libtest.so
$ objdump -s -j .gnu_debuglink libtest.so

libtest.so:     file format elf32-i386

Contents of section .gnu_debuglink:
 0000 6c696274 6573742e 64656275 67000000  libtest.debug...
 0010 52a7fd0a                             R... 
```


符号占用的空间要小得多，但也是从最终输出中删除的目标。一旦可执行文件的单个目标文件链接到单个最终图像中，一般就不需要保留大多数符号。正如在“符号和重定位”一节中所讨论的那样，修复重定位条目需要使用符号，但是一旦完成，这些符号就不再是运行最终程序所必需的了。在Linux上，GNU工具链剥离程序提供了删除符号的选项。请注意，有些符号需要在运行时解析(对于动态链接，第9章的重点是动态链接)，但是这些符号被放在单独的动态符号表中，这样它们就不会被删除，最终的输出也就没有用了。


###  coredumps内部

coredump实际上只是另一个ELF文件;这说明了ELF作为二进制格式的灵活性。


> 8.14的例子。使用readelf和eu-readelf检查coredump的示例。

```
$ readelf --all ./core
ELF Header:
  Magic:   7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF32
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              CORE (Core file)
  Machine:                           Intel 80386
  Version:                           0x1
  Entry point address:               0x0
  Start of program headers:          52 (bytes into file)
  Start of section headers:          0 (bytes into file)
  Flags:                             0x0
  Size of this header:               52 (bytes)
  Size of program headers:           32 (bytes)
  Number of program headers:         15
  Size of section headers:           0 (bytes)
  Number of section headers:         0
  Section header string table index: 0

There are no sections in this file.

There are no sections to group in this file.

Program Headers:
  Type           Offset   VirtAddr   PhysAddr   FileSiz MemSiz  Flg Align
  NOTE           0x000214 0x00000000 0x00000000 0x0022c 0x00000     0
  LOAD           0x001000 0x08048000 0x00000000 0x01000 0x01000 R E 0x1000
  LOAD           0x002000 0x08049000 0x00000000 0x01000 0x01000 RW  0x1000
  LOAD           0x003000 0x489fc000 0x00000000 0x01000 0x1b000 R E 0x1000
  LOAD           0x004000 0x48a17000 0x00000000 0x01000 0x01000 R   0x1000
  LOAD           0x005000 0x48a18000 0x00000000 0x01000 0x01000 RW  0x1000
  LOAD           0x006000 0x48a1f000 0x00000000 0x01000 0x153000 R E 0x1000
  LOAD           0x007000 0x48b72000 0x00000000 0x00000 0x01000     0x1000
  LOAD           0x007000 0x48b73000 0x00000000 0x02000 0x02000 R   0x1000
  LOAD           0x009000 0x48b75000 0x00000000 0x01000 0x01000 RW  0x1000
  LOAD           0x00a000 0x48b76000 0x00000000 0x03000 0x03000 RW  0x1000
  LOAD           0x00d000 0xb771c000 0x00000000 0x01000 0x01000 RW  0x1000
  LOAD           0x00e000 0xb774d000 0x00000000 0x02000 0x02000 RW  0x1000
  LOAD           0x010000 0xb774f000 0x00000000 0x01000 0x01000 R E 0x1000
  LOAD           0x011000 0xbfeac000 0x00000000 0x22000 0x22000 RW  0x1000

There is no dynamic section in this file.

There are no relocations in this file.

There are no unwind sections in this file.

No version information found in this file.

Notes at offset 0x00000214 with length 0x0000022c:
  Owner                 Data size	Description
  CORE                 0x00000090	NT_PRSTATUS (prstatus structure)
  CORE                 0x0000007c	NT_PRPSINFO (prpsinfo structure)
  CORE                 0x000000a0	NT_AUXV (auxiliary vector)
  LINUX                0x00000030	Unknown note type: (0x00000200)

$ eu-readelf -n ./core

Note segment of 556 bytes at offset 0x214:
  Owner          Data size  Type
  CORE                 144  PRSTATUS
    info.si_signo: 11, info.si_code: 0, info.si_errno: 0, cursig: 11
    sigpend: <>
    sighold: <>
    pid: 31614, ppid: 31544, pgrp: 31614, sid: 31544
    utime: 0.000000, stime: 0.000000, cutime: 0.000000, cstime: 0.000000
    orig_eax: -1, fpvalid: 0
    ebx:     1219973108  ecx:     1243440144  edx:              1
    esi:              0  edi:              0  ebp:     0xbfecb828
    eax:          74565  eip:     0x080483c4  eflags:  0x00010286
    esp:     0xbfecb818
    ds: 0x007b  es: 0x007b  fs: 0x0000  gs: 0x0033  cs: 0x0073  ss: 0x007b
  CORE                 124  PRPSINFO
    state: 0, sname: R, zomb: 0, nice: 0, flag: 0x00400400
    uid: 1000, gid: 1000, pid: 31614, ppid: 31544, pgrp: 31614, sid: 31544
    fname: coredump, psargs: ./coredump 
  CORE                 160  AUXV
    SYSINFO: 0xb774f414
    SYSINFO_EHDR: 0xb774f000
    HWCAP: 0xafe8fbff  <fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov clflush dts acpi mmx fxsr sse sse2 ss tm pbe>
    PAGESZ: 4096
    CLKTCK: 100
    PHDR: 0x8048034
    PHENT: 32
    PHNUM: 8
    BASE: 0
    FLAGS: 0
    ENTRY: 0x8048300
    UID: 1000
    EUID: 1000
    GID: 1000
    EGID: 1000
    SECURE: 0
    RANDOM: 0xbfecba1b
    EXECFN: 0xbfecdff1
    PLATFORM: 0xbfecba2b
    NULL
  LINUX                 48  386_TLS
    index: 6, base: 0xb771c8d0, limit: 0x000fffff, flags: 0x00000051
    index: 7, base: 0x00000000, limit: 0x00000000, flags: 0x00000028
    index: 8, base: 0x00000000, limit: 0x00000000, flags: 0x00000028
```

在示例8.14中，“使用readelf和eu-readelf检查coredump的示例。我们可以看到示例8.12生成的核心文件，“使用readelf工具创建核心转储并与gdb一起使用的示例”。文件中没有任何段、重定位或其他无关信息可能需要加载可执行文件或库;它只是由一系列描述加载段的程序头组成。这些段是由内核创建的当前内存分配的原始数据转储。


核心转储的另一个组件是notes段，其中包含调试所需的数据，但不一定在内存分配的直接快照中捕获。图的第二部分中使用的eu-readelf程序通过对数据进行解码，提供了一个更完整的数据视图。


PRSTATUS记录提供了运行过程的一系列有趣信息;例如，我们可以从cursig中看到，程序收到了一个信号11，或分割错误，正如我们所期望的。除了进程号信息，它还包括所有当前寄存器的转储。给定寄存器值，调试器可以重构堆栈状态，从而提供回溯;结合来自原始二进制文件的符号和调试信息，调试器可以精确地显示您如何到达当前执行点。


另一个有趣的输出是当前辅助向量(AUXV)，在“内核到程序的通信”一节中讨论过。386_TLS描述用于线程本地存储x86实现的全局描述符表条目(有关分段使用的更多信息，请参阅“快速系统调用”一节，有关线程[26]的信息，请参阅“线程”一节)。


内核创建核心转储文件的范围内当前ulimit设置——因为一个程序使用了大量的内存可能会导致一个非常大的垃圾场,可能填满磁盘,使问题更糟糕的是,通常ulimit设置低甚至为零,因为大多数非开发人员没有使用核心转储文件。但是，在事后分析的方式中，核心转储仍然是调试意外情况的最有效的方法。


### 自定义部分

在大多数情况下，代码、数据和符号的组织是程序员可以保留的工具链默认值。然而，有时候扩展或定制部分及其内容是有意义的。一个常见的例子是Linux内核模块，它用于将驱动程序和其他特性动态加载到正在运行的内核中。因为这些模块是不可移植的，因为它们只能在一个固定的内核构建版本中工作，所以模块和内核之间的接口可以是灵活的，不受特定标准的约束。这意味着为moudule存储许可信息、作者身份、依赖关系和参数等内容的方法可以由内核惟一和完全地定义。


modinfo工具可以在模块中检查此信息并将其呈现给用户。下面我们使用FUSE Linux内核模块的示例，该模块允许用户空间库向内核提供文件系统实现。


> 8.15的例子。modinfo输出示例

```
  1 $ cd /lib/modules/$(uname -r)
    
    $ sudo modinfo ./kernel/fs/fuse/fuse.ko 
    filename:       /lib/modules/3.2.0-4-amd64/./kernel/fs/fuse/fuse.ko
  5 alias:          devname:fuse
    alias:          char-major-10-229
    license:        GPL
    description:    Filesystem in Userspace
    author:         Miklos Szeredi <miklos@szeredi.hu>
 10 depends:        
    intree:         Y
    vermagic:       3.2.0-4-amd64 SMP mod_unload modversions 
    parm:           max_user_bgreq:Global limit for the maximum number of backgrounded requests an unprivileged user can set (uint)
    parm:           max_user_congthresh:Global limit for the maximum congestion threshold an unprivileged user can set (uint)
 15 
    $ objdump -s -j .modinfo ./kernel/fs/fuse/fuse.ko 
    
    ./kernel/fs/fuse/fuse.ko:     file format elf64-x86-64
    
 20 Contents of section .modinfo:
     0000 616c6961 733d6465 766e616d 653a6675  alias=devname:fu
     0010 73650061 6c696173 3d636861 722d6d61  se.alias=char-ma
     0020 6a6f722d 31302d32 32390070 61726d3d  jor-10-229.parm=
     0030 6d61785f 75736572 5f636f6e 67746872  max_user_congthr
 25  0040 6573683a 476c6f62 616c206c 696d6974  esh:Global limit
     0050 20666f72 20746865 206d6178 696d756d   for the maximum
     0060 20636f6e 67657374 696f6e20 74687265   congestion thre
     0070 73686f6c 6420616e 20756e70 72697669  shold an unprivi
     0080 6c656765 64207573 65722063 616e2073  leged user can s
 30  0090 65740070 61726d74 7970653d 6d61785f  et.parmtype=max_
     00a0 75736572 5f636f6e 67746872 6573683a  user_congthresh:
     00b0 75696e74 00706172 6d3d6d61 785f7573  uint.parm=max_us
     00c0 65725f62 67726571 3a476c6f 62616c20  er_bgreq:Global 
     00d0 6c696d69 7420666f 72207468 65206d61  limit for the ma
 35  00e0 78696d75 6d206e75 6d626572 206f6620  ximum number of 
     00f0 6261636b 67726f75 6e646564 20726571  backgrounded req
     0100 75657374 7320616e 20756e70 72697669  uests an unprivi
     0110 6c656765 64207573 65722063 616e2073  leged user can s
     0120 65740070 61726d74 7970653d 6d61785f  et.parmtype=max_
 40  0130 75736572 5f626772 65713a75 696e7400  user_bgreq:uint.
     0140 6c696365 6e73653d 47504c00 64657363  license=GPL.desc
     0150 72697074 696f6e3d 46696c65 73797374  ription=Filesyst
     0160 656d2069 6e205573 65727370 61636500  em in Userspace.
     0170 61757468 6f723d4d 696b6c6f 7320537a  author=Miklos Sz
 45  0180 65726564 69203c6d 696b6c6f 7340737a  eredi <miklos@sz
     0190 65726564 692e6875 3e000000 00000000  eredi.hu>.......
     01a0 64657065 6e64733d 00696e74 7265653d  depends=.intree=
     01b0 59007665 726d6167 69633d33 2e322e30  Y.vermagic=3.2.0
     01c0 2d342d61 6d643634 20534d50 206d6f64  -4-amd64 SMP mod
 50  01d0 5f756e6c 6f616420 6d6f6476 65727369  _unload modversi
     01e0 6f6e7320 00                          ons .           
```

如上所示，modinfo正在解析模块文件中嵌入的.modinfo段，以显示模块的详细信息。例8.16“将模块信息放入段”展示了如何将“author”字段放入模块中。代码主要来自include/linux/module.h。


> 8.16的例子。将模块信息分成几个部分

```
  1 /*
     * Start at the bottom, and work your way up!
     */
    
  5 /* Indirect macros required for expanded argument pasting, eg. __LINE__. */
    #define ___PASTE(a,b) a##b
    #define __PASTE(a,b) ___PASTE(a,b)
    
    
 10 #define __UNIQUE_ID(prefix) __PASTE(__PASTE(__UNIQUE_ID_, prefix), __COUNTER__)
    
    /* Indirect stringification.  Doing two levels allows the parameter to be a
     * macro itself.  For example, compile with -DFOO=bar, __stringify(FOO)
     * converts to "bar".
 15  */
    
    #define __stringify_1(x...)     #x
    #define __stringify(x...)       __stringify_1(x)
    
 20 #define __MODULE_INFO(tag, name, info)                                    \
    static const char __UNIQUE_ID(name)[]                                     \
      __used __attribute__((section(".modinfo"), unused, aligned(1)))         \
      = __stringify(tag) "=" info
    
 25 /* Generic info of form tag = "info" */
    #define MODULE_INFO(tag, info) __MODULE_INFO(tag, tag, info)
    
    /*
     * Author(s), use "Name <email>" or just "Name", for multiple
 30  * authors use multiple MODULE_AUTHOR() statements/lines.
     */
    #define MODULE_AUTHOR(_author) MODULE_INFO(author, _author)
    
    /* ---- */
 35 
    MODULE_AUTHOR("Your Name <your@name.com>");
```

起初，这看起来像是一场宏观噩梦，但它可以逐步被解开。从底部开始，我们看到MODULE_AUTHOR是更通用的“__MODULE_INFO”宏的包装器，这是大多数魔术发生的地方。在这里，我们可以看到我们正在构建一个静态const char[]变量来保存字符串“author=Your Name ' '”。值得注意的是，这个变量有一个额外的参数`__attribute__((section(".modinfo")))`，它告诉编译器不要将它与所有其他变量一起放入数据部分，而是将其存储在名为.modinfo的ELF部分中。其他参数阻止了变量的优化，因为它看起来是未使用的，并且通过指定对齐方式确保我们将变量打包在一起。


大量使用了stringification宏，这是在C预处理器中使用的相当神秘的技巧，以确保字符串和定义可以共存。唯一的另一个技巧是使用gcc提供的`__COUNTER__` 特殊定义，它在每次调用时都提供一个惟一的递增值;这允许在一个文件中调用多个MODULE_AUTHOR，而不会以相同的变量名结束。


我们可以检查放置在最终模块中的符号，查看最终结果:


> 8.17的例子。模块符号。modinfo部分
```
  1 $ objdump --syms ./fuse.ko | grep modinfo
    
    0000000000000000 l    d  .modinfo	0000000000000000 .modinfo
    0000000000000000 l     O .modinfo	0000000000000013 __UNIQUE_ID_alias1
  5 0000000000000013 l     O .modinfo	0000000000000018 __UNIQUE_ID_alias0
    000000000000002b l     O .modinfo	0000000000000011 __UNIQUE_ID_alias8
    000000000000003c l     O .modinfo	000000000000000e __UNIQUE_ID_alias7
    000000000000004a l     O .modinfo	0000000000000068 __UNIQUE_ID_max_user_congthresh6
    00000000000000b2 l     O .modinfo	0000000000000022 __UNIQUE_ID_max_user_congthreshtype5
 10 00000000000000d4 l     O .modinfo	000000000000006e __UNIQUE_ID_max_user_bgreq4
    0000000000000142 l     O .modinfo	000000000000001d __UNIQUE_ID_max_user_bgreqtype3
    000000000000015f l     O .modinfo	000000000000000c __UNIQUE_ID_license2
    000000000000016b l     O .modinfo	0000000000000024 __UNIQUE_ID_description1
    000000000000018f l     O .modinfo	000000000000002a __UNIQUE_ID_author0
 15 00000000000001b9 l     O .modinfo	0000000000000011 __UNIQUE_ID_alias0
    00000000000001d0 l     O .modinfo	0000000000000009 __module_depends
    00000000000001d9 l     O .modinfo	0000000000000009 __UNIQUE_ID_intree1
    00000000000001e2 l     O .modinfo	000000000000002f __UNIQUE_ID_vermagic0
```

### 链接器脚本

在示例8.7中，我们描述了段如何在最终输出中组成部分。链接器的工作是将这些段构建成片段;为了实现这一点，它使用了一个链接器脚本，该脚本描述了段的起始位置、进入段的部分以及各种其他参数。


例8.18“默认链接器脚本”显示了默认链接器脚本的一个摘录，当链接器通过指定-Wl、-verbose到gcc来指定其详细标志时，将显示该脚本。默认脚本内置在链接器中，基于标准API定义为构建平台创建可用的用户空间程序。


> 8.18的例子。默认链接器脚本

```
  1 $ gcc -Wl,--verbose -o test test.c
    GNU ld (GNU Binutils for Debian) 2.26
    ...
    using internal linker script:
  5 ==================================================
    OUTPUT_FORMAT("elf64-x86-64", "elf64-x86-64",
    	      "elf64-x86-64")
    OUTPUT_ARCH(i386:x86-64)
    ENTRY(_start)
 10 SEARCH_DIR("=/usr/local/lib/x86_64-linux-gnu"); ...
    SECTIONS
    {
      /* Read-only sections, merged into text segment: */
      PROVIDE (__executable_start = SEGMENT_START("text-segment", 0x400000)); . = SEGMENT_START("text-segment", 0x400000) + SIZEOF_HEADERS;
 15   .interp         : { *(.interp) }
      .note.gnu.build-id : { *(.note.gnu.build-id) }
      .hash           : { *(.hash) }
      .gnu.hash       : { *(.gnu.hash) }
      .dynsym         : { *(.dynsym) }
 20   .dynstr         : { *(.dynstr) }
      .gnu.version    : { *(.gnu.version) }
      .gnu.version_d  : { *(.gnu.version_d) }
      .gnu.version_r  : { *(.gnu.version_r) }
      .rela.dyn       :
 25     {
        ...
        }
      PROVIDE (etext = .);
      .rodata         : { *(.rodata .rodata.* .gnu.linkonce.r.*) }
 30   .rodata1        : { *(.rodata1) }
    ...
```

您可以大致看到链接器脚本如何指定开始位置以及将哪些段分组到各个部分。与使用-Wl通过gcc将-verbose传递给链接器的方式相同，标记可以提供定制的链接器脚本。普通的用户空间开发人员不太可能需要覆盖默认的链接器脚本。然而，通常非常定制的应用程序(如内核构建)需要定制的链接器脚本。


对于多线程应用程序，每个运行的线程都会有重复的条目。调试器会理解这一点，gdb就是这样实现线程命令来显示和在线程之间切换的。


## ABI

ABI是您在使用系统编程时经常听到的术语。我们已经详细讨论了API，它是程序员对代码的接口。


ABI是指较低级别的接口，编译器、操作系统以及某种程度上的处理器必须同意这些接口进行通信。下面我们将介绍一些概念，这些概念对于理解ABI注意事项非常重要。


### 字节顺序

Endianess


### 调用约定


#### 传递参数


寄存器或堆栈?


#### 功能描述符

在许多体系结构中，必须通过函数描述符调用函数，而不是直接调用函数。


例如，在IA64上，函数描述符包含两个组件;函数的地址(64位或8字节值)和全局指针(gp)的地址。ABI指定r1应该总是包含一个函数的gp值。这意味着，当您调用一个函数时，调用函数的任务是保存它们的gp值，将r1设置为新值(来自函数描述符)，然后调用函数。


这看起来似乎是一种奇怪的方法，但它具有非常有用的实际意义，您将在下一章看到全局偏移表。在IA64上，添加指令只能接受最大的22位立即值[27]。立即值是直接指定的值，而不是在寄存器中指定的值(例如，在add r1 + 100100中是立即值)。


您可能认为22位可以表示4194304字节或4MB。因此，每个函数都可以直接偏移到4MB大的内存区域，而无需将任何值加载到寄存器中。如果编译器、链接器和加载器都同意全局指针指向什么(如ABI中指定的那样)，那么通过减少加载就可以提高性能。


从技术上讲，这是因为IA64捆绑指令的方式。在每个包中放入三个指令，并且只有足够的空间来保持一个22位的值来保持包在一起。



#### 开始一个进程

我们之前提到过，简单地说程序从main()函数开始并不完全正确。下面我们将分析在加载和运行一个典型的动态链接程序时发生了什么

<!-- (静态链接的程序是相似的，但是不同的XXX，我们应该对此进行讨论吗?) -->


首先，为了响应exec系统调用，内核为新进程分配结构并从磁盘读取指定的ELF文件。


我们提到ELF有一个程序解释器字段PT_INTERP，它可以被设置为“解释”程序。对于动态链接的应用程序，解释器是动态链接器，也就是ld.so，它允许在程序启动之前动态地完成一些链接过程。


在这种情况下，内核还读取动态链接器代码，并按照它指定的入口点地址启动程序。我们检查的作用深度动态链接器在下一章,但足以说等设置加载应用程序所需的任何库中指定(二进制)的动态部分,然后开始执行程序的二进制的入口点地址(即_init函数)。


#### 与程序的内核通信

内核需要在程序启动时与程序进行通信;即程序的参数、当前环境变量和称为辅助向量或auxv的特殊结构(您可以通过指定环境值LD_SHOW_AUXV=1请求动态链接器显示auxv的一些调试输出)。


参数和环境非常直接，exec系统调用的各种形式允许您为程序指定这些参数。


内核通过将所有需要的信息放在堆栈上进行通信，以便新创建的程序接收这些信息。因此，当程序启动时，它可以使用它的堆栈指针来查找所需的所有启动信息。


辅助向量是一种特殊的结构，用于将信息直接从内核传递到新运行的程序。它包含可能需要的系统特定信息，例如系统上虚拟内存页面的默认大小或硬件功能;这是内核识别的特定特性，用户空间程序可以利用底层硬件。

### 内核库

我们在前面提到过，系统调用很慢，现代系统具有避免调用处理器陷阱的开销的机制。


在Linux中，这是通过动态加载器和内核之间的一个巧妙的技巧实现的，这些技巧都与AUXV结构通信。内核实际上是在每个新创建的进程的地址空间中添加了一个小的共享库，其中包含一个为您进行系统调用的函数。这个系统的美妙之处在于，如果底层硬件支持快速系统调用机制，内核(作为库的创建者)可以使用它，否则它可以使用生成陷阱的旧方案。这个库被命名为linux-gate。之所以叫它，是因为它是通向内核内部工作的通道。


当内核启动动态链接器时，它向auxv添加一个名为AT_SYSINFO_EHDR的条目，这是内存中的地址，特殊的内核库就位于这个地址中。当动态链接器启动时，它可以查找AT_SYSINFO_EHDR指针，如果找到，则为程序加载该库。程序不知道这个库存在;这是动态链接器和内核之间的私有安排。


我们提到程序员通过调用系统库中的函数间接地进行系统调用，即libc。libc可以检查是否加载了特殊的内核二进制文件，如果是，则使用其中的函数进行系统调用。如前所述，如果内核确定硬件的能力，这将使用快速系统调用方法。


### 启动程序

一旦内核加载了解释器，它就会把它传递到解释器文件中给出的入口点(注意，这里不会检查动态链接器是如何启动的;有关动态链接的完整讨论，请参阅第9章，动态链接)。动态链接器将跳转到ELF二进制文件中给出的入口地址。


> 8.19的例子。反汇编程序启动

```
  1 $ cat test.c
    
    int main(void)
    {
  5 	return 0;
    }
    
    $ gcc -o test test.c
    
 10 $ readelf --headers ./test | grep Entry
      Entry point address:               0x80482b0
    
    $ objdump --disassemble ./test
    
 15 [...]
    
    080482b0 <_start>:
     80482b0:       31 ed                   xor    %ebp,%ebp
     80482b2:       5e                      pop    %esi
 20  80482b3:       89 e1                   mov    %esp,%ecx
     80482b5:       83 e4 f0                and    $0xfffffff0,%esp
     80482b8:       50                      push   %eax
     80482b9:       54                      push   %esp
     80482ba:       52                      push   %edx
 25  80482bb:       68 00 84 04 08          push   $0x8048400
     80482c0:       68 90 83 04 08          push   $0x8048390
     80482c5:       51                      push   %ecx
     80482c6:       56                      push   %esi
     80482c7:       68 68 83 04 08          push   $0x8048368
 30  80482cc:       e8 b3 ff ff ff          call   8048284 <__libc_start_main@plt>
     80482d1:       f4                      hlt
     80482d2:       90                      nop
     80482d3:       90                      nop
    
 35 08048368 <main>:
     8048368:       55                      push   %ebp
     8048369:       89 e5                   mov    %esp,%ebp
     804836b:       83 ec 08                sub    $0x8,%esp
     804836e:       83 e4 f0                and    $0xfffffff0,%esp
 40  8048371:       b8 00 00 00 00          mov    $0x0,%eax
     8048376:       83 c0 0f                add    $0xf,%eax
     8048379:       83 c0 0f                add    $0xf,%eax
     804837c:       c1 e8 04                shr    $0x4,%eax
     804837f:       c1 e0 04                shl    $0x4,%eax
 45  8048382:       29 c4                   sub    %eax,%esp
     8048384:       b8 00 00 00 00          mov    $0x0,%eax
     8048389:       c9                      leave
     804838a:       c3                      ret
     804838b:       90                      nop
 50  804838c:       90                      nop
     804838d:       90                      nop
     804838e:       90                      nop
     804838f:       90                      nop
    
 55 08048390 <__libc_csu_init>:
     8048390:       55                      push   %ebp
     8048391:       89 e5                   mov    %esp,%ebp
     [...]
    
 60 08048400 <__libc_csu_fini>:
     8048400:       55                      push   %ebp
     [...]
```

上面我们研究了最简单的程序。使用readelf，我们可以看到入口点是二进制文件中的_start函数。此时，我们可以在反汇编层看到一些值被推到堆栈上。第一个值0x8048400是 `__libc_csu_fini` 函数;0x8048390是`__libc_csu_init`，最后是0x8048368, main()函数。然后调用`__libc_start_main`函数。


`__libc_start_main`是在glibc源sysdeps/generic/libc-start.c中定义的。文件函数非常复杂，隐藏在大量定义之间，因为它需要在glibc可以运行的非常广泛的系统和体系结构之间进行移植。它做了许多与建立C库相关的具体事情，而这是一般程序员不需要担心的。库回调到程序中的下一个点是处理init代码。


init和fini是两个特殊的概念，它们分别调用共享库中可能需要在库启动之前或库被卸载时调用的代码部分。您可以看到，对于库程序员来说，在库启动时设置变量或者在库结束时清理变量是非常有用的。最初在库中查找函数_init和_fini;然而，由于在这些函数中所有的东西都是必需的，这就有点限制了。下面我们将研究init/fini过程是如何工作的。


在这个阶段，我们可以看到`__libc_start_main`函数将在堆栈上接收到相当多的输入参数。首先，它可以访问内核中的程序参数、环境变量和辅助向量。然后，初始化函数将被推送到堆栈地址，以便函数处理init、fini，最后是主函数本身的地址。


我们需要在源代码中指明函数应该由init或fini调用。在gcc中，我们使用属性在主程序中将两个函数标记为构造函数和析构函数。这些术语通常与面向对象语言一起用于描述对象生命周期。


> 8.20的例子。构造函数和析构函数

```
  1 $ cat test.c
    #include <stdio.h>
    
    void __attribute__((constructor)) program_init(void)  {
  5   printf("init\n");
    }
    
    void  __attribute__((destructor)) program_fini(void) {
      printf("fini\n");
 10 }
    
    int main(void)
    {
      return 0;
 15 }
    
    $ gcc -Wall  -o test test.c
    
    $ ./test
 20 init
    fini
    
    $ objdump --disassemble ./test | grep program_init
    08048398 <program_init>:
 25 
    $ objdump --disassemble ./test | grep program_fini
    080483b0 <program_fini>:
    
    $ objdump --disassemble ./test 
 30 
    [...]
    08048280 <_init>:
     8048280:       55                      push   %ebp
     8048281:       89 e5                   mov    %esp,%ebp
 35  8048283:       83 ec 08                sub    $0x8,%esp
     8048286:       e8 79 00 00 00          call   8048304 <call_gmon_start>
     804828b:       e8 e0 00 00 00          call   8048370 <frame_dummy>
     8048290:       e8 2b 02 00 00          call   80484c0 <__do_global_ctors_aux>
     8048295:       c9                      leave
 40  8048296:       c3                      ret
    [...]
    
    080484c0 <__do_global_ctors_aux>:
     80484c0:       55                      push   %ebp
 45  80484c1:       89 e5                   mov    %esp,%ebp
     80484c3:       53                      push   %ebx
     80484c4:       52                      push   %edx
     80484c5:       a1 2c 95 04 08          mov    0x804952c,%eax
     80484ca:       83 f8 ff                cmp    $0xffffffff,%eax
 50  80484cd:       74 1e                   je     80484ed <__do_global_ctors_aux+0x2d>
     80484cf:       bb 2c 95 04 08          mov    $0x804952c,%ebx
     80484d4:       8d b6 00 00 00 00       lea    0x0(%esi),%esi
     80484da:       8d bf 00 00 00 00       lea    0x0(%edi),%edi
     80484e0:       ff d0                   call   *%eax
 55  80484e2:       8b 43 fc                mov    0xfffffffc(%ebx),%eax
     80484e5:       83 eb 04                sub    $0x4,%ebx
     80484e8:       83 f8 ff                cmp    $0xffffffff,%eax
     80484eb:       75 f3                   jne    80484e0 <__do_global_ctors_aux+0x20>
     80484ed:       58                      pop    %eax
 60  80484ee:       5b                      pop    %ebx
     80484ef:       5d                      pop    %ebp
     80484f0:       c3                      ret
     80484f1:       90                      nop
     80484f2:       90                      nop
 65  80484f3:       90                      nop
    
    
    $ readelf --sections ./test
    There are 34 section headers, starting at offset 0xfb0:
 70 
    Section Headers:
      [Nr] Name              Type            Addr     Off    Size   ES Flg Lk Inf Al
      [ 0]                   NULL            00000000 000000 000000 00      0   0  0
      [ 1] .interp           PROGBITS        08048114 000114 000013 00   A  0   0  1
 75   [ 2] .note.ABI-tag     NOTE            08048128 000128 000020 00   A  0   0  4
      [ 3] .hash             HASH            08048148 000148 00002c 04   A  4   0  4
      [ 4] .dynsym           DYNSYM          08048174 000174 000060 10   A  5   1  4
      [ 5] .dynstr           STRTAB          080481d4 0001d4 00005e 00   A  0   0  1
      [ 6] .gnu.version      VERSYM          08048232 000232 00000c 02   A  4   0  2
 80   [ 7] .gnu.version_r    VERNEED         08048240 000240 000020 00   A  5   1  4
      [ 8] .rel.dyn          REL             08048260 000260 000008 08   A  4   0  4
      [ 9] .rel.plt          REL             08048268 000268 000018 08   A  4  11  4
      [10] .init             PROGBITS        08048280 000280 000017 00  AX  0   0  4
      [11] .plt              PROGBITS        08048298 000298 000040 04  AX  0   0  4
 85   [12] .text             PROGBITS        080482e0 0002e0 000214 00  AX  0   0 16
      [13] .fini             PROGBITS        080484f4 0004f4 00001a 00  AX  0   0  4
      [14] .rodata           PROGBITS        08048510 000510 000012 00   A  0   0  4
      [15] .eh_frame         PROGBITS        08048524 000524 000004 00   A  0   0  4
      [16] .ctors            PROGBITS        08049528 000528 00000c 00  WA  0   0  4
 90   [17] .dtors            PROGBITS        08049534 000534 00000c 00  WA  0   0  4
      [18] .jcr              PROGBITS        08049540 000540 000004 00  WA  0   0  4
      [19] .dynamic          DYNAMIC         08049544 000544 0000c8 08  WA  5   0  4
      [20] .got              PROGBITS        0804960c 00060c 000004 04  WA  0   0  4
      [21] .got.plt          PROGBITS        08049610 000610 000018 04  WA  0   0  4
 95   [22] .data             PROGBITS        08049628 000628 00000c 00  WA  0   0  4
      [23] .bss              NOBITS          08049634 000634 000004 00  WA  0   0  4
      [24] .comment          PROGBITS        00000000 000634 00018f 00      0   0  1
      [25] .debug_aranges    PROGBITS        00000000 0007c8 000078 00      0   0  8
      [26] .debug_pubnames   PROGBITS        00000000 000840 000025 00      0   0  1
100   [27] .debug_info       PROGBITS        00000000 000865 0002e1 00      0   0  1
      [28] .debug_abbrev     PROGBITS        00000000 000b46 000076 00      0   0  1
      [29] .debug_line       PROGBITS        00000000 000bbc 0001da 00      0   0  1
      [30] .debug_str        PROGBITS        00000000 000d96 0000f3 01  MS  0   0  1
      [31] .shstrtab         STRTAB          00000000 000e89 000127 00      0   0  1
105   [32] .symtab           SYMTAB          00000000 001500 000490 10     33  53  4
      [33] .strtab           STRTAB          00000000 001990 000218 00      0   0  1
    Key to Flags:
      W (write), A (alloc), X (execute), M (merge), S (strings)
      I (info), L (link order), G (group), x (unknown)
110   O (extra OS processing required) o (OS specific), p (processor specific)
    
    $ objdump --disassemble-all --section .ctors ./test
    
    ./test:     file format elf32-i386
115 
    Contents of section .ctors:
     8049528 ffffffff 98830408 00000000           ............
```

__libc_start_main的最后一个推入堆栈的值是初始化函数__libc_csu_init。如果我们沿着__libc_csu_init的调用链，我们可以看到它做了一些设置，然后在可执行文件中调用_init函数。_init函数最终调用一个名为__do_global_ctors_aux的函数。查看这个函数的反汇编层，我们可以看到它似乎从地址0x804952c开始循环，读取一个值并调用它。我们可以看到这个起始地址在文件的.ctors段;如果我们深入查看，我们会发现它包含第一个值-1，一个函数地址(大端字节格式)和值0。


大endian格式的地址是0x08048398，也就是program_init函数的地址!因此，.ctors段的格式首先是-1，然后是初始化时要调用的函数地址，最后是一个0表示列表已经完成。每个条目都将被调用(在本例中，我们只有一个函数)。


一旦__libc_start_main完成了_init调用，它最终会调用main()函数!请记住，它最初是使用内核的参数和环境指针进行堆栈设置的;这就是main获取argc, argv[]， envp[]参数的方式。现在运行这个过程，设置阶段就完成了。


当程序退出时，用.dtors实现了一个类似的过程。__libc_start_main在main()函数完成时调用这些函数。


正如您所看到的，在程序开始之前已经做了很多事情，甚至在您认为它已经完成之后也做了一点!