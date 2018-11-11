# 第 2 章 : 二进制和数字表示 (Binary and Number Representation)

## 二进制 : 计算的基础 (Binary — the basis of computing)

### 二进制理论 (Binary Theory)

#### 介绍 (Introduction)

二进制是一个基数为2的数字系统，它使用两个相互排斥的状态来表示信息。二进制数是由称为位的元素组成的，每个位都可以处于两种可能的状态之一。通常，我们用数字1和0来表示它们。我们也讨论了它们的真假。电性上，这两种状态可以用高电压和低电压或某种形式的开关来表示。


我们构建二进制数的方式与我们在传统的基数10系统中构建数字的方式相同。然而，与1的列、10的列、100的列(等等)不同的是，我们有1的列、2的列、4的列、8的列等等，如下图所示。

Binary is a base-2 number system that uses two mutually exclusive states to represent information. A binary number is made up of elements called bits where each bit can be in one of the two possible states. Generally, we represent them with the numerals 1 and 0. We also talk about them being true and false. Electrically, the two states might be represented by high and low voltages or some form of switch turned on or off.

We build binary numbers the same way we build numbers in our traditional base 10 system. However, instead of a one's column, a 10's column, a 100's column (and so on) we have a one's column, a two's columns, a four's column, an eight's column, and so on, as illustrated below.

> 表2.1。二进制
> 
> Table 2.1. Binary

2... | 2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup>
-----|----|----|----|----|----|----|----
...  | 64 | 32 | 16 | 8  | 4  | 2  | 1

例如，为了表示以10为底的数字203，我们知道我们把3放在1的列上，0放在10的列上，2放在100的列上。这是用下面表中的指数表示的。

For example, to represent the number 203 in base 10, we know we place a 3 in the 1's column, a 0 in the 10's column and a 2 in the 100's column. This is expressed with exponents in the table below.

> 表2.2。203以10为底 (203 in base 10)

10<sup>2</sup> |10<sup>1</sup> | 10<sup>0</sup>
----|----|----
2   | 0  | 3

或者,换句话说, 2 × 10<sup>2</sup> + 3 × 10<sup>0</sup> = 200 + 3 = 203. 为了在二进制中表示相同的东西，我们会有下面的表格。

Or, in other words, 2 × 10<sup>2</sup> + 3 × 10<sup>0</sup> = 200 + 3 = 203. To represent the same thing in binary, we would have the following table.

> 表 2.3。 203以2为底 (203 in base 2)

2<sup>7<sup> |2<sup>6<sup> |2<sup>5<sup> |2<sup>4<sup> |2<sup>3<sup> |2<sup>2<sup> |2<sup>1<sup> |2<sup>0<sup>
--|--|--|--|--|--|--|--
1 |1 |0 |0 |1 |0 |1 |1

这等于 2<sup>7</sup> + 2<sup>6</sup> + 2<sup>3</sup>+2<sup>1</sup> + 2<sup>0</sup> = 128 + 64 + 8 + 2 + 1 = 203.

That equates to 2<sup>7</sup> + 2<sup>6</sup> + 2<sup>3</sup>+2<sup>1</sup> + 2<sup>0</sup> = 128 + 64 + 8 + 2 + 1 = 203.

## 计算的基础 The basis of computing

你可能想知道，一个简单的数字是计算机所能做的所有神奇事情的基础。信不信由你，确实如此!处理器在您的计算机有一个复杂但最终有限的指令集,它可以执行等价值观,乘法,等。从本质上讲,这些指令被分配一个号码,这样整个程序(添加这个,乘以,除以这个等等)可以表示为一个只是一串数字。例如，如果处理器知道操作2是加法操作，那么252可能意味着“添加5和2并将输出存储在某处”。当然，实际情况要复杂得多(参见第3章，计算机体系结构)，但简言之，这就是计算机。


在打孔卡的时代，人们可以通过观察卡上的孔来观察组成程序流的0和1。当然，这个过程通过小的磁性粒子的极性很快地(磁带、磁盘)被储存起来，直到今天，我们的口袋里还能装下难以想象的大量数据。


把这些数字转换成对人类有用的东西，是电脑如此有用的原因。例如，屏幕由数百万个离散像素组成，每一个像素都太小，人眼无法分辨，但它们结合在一起构成了完整的图像。通常每个像素都有一个特定的红色、绿色和蓝色的组件来组成它的显示颜色。当然，这些值可以用数字表示，当然也可以用二进制表示!因此，任何图像都可以被分割成数百万个单独的点，每个点都由表示像素的红、绿、蓝三个值的元组表示。因此，如果给定一长串这样的数字，格式正确，计算机中的视频硬件可以将这些数字转换为电信号，以打开和关闭单个像素，从而显示图像。

随着你的阅读，我们将建立整个现代计算环境从这个基本的建筑块;如果你愿意，从下至上!

You may be wondering how a simple number is the basis of all the amazing things a computer can do. Believe it or not, it is! The processor in your computer has a complex but ultimately limited set of instructions it can perform on values such as addition, multiplication, etc. Essentially, each of these instructions is assigned a number so that an entire program (add this to that, multiply by that, divide by this and so on) can be represented by a just a stream of numbers. For example, if the processor knows operation 2 is addition, then 252 could mean "add 5 and 2 and store the output somewhere". The reality is of course much more complicated (see Chapter 3, Computer Architecture) but, in a nutshell, this is what a computer is.

In the days of punch-cards, one could see with their eye the one's and zero's that make up the program stream by looking at the holes present on the card. Of course this moved to being stored via the polarity of small magnetic particles rather quickly (tapes, disks) and onto the point today that we can carry unimaginable amounts of data in our pocket.

Translating these numbers to something useful to humans is what makes a computer so useful. For example, screens are made up of millions of discrete pixels, each too small for the human eye to distinguish but combining to make a complete image. Generally each pixel has a certain red, green and blue component that makes up it's display color. Of course, these values can be represented by numbers, which of course can be represented by binary! Thus any image can be broken up into millions of individual dots, each dot represented by a tuple of three values representing the red, green and blue values for the pixel. Thus given a long string of such numbers, formatted correctly, the video hardware in your computer can convert those numbers to electrical signals to turn on and off individual pixels and hence display an image.

As you read on, we will build up the entire modern computing environment from this basic building block; from the bottom-up if you will!

## 比特和字节 Bits and Bytes

如上所述，我们基本上可以选择用一个数字来表示任何东西，这个数字可以转换成二进制并由计算机操作。例如，为了表示字母表中的所有字母，我们至少需要足够多的不同组合来表示所有小写字母、大写字母、数字和标点符号，以及一些额外的元素。加起来意味着我们可能需要大约80种不同的组合。


如果我们有两个比特，我们可以表示四个可能的唯一组合(00 01 10 11)。如果有3位，我们可以表示8种不同的组合。一般来说，有n位，我们可以表示 2<sup>n</sup> 个唯一的组合。

8位给我们2<sup>8</sup> = 256的唯一表示，超过了我们的字母表组合。我们称一组8位的字节为一个字节。猜猜 C char 变量有多大?一个字节。

As discussed above, we can essentially choose to represent anything by a number, which can be converted to binary and operated on by the computer. For example, to represent all the letters of the alphabet we would need at least enough different combinations to represent all the lower case letters, the upper case letters, numbers and punctuation, plus a few extras. Adding this up means we need probably around 80 different combinations.

If we have two bits, we can represent four possible unique combinations (00 01 10 11). If we have three bits, we can represent 8 different combinations. In general, with n bits we can represent  2<sup>n</sup> unique combinations.

8 bits gives us 2<sup>8</sup> = 256 unique representations, more than enough for our alphabet combinations. We call a group of 8 bits a byte. Guess how big a C char variable is? One byte.

## ASCII

如果一个字节可以表示0到255的任何值，任何人都可以任意地在字符和数字之间建立映射。例如，显卡制造商可能会认为1代表a，所以当值1被发送到显卡时，它会在屏幕上显示一个大写的“a”。打印机制造商可能出于某种不明原因决定，1表示小写的“z”，这意味着显示和打印相同的东西需要复杂的转换。


为了避免这种情况发生，发明了美国信息交换标准代码或ASCII。这是一个7位的代码，意味着有2<sup>7</sup> 或128个可用代码。


代码的范围分为两个主要部分;不可打印的和可打印的。可打印字符包括字符(大写和小写)、数字和标点符号。不可打印的代码是用于控制的，可以执行诸如回车、按下终端铃或根本不代表任何东西的特殊空代码之类的操作。

127个独特的字符对于美式英语来说就足够了，但是当一个人想要表示其他语言中常见的字符时，尤其是亚洲语言中可能有成千上万个独特的字符时，就会变得非常严格。

为了解决这个问题，现代系统正在从 ASCII 转换到 Unicode, Unicode 可以使用最多 4 个字节来表示一个字符，从而提供了更多的空间 !

Given that a byte can represent any of the values 0 through 255, anyone could arbitrarily make up a mapping between characters and numbers. For example, a video card manufacturer could decide that 1 represents A, so when value 1 is sent to the video card it displays a capital 'A' on the screen. A printer manufacturer might decide for some obscure reason that 1 represented a lower-case 'z', meaning that complex conversions would be required to display and print the same thing.

