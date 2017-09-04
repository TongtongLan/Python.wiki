# 编译运行环境配置

## Java 环境配置

1. Preferences --> Browse Packages -->

　　在该文件夹下新建build文件如: MyjavaC.sublime-build, 粘贴以下代码：

>     {
>          "cmd": ["javac \"$file_name\" && java \"$file_base_name\""],
>          "shell": true,
>          "file_regex": "^(...*?):([0-9]*):?([0-9]*)",
>          "selector": "source.java"
>     }

2. 重启sublime text3，打开一个java文件, ctrl+b 编译运行（Tools->Build System 中需要提前选择 Automatic 或者新添加的模式，如 MyjavaC）