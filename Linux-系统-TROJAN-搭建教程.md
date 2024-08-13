# Linux 系统 TROJAN 搭建教程

### 一、创建 Trojan-go 文件夹，并进入 Trojan
```bash
mkdir /root/Trojan
cd /root/Trojan
```

### 二、下载 Trojan-go 官方程序
```bash
wget https://github.com/p4gefau1t/trojan-go/releases/download/v0.10.6/trojan-go-linux-amd64.zip
```

### 三、解压 Trojan-go
```bash
unzip trojan-go-linux-amd64.zip && trojan-go-linux-amd64.zip
```

### 四、申请证书（包含自签证书）

#### 有域名

#### 无域名
```bash
# 方案1

# 生成私钥：
openssl ecparam -genkey -name prime256v1 -out server.key

# 生成证书：
openssl req -new -x509 -days 36500 -key server.key -out server.crt  -subj "/CN=bing.com"

# 方案2

openssl req -x509 -nodes -newkey ec:<(openssl ecparam -name prime256v1) -keyout /root/Trojan/server.key -out /root/Trojan/server.crt -subj "/CN=bing.com" -days 36500 && chown Trojan /root/Trojan/server.key && chown Trojan /root/Trojan/server.crt
```

### 五、创建 config.json 文件，并配置
```bash
nano /root/Trojan/config.json
```
#### Trojan-go 配置文件，按需修改
```bash
{
    "run_type": "server",
    "local_addr": "0.0.0.0",
    "local_port": 443,
    "remote_addr": "192.83.167.78",
    "remote_port": 80,
    "password": [
        "your_awesome_password"
    ],
    "ssl": {
        "cert": "/root/Trojan/server.crt",
        "key": "/root/Trojan/server.key"
    }
}
```

### 六、复制 trojan-go.service 到 /etc/systemd/system
```bash
cp /root/Trojan/example/trojan-go.service /etc/systemd/system
```

#### 六.一、把下面代码复制并替换掉原来的代码
```bash
cat << EOF > /etc/systemd/system/trojan-go.service
[Unit]
Description=Trojan-Go - An unidentifiable mechanism that helps you bypass GFW
Documentation=https://p4gefau1t.github.io/trojan-go/
After=network.target nss-lookup.target

[Service]
User=root
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ExecStart=/root/Trojan/trojan-go -config /root/Trojan/config.json
Restart=on-failure
RestartSec=10s
LimitNOFILE=infinity

[Install]
WantedBy=multi-user.target
EOF
```

### 启动
```bash
# 重新加载
systemctl daemon-reload

# 设置为开机自启
systemctl enable trojan-go

# 启动 Trojan-Go
systemctl start trojan-go

# 查看 Trojan-Go 状态
systemctl status trojan-go
```