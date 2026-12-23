实验三 C程序设计实验 实验报告
一、 实验目的
进一步巩固C程序设计语言基本语法，加深对所学知识理解。

掌握 Linux 环境下使用 make 工具管理 C 语言项目编译与链接的流程。

熟悉标准 I/O 库的文件操作、目录遍历以及进程工作目录的修改。

二、 实验环境
操作系统：Ubuntu (Linux)

编译器：GCC (GNU Compiler Collection)

构建工具：GNU Make

文本编辑器：Nano

三、 实验内容与结果
任务一：显示文本文件的内容
1. 实验要求
编写一个 C 程序，采用标准 I/O 库显示文本文件的内容。使用 make 工具编译链接，要求先产生 .o 文件再产生可执行文件，且 Makefile 具备删除中间文件的功能。

2. 代码及运行结果截图
![alt text](experiment3-1.1-1.png)
![alt text](experiment3-1.2-1.png)
![alt text](experiment3-1.4-1.png)


3. 结果分析
程序成功通过 fopen 以只读方式打开文件，并利用 fgetc 逐个字符读取并打印。测试了正常文件（包含中英文）和不存在的文件，均得到了正确的预期输出。make 成功先生成了 .o 文件再链接，make clean 也成功清理了编译产物。

任务二：显示当前目录下所有文件名
1. 实验要求
编写一个 C 程序，显示当前目录下的所有文件名。同样要求使用 make 工具，先生成 .o 文件，具备 clean 功能。

2. 代码及运行结果截图
![alt text](experiment3-2.1-1.png)
![alt text](experiment3-2.2-1.png)
![alt text](experiment3-2.3-1.png)

3. 结果分析
程序通过 <dirent.h> 库中的 opendir 和 readdir 函数，成功遍历并打印了当前目录下的所有文件，输出结果包含了当前目录 .、上级目录 ..、源文件、目标文件以及可执行文件，完全符合预期。

任务三：改变当前进程的工作目录
1. 实验要求
编写一个 C 程序，改变当前进程的工作目录。同样要求使用 make 工具，先生成 .o 文件，具备 clean 功能。

2. 代码及运行结果截图
![alt text](experiment3-3.1-1.png)
![alt text](experiment3-3.2-1.png)
![alt text](experiment3-3.3-1.png)
3. 结果分析
程序使用 unistd.h 中的 chdir() 函数成功将当前进程的工作目录切换到了 /tmp，并通过 getcwd() 获取并验证了切换结果。在测试不存在的目录时，程序能正确捕获错误并打印提示。需要注意，该操作仅影响当前程序进程，程序结束后，Shell 终端所在目录并未改变。

四、 实验总结
关于 Makefile：通过本次实验，深刻理解了 Makefile 的工作原理。将源文件先编译成 .o 目标文件，再统一链接成可执行文件，是模块化编程的体现。如果只修改了部分 .c 文件，Make 工具会自动识别并只重新编译修改过的文件，极大提升了编译效率。.PHONY: clean 伪目标的定义，有效保持了工程目录的整洁。

关于 Linux API：熟悉了 C 语言在 Linux 下的系统调用与库函数，如 opendir、readdir 进行目录遍历，chdir、getcwd 进行工作目录的获取与修改，以及标准 I/O 库 fopen、fgetc 对文件内容的读取。

注意事项：在编写 Makefile 时，千万要牢记命令行的缩进必须使用 Tab 键，不能使用空格，否则 make 会报 missing separator 错误；这也是实验过程中容易踩坑的地方。