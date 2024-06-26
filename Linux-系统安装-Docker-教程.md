# Linux 系统安装 Docker 教程

- PS：适用于 Alpine & Debian & Ubuntu 系统；

- PS：推荐SSH工具【[点击进入下载 MobaXterm](https://mobaxterm.mobatek.net/download.html)】、【[点击进入下载 FinalShell](https://www.hostbuf.com/t/988.html)】；

- PS：升级更新更换好【[点击此处查看 LXC 源](https://github.com/axcsz/Collect/wiki/Proxmox-VE-%E7%B3%BB%E7%BB%9F-%E6%8D%A2%E6%BA%90%E6%95%99%E7%A8%8B)】；

- PS：如果使用第三方工具需要先开启允许登录。【[点击此处查看如何开启](https://github.com/axcsz/Collect/wiki/Linux-%E7%B3%BB%E7%BB%9F-ROOT-%E8%BF%9C%E7%A8%8B%E7%99%BB%E9%99%86%E5%BC%80%E5%90%AF%E6%95%99%E7%A8%8B)】。

# Debian & Ubuntu系统 docke 安装

## 一、使用以下命令，更新
~~~
apt update && apt dist-upgrade -y
~~~

## 二、使用以下命令，安装必要插件
~~~
apt install -y curl git wget nano
~~~

## 三、使用以下命令，安装docker和docker-Compose，根据提示安装即可
~~~
bash <(curl -sSL https://gitee.com/SuperManito/LinuxMirrors/raw/main/DockerInstallation.sh)
~~~

# Alpine 系统 docke 安装

## 一、 更新
```
apk update && apk upgrade
```

## 二、 安装 docker
```
apk add docker
```

## 三、设置开机启动
```
rc-update add docker boot
```

## 四、启动docke
```
service docker start
```

## 五、查看运行情况
```
docker info
```

## 六、查看版本
```
docker version
```

# 到此，docker 安装完成！！！
