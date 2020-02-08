## 安装使用方法
QTST v1.4 可在[官方网站](https://github.com/Linqiaosong/QTST)下载。
## 1.1. Windows
### 1.1.1. 下载预编译的二进制文件
下载Windows预编译的二进制文件```QTST_1_4_win_binary.zip```，解压后直接运行。

---
### 1.1.2. 使用GCC编译器编译源码
下载[mingw64-gcc](https://sourceforge.net/projects/mingw-w64/files/latest/download)。

安装gcc 4.6以上版本。

将```mingw64/bin```目录加入PATH：[方法教程](https://blog.csdn.net/Flood_Dragon/article/details/12363705)

下载源码，将```make_file```文件夹中```makefile.win64.mk```复制到```source```文件夹，并修改文件名为```makefile```。

在当前目录下启动命令提示符或PowerShell，运行```mingw32-make```，编译完成将在当前目录下生成```QTST.exe```二进制文件。

运行```QTST.exe```即可。

---
### 1.1.3. 使用Microsoft Visual Studio编译源码
下载[Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/zh-hans/downloads/)。

下载源码，通过文本编辑器（如：[Visual Studio Code](https://code.visualstudio.com/), [Vim](https://www.vim.org/), [Notepad++](https://notepad-plus-plus.org/)等）将源码的文字编码由UTF-8改为GBK。

使用Microsoft Visual Studio新建空项目，将源码的.cpp文件和.h文件分别导入空项目，然后编译整个项目，编译完成将生成二进制文件。

---
## 1.2. Linux
### 1.2.1. 下载预编译的二进制文件
下载Linux预编译的二进制文件```QTST_1_4_linux_binary.tar.gz```

使用```tar -zxvf QTST_1_4_linux_binary.tar.gz```解压。

进入文件夹赋予二进制文件可执行权限
```bash
cd QTST_1_4_linux_binary
chmod +x QTST
```

使用```./QTST```启动软件

也可以将```.../QTST_1_4_linux_binary```目录加入PATH，直接在终端使用```QTST```启动软件。

---
### 1.2.2. 使用GCC编译器编译源码
要求安装有GCC 4.6以上版本，可以在终端中通过```gcc -v```来查看系统自带GCC编译器版本。

下载源码，将```make_file```文件夹中```makefile.linux.mk```复制到```source```文件夹，并修改文件名为```makefile```。

在当前目录下启动终端，运行```make```，编译完成将在当前目录下生成```QTST```二进制文件。

运行```./QTST```即可。

---
## 1.3. MacOS
### 1.3.1. 使用Clang编译器编译源码
要求安装有Clang 3.1以上版本，可以通过```clang --version```来查看系统自带Clang编译器版本。

下载源码，将```make_file```文件夹中```makefile.macos.mk```复制到```source```文件夹，并修改文件名为```makefile```。

在当前目录下启动终端，运行```make```，编译完成将在当前目录下生成```QTST```二进制文件。

运行```./QTST```即可。

---
## 1.4. Android
### 1.4.1. 借助C4droid使用源码
下载安装```C4droid 5.96```及以上版本，```GCC for C4droid 6.1.0```及以上版本，```SDL plugin for C4droid 2.0.4```及以上版本。

修改C4droid默认编译器为g++编译器，修改g++编译器参数```-std=c++11```或更高C++语言标准。

下载```QTST_1_4_android.cpp```文件，用C4droid打开，编译运行。