To avoid this happening, the American Standard Code for Information Interchange or ASCII was invented. This is a 7-bit code, meaning there are 27 or 128 available codes.

The range of codes is divided up into two major parts; the non-printable and the printable. Printable characters are things like characters (upper and lower case), numbers and punctuation. Non-printable codes are for control, and do things like make a carriage-return, ring the terminal bell or the special NULL code which represents nothing at all.

127 unique characters is sufficient for American English, but becomes very restrictive when one wants to represent characters common in other languages, especially Asian languages which can have many thousands of unique characters.

To alleviate this, modern systems are moving away from ASCII to Unicode, which can use up to 4 bytes to represent a character, giving much more room!

## 奇偶校验 Parity

ASCII 是一个 7 位的代码，只留下一个字节的空闲。这可以用来实现奇偶校验，这是一种简单的错误检查形式。考虑使用打孔卡进行输入的计算机，其中一个孔表示 1，没有孔表示 0。任何不小心覆盖的洞将导致错误的值读取，导致未定义的行为。


奇偶校验允许对字节位进行简单的检查，以确保它们被正确读取。我们可以通过使用额外的位作为奇偶校验位来实现奇偶校验位或偶校验位。


在奇奇偶校验中，如果 7 位信息中的1的个数是奇数，奇偶校验位就被设置，否则就不被设置。如果1的个数是偶数奇偶校验位设为1。


通过这种方式，位的翻转会导致奇偶校验错误，这是可以检测到的。


XXX更多关于错误纠正

ASCII, being only a 7-bit code, leaves one bit of the byte spare. This can be used to implement parity which is a simple form of error checking. Consider a computer using punch-cards for input, where a hole represents 1 and no hole represents 0. Any inadvertent covering of a hole will cause an incorrect value to be read, causing undefined behaviour.

Parity allows a simple check of the bits of a byte to ensure they were read correctly. We can implement either odd or even parity by using the extra bit as a parity bit.

In odd parity, if the number of 1's in the 7 bits of information is odd, the parity bit is set, otherwise it is not set. Even parity is the opposite; if the number of 1's is even the parity bit is set to 1.

In this way, the flipping of one bit will case a parity error, which can be detected.

XXX more about error correcting

## 16, 32和64位计算机 (16, 32 and 64 bit computers)

数字不适合字节; 希望您的银行余额美元将需要更多的范围可以容纳一个字节! 现代架构至少是 32 位计算机。这意味着它们在处理和读写内存时一次处理 4 个字节。我们把4字节看作一个单词; 这类似于一种语言，在这种语言中，字母(比特)组成了一个句子中的单词，但在计算中，每个单词都有相同的大小! C int变量的大小是32位。现代的体系结构是64位，这使处理器工作时的大小加倍到8字节。

Numbers do not fit into bytes; hopefully your bank balance in dollars will need more range than can fit into one byte! Modern architectures are at least 32 bit computers. This means they work with 4 bytes at a time when processing and reading or writing to memory. We refer to 4 bytes as a word; this is analogous to language where letters (bits) make up words in a sentence, except in computing every word has the same size! The size of a C int variable is 32 bits. Modern architectures are 64 bits, which doubles the size the processor works with to 8 bytes.

## Kilo, Mega and Giga Bytes

计算机处理大量字节; 这就是他们强大的原因! 我们需要一种谈论大量字节的方法，一种自然的方法是使用 “国际单位制”(SI) 前缀，就像大多数其他科学领域所使用的那样。 例如，千克是指10<sup>3</sup>或1000单位，千克是1000克。


以 10 为基数的 1000 是一个不错的整数，但在二进制中它是 1111101000 ，这不是一个特别的 “整数”。然而，1024 (或2<sup>10</sup>) 是一个整数 —— (10000000000)，恰好与“kilo” (1000，而不是1024) 的基数10非常接近。因此，1024 字节自然被称为千字节。下一个 SI 单元是 “mega”，代表10<sup>6</sup>个单位，前缀继续向上10<sup>3</sup>个单位(相当于写大数时通常的三位数分组)。实际情况是，2<sup>20</sup> 再次接近以10为基数的SI对mega的定义; 1048576 而不是1000000。以10的幂来增加基数2的单位在功能上仍然接近 SI 基数 10 的值，尽管每个增加的因素都略微偏离SI基数的含义。因此，SI 基-10单位是“足够接近”的，已经成为常用的以 2 为基数的值。

Computers deal with a lot of bytes; that's what makes them so powerful! We need a way to talk about large numbers of bytes, and a natural way is to use the "International System of Units" (SI) prefixes as used in most other scientific areas. So for example, kilo refers to <sup>3</sup> or 1000 units, as in a kilogram has 1000 grams.

