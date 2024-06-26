# Linux 系统安装 Hysteria 2 教程

- PS：适用于 Debian & Ubuntu 系统；

- PS：推荐SSH工具【[点击进入下载 MobaXterm](https://mobaxterm.mobatek.net/download.html)】、【[点击进入下载 FinalShell](https://www.hostbuf.com/t/988.html)】；

- PS：升级更新更换好【[点击此处查看 LXC 源](https://github.com/axcsz/Collect/wiki/Proxmox-VE-%E7%B3%BB%E7%BB%9F-%E6%8D%A2%E6%BA%90%E6%95%99%E7%A8%8B)】；

- PS：如果使用第三方工具需要先开启允许登录。【[点击此处查看如何开启](https://github.com/axcsz/Collect/wiki/Linux-%E7%B3%BB%E7%BB%9F-ROOT-%E8%BF%9C%E7%A8%8B%E7%99%BB%E9%99%86%E5%BC%80%E5%90%AF%E6%95%99%E7%A8%8B)】。

# Debian & Ubuntu 系统 AdGuard Home 安装教程

## 一、使用以下命令，更新
~~~
apt update && apt dist-upgrade -y
~~~

## 二、使用以下命令，安装必要插件
~~~
apt install -y curl git wget nano
~~~

## 三、使用以下命令，安装 Hysteria 2
```
# 安装或升级到最新版本 Hysteria 2:
bash <(curl -fsSL https://get.hy2.sh/)

# 移除 Hysteria 2:
bash <(curl -fsSL https://get.hy2.sh/) --remove
```

## 四、使用以下命令，生成自签证书
```
openssl req -x509 -nodes -newkey ec:<(openssl ecparam -name prime256v1) -keyout /etc/hysteria/server.key -out /etc/hysteria/server.crt -subj "/CN=bing.com" -days 36500 && chown hysteria /etc/hysteria/server.key && chown hysteria /etc/hysteria/server.crt
```

## 五使用以下命令，修改并导入配置文件
- PS：端口可以修改，密码必须修改
```
cat << EOF > /etc/hysteria/config.yaml
listen: :443 #监听端口

#使用自签证书
tls:
  cert: /etc/hysteria/server.crt
  key: /etc/hysteria/server.key

auth:
  type: password
  password: 123456 #设置认证密码
  
masquerade:
  type: proxy
  proxy:
    url: https://bing.com #伪装网址
    rewriteHost: true
EOF
```

## 六、使用以下命令，启动 重启 查询运行状况
```
#启动Hysteria2
systemctl start hysteria-server.service

#重启Hysteria2
systemctl restart hysteria-server.service

#查看Hysteria2状态
systemctl status hysteria-server.service

#停止Hysteria2
systemctl stop hysteria-server.service

#设置开机自启
systemctl enable hysteria-server.service

#查看日志
journalctl -u hysteria-server.service
```