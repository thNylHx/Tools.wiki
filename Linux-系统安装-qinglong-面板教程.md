# Linux 系统安装 qinglong 面板教程

- PS：适用于 Alpine & Debian & Ubuntu 系统；

- PS：推荐SSH工具【[点击进入下载 MobaXterm](https://mobaxterm.mobatek.net/download.html)】、【[点击进入下载 FinalShell](https://www.hostbuf.com/t/988.html)】；

- PS：升级更新更换好【[点击此处查看 LXC 源](https://github.com/axcsz/Collect/wiki/Proxmox-VE-%E7%B3%BB%E7%BB%9F-%E6%8D%A2%E6%BA%90%E6%95%99%E7%A8%8B)】；

- PS：安装好 Docker 【[点击此处查看 Docker 安装教程](https://github.com/axcsz/Collect/wiki/Linux-%E7%B3%BB%E7%BB%9F-Docker-%E5%AE%89%E8%A3%85%E6%95%99%E7%A8%8B)】；

- PS：如果使用第三方工具需要先开启允许登录。【[点击此处查看如何开启](https://github.com/axcsz/Collect/wiki/Linux-%E7%B3%BB%E7%BB%9F-ROOT-%E8%BF%9C%E7%A8%8B%E7%99%BB%E9%99%86%E5%BC%80%E5%90%AF%E6%95%99%E7%A8%8B)】。

# Alpine & Debian & Ubuntu 系统青龙面板安装

## Alpine 系统需要安装下面插件
```
apk add curl bash git docker
```

## 使用以下命令，安装青龙
~~~
docker run -dit \
-v $PWD/ql:/ql/data \
-p 5700:5700 \
-e TZ=Asia/Shanghai \
-e ENABLE_HANGUP=true \
-e ENABLE_WEB_PANEL=true \
--name qinglong \
--hostname qinglong \
--restart always \
whyour/qinglong:latest
~~~