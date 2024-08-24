# Linux 系统安装 mihomo 教程

> 友情提示：
>
> 适用于 Debian & Ubuntu 系统（我的环境是 PVE 虚拟机 LXC 容器，也叫 CT 模板）；
>
> 推荐SSH工具 【[MobaXterm](https://mobaxterm.mobatek.net/download.html)】、【[FinalShell](https://www.hostbuf.com/t/988.html)】；
>
> 升级更新更换好 【[查看 LXC 源](https://github.com/axcsz/Collect/wiki/Proxmox-VE-%E7%B3%BB%E7%BB%9F-%E6%8D%A2%E6%BA%90%E6%95%99%E7%A8%8B)】；
>
> 如果需要使用第三方工具登录（**此方法只适合用于 PVE 虚拟机下的 LXC 容器**） 【[开启 ROOT ](https://github.com/axcsz/Collect/wiki/Linux-%E7%B3%BB%E7%BB%9F-ROOT-%E8%BF%9C%E7%A8%8B%E7%99%BB%E9%99%86%E5%BC%80%E5%90%AF%E6%95%99%E7%A8%8B)】；


## 安装方式一 

### 一键脚本安装 mihomo

> ******温馨提示：******
>
> 1、使用一键脚本，请提前准备好你的机场订阅连接；
>
> 2、面板功能 3 可以修改机场订阅连接，但是不能保存以前添加的
>
> 举例说明，你安装的时候添加了2个机场，现在你需要再添加一个新的机场，那么前面2个你需要重新在添加一次。
>
> 3、需要开启 TUN 【**推举用方法 3)**】 （**此方法只适合用于 PVE 虚拟机下的 LXC 容器**）
>
> 最后，请认真的看教程，一定要**认真、认真、认真** ，重要事情说三篇！！！

#### 1、开启 TUN

**1)**、进入 **PVE** 管理后台，依次选择 **PVE** 节点 - **Shell** 里面操作（如下图）；

把下面 /etc/pve/lxc/ID.conf 里面的 **ID** ，修改成你实际 **创建** 的 **LXC** 容器 **ID**

```bash
echo -e "lxc.cgroup2.devices.allow: c 10:200 rwm\nlxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file" >>/etc/pve/lxc/ID.conf
```

![image](https://github.com/user-attachments/assets/650facf6-5c90-4604-b5a8-24947d651226)

**2)**、用上面推举的 **SSH** 工具连接 **PVE** 进行操作

把下面 /etc/pve/lxc/ID.conf 里面的 **ID** ，修改成你实际 **创建** 的 **LXC** 容器 **ID**

```bash
echo -e "lxc.cgroup2.devices.allow: c 10:200 rwm\nlxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file" >>/etc/pve/lxc/ID.conf
```

**3)**、进入 **PVE** 管理后台操作

依次选择 **PVE** 节点 - 你创建的 **LXC** 容器 - 资源 - 添加 - 选择 Device - 输入下面代码

```bash
/dev/net/tun
```

