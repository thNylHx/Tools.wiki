# Linux 系统开启 Root 远程登陆教程

## Debian & Ubuntu 系统开启教程

### 方法一
####  1、使用以下命令，添加 PermitRootLogin yes , 并重启SSH服务
~~~
echo "PermitRootLogin yes" >> /etc/ssh/sshd_config && systemctl restart sshd
~~~

### 方法二
#### 1、使用以下命令，进入sshd_config文件
```
nano /etc/ssh/sshd_config
```

#### 2、在最后面，粘贴下面内容进去，按Ctrl+x，再按y保存、按回车建确认
~~~
PermitRootLogin yes
~~~

#### 3、使用以下命令，重启SSH服务
~~~
systemctl restart sshd
~~~

## Alpine 系统开启教程
#### 1、使用以下命令，安装 openssh 服务
~~~
apk add openssh
~~~
#### 2、使用以下命令，添加 PermitRootLogin yes , 并重启SSH服务
~~~
echo "PermitRootLogin yes" >> /etc/ssh/sshd_config
echo "PasswordAuthentication yes" >> /etc/ssh/sshd_config && rc-update add sshd && rc-service sshd start
~~~

#### 3、使用以下命令，更新
~~~
apk update && apk upgrade
~~~
