# Windows 系统运行 mihomo 教程

## 注意、注意、注意、重要事情说三遍！！！
### 如果 TUN 模式无法开启，把配置文件里面 TUN 配置里面的《 stack: mixed 》把 mixed 改成 gvisor

- tun 模式堆栈（可选：system/gvisor/mixed），默认使用 mixed 栈，MacOS & Windows 用户推荐 gvisor 栈
- system 使用系统协议栈，可以提供更稳定/全面的 tun 体验,且占用相对其他堆栈更低。 
- gvisor 通过在用户空间中实现网络协议栈，可以提供更高的安全性和隔离性，同时可以避免操作系统内核和用户空间之间的切换，从而在特定情况下具有更好的网络处理性能
- mixed  混合堆栈，tcp 使用 system 栈，udp 使用 gvisor 栈，使用体验可能相对更好

## 一、下载相关文件
### 1、在你的 D 盘新建一个文件夹，重命名为 mihomo ，然后在 mihomo 的文件夹里面再新建一个文件夹，重命名为 ui

### 2、下载 mihomo 内核，进入下载页面后，选择 mihomo-windows-amd64-compatible-alpha-XXXXXXX.zip
#### 2.1、下载到本地并解压到刚刚新建的文件夹，重命名为 mihomo
[点击进入 mihomo 下载页面](https://wiki.metacubex.one/startup)

### 3、Wintun 虚拟网卡（Tun模式需要使用），mihomo（meta） 内核不需要下载。

[点击进入 Wintun 下载页面](https://www.wintun.net)

### 4、下载GEOIP数据库，并保存到 mihomo 文件夹
[点击 geoip 下载](https://gcore.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geoip.metadb)

[点击 geosite 下载](https://gcore.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geosite.dat)


### 5、下载 metacubexd 的 UI，选择最新发行版，下载并解压全部内容到 ui 文件夹里面，下面是下载地址。
[点击进入 metacubexd 下载页面](https://github.com/MetaCubeX/metacubexd/releases) 

### 6、准备一份 config.yaml 文件，保存到 mihomo 文件夹
#### 6.1、可以使用 [官方配置文件](https://wiki.metacubex.one/example/conf/#__tabbed_1_3) ，也可以使用下面的配置文件

[点击进入 config 配置文件](https://github.com/axcsz/Collect/blob/master/Clash.Meta/config.yaml)

## 二、运行mihomo

### 方法一
#### 1、鼠标右键开始菜单，找到搜索，输入 cmd，鼠标右键已管理员身份运行。

### 2、依次使用下面命令，运行 mihomo
```
d:

cd \mihomo

.\mihomo -d .\
```

### 方法二、
#### 1、进入 Windows 系统设置 - 个性化 - 任务栏，找到如下图选项并确认开启；

![image](https://github.com/axcsz/Collect/assets/97789607/7458f895-0df4-44a4-b1b9-2e19e5f1a3a1)

#### 2、鼠标右键开始菜单，找到 Windows PowerShell（管理员），点击打开，并在弹出对话框选择是。

#### 3、依次使用下面命令，运行 mihomo
```
cd D:\mihomo

.\mihomo -d .\
```

## 三、进入 UI 界面
### 使用下面地址进入 UI 管理界面
#### 如果进去是空白页，可以试试在无痕模式下能否进入，如果无痕模式下可以进入，那你需要清理浏览器的缓存，就可以正常进入使用了
```
http://127.0.0.1:9090/ui
```