# Linux 实验一：基本命令与服务器搭建

**学号：B24040708
**姓名：史煜
**实验日期： 2026-10-10

---

## 一、 实验目的
1. 熟悉 Linux 操作系统环境，掌握基本 Linux 命令的使用。
2. 掌握 Linux 文件权限管理、用户管理、文件压缩与归档。
3. 掌握 OpenSSH、Nginx、MySQL 服务器的搭建方法。

## 二、 实验环境
- 操作系统：Ubuntu (VMware Virtual Platform)
- 终端：Bash

---

## 三、 实验步骤与截图

### 1. 目录操作
**执行命令：**
```bash
pwd
cd ~
mkdir 0708
cd 0708
mkdir cs
ls
rmdir cs
ls
```
**操作结果截图：**
![alt text](实验1-1.png)

### 2. 文件操作
**执行命令：**
```bash
cd ~
touch 史煜.txt
ls
echo "hello world" > 0708.txt
cat 0708.txt
cp 史煜.txt 0708_copy.txt
mv 史煜.txt 0708_史煜.txt
ls
```
**操作结果截图：**
![alt text](实验1-2.png)

### 3. 用户管理
**执行命令：**
```bash
whoami
sudo su root
groupadd student
whoami
adduser NY0708
usermod -g student NY0708
su - NY0708
cd ~
touch NY0708.txt
ls -l
```
**操作结果截图（需展示文件属主与属组）：**
![alt text](实验1-3-1.png)
> 图中可以看到 `NY0708.txt` 的所有者是 `NY0708`，所属组是 `student`。

### 4. 权限管理
**执行命令：**
```bash
cd ~
touch demo
ls -l demo
chmod 777 demo
ls -l demo
chmod a-x demo
ls -l demo
chmod go-w demo
ls -l demo
chmod g+w demo
ls -l demo
chmod a= demo
ls -l demo
chmod +t demo
ls -l demo
chmod u+s demo
ls -l demo
chmod u+rx demo
ls -l demo
chmod g+rw demo
ls -l demo
```
**操作结果截图：**
![alt text](实验1-4-1.png)
### 5. 其他管理（打包与搜索）
**打包和解包：**
```bash
cd ~
mkdir others
cd others
touch file1 file2
cd ~
tar -czvf backup.tar.gz others
ls -l
tar -xzvf backup.tar.gz
ls -l
```
![alt text](实验1-5.1-1.png)
![alt text](实验1-5.2-1.png)
**创建文本文件并搜索：**
```bash
cat > textfile <<'EOF'
no, I study in njupt.
this line ends with 00
this line ends with .00
I am 25 years old.
He is 15.
It is 16.00
wy is the short of my name.
EOF

grep '^n' textfile
grep '\.00$' textfile
grep '5\..' textfile
grep '^[wy]' textfile
```
**操作结果截图：**
![alt text](实验1-6-1.png)

