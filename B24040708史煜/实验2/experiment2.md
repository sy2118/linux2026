Linux 实验二：Shell 程序设计实验
**学号：B24040708
**姓名：史煜
**实验日期： 2026-11-11

一、 实验目的
进一步巩固 shell 程序设计语言基本语法，加深对所学知识理解。

掌握局部变量和环境变量的区别与使用。

掌握引号（单引号、双引号、反引号）的作用。

掌握 shell 控制语句（条件判断、循环）及函数的定义与调用。

二、 实验环境
操作系统：Ubuntu (VMware Virtual Platform)

终端：Bash

三、 实验步骤与截图
1. 局部变量和环境变量
执行命令：

bash
var1="welcome to use local variable"
var2="I am global variable"
export var2
bash
echo "$var1"
echo "$var2"
exit
echo "$var1"
echo "$var2"
操作结果截图：操作结果截图：
![实验2-1](picture1.png)


子 Bash 中 $var1 为空（不显示），$var2 显示内容；退出子 Bash 后，两者均正常显示。

2. 引号的作用
执行命令：

bash
echo *
echo "*"
var3="*"
echo $var3
echo "$var3"
echo '$var3'
var4=`ls -l`
echo "$var4"
var5=ls
echo "`$var5`"
操作结果截图：
![实验2-2](picture2.png)

3. Shell 程序设计
执行命令：
新建一个脚本文件 lab2.sh，将以下完整代码复制进去，保存并退出。

bash
#!/bin/bash

echo "========== 1. 获得系统时间，判断上午/下午/晚上 =========="
hour=`date +%H`
case $hour in
    0[1-9]|1[01]) echo "Good morning !!" ;;
    1[2-9])       echo "Good afternoon !!" ;;
    *)            echo "Good evening !!" ;;
esac
echo ""


echo "========== 2. 输入两个数，比较大小 =========="
echo "Enter the first integer:"
read first
echo "Enter the second integer:"
read second

if [ "$first" -gt "$second" ]; then
    echo "$first is greater than $second"
elif [ "$first" -lt "$second" ]; then
    echo "$first is less than $second"
else
    echo "$first is equal to $second"
fi
echo ""


echo "========== 3. 从若干数中寻找最小值 =========="
smallest=10000
for i in 8 2 18 0 -3 87
do
    if test $i -lt $smallest; then
        smallest=$i
    fi
done
echo "The smallest number is: $smallest"
echo ""


echo "========== 4. 计算当前目录下可执行文件的个数 =========="
count=0
for i in *
do
    if test -x "$i"; then
        count=`expr $count + 1`
    fi
done
echo "Total of $count files executable"
echo ""


echo "========== 5. 判断一个数是否是素数 =========="
prime()
{
    flag=1
    j=2
    while [ $j -le `expr $1 / 2` ]
    do
        if [ `expr $1 % $j` -eq 0 ]; then
            flag=0
            break
        fi
        j=`expr $j + 1`
    done

    if [ $flag -eq 1 ]; then
        return 1
    else
        return 0
    fi
}

prime 7

if [ $? -eq 1 ]; then
    echo "7 is a prime!"
else
    echo "7 is not a prime!"
fi
赋予执行权限并运行：

bash
chmod +x lab2.sh
./lab2.sh
操作结果截图：
![实验2-3](picture3.png)
![实验2-4-1](picture4-1.png)
![实验2-4-2](picture4-2.png)
![实验2-5-1](picture5-1.png)
![实验2-5-2](picture5-2.png)
![实验2-6-1](picture6-1.png)
![实验2-6-2](picture6-2.png)
![实验2-7-1](picture7-1.png)
![实验2-7-2](picture7-2.png)

图中展示了 5 个程序依次运行的结果，包括时间问候语、大小比较、最小值寻找、可执行文件统计以及素数判断。

四、 实验总结
通过本次实验一，我掌握了 Linux 基本操作命令、文件与目录管理、用户与权限配置，并成功完成了打包压缩及文本搜索等常用操作。通过本次实验二，我掌握了 Shell 中局部变量与环境变量的区别，理解了 export 命令在父子进程间的传递作用；通过对比不同的引号，理解了单引号、双引号和反引号的作用差异。在程序设计环节，我熟悉了 if、case 条件控制语句以及 for、while 循环的语法结构，并成功将判断素数的逻辑封装为函数。实验过程中，我深刻体会到了 Shell 脚本对空格和变量大小写的严格要求，进一步加深了对 Linux 系统底层操作的理解。