![image](https://github.com/user-attachments/assets/df47c9e8-6544-4620-aa50-1ca3bfa25028)

![image](https://github.com/user-attachments/assets/81366a55-599a-4baf-98f6-1368be40eb97)

![image](https://github.com/user-attachments/assets/4ec37593-2755-42fb-b876-19d53539b860)

![image](https://github.com/user-attachments/assets/68218a65-6f49-4122-9f0b-4f027cb22086)

#### 2、使用以下命令，更新系统

```bash
apt update && apt dist-upgrade -y
```

#### 3、使用以下命令，安装必要插件

```
apt install -y curl git wget nano
```

#### 4、使用以下命令，一键安装 mihomo

```bash
wget -O mihomo-install.sh --no-check-certificate https://raw.githubusercontent.com/thNylHx/Tools/main/Script/mihomo-install.sh && chmod +x mihomo-install.sh && ./mihomo-install.sh
```

### 好了一键安装 mihomo 完成，具体安装脚本的要求来就可以了。

---

## 安装方式二

### 手动安装 mihomo

#### 1、使用以下命令，开启 TUN （开启方法参考安装方式一的 1 ）

#### 2、使用以下命令，更新系统 （开启方法参考安装方式一的 2 ）

#### 3、使用以下命令，安装必要插件 （开启方法参考安装方式一的 3 ）

#### 4、使用以下命令，开启 V4 路由转发

```
echo -e "net.ipv4.ip_forward = 1" >>/etc/sysctl.conf && reboot
```

#### 5、使用以下命令，创建 mihomo 并进入文件夹

```bash
mkdir /root/mihomo && cd /root/mihomo
```

#### 6、使用以下命令，下载 mihomo 内核（首先查看 [最新版](https://wiki.metacubex.one/startup/#__tabbed_1_2) 的版本号，下面命令里面的 **974332c** 版本号，**需要修改成最新的版本号！！！**）

```bash
wget https://github.com/MetaCubeX/mihomo/releases/download/Prerelease-Alpha/mihomo-linux-amd64-compatible-alpha-974332c.gz
```

#### 7、使用以下命令，解压文件，（需要修改成你下载的版本号！！！）

```bash
gzip -d mihomo-linux-amd64-compatible-alpha-974332c.gz
```

#### 8、使用以下命令，授权最高权限，（需要修改成你下载的版本号！！！）

```bash
chmod 777 mihomo-linux-amd64-compatible-alpha-974332c
```

#### 9、使用以下命令，重命名 mihomo，（需要修改成你下载的版本号！！！）

```bash
mv mihomo-linux-amd64-compatible-alpha-974332c mihomo
```

#### 10、使用以下命令，安装 UI 界面

```bash
git clone https://github.com/metacubex/metacubexd.git -b gh-pages /root/mihomo/ui
```

#### 11、使用以下命令，创建 systemd 配置文件

```bash
cat << EOF > /etc/systemd/system/mihomo.service
[Unit]
Description=mihomo Daemon, Another Clash Kernel.
After=network.target NetworkManager.service systemd-networkd.service iwd.service

[Service]
Type=simple
LimitNPROC=500
LimitNOFILE=1000000
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_RAW CAP_NET_BIND_SERVICE CAP_SYS_TIME CAP_SYS_PTRACE CAP_DAC_READ_SEARCH CAP_DAC_OVERRIDE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW CAP_NET_BIND_SERVICE CAP_SYS_TIME CAP_SYS_PTRACE CAP_DAC_READ_SEARCH CAP_DAC_OVERRIDE
Restart=always
ExecStartPre=/usr/bin/sleep 1s
ExecStart=/root/mihomo/mihomo -d /root/mihomo
ExecReload=/bin/kill -HUP $MAINPID

[Install]
WantedBy=multi-user.target
EOF
```

#### 12、使用以下命令，创建 mihomo 配置文件文件夹

把我提供的 [配置文件](https://github.com/thNylHx/Tools/blob/main/Config/mihomo/meta.yaml)，添加你的机场订阅后，拷贝进去

```bash
nano /root/mihomo/config.yaml
```

#### 13、依次运行下面命令

```bash
### 1、使用以下命令，重新加载 systemd
systemctl daemon-reload

### 2、使用以下命令，设置开机启动 mihomo
systemctl enable mihomo

### 3、使用以下命令，立即启动 mihomo
systemctl start mihomo

### 4、使用以下命令，检查 mihomo 运行状况
systemctl status mihomo

### 5、使用以下命令，检查 mihomo 运行日志
journalctl -u mihomo -o cat -e

### 6、使用以下命令，重新加载 mihomo
systemctl reload mihomo
```

### 访问 mihomo 管理面板地址

ip，换成你本机的ip地址即可

```bash
http://ip:9090/ui
```

---

# 下面类容根据自己需要

- PS：此操作是用 SSH 工具连接 PVE

## 一、LXC网卡直通

### 1、使用以下命令打开（下面的 LXCID 修改成你实际的ID号）

```bash
nano /etc/pve/lxc/LXCID.conf
```

### 2、拷贝下面内全部类容，粘贴进去并修改，按 Ctrl+x，按y保存。（link是物理网卡设备名称，name 是 LXC 内设备名称）

```bash
lxc.net.0.type: phys
lxc.net.0.link: enp4s0
lxc.net.0.flags: up
lxc.net.0.name: eth0
```

## 二、修改 IP 地址

### 1、使用以下命令打开（下面的 LXCID 修改成你实际的ID号）

- PS：此操作是用SSH工具连接PVE

```bash
lxc-attach LXCID
```

### 2、使用以下命令打开（下面的 eth0 修改成你实际的网卡）

```bash
nano /etc/systemd/network/eth0.network
```

### 3、拷贝下面内全部类容，粘贴进去并修改，按Ctrl+x，按y保存。

- PS：{Address是lan口ip地址，Gateway是网关地址）

```bash
[Match]
Name = eth0

[Network]
Description = Interface eth0 autoconfigured by PVE
Address = 192.168.1.2/24
Gateway = 192.168.1.1
DHCP = no
IPv6AcceptRA = false
```