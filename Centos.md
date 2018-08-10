## 下载

- [阿里云](http://mirrors.aliyun.com/centos/7/isos/x86_64/)

## 虚拟机网络配置
- 在终端命令窗口中输入（如果不是克隆的虚拟机可以跳过这一步）

```shell
vim /etc/udev/rules.d/70-persistent-net.rules

```

- 进入如下页面，删除eth0该行；将eth1修改为eth0，同时复制物理ip地址


- 修改ip地址

```shel
IPADDR=192.168.1.101
GATEWAY=192.168.1.2
ONBOOT=yes
BOOTPROTO=static
DNS1=192.168.1.2
```

- 重启网络
```shell
service network restart
```

### 防火墙配置
- 永久的开放需要的端口

```shell
sudo firewall-cmd --zone=public --add-port=3000/tcp --permanent
sudo firewall-cmd --reload
```

- 检查新的防火墙规则

```bash
firewall-cmd --list-all
```

- 关闭防火墙
```shell
//临时关闭防火墙,重启后会重新自动打开
systemctl restart firewalld
//检查防火墙状态
firewall-cmd --state
firewall-cmd --list-all
//Disable firewall
systemctl disable firewalld
systemctl stop firewalld
systemctl status firewalld
//Enable firewall
systemctl enable firewalld
systemctl start firewalld
systemctl status firewalld

```
## 软件安装

### oh my zsh
```shell
sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

chsh -s /bin/zsh

reboot
```

