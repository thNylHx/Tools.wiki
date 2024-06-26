# Linux 系统安装 WireGuard 教程

- PS：适用于 Alpine & Debian & Ubuntu 系统；

- PS：推荐SSH工具【[点击进入下载 MobaXterm](https://mobaxterm.mobatek.net/download.html)】、【[点击进入下载 FinalShell](https://www.hostbuf.com/t/988.html)】；

- PS：升级更新更换好【[点击此处查看 LXC 源](https://github.com/axcsz/Collect/wiki/Proxmox-VE-%E7%B3%BB%E7%BB%9F-%E6%8D%A2%E6%BA%90%E6%95%99%E7%A8%8B)】；

- PS：安装好 Docker 【[点击此处查看 Docker 安装教程](https://github.com/axcsz/Collect/wiki/Linux-%E7%B3%BB%E7%BB%9F-Docker-%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B)】；

- PS：如果使用第三方工具需要先开启允许登录。【[点击此处查看如何开启](https://github.com/axcsz/Collect/wiki/Linux-%E7%B3%BB%E7%BB%9F-ROOT-%E8%BF%9C%E7%A8%8B%E7%99%BB%E9%99%86%E5%BC%80%E5%90%AF%E6%95%99%E7%A8%8B)】。

## IPV4 是动态公网，所以需要绑定域名，用 DDNS 提前解析好


## 需要在主路由端口映射，只需要映射 UPD 端口即可（内外网端口需一样）

## 使用以下命令，安装 WireGuard
- PS：<🚨YOUR_SERVER_IP> 修改成你的 IP 或 域名；

- PS：<🚨YOUR_ADMIN_PASSWORD> 修改成一个好记但不简单的密码，其他保持默认即可

```
  docker run -d \
  --name=wg-easy \
  -e LANG=de \
  -e WG_HOST=<🚨YOUR_SERVER_IP> \
  -e PASSWORD=<🚨YOUR_ADMIN_PASSWORD> \
  -e WG_DEFAULT_DNS=223.5.5.5 \
  -v ~/.wg-easy:/etc/wireguard \
  -p 51820:51820/udp \
  -p 51821:51821/tcp \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_MODULE \
  --sysctl="net.ipv4.conf.all.src_valid_mark=1" \
  --sysctl="net.ipv4.ip_forward=1" \
  --restart unless-stopped \
  ghcr.io/wg-easy/wg-easy
```