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
unzip trojan-go-linux-amd64.zip
```

### 四、申请证书（包含自签证书）

#### 有域名

#### 无域名
##### 方案1
```bash
# 生成私钥：
openssl ecparam -genkey -name prime256v1 -out server.key

# 生成证书：
openssl req -new -x509 -days 36500 -key ca.key -out server.crt  -subj "/CN=bing.com"

##### 方案2
```bash
openssl req -x509 -nodes -newkey ec:<(openssl ecparam -name prime256v1) -keyout /root/Trojan/server.key -out /root/Trojan/server.crt -subj "/CN=bing.com" -days 36500 && chown Trojan /root/Trojan/server.key && chown Trojan /root/Trojan/server.crt
```

### 五、创建 config.json 文件，并配置
```bash
nano /Trojan/config.json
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
        "cert": "server.crt",
        "key": "server.key"
    }
}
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