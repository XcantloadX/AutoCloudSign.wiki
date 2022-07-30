# 安装教程 - 本地 Android
没有服务器怎么办？在自己的手机上运行也是可以的！

## 方案一：Servers Ultimate + Tasker
**待填坑...**

## 方案二：Termux + Tasker (Android 7.0+)
**待续...**  
### 安装 Termux  
安装完成之后**需要你手动开启应用的储存权限**  
以华为为例：`设置->应用和服务->权限管理->储存->Termux`
运行以下命令  
```bash
# 清华源，加快下载速度
sed -i 's@packages.termux.org@mirrors.ustc.edu.cn/termux@' $PREFIX/etc/apt/sources.list
pkg up
# 安装 php git
pkg install php git
# clone 项目
cd /sdcard # 方便之后修改 conf.php
git clone https://github.com/XcantloadX/AutoCloudSign.git
cd AutoCloudSign
php start.php
# 出现请修改配置后重新运行即可
```

### 配置 Tasker
安装 Tasker 和 [Termux-Tasker](https://github.com/termux/termux-tasker)  
若出现`共享同一个用户的应用需要使用相同签名`

## 暂未实现
以下方案可以减少储存占用，并且让安装更简单（？）。不过需要实现起来需要一些成本。
* 交叉编译 PHP 到 Android 上
* [借助 Mono](https://www.peachpie.io/)
* [直接编译为 Java 字节码](https://github.com/jphp-group/jphp)