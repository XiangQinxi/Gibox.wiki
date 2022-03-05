# Gibox安装教程
>以下安装方法仅支持Windows系统
#### 1.先进 [Msys2](https://www.msys2.org/) 官网安装Msys2
>[Msys2下载地址](https://github.com/msys2/msys2-installer/releases/download/2021-11-30/msys2-x86_64-20211130.exe)
#### 2.安装好Msys2后打开MSYS2 MSYS程序。首先安装Gtk的依赖库。在MSYS2 MSYS程序里输入以下代码后，等待安装好。
>>pacman -S mingw-w64-x86_64-gtk3
> 
> 注意：在在中途会提示是否安装gtk,请输入`Y`即可继续安装。
#### 3.安装好Gtk后可以再安装一个Glade设计器。在MSYS2 MSYS程序里输入以下代码安装。
>>pacman -S mingw-w64-x86_64-glade
> 
> 注意：在在中途会提示是否安装glade,请输入`Y`即可继续安装。
> 
#### 4.安装由Gtk绑定后的Python解释器。请输入以下代码进行安装。

>Python2.x绑定
>>pacman -S mingw-w64-x86_64-python2-gobject
>
> Python3.x绑定
>>pacman -S mingw-w64-x86_64-python3-gobject
>
> 注意：在在中途会提示是否安装glade,请输入`Y`即可继续安装。

#### 5.安装好后进入``MSYS2``文件夹的``mingw64/bin``文件夹中找到``python.exe``（文件地址：`.\Msys2\mingw64\bin\python.exe`），这就是绑定后的解释器。还可以在这个文件夹里找到Glade设计器的执行程序（文件地址：`.\Msys2\mingw64\bin\glade.exe`）

#### 6.安装Gibox库。
>{pip绝对路径} + install {Gibox Wheel文件绝对路径}
