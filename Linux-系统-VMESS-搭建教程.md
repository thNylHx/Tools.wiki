# Linux 系统 VMESS 搭建教程

### 一键安装

```bash
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)
```

### 一键移除
```bash
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh) --remove
```


### 手动安装

#### 创建 V2ray 文件夹，并进入
```bash
mkdir /root/V2ray
cd /root/V2ray
```

#### 下载 V2ray 官方程序

##### 官方发行版，查看 [版本号](https://github.com/v2fly/v2ray-core/releases)，把 v5.16.1 修改成最新版本号

```bash
wget https://github.com/v2fly/v2ray-core/releases/download/v5.16.1/v2ray-linux-64.zip
```

#### 解压 V2ray
```bash
unzip v2ray-linux-64.zip && rm v2ray-linux-64.zip
```

### 申请证书（非必须）
#### 有域名
```bash
# 安装acme：
curl https://get.acme.sh | sh

# 安装socat：
apt install socat

# 添加软链接：
ln -s  /root/.acme.sh/acme.sh /usr/local/bin/acme.sh

# 切换CA机构： 
acme.sh --set-default-ca --server letsencrypt

# 申请证书： 
acme.sh  --issue -d 替换为你的域名 --standalone -k ec-256

# 安装证书： 
acme.sh --installcert -d 替换为你的域名 --ecc  --key-file   /root/V2ray/server.key   --fullchain-file /root/V2ray/server.crt 
```

#### 无域名
```bash
# 生成私钥：
openssl ecparam -genkey -name prime256v1 -out server.key

# 生成证书：
openssl req -new -x509 -days 36500 -key server.key -out server.crt  -subj "/CN=bing.com"
```

### 配置 V2ray
```bash
cat << EOF > /etc/systemd/system/v2ray.service
[Unit]
Description=V2Ray Service
Documentation=https://www.v2fly.org/
After=network.target nss-lookup.target

[Service]
User=root
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ExecStart=/root/V2ray/v2ray run -config /root/V2ray/config.json
Restart=on-failure
RestartPreventExitStatus=23

[Install]
WantedBy=multi-user.target
EOF
```

### 服务端配置文件 vmess+tcp （不需要域名和证书）

```bash
cat << EOF > /root/V2ray/config.json
{
  "inbounds": [
    {
      "port": 443, 
      "protocol": "vmess",    
      "settings": {
        "clients": [
          {
            "id": "af41686b-cb85-494a-a554-eeaa1514bca7",  
            "alterId": 0
          }
        ]
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",  
      "settings": {}
    }
  ],
  "vmess-aead": true
}
EOF
```

### 服务端配置 vmess+ws （不需要域名和证书）

```bash
cat << EOF > /root/V2ray/config.json
{
  "inbounds": [
    {
      "port": 443, 
      "protocol": "vmess",    
      "settings": {
        "clients": [
          {
            "id": "af41686b-cb85-494a-a554-eeaa1514bca7",  
            "alterId": 0
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/v2ray"
          }
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ],
  "vmess-aead": true
}
EOF
```

### 服务端配置 vmess+ws+tls （需要域名和证书）

```bash
cat << EOF > /root/V2ray/config.json
{
  "inbounds": [
    {
      "port": 443, 
      "protocol": "vmess",    
      "settings": {
        "clients": [
          {
            "id": "af41686b-cb85-494a-a554-eeaa1514bca7",  
            "alterId": 0
          }
        ]
      },
        "streamSettings": {
          "network": "ws",
          "wsSettings": {
            "path": "/v2ray"
            },
          "security": "tls",
          "tlsSettings": {
            "certificates": [
              {
                "certificateFile": "/root/V2ray/server.crt", 
                "keyFile": "/root/V2ray/server.key" 
              }
            ]
          }
        }
      }
    ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ],
  "vmess-aead": true
}
EOF
```

### 服务端配置 vmess+tcp+tls （需要域名和证书）

```bash
cat << EOF > /root/V2ray/config.json
{
  "inbounds": [
    {
      "port": 443, 
      "protocol": "vmess",    
      "settings": {
        "clients": [
          {
            "id": "af41686b-cb85-494a-a554-eeaa1514bca7",  
            "alterId": 0
          }
        ]
      },
        "streamSettings": {
          "network": "tcp",
          "security": "tls",
          "tlsSettings": {
            "certificates": [
              {
                "certificateFile": "/root/V2ray/server.crt", 
                "keyFile": "/root/V2ray/server.key" 
              }
            ]
          }
        }
      }
    ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ],
  "vmess-aead": true
}
EOF
```

### 启动服务

```bash
# 重新加载
systemctl daemon-reload

# 启动 V2Ray 服务
systemctl start v2ray

# 检查 V2Ray 服务状态
systemctl status v2ray

# 重启 V2Ray 服务
systemctl restart v2ray

# 设置开机启动
systemctl enable v2ray
```