1000 is a nice round number in base 10, but in binary it is 1111101000 which is not a particularly "round" number. However, 1024 (or 2<sup>10</sup>) is a round number — (10000000000 — and happens to be quite close to the base 10 meaning value of "kilo" (1000 as opposed to 1024). Thus 1024 bytes naturally became known as a kilobyte. The next SI unit is "mega" for 10<sup>6</sup> and the prefixes continue upwards by 10<sup>3</sup> (corresponding to the usual grouping of three digits when writing large numbers). As it happens, 2<sup>20</sup> is again close to the SI base 10 definition for mega; 1048576 as opposed to 1000000. Increasing the base 2 units by powers of 10 remains functionally close to the SI base 10 value, although each increasing factor diverges slightly further from the base SI meaning. Thus the SI base-10 units are "close enough" and have become the commonly used for base 2 values.

> 表2.4。基数2和10与字节相关的因数 (Base 2 and 10 factors related to bytes)

名字 Name |	二的次方 Base 2 Factor | Bytes |	接近的十進位 Close Base 10 Factor | Base 10 bytes
-----|----------------|-------|----------------------|------------------
1 Kilobyte |	2<sup>10<sup> |	1,024 |	10<sup>3<sup> |	1,000
1 Megabyte |	2<sup>20<sup> |	1,048,576 |	10<sup>6<sup> |	1,000,000
1 Gigabyte |	2<sup>30<sup> |	1,073,741,824 |	10<sup>9<sup> |	1,000,000,000
1 Terabyte |	2<sup>40<sup> |	1,099,511,627,776 |	10<sup>12<sup> |	1,000,000,000,000
1 Petabyte |	2<sup>50<sup> |	1,125,899,906,842,624 |	10<sup>15<sup> |	1,000,000,000,000,000
1 Exabyte |	2<sup>60<sup> |	1,152,921,504,606,846,976 |	10<sup>18<sup> |	1,000,000,000,000,000,000

> 以2为基数和以10为基数进行比较
> SI units compared in base 2 and base 10

将基本的2因素提交到内存中以帮助快速关联比特数和“人类”大小之间的关系，这是非常有用的。例如，我们可以通过记录2<sup>2</sup>(4)+ 230的重新组合，快速计算出一台32位计算机最多可以处理4g内存。一个64位的值同样可以处理16艾字节(2<sup>4</sup> + 2<sup>60</sup>);你可能会对计算出这个数有多大感兴趣。要想知道这个数字有多大，计算一下如果每秒递增一次，要数到 2<sup>64</sup> 需要多长时间。

It can be very useful to commit the base 2 factors to memory as an aid to quickly correlate the relationship between number-of-bits and "human" sizes. For example, we can quickly calculate that a 32 bit computer can address up to four gigabytes of memory by noting the recombination of 2<sup>2</sup> (4) + 2<sup>30</sup>. A 64-bit value could similarly address up to 16 exabytes (2<sup>4</sup> + 2<sup>60</sup>); you might be interested in working out just how big a number this is. To get a feel for how big that number is, calculate how long it would take to count to 2<sup>64</sup> if you incremented once per second.

## Kilo, Mega and Giga Bits

除了与二进制和以10为基数的SI单位的重载有关的混淆之外，容量通常用位而不是字节来表示。通常这发生在谈论网络或存储设备时;您可能已经注意到您的ADSL连接被描述为大约1500千比特/秒。计算简单;乘以1000(千克)，除以8得到字节，然后是1024得到千字节(1500千比特/秒=183千字节每秒)。

SI标准化主体已经识别了这些双重用途，并为二进制用法指定了唯一的前缀。在标准 1024 字节下是一个 kibibyte，是千字节的简称(简称KiB)。其他前缀有相似的前缀(例如 Mebibyte, MiB)。传统在很大程度上禁止使用这些术语，但你可能在某些文学作品中看到它们。

Apart from the confusion related to the overloading of SI units between binary and base 10, capacities will often be quoted in terms of bits rather than bytes. Generally this happens when talking about networking or storage devices; you may have noticed that your ADSL connection is described as something like 1500 kilobits/second. The calculation is simple; multiply by 1000 (for the kilo), divide by 8 to get bytes and then 1024 to get kilobytes (so 1500 kilobits/s=183 kilobytes per second).

The SI standardisation body has recognised these dual uses and has specified unique prefixes for binary usage. Under the standard 1024 bytes is a kibibyte, short for kilo binary byte (shortened to KiB). The other prefixes have a similar prefix (Mebibyte, MiB, for example). Tradition largely prevents use of these terms, but you may seem them in some literature.

## 转化 Conversion

最简单的转换方式是使用电脑，毕竟，这是他们擅长的!但是，知道如何手工进行转换通常很有用。

基之间最简单的转换方法是重复除法。要进行转换，要反复地把商除以基数，直到商为零，在每一步都要记下余数。然后，把余数反过来写，从下面开始，每次都在右边加上。举例说明;因为我们要转换成二进制，所以我们用 2 为底。

The easiest way to convert between bases is to use a computer, after all, that's what they're good at! However, it is often useful to know how to do conversions by hand.

The easiest method to convert between bases is repeated division. To convert, repeatedly divide the quotient by the base, until the quotient is zero, making note of the remainders at each step. Then, write the remainders in reverse, starting at the bottom and appending to the right each time. An example should illustrate; since we are converting to binary we use a base of 2.

> 表2.5。将203转换为二进制 (Convert 203 to binary)

Quotient | 　	  |	Remainder	 | 　
---------|--------|----------------------|-----------
203<sub>10</sub> ÷ 2 = | 101 |	1 |	  |
101<sub>10</sub> ÷ 2 = | 50 |	1 |	↑ |
50<sub>10</sub> ÷ 2 = |	25 |	0 |	↑ |
25<sub>10</sub> ÷ 2 = |	12 |	1 |	↑ |
12<sub>10</sub> ÷ 2 = |	6 |	0 |	↑ |
6<sub>10</sub> ÷ 2 = |	3 |	0 |	↑ |
3<sub>10</sub> ÷ 2 = |	1 |	1 |	↑ |
1<sub>10</sub> ÷ 2 = |	0 |	1 |	↑ |

## 布尔操作 Boolean Operations

乔治·布尔是一位数学家，他发现了一门叫做布尔代数的数学领域。当他在19世纪中期做出发现时，他的数学是所有计算机科学的基础。布尔代数是一个范围很广的话题，我们在这里只给出最基本的开始。


布尔操作只是接受一个特定的输入并根据规则产生一个特定的输出。例如，最简单的布尔运算，并不是简单地反转输入操作数的值。其他操作数通常接受两个输入，并产生一个输出。


计算机科学中使用的基本布尔运算很容易记住，下面列出。我们用真值表来表示它们;它们只是显示所有可能的输入和输出。真这个词简单地反映了二进制中的 1。

George Boole was a mathematician who discovered a whole area of mathematics called Boolean Algebra. Whilst he made his discoveries in the mid 1800's, his mathematics are the fundamentals of all computer science. Boolean algebra is a wide ranging topic, we present here only the bare minimum to get you started.

Boolean operations simply take a particular input and produce a particular output following a rule. For example, the simplest boolean operation, not simply inverts the value of the input operand. Other operands usually take two inputs, and produce a single output.

The fundamental Boolean operations used in computer science are easy to remember and listed below. We represent them below with truth tables; they simply show all possible inputs and outputs. The term true simply reflects 1 in binary.

### Not

通常用!来表示，而不是简单地求倒数，所以 0 变成 1, 1 变成 0

Usually represented by !, not simply inverts the value, so 0 becomes 1 and 1 becomes 0

> 表2.6。 Not 的真值表

Input|	Output
------|--------
1|	0
0|	1

### And

要记住和运算是如何工作的，可以把它想象成“如果一个输入和另一个输入是正确的，那么结果就是正确的。

To remember how the and operation works think of it as "if one input and the other are true, result is true

> 表2.7。 AND 的真值表

Input 1	| Input 2 | Output
--------|---------|----------
0 | 	0 | 	0
1 | 	0 | 	0
0 | 	1 | 	0
1 | 	1 | 	1

### Or

要记住 or 操作是如何工作的，请将其视为 “如果一个输入或另一个输入为真，则结果为真”

To remember how the or operation works think of it as "if one input or the other input is true, the result is true

> 表2.8。 OR 的真值表


Input 1 | Input 2 | Output
--------|---------|----------
0 | 	0 | 	0
1 | 	0 | 	1
0 | 	1 | 	1
1 | 	1 | 	1

### Exclusive Or (xor)

如果输入中的一个(且仅一个)为真，则用Exclusive or(异或)表示，它是输出为真或为真的特殊情况。这个操作可以令人惊讶地执行许多有趣的技巧，但是在内核中不会看到很多。

Exclusive or, written as xor is a special case of or where the output is true if one, and only one, of the inputs is true. This operation can surprisingly do many interesting tricks, but you will not see a lot of it in the kernel.

> 表2.9。 Xor 的真值表

Input 1 | Input 2 | Output
--|---|--
0 | 0 | 0
1 | 0 | 1
0 | 1 | 1
1 | 1 | 0

## 计算机如何使用布尔运算 How computers use boolean operations

信不信由你，基本上你的电脑所做的一切都回到了上面的操作。例如，半加法器是一种由布尔运算组成的电路，它可以把位加在一起(它被称为半加法器，因为它不处理进位)。将一半以上的加法器放在一起，您就可以开始构建可以将长二进制数相加的东西。加上一些外部存储器，你就有一台电脑了。


在电子技术上，布尔运算是在晶体管制造的门中实现的。这就是为什么你可能听说过晶体管计数和摩尔定律。晶体管越多，门越多，可以加在一起的东西就越多。为了创造现代计算机，有很多门，很多晶体管。一些最新的安腾处理器拥有大约4.6亿个晶体管。

Believe it or not, essentially everything your computer does comes back to the above operations. For example, the half adder is a type of circuit made up from boolean operations that can add bits together (it is called a half adder because it does not handle carry bits). Put more half adders together, and you will start to build something that can add together long binary numbers. Add some external memory, and you have a computer.

Electronically, the boolean operations are implemented in gates made by transistors. This is why you might have heard about transistor counts and things like Moore's Law. The more transistors, the more gates, the more things you can add together. To create the modern computer, there are an awful lot of gates, and an awful lot of transistors. Some of the latest Itanium processors have around 460 million transistors.

## 在C语言中使用二进制 Working with binary in C

在C语言中，我们有对所有上述操作的直接接口。下表描述了操作符
In C we have a direct interface to all of the above operations. The following table describes the operators

> 表2.10。C 中的布尔运算


操作 Operation | C 的符號 Usage in C
----|----
not | !
and | &
or | |
xor | ^

我们对变量使用这些操作来修改变量中的位。在我们看到这个例子之前，首先我们必须转移到描述十六进制表示法。

We use these operations on variables to modify the bits within the variable. Before we see examples of this, first we must divert to describe hexadecimal notation.

## 十六进制 Hexadecimal

十六进制是指以16为基数的数字系统。我们在计算机科学中使用这个只有一个原因，它使人们更容易思考二进制数字。计算机只能处理二进制和十六进制的数据，这对我们人类使用计算机来说是一条捷径。


为什么以16为底?最自然的选择是以10为基数，因为我们习惯于从我们每天的数字系统中以10为基数来思考。但是以10为底不能很好地表示二进制——要表示二进制中的10个不同的元素，我们需要4位。然而，4位，给了我们16种可能的组合。因此，我们可以采取非常棘手的方法，试图在10和二进制之间进行转换，或者采取简单的方法，构建一个16进制的数字系统——十六进制!


十六进制使用的是以10为基数的标准数字，但加了一个B C D E F，表示 10 11 12 13 14 15(注意，我们从0开始)。


传统上，任何时候你看到一个以 0x 为前缀的数字，这将表示一个十六进制数。


如前所述，要在二进制中表示16种不同的模式，我们需要4位。因此，每个十六进制数恰好代表4位。你应该把背下这张表当作一种练习。

Hexadecimal refers to a base 16 number system. We use this in computer science for only one reason, it makes it easy for humans to think about binary numbers. Computers only ever deal in binary and hexadecimal is simply a shortcut for us humans trying to work with the computer.

So why base 16? Well, the most natural choice is base 10, since we are used to thinking in base 10 from our every day number system. But base 10 does not work well with binary -- to represent 10 different elements in binary, we need four bits. Four bits, however, gives us sixteen possible combinations. So we can either take the very tricky road of trying to convert between base 10 and binary, or take the easy road and make up a base 16 number system -- hexadecimal!

Hexadecimal uses the standard base 10 numerals, but adds A B C D E F which refer to 10 11 12 13 14 15 (n.b. we start from zero).

Traditionally, any time you see a number prefixed by 0x this will denote a hexadecimal number.

As mentioned, to represent 16 different patterns in binary, we would need exactly four bits. Therefore, each hexadecimal numeral represents exactly four bits. You should consider it an exercise to learn the following table off by heart.

> 表 2.11. 十六进制, 二进制 and 十进制

十六进制 Hexadecimal | 二进制 Binary | 十进制 Decimal
--|----------|------- 
0 | 	0000 | 	0
1 | 	0001 | 	1
2 | 	0010 | 	2
3 | 	0011 | 	3
4 | 	0100 | 	4
5 | 	0101 | 	5
6 | 	0110 | 	6
7 | 	0111 | 	7
8 | 	1000 | 	8
9 | 	1001 | 	9
A | 	1010 | 	10
B | 	1011 | 	11
C | 	1100 | 	12
D | 	1101 | 	13
E | 	1110 | 	14
F | 	1111 | 	15

当然没有理由不继续模式(说,分配G值16),但16个值是一个很好的权衡之间变幻莫测的人类记忆和计算机使用的位数(偶尔你也会看到基地8使用,例如UNIX下的文件权限)。我们只是用更多的数字表示更大的比特数。例如，一个16位的变量可以用0xAB12表示，要找到二进制的变量，只需将每个单独的数字转换成表，并将它们连接在一起(因此0xAB12最终是16位二进制数字1010101100010010)。我们可以使用反向将二进制转换回十六进制。


我们也可以使用相同的重复除法方案来改变一个数字的基数。例如，在十六进制中找到203


Of course there is no reason not to continue the pattern (say, assign G to the value 16), but 16 values is an excellent trade off between the vagaries of human memory and the number of bits used by a computer (occasionally you will also see base 8 used, for example for file permissions under UNIX). We simply represent larger numbers of bits with more numerals. For example, a sixteen bit variable can be represented by 0xAB12, and to find it in binary simply take each individual numeral, convert it as per the table and join them all together (so 0xAB12 ends up as the 16-bit binary number 1010101100010010). We can use the reverse to convert from binary back to hexadecimal.

We can also use the same repeated division scheme to change the base of a number. For example, to find 203 in hexadecimal

> 表2.12。将 203 转换为十六进制 (Convert 203 to hexadecimal)

商 Quotient     |     | 余数 Remainder | 
-------------|-----|------------------ 
20310 ÷ 16 = | 	12 | 11 (0xB) | 
1210 ÷ 16 =  | 0   | 12 (0xC) | ↑

因此，十六进制中的203是0xCB。

Hence 203 in hexadecimal is 0xCB.

## 实际意义 Practical Implications

### 在代码中使用二进制代码 Use of binary in code

虽然二进制是每台计算机的基础语言，但是用高级语言编写计算机程序而不知道它的第一件事是完全实用的。然而，对于低级代码，我们感兴趣的是一些基本的二进制原则被反复使用。

Whilst binary is the underlying language of every computer, it is entirely practical to program a computer in high level languages without knowing the first thing about it. However, for the low level code we are interested in a few fundamental binary principles are used repeatedly.

## 屏蔽和旗帜 Masking and Flags

### 屏蔽 Masking

在低级代码中，保持结构和变量尽可能高效通常是很重要的。在某些情况下，这可能涉及到将两个(通常相关的)变量有效地打包为一个变量。


记住，每个位代表两种状态，所以如果我们知道一个变量只有，比如说，16种可能的状态，它可以用4位表示(即24=16个唯一值)。但是我们可以在C中声明的最小类型是8位(一个char)，所以我们可以浪费4位，或者找到一些方法来使用这些剩余的位。

我们可以通过掩蔽的过程很容易地做到这一点。要记住逻辑操作的规则，应该很清楚如何提取值。

这个过程如下图所示。我们感兴趣的是下面的4位，因此将蒙版设置为这些位设置为1。由于逻辑和操作只会在两个位都为1的情况下设置位，因此掩码的这些位设置为0实际上会隐藏我们不感兴趣的位。

In low level code, it is often important to keep your structures and variables as space efficient as possible. In some cases, this can involve effectively packing two (generally related) variables into one.

Remember each bit represents two states, so if we know a variable only has, say, 16 possible states it can be represented by 4 bits (i.e. 24=16 unique values). But the smallest type we can declare in C is 8 bits (a char), so we can either waste four bits, or find some way to use those left over bits.

We can easily do this by the process of masking. Remembering the rules of the logical operations, it should become clear how the values are extracted.

The process is illustrated in the figure below. We are interested in the lower four bits, so set our mask to have these bits set to 1. Since the logical and operation will only set the bit if both bits are 1, those bits of the mask set to 0 effectively hide the bits we are not interested in.

> 图2.1。屏蔽 (Masking)

![Figure 2.1. Masking](http://www.bottomupcs.com/chapter01/figures/masking.png)


为了得到顶部(蓝色)4位，我们将反转掩模。当我们真正想要0x09时，您会注意到这给出了0x90的结果。为了把比特放到正确的位置，我们使用了正确的移位操作。

设置位需要逻辑或操作。但是，我们使用的不是1，而是0。您应该绘制一个类似于上面图的图表，并使用逻辑或操作来设置位。

To get the top (blue) four bits, we would invert the mask. You will note this gives a result of 0x90 when really we want a value of 0x09. To get the bits into the right position we use the right shift operation.

Setting the bits requires the logical or operation. However, rather than using 1's as the mask, we use 0's. You should draw a diagram similar to the above figure and work through setting bits with the logical or operation.

### 旗帜 Flags

通常，程序会有大量的变量，这些变量只作为标记存在于某些条件中。例如，状态机是一种通过多个不同状态进行转换的算法，但一次只能在一个状态中进行转换。假设它有8种不同的状态;我们可以很容易地声明8个不同的变量，每个变量对应一个状态。但在许多情况下，最好是声明一个8位变量，并将每个位分配给标志一个特定状态。

标志是掩蔽的一种特殊情况，但是每个位代表一个特定的布尔状态(打开或关闭)。一个n位变量可以容纳n个不同的标志。关于使用标志的典型示例，请参阅下面的代码示例——您将经常看到这种基本代码的变体。

Often a program will have a large number of variables that only exist as flags to some condition. For example, a state machine is an algorithm that transitions through a number of different states but may only be in one at a time. Say it has 8 different states; we could easily declare 8 different variables, one for each state. But in many cases it is better to declare one 8 bit variable and assign each bit to flag flag a particular state.

Flags are a special case of masking, but each bit represents a particular boolean state (on or off). An n bit variable can hold n different flags. See the code example below for a typical example of using flags -- you will see variations on this basic code very often.

> 例2.1。使用标志 (Using flags)

```c
#include <stdio.h>

/*
 *  define all 8 possible flags for an 8 bit variable
 *      name  hex     binary
 */
#define FLAG1 0x01 /* 00000001 */
#define FLAG2 0x02 /* 00000010 */
#define FLAG3 0x04 /* 00000100 */
#define FLAG4 0x08 /* 00001000 */
/* ... and so on */
#define FLAG8 0x80 /* 10000000 */

int main(int argc, char *argv[])
{
	char flags = 0; /* an 8 bit variable */

	/* set flags with a logical or */
	flags = flags | FLAG1; /* set flag 1 */
	flags = flags | FLAG3; /* set flag 3
	/* check flags with a logical and.  If the flag is set (1)
	 * then the logical and will return 1, causing the if
	 * condition to be true. */
	if (flags & FLAG1)
		printf("FLAG1 set!\n");

	/* this of course will be untrue. */
	if (flags & FLAG8)
		printf("FLAG8 set!\n");

	/* check multiple flags by using a logical or
	 * this will pass as FLAG1 is set */
	if (flags & (FLAG1|FLAG4))
		printf("FLAG1 or FLAG4 set!\n");

	return 0;
}
```

## 类型和数字表示 Types and Number Representation

### C标准 (C Standards)

虽然有一点分歧，但是了解一点关于C语言的历史是很重要的。

C是系统编程世界的通用语言。每个操作系统及其相关的常用系统库都是用C语言编写的，每个系统都提供一个C编译器。为了防止语言在这些系统之间产生分歧，每个系统都必须进行大量不兼容的更改，已经为该语言编写了严格的标准。

这个标准的官方名称是ISO/IEC 989:1999(E)，但通常简称为C99。该标准由国际标准化组织(ISO)维护，完整标准可在线购买。较老的标准版本，如C89(1989年发布的C99的前身)和ANSI C不再常用，并被包含在最新的标准中。标准文档是非常技术性的，详细描述了语言的每个部分。例如，它解释了语法(在Backus Naur形式中)、标准#定义值以及操作的行为方式。

同样重要的是要注意C标准没有定义什么。最重要的是，标准需要适合当前和未来的所有体系结构。因此，它不需要定义依赖于体系结构的领域。C标准和底层架构之间的“粘合剂”是应用程序二进制接口(或ABI)，我们将在下面讨论。在一些地方，标准会提到一个特定的操作或构造有一个不确定的或依赖于实现的结果。显然，如果程序员要编写可移植的代码，就不能依赖于这些结果。

Although a slight divergence, it is important to understand a bit of history about the C language.

C is the common languge of the systems programming world. Every operating system and its associated system libraries in common use is written in C, and every system provides a C compiler. To stop the language diverging across each of these systems where each would be sure to make numerous incompatible changes, a strict standard has been written for the language.

Officially this standard is known as ISO/IEC 9899:1999(E), but is more commonly referred to by its shortened name C99. The standard is maintained by the International Standards Organisation (ISO) and the full standard is available for purchase online. Older standards versions such as C89 (the predecessor to C99 released in 1989) and ANSI C are no longer in common usage and are encompassed within the latest standard. The standard documentation is very technical, and details most every part of the language. For example it explains the syntax (in Backus Naur form), standard #define values and how operations should behave.

It is also important to note what the C standards does not define. Most importantly the standard needs to be appropriate for every architecture, both present and future. Consequently it takes care not to define areas that are architecture dependent. The "glue" between the C standard and the underlying architecture is the Application Binary Interface (or ABI) which we discuss below. In several places the standard will mention that a particular operation or construct has an unspecified or implementation dependent result. Obviously the programmer can not depend on these outcomes if they are to write portable code.

### GNU C

GNU C编译器(通常称为gcc)几乎完全实现了C99标准。然而，它也实现了对标准的一系列扩展，程序员通常会使用这些扩展来获得额外的功能，而代价是牺牲了对另一个编译器的可移植性。这些扩展通常与非常低级的代码相关，在系统编程领域更为常见;在这个领域中最常用的扩展是内联汇编代码。程序员应该阅读gcc文档，并了解何时使用与标准不同的特性。

可以指示gcc严格遵守标准(例如-std=c99标志)，并在执行某些不属于标准的任务时发出警告或创建错误。如果您需要确保您的代码可以轻松地移动到另一个编译器，那么这显然是合适的。

The GNU C Compiler, more commonly referred to as gcc, almost completely implements the C99 standard. However it also implements a range of extensions to the standard which programmers will often use to gain extra functionality, at the expense of portability to another compiler. These extensions are usually related to very low level code and are much more common in the system programming field; the most common extension being used in this area being inline assembly code. Programmers should read the gcc documentation and understand when they may be using features that diverge from the standard.

gcc can be directed to adhere strictly to the standard (the -std=c99 flag for example) and warn or create an error when certain things are done that are not in the standard. This is obviously appropriate if you need to ensure that you can move your code easily to another compiler.

### 类型 Types

作为程序员，我们熟悉使用变量来表示存储值的内存区域。在类型化语言(如C)中，每个变量都必须用类型声明。类型告诉编译器我们希望在变量中存储什么;然后，编译器可以为这种用法分配足够的空间，并检查程序员是否违反类型规则。在下面的示例中，我们将看到为某些常见类型的变量分配的空间示例。

As programmers, we are familiar with using variables to represent an area of memory to hold a value. In a typed language, such as C, every variable must be declared with a type. The type tells the compiler about what we expect to store in a variable; the compiler can then both allocate sufficient space for this usage and check that the programmer does not violate the rules of the type. In the example below, we see an example of the space allocated for some common types of variables.

> 图2.2。类型 (Types)

![](http://www.bottomupcs.com/chapter01/figures/types.png)


C99标准故意只提到为c定义的每个类型的最小可能大小，这是因为在不同的处理器体系结构和操作系统中，类型的最佳大小可能相差很大。

为了完全安全，程序员永远不需要假设任何变量的大小，然而一个正常运行的系统显然需要就系统中将要使用的大小类型达成一致。每个体系结构和操作系统都符合应用程序二进制接口或ABI。系统的ABI填补了C标准与底层硬件和操作系统需求之间的细节。ABI是为特定处理器和操作系统的组合而编写的。

The C99 standard purposely only mentions the smallest possible size of each of the types defined for C. This is because across different processor architectures and operating systems the best size for types can be wildly different.

To be completely safe programmers need to never assume the size of any of their variables, however a functioning system obviously needs agreements on what sizes types are going to be used in the system. Each architecture and operating system conforms to an Application Binary Interface or ABI. The ABI for a system fills in the details between the C standard and the requirements of the underlying hardware and operating system. An ABI is written for a specific processor and operating system combination.

> 表2.13。标准整数类型和大小
> 
> Table 2.13. Standard Integer Types and Sizes

| C99最小尺寸(比特)|普通尺寸(32位架构)
型態 Type | C99最小尺寸(比特) C99 minimum size (bits) | 普通尺寸(32位架构) Common size (32 bit architecture)
-----|---|-------
char | 8 | 8
short | 16 | 16
int | 16 | 32
long | 32 | 32
long long | 64 | 64
Pointers | 依赖于实现的 Implementation dependent | 32

在上面，我们可以看到与标准的唯一不同之处是int通常是一个32位的数量，这是C99所要求的严格最小16位大小的两倍。


指针实际上只是一个地址(也就是说，它们的值是一个地址，因此“点”在内存中的其他地方)，因此指针需要足够大的空间来处理系统中的任何内存。

Above we can see the only divergence from the standard is that int is commonly a 32 bit quantity, which is twice the strict minimum 16 bit size that the C99 requires.

Pointers are really just an address (i.e. their value is an address and thus "points" somewhere else in memory) therefore a pointer needs to be sufficient in size to be able to address any memory in the system.

### 64 bit

引起混乱的一个领域是64位计算的引入。这意味着处理器可以处理长度为64位的地址(特别是寄存器为64位宽;这是我们在第三章“计算机架构”中讨论的主题。


这首先意味着所有指针都必须是64位宽的，这样它们就可以表示系统中任何可能的地址。然而，系统实现者必须决定其他类型的大小。两种常见的模型被广泛使用，如下所示。

One area that causes confusion is the introduction of 64 bit computing. This means that the processor can handle addresses 64 bits in length (specifically the registers are 64 bits wide; a topic we discuss in Chapter 3, Computer Architecture).

This firstly means that all pointers are required to be a 64 bits wide so they can represent any possible address in the system. However, system implementers must then make decisions about the size of the other types. Two common models are widely used, as shown below.

> 表2.14。标准标量类型和大小
> 
> Table 2.14. Standard Scalar Types and Sizes

型態 Type | C99最小尺寸(比特) C99 minimum size (bits) | 普通尺寸 Common size (LP64) | 普通尺寸 Common size (Windows)
-----|---|---|---
char | 8 | 8 | 8
short | 16 | 16 | 16
int | 16 | 32 | 32
long | 32 | 64 | 32
long long | 64 | 64 | 64
Pointers | Implementation dependent | 64 | 64

可以看到，在LP64(长指针64)模型中，长值被定义为64位宽。这与我们之前展示的32位模型不同。LP64模型在UNIX系统中广泛使用。


在另一个模型中，long保持32位的值。这将保持与32代码的最大兼容性。这个模型在64位窗口中使用。


在这两种模型中，int的大小都没有增加到64位，这是有充分理由的。考虑到如果int的大小增加到64位，程序员就无法获得32位的变量。唯一可能的是重新定义短裤为更大的32位类型。


64位变量非常大，通常不需要表示很多变量。例如，循环的重复次数很少超过32位变量(4294967296次!)图像通常用8位表示一个红、绿、蓝值，另外8位表示额外的(alpha通道)信息;总共32位。因此，在许多情况下，使用64位变量将浪费至少前32位(如果不是更多的话)。不仅如此，一个整数数组的大小现在也翻了一番。这意味着程序会占用更多的系统内存(从而占用更多的缓存;详细讨论在第三章，计算机架构)没有真正的改进。出于同样的原因，Windows选择将其长值保持为32位;由于很多Windows API最初是为32位系统上使用长变量而编写的，因此不需要额外的位，这节省了系统中大量的浪费空间，而无需重写所有的API。


如果我们考虑建议的替代方案，其中short被重新定义为一个32位变量;在64位系统上工作的程序员可以用它来处理他们知道有限制的变量。然而，当回到32位系统时，它们相同的短变量现在只会是16位长，这个值实际上会溢出(65536)。


通过让程序员在知道需要时请求更大的变量，可以在考虑可移植性和浪费二进制文件空间方面取得平衡。

You can see that in the LP64 (long-pointer 64) model long values are defined to be 64 bits wide. This is different to the 32 bit model we showed previously. The LP64 model is widely used on UNIX systems.

In the other model, long remains a 32 bit value. This maintains maximum compatibility with 32 code. This model is in use with 64 bit Windows.

There are good reasons why the size of int was not increased to 64 bits in either model. Consider that if the size of int is increased to 64 bits you leave programmers no way to obtain a 32 bit variable. The only possibly is redefining shorts to be a larger 32 bit type.

A 64 bit variable is so large that it is not generally required to represent many variables. For example, loops very rarely repeat more times than would fit in a 32 bit variable (4294967296 times!). Images usually are usually represented with 8 bits for each of a red, green and blue value and an extra 8 bits for extra (alpha channel) information; a total of 32 bits. Consequently for many cases, using a 64 bit variable will be wasting at least the top 32 bits (if not more). Not only this, but the size of an integer array has now doubled too. This means programs take up more system memory (and thus more cache; discussed in detail in Chapter 3, Computer Architecture) for no real improvement. For the same reason Windows elected to keep their long values as 32 bits; since much of the Windows API was originally written to use long variables on a 32 bit system and hence does not require the extra bits this saves considerable wasted space in the system without having to re-write all the API.

If we consider the proposed alternative where short was redefined to be a 32 bit variable; programmers working on a 64 bit system could use it for variables they know are bounded to smaller values. However, when moving back to a 32 bit system their same short variable would now be only 16 bits long, a value which is much more realistically overflowed (65536).

By making a programmer request larger variables when they know they will be needed strikes a balance with respect to portability concerns and wasting space in binaries.

### 类型限定符 Type qualifiers

C标准还讨论了一些变量类型的限定符。例如，const意味着变量永远不会从其原始值修改，volatile向编译器表明这个值可能会在程序执行流之外更改，因此编译器必须小心，不要以任何方式重新排序对它的访问。


有符号和无符号可能是两个最重要的限定词;题目说一个变量是否可以取负值。我们将在下面更详细地研究这个问题。


限定符都是为了向编译器传递关于变量如何使用的额外信息。这意味着两件事;编译器可以检查你是否违反了你自己的规则(例如，写一个常量值)，并且它可以根据额外的知识进行优化(在后面的章节中讨论)。

The C standard also talks about some qualifiers for variable types. For example const means that a variable will never be modified from its original value and volatile suggests to the compiler that this value might change outside program execution flow so the compiler must be careful not to re-order access to it in any way.

signed and unsigned are probably the two most important qualifiers; and they say if a variable can take on a negative value or not. We examine this in more detail below.

Qualifiers are all intended to pass extra information about how the variable will be used to the compiler. This means two things; the compiler can check if you are violating your own rules (e.g. writing to a const value) and it can make optimisations based upon the extra knowledge (examined in later chapters).

### 标准类型 Standard Types

C99意识到，所有这些规则、大小和可移植性问题都会很快变得非常混乱。为了提供帮助，它提供了一系列特殊类型，可以指定变量的确切属性。这些在h>，有形式qtypes_t，其中q是一个限定符，类型是基类型，s是位的宽度，_t是一个扩展，所以你知道你在使用C99定义的类型。


例如uint8_t是一个8比特宽的无符号整数。定义了许多其他类型;完整的列表在头文件的c9917.8或(更神秘的)详细说明。[3]


通过将这些类型映射到目标系统上适当大小的类型，由实现C99标准的系统为您提供这些类型;在Linux上，这些头文件由系统库提供。

C99 realises that all these rules, sizes and portability concerns can become very confusing very quickly. To help, it provides a series of special types which can specify the exact properties of a variable. These are defined in `<stdint.h>` and have the form qtypes_t where q is a qualifier, type is the base type, s is the width in bits and _t is an extension so you know you are using the C99 defined types.

So for example uint8_t is an unsigned integer exactly 8 bits wide. Many other types are defined; the complete list is detailed in C99 17.8 or (more cryptically) in the header file. [3]

It is up to the system implementing the C99 standard to provide these types for you by mapping them to appropriate sized types on the target system; on Linux these headers are provided by the system libraries.

### 类型的作用 Types in action

下面的示例2.2“类型不匹配时的警告示例”中，我们将看到一个示例，它说明了类型如何对变量的有效操作施加限制，以及当变量以不正确的方式使用时，编译器如何使用此信息来警告。在这段代码中，我们首先给char变量赋一个整数值。因为char变量更小，所以我们释放了整数的正确值。再往下，我们尝试将一个指向char类型的指针分配给指定为整数的内存。这个操作可以完成;但这并不安全。第一个示例在32位的奔腾计算机上运行，并返回正确的值。然而，正如第二个示例所示，在64位的安腾计算机上，指针是64位(8字节)长，而整数只有4字节长。显然，8个字节不能容纳4个字节!我们可以尝试通过在赋值前转换值来“愚弄”编译器;注意，在本例中，我们通过执行这种强制转换而忽略编译器警告，这是对我们自己的一种打击，因为较小的变量不能保存指针的所有信息，我们最终会得到一个无效的地址。


Below in Example 2.2, “Example of warnings when types are not matched” we see an example of how types place restrictions on what operations are valid for a variable, and how the compiler can use this information to warn when variables are used in an incorrect fashion. In this code, we firstly assign an integer value into a char variable. Since the char variable is smaller, we loose the correct value of the integer. Further down, we attempt to assign a pointer to a char to memory we designated as an integer. This operation can be done; but it is not safe. The first example is run on a 32-bit Pentium machine, and the correct value is returned. However, as shown in the second example, on a 64-bit Itanium machine a pointer is 64 bits (8 bytes) long, but an integer is only 4 bytes long. Clearly, 8 bytes can not fit into 4! We can attempt to "fool" the compiler by casting the value before assigning it; note that in this case we have shot ourselves in the foot by doing this cast and ignoring the compiler warning since the smaller variable can not hold all the information from the pointer and we end up with an invalid address.

> 例2.2。类型不匹配时的警告示例
> 
> Example 2.2. Example of warnings when types are not matched

```c
/*
 * types.c
 */

#include <stdio.h>
#include <stdint.h>

int main(void)
{
	char a;
	char *p = "hello";

	int i;

	// moving a larger variable into a smaller one
	i = 0x12341234;
	a = i;
	i = a;
	printf("i is %d\n", i);

	// moving a pointer into an integer
	printf("p is %p\n", p);
	i = p;
	// "fooling" with casts
	i = (int)p;
	p = (char*)i;
	printf("p is %p\n", p);

	return 0;
}
```

```
$ uname -m
i686

$ gcc -Wall -o types types.c
types.c: In function 'main':
types.c:19: warning: assignment makes integer from pointer without a cast

$ ./types
i is 52
p is 0x80484e8
p is 0x80484e8

$ uname -m
ia64

$ gcc -Wall  -o types types.c
types.c: In function 'main':
types.c:19: warning: assignment makes integer from pointer without a cast
types.c:21: warning: cast from pointer to integer of different size
types.c:22: warning: cast to pointer from integer of different size

$ ./types
i is 52
p is 0x40000000000009e0
p is 0x9e0

```

## 数字表示法 Number Representation

### 负值 Negative Values

在现代的10进制下，我们通过在它前面放一个负号来表示一个负数。当使用二进制时，我们需要使用不同的系统来表示负数。

在现代硬件上只有一种常用方案，但C99为负值表示定义了三种可接受的方法。

With our modern base 10 numeral system we indicate a negative number by placing a minus (-) sign in front of it. When using binary we need to use a different system to indicate negative numbers.

There is only one scheme in common use on modern hardware, but C99 defines three acceptable methods for negative value representation.

### 符号位 Sign Bit

最直接的方法是简单地说，数字的一个位表示一个负数或正数，这取决于它是否被设置。


这类似于拥有+和-的数学方法。这是相当合理的，一些原始计算机确实用这种方式表示负数。但是，使用二进制数字会带来其他一些可能性，使硬件设计人员的工作更加轻松。


但是，注意0现在有两个等价的值;一个有符号位集，一个没有符号位集。有时这些值分别称为+0和-0。

The most straight forward method is to simply say that one bit of the number indicates either a negative or positive value depending on it being set or not.

This is analogous to mathematical approach of having a + and -. This is fairly logical, and some of the original computers did represent negative numbers in this way. But using binary numbers opens up some other possibilities which make the life of hardware designers easier.

However, notice that the value 0 now has two equivalent values; one with the sign bit set and one without. Sometimes these values are referred to as +0 and -0 respectively.

### 1 補數 One's Complement

补码就是将not运算应用于正数来表示负数。例如，值-90 (-0x5A)用~01011010 = 10100101[4]表示


使用这种方案的最大优点是，在正数和负数之间添加一个负数并不需要特殊的逻辑，只需要将剩余的任何进位加回最终值即可。考虑

One's complement simply applies the not operation to the positive number to represent the negative number. So, for example the value -90 (-0x5A) is represented by ~01011010 = 10100101[4]

With this scheme the biggest advantage is that to add a negative number to a positive number no special logic is required, except that any additional carry left over must be added back to the final value. Consider

> 表2.15。一補數的加法
> 
> Table 2.15. One's Complement Addition

十进制 Decimal | 二进制 Binary | 運算 Op
----|------------|---------
-90 | 	10100101 | 	+
100 | 	01100100 | 	 
--- | 	-------- | 	 
10 | 	100001001 | 	9
  | 	00001010 | 	10

如果你一个一个地加位，你会发现你最后会得到一个进位(上面高亮显示)。通过将这个值添加到原始值，我们得到了正确的值10


我们仍然有两个0被表示的问题。再一次，现代计算机没有使用一个人的补充，主要是因为有一个更好的方案。

If you add the bits one by one, you find you end up with a carry bit at the end (highlighted above). By adding this back to the original we end up with the correct value, 10

Again we still have the problem with two zeros being represented. Again no modern computer uses one's complement, mostly because there is a better scheme.

### 2 捕數 (Two's Complement)

2的补数和1的补数是一样的，除了负的表示加了一个，然后我们就把剩下的进位去掉。继续前面的例子，-90是~01011010+1=10100101+1 = 10100110。


这意味着在数字中有一个稍微奇怪的对称可以被表示;例如一个8位整数2 ^ 8 = 256可能的值;用符号位表示，我们可以表示-127到127但用2的补码，我们可以表示-127到128。这是因为我们去掉了两个0的问题;假设“- 0”为(~00000000 +1)=(11111111+1)=00000000(注意丢弃进位)。



您可以看到，通过实现two的补全硬件设计人员只需要为加法电路提供逻辑;减法可以通过两个补数减去要减去的值，然后加上新的值来实现。


类似地，你也可以用重复加法和重复减法除法来实现乘法。因此，2的补数可以将所有简单的数学运算简化为加法!


所有现代计算机都使用二进制补码表示。

Two's complement is just like one's complement, except the negative representation has one added to it and we discard any left over carry bit. So to continue with the example from before, -90 would be ~01011010+1=10100101+1 = 10100110.

This means there is a slightly odd symmetry in the numbers that can be represented; for example with an 8 bit integer we have 2^8 = 256 possible values; with our sign bit representation we could represent -127 thru 127 but with two's complement we can represent -127 thru 128. This is because we have removed the problem of having two zeros; consider that "negative zero" is (~00000000 +1)=(11111111+1)=00000000 (note discarded carry bit).


You can see that by implementing two's complement hardware designers need only provide logic for addition circuits; subtraction can be done by two's complement negating the value to be subtracted and then adding the new value.

Similarly you could implement multiplication with repeated addition and division with repeated subtraction. Consequently two's complement can reduce all simple mathematical operations down to addition!

All modern computers use two's complement representation.

### 符号扩展 Sign-extension

由于2的补码格式，当增加有符号值的大小时，重要的是附加的位是符号扩展的;也就是说，从现有值的顶部复制。


例如，32位int -10的值将在两个补码二进制文件中表示为111111111111111111110110。如果要将其转换为64位的long long int，则需要确保将额外的32位设置为1，以保持原来的符号相同。


由于有了two的补码，将现有值的顶部位替换为这个值就足够了。这个过程被称为符号扩展，通常由编译器在语言标准定义的情况下处理，处理器通常提供特殊的指令来获取一个值并将其扩展到某个更大的值。

Because of two's complement format, when increasing the size of signed value, it is important that the additional bits be sign-extended; that is, copied from the top-bit of the existing value.

For example, the value of an 32-bit int -10 would be represented in two's complement binary as 11111111111111111111111111110110. If one were to cast this to a 64-bit long long int, we would need to ensure that the additional 32-bits were set to 1 to maintain the same sign as the original.

Thanks to two's complement, it is sufficient to take the top bit of the exiting value and replace all the added bits with this value. This processes is referred to as sign-extension and is usually handled by the compiler in situations as defined by the language standard, with the processor generally providing special instructions to take a value and sign-extended it to some larger value.

### 浮点數 Floating Point

到目前为止，我们只讨论整数或整数;可以表示十进制值的这类数字称为浮点数。


为了创建一个小数，我们需要一些方法来表示二进制中的小数位数的概念。最常见的方案是IEEE-754浮点标准，因为该标准是由电气和电子工程师协会发布的。这个方案在概念上相当简单，有点类似于“科学符号”。


在科学符号中，值123.45通常表示为1.2345x102。1。2345是尾数或表示，10是基数2是指数。


在IEEE浮点模型中，我们分解可用位来表示十进制数的符号、尾数和指数。一个十进制数由标志×significand×2 ^指数。


符号位等于1或-1。因为我们是二进制的，所以我们总是有隐含的基数2。


对于浮点值有不同的宽度——我们在下面只检查32位值。更多的位允许更大的精度。

So far we have only discussed integer or whole numbers; the class of numbers that can represent decimal values is called floating point.

To create a decimal number, we require some way to represent the concept of the decimal place in binary. The most common scheme for this is known as the IEEE-754 floating point standard because the standard is published by the Institute of Electric and Electronics Engineers. The scheme is conceptually quite simple and is somewhat analogous to "scientific notation".

In scientific notation the value 123.45 might commonly be represented as 1.2345x102. We call 1.2345 the mantissa or significand, 10 is the radix and 2 is the exponent.

In the IEEE floating point model, we break up the available bits to represent the sign, mantissa and exponent of a decimal number. A decimal number is represented by sign × significand × 2^exponent.

The sign bit equates to either 1 or -1. Since we are working in binary, we always have the implied radix of 2.

There are differing widths for a floating point value -- we examine below at only a 32 bit value. More bits allows greater precision.

> 表2.17。IEEE浮点
> 
> Table 2.17. IEEE Floating Point

Sign | 	Exponent | Significand/Mantissa
--|----------|--------------------------
S | EEEEEEEE | MMMMMMMMMMMMMMMMMMMMMMM

另一个重要的因素是指数的偏差。指数需要能够同时表示正值和负值，因此从指数中减去隐含值127。例如，0的指数域为127,128表示1,126表示-1。


每一点意义，并增加一点精度的价值，我们可以表示。考虑一下198765值的科学表示法表示。我们可以写成1。98765x106，对应于下面的表示

The other important factor is bias of the exponent. The exponent needs to be able to represent both positive and negative values, thus an implied value of 127 is subtracted from the exponent. For example, an exponent of 0 has an exponent field of 127, 128 would represent 1 and 126 would represent -1.

Each bit of the significand adds a little more precision to the values we can represent. Consider the scientific notation representation of the value 198765. We could write this as 1.98765x106, which corresponds to a representation below

> 表2.18。科学记数法 1.98765x10^6
> 
> Table 2.18. Scientific Notation for 1.98765x10^6

100 | 	. | 	10<sup>-1</sup> | 	10<sup>-2</sup> | 	10<sup>-3</sup> | 	10<sup>-4</sup> | 	10<sup>-5</sup>
--|-------|-------|-------|-------|-------|----------
1 | 	. | 	9 | 	8 | 	7 | 	6 | 	5

每一个额外的数字允许我们可以表示更大范围的十进制值。在以10为基数的情况下，小数点后每一位数字的精度都要提高10倍。例如，我们可以用一位小数表示0.0到0.9(10个值)，用两位数字表示0.00到0.99(100个值)，以此类推。在二进制中，不是每一个额外的数字给我们10倍的精度，我们只得到2倍的精度，如下表所示。这意味着二进制表示并不总是直接映射到十进制表示。

Each additional digit allows a greater range of decimal values we can represent. In base 10, each digit after the decimal place increases the precision of our number by 10 times. For example, we can represent 0.0 through 0.9 (10 values) with one digit of decimal place, 0.00 through 0.99 (100 values) with two digits, and so on. In binary, rather than each additional digit giving us 10 times the precision, we only get two times the precision, as illustrated in the table below. This means that our binary representation does not always map in a straight-forward manner to a decimal representation.

> 表2.19。Significands以二进制
> 
> Table 2.19. Significands in binary

20 | 	. | 2<sup>-1</sup> | 2<sup>-2</sup> | 2<sup>-3</sup> | 2<sup>-4</sup> | 2<sup>-5</sup>
--|-------|-------|-------|-------|-------|----------
1 | 	. | 	1/2 | 	1/4 | 	1/8 | 	1/16 | 	1/32
1 | 	. | 	0.5 | 	0.25 | 	0.125 | 0.0625 | 0.03125

由于只有一点精度，我们的分数精度不是很大;我们只能说分数要么是0，要么是0。5。如果我们再加上一点精度，现在我们可以说小数是0 0。25 0。5 0。75。通过另一种精度，我们现在可以表示值0、0.125、0.25、0.375、0.5、0.625、0.75、0.875。


因此，增加比特数可以使我们的精度越来越高。然而，由于可能的数字的范围是无限的，我们永远不会有足够的位来表示任何可能的值。


例如，如果我们只有两位精度并且需要表示值0。3我们只能说它最接近0。25;显然，这对于大多数应用程序来说都是不够的。有22位的意义，我们有一个更好的分辨率，但它仍然是不够的大多数应用。双值将有效位的数量增加到52(它也增加了指数值的范围)。有些硬件有一个84位浮点数，有整整64位的意义。64位允许极高的精度，并且应该适用于除最苛刻的应用程序之外的所有应用程序(XXX是否足以表示长度小于一个原子的大小?)

With only one bit of precision, our fractional precision is not very big; we can only say that the fraction is either 0 or 0.5. If we add another bit of precision, we can now say that the decimal value is one of either 0,0.25,0.5,0.75. With another bit of precision we can now represent the values 0,0.125,0.25,0.375,0.5,0.625,0.75,0.875.

Increasing the number of bits therefore allows us greater and greater precision. However, since the range of possible numbers is infinite we will never have enough bits to represent any possible value.

For example, if we only have two bits of precision and need to represent the value 0.3 we can only say that it is closest to 0.25; obviously this is insufficient for most any application. With 22 bits of significand we have a much finer resolution, but it is still not enough for most applications. A double value increases the number of significand bits to 52 (it also increases the range of exponent values too). Some hardware has an 84-bit float, with a full 64 bits of significand. 64 bits allows a tremendous precision and should be suitable for all but the most demanding of applications (XXX is this sufficient to represent a length to less than the size of an atom?)

> 例 2.3。單精度與雙精度浮點數
> 
> Example 2.3. Floats versus Doubles

```c
$ cat float.c
#include <stdio.h>

int main(void)
{
        float a = 0.45;
        float b = 8.0;

        double ad = 0.45;
        double bd = 8.0;

        printf("float+float, 6dp    : %f\n", a+b);
        printf("double+double, 6dp  : %f\n", ad+bd);
        printf("float+float, 20dp   : %10.20f\n", a+b);
        printf("dobule+double, 20dp : %10.20f\n", ad+bd);

        return 0;
}

$ gcc -o float float.c

$ ./float
float+float, 6dp    : 8.450000
double+double, 6dp  : 8.450000
float+float, 20dp   : 8.44999998807907104492
dobule+double, 20dp : 8.44999999999999928946

$ python
Python 2.4.4 (#2, Oct 20 2006, 00:23:25)
[GCC 4.1.2 20061015 (prerelease) (Debian 4.1.1-16.1)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> 8.0 + 0.45
8.4499999999999993
```

上面举例说明了一个实际的例子。注意，对于printf给出的默认6位小数精度，两个答案都是相同的，因为它们都是四舍五入的。然而，当要求以更大的精度给出结果时，在这种情况下是20位小数，我们可以看到结果开始出现分歧。使用double的代码有更精确的结果，但仍然不是完全正确的。我们还可以看到，没有明确处理浮点值的程序员仍然存在变量精度问题!

A practical example is illustrated above. Notice that for the default 6 decimal places of precision given by printf both answers are the same, since they are rounded up correctly. However, when asked to give the results to a larger precision, in this case 20 decimal places, we can see the results start to diverge. The code using doubles has a more accurate result, but it is still not exactly correct. We can also see that programmers not explicitly dealing with float values still have problems with precision of variables!

### 正規化 Normalised Values

在科学符号中，我们可以用许多不同的方式表示一个值。例如，10023x10<sup>0</sup> = 1002.3x10<sup>1</sup> = 100.23x10<sup>2</sup>。因此，我们将规范化的版本定义为1/基数<= significant < 1。在二进制中，这确保了最左边的意义总是1。知道了这一点，我们可以获得额外的精度，通过让标准说，最左边的位是1是隐含的。

In scientific notation, we can represent a value in many different ways. For example, 10023x10<sup>0</sup> = 1002.3x10<sup>1</sup> = 100.23x10<sup>2</sup>. We thus define the normalised version as the one where 1/radix <= significand < 1. In binary this ensures that the leftmost bit of the significand is always one. Knowing this, we can gain an extra bit of precision by having the standard say that the leftmost bit being one is implied.

> 表2.20。正規化0.375的例子
> 
> Table 2.20. Example of normalising 0.375

2<sup>0</sup> | . | 2<sup>-1</sup> | 2<sup>-2</sup> |2<sup>-3</sup> |2<sup>-4</sup> |2<sup>-5</sup> |Exponent | 	Calculation
---|------|-------|-------|-------|-------|-------|---------|------------------------
0 | 	. | 	0 | 	1 | 	1 | 	0 | 	0 | 	2^0 | 	(0.25+0.125) × 1 = 0.375
0 | 	. | 	1 | 	1 | 	0 | 	0 | 	0 | 	2^-1 | 	(0.5+0.25)×.5=0.375
1 | 	. | 	1 | 	0 | 	0 | 	0 | 	0 | 	2^-2 | 	(1+0.5)×0.25=0.375

正如您在上面看到的，我们可以通过向上移动位使值标准化，只要我们通过增加指数来补偿。

As you can see above, we can make the value normalised by moving the bits upwards as long as we compensate by increasing the exponent.

### 正常化技巧 Normalisation Tricks

程序员面临的一个常见问题是在位域中查找第一个集合位。考虑bitfield 0100;从右边开始，第一个集合位将是位2(从0开始，这是惯例)。


找到这个值的标准方法是向右移动，检查最上面的位是否为1，然后终止或重复。这是一个缓慢的过程;如果位字段是64位长，并且只设置了最后一个位，那么您必须遍历所有前面的63位!


然而，如果这个位场值是浮点数的符号，我们将它标准化，指数的值会告诉我们它移位了多少次。数字规范化的过程通常内置于处理器的浮点硬件单元中，因此操作非常快;通常比重复移位和检查操作快得多。


下面的示例程序演示了在Itanium处理器上查找第一个设置位的两种方法。与大多数服务器处理器一样，Itanium支持80位扩展浮点类型，具有64位的含义。这意味着一个未签名的长符合长的双重含义。当该值被加载时，它被规范化，因此通过读取指数值(减去16位偏差)，我们可以看到它移动了多远。

A common problem programmers face is finding the first set bit in a bitfield. Consider the bitfield 0100; from the right the first set bit would be bit 2 (starting from zero, as is conventional).

The standard way to find this value is to shift right, check if the uppermost bit is a 1 and either terminate or repeat. This is a slow process; if the bitfield is 64 bits long and only the very last bit is set, you must go through all the preceding 63 bits!

However, if this bitfield value were the signficand of a floating point number and we were to normalise it, the value of the exponent would tell us how many times it was shifted. The process of normalising a number is generally built into the floating point hardware unit on the processor, so operates very fast; usually much faster than the repeated shift and check operations.

The example program below illustrates two methods of finding the first set bit on an Itanium processor. The Itanium, like most server processors, has support for an 80-bit extended floating point type, with a 64-bit significand. This means a unsigned long neatly fits into the significand of a long double. When the value is loaded it is normalised, and and thus by reading the exponent value (minus the 16 bit bias) we can see how far it was shifted.

> 例 2.4。程序找到第一个设置位
> 
> Example 2.4. Program to find first set bit

```c
#include <stdio.h>

int main(void)
{
	//  in binary = 1000 0000 0000 0000
	//  bit num     5432 1098 7654 3210
	int i = 0x8000;
	int count = 0;
	while ( !(i & 0x1) ) {
		count ++;
		i = i >> 1;
	}
	printf("First non-zero (slow) is %d\n", count);

	// this value is normalised when it is loaded
	long double d = 0x8000UL;
	long exp;

	// Itanium "get floating point exponent" instruction
	asm ("getf.exp %0=%1" : "=r"(exp) : "f"(d));

	// note exponent include bias
	printf("The first non-zero (fast) is %d\n", exp - 65535);

}
```

### 把它放在一起 Bringing it together

在下面的示例代码中，我们提取浮点数的组件并输出它所表示的值。这只适用于IEEE格式的32位浮点值;然而，对于大多数具有浮点类型的体系结构来说，这是很常见的。

In the example code below we extract the components of a floating point number and print out the value it represents. This will only work for a 32 bit floating point value in the IEEE format; however this is common for most architectures with the float type.

> 例2.5。检查浮點
> 
> Example 2.5. Examining Floats

```c
#include <stdio.h>

int main(void)
{
	//  in binary = 1000 0000 0000 0000
	//  bit num     5432 1098 7654 3210
	int i = 0x8000;
	int count = 0;
	while ( !(i & 0x1) ) {
		count ++;
		i = i >> 1;
	}
	printf("First non-zero (slow) is %d\n", count);

	// this value is normalised when it is loaded
	long double d = 0x8000UL;
	long exp;

	// Itanium "get floating point exponent" instruction
	asm ("getf.exp %0=%1" : "=r"(exp) : "f"(d));

	// note exponent include bias
	printf("The first non-zero (fast) is %d\n", exp - 65535);

}
```

我们之前检查过的值8.45的示例输出如下所示。

Sample output of the value 8.45, which we previously examined, is shown below.

> 例 2.6。分析8.45
> 
> Example 2.6. Analysis of 8.45

```
$ ./float 8.45
8.450000 = 1 * (1/2^0 + 1/2^5 + 1/2^6 + 1/2^7 + 1/2^10 + 1/2^11 + 1/2^14 + 1/2^15 + 1/2^18 + 1/2^19 + 1/2^22 + 1/2^23) * 2^3
8.450000 = 1 * (1/1 + 1/32 + 1/64 + 1/128 + 1/1024 + 1/2048 + 1/16384 + 1/32768 + 1/262144 + 1/524288 + 1/4194304 + 1/8388608) * 2^3
8.450000 = 1 * 1.05624997616 * 8.000000
8.450000 = 8.44999980927
```

从这个例子中，我们了解了不精确是如何潜入到浮点数中的。

From this example, we get some idea of how the inaccuracies creep into our floating point numbers.

## Note

[1]经常会看到参数的名称被省略，并且只指定参数的类型。这允许实现者指定自己的参数名，以避免编译器发出警告。


[2]一个双下划线函数__foo可以被称为“dunder foo”。


[3] 注意，C99还有printf的可移植性助手。`<inttypes.h>` 可以用作指定大小类型的说明符。再次查看标准或拉开标题的完整信息。


[4] ~运算符是C语言运算符，用于不应用于该值。它有时也被称为补码运算符，原因显而易见!

[1] Often you will see that the names of the parameters are omitted, and only the type of the parameter is specified. This allows the implementer to specify their own parameter names avoiding warnings from the compiler.

[2] A double-underscore function __foo may conversationally be referred to as "dunder foo".

[3] Note that C99 also has portability helpers for printf. The PRI macros in `<inttypes.h>` can be used as specifiers for types of specified sizes. Again see the standard or pull apart the headers for full information.

[4] The ~ operator is the C language operator to apply NOT to the value. It is also occasionally called the one's complement operator, for obvious reasons now!