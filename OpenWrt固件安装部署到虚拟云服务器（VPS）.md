
介绍：把openwrt系统部署到云服务器（VPS），因为openwrt是网络系统，对转发做了不少优化，而且有良好的配置界面，很多服务比如OpenVPN等可以一键部署，注意本教程只适用于natcap固件，其它openwrt固件不适用。

## 下面简单介绍一下部署安装流程

### 固件下载（https://router-sh.ptpt52.com/rom/）
```sh
选择x86 64bits (MBR dos)或者x86 64bits (UEFI gpt)
```

### VPS系统部署（我们首先安装其它系统比如Ubuntu，然后从Ubuntu系统刷机，变成Openwrt系统）

1. 安装VPS初始系统
```sh
在安装VPS的时候，选择Ubuntu系统，哪个版本都可以，不同的运营商可能不同。
```

2. 上传固件
```sh
把固件（比如natcap-4.0-b2018xxxxxxxx-x86-64-combined-ext4.img.gz）
上传到VPS的/root/目录（其它目录也是可以的）
```

3. 确定磁盘的路径 
```sh
用df -h 命令，查看 / 挂载的设备是什么，比如 /dev/vda1
那么就可以确定磁盘路径是 /dev/vda（去掉了1）

Filesystem      Size  Used Avail Use% Mounted on
udev            916M     0  916M   0% /dev
tmpfs           188M   22M  166M  12% /run
/dev/vda1        50G  3.9G   44G   9% /
tmpfs           937M   24K  937M   1% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           937M     0  937M   0% /sys/fs/cgroup
tmpfs           188M     0  188M   0% /run/user/500
```

4. 确定网络配置
```sh
判断是自动获取IP还是静态配置IP，不同的运营商不一样
大概的判断方法是查看看配置 cat /etc/network/interfaces
这里明显是静态配置的IP

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 172.21.170.245
    netmask 255.255.240.0
    post-up route add default gw 172.21.175.253 || true
    pre-down route del default gw 172.21.175.253 || true
```

5. 刷机准备
```sh
要把 /etc/fstab 修改一下，把 / 挂载选项改成 ro 只读挂载，然后 reboot 重启VPS系统

# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sda2 during installation
UUID=061939c8-339d-488f-9538-83b9cbf559ea /     ext4    errors=remount-ro 0       1

比如这个文件，把 errors=remount-ro  改成 ro
```

6. 开始刷机
```sh
选择一个 tmpfs 类型的路径，用 df -h 命令查看并选择，剩余空间要大于400M，
比如 /dev/shm/ 可能就合适。
步骤1: 把固件写入 /dev/shm/ 路径，如果网络配置是自动获取IP，使用下面命令

(zcat /root/natcap-xx.img.gz; echo open=443,network=dhcp)>/dev/shm/openwrt.img

如果网络配置是静态配置IP，使用下面命令

(zcat /root/natcap-xx.img.gz; echo open=443,network=172.21.170.245,255.255.240.0,172.21.175.253,8.8.8.8) >/dev/shm/openwrt.img
```

`注意这个命令，open=xxx 是设置开放端口，因为openwrt系统默认wan口无法访问，所以设置open开放443端口，就可以访问https的管理界面。network=ip,mask,gateway,dns 是设置静态IP地址和DNS，这里4个IP参数全部需要，缺一不可`

`我们要用这种方式预先给系统设置网络配置和防火墙配置，否则刷机后，VPS将无法访问，彻底“丢失了”`

```sh
步骤2: 把固件刷入磁盘并且重启`

cat /dev/shm/openwrt.img >/dev/vda && reboot
```

`重启成功后，重新访问管理界面 https://[VPS_IP]/，进行更多的配置`

`最主要的配置：首先要立刻修改默认的管理密码，默认的账号密码是 root/admin`

`其次，如果有需要，进入系统，管理权页面，开启ssh账号密码登录，然后设置防火墙开放22端口`


![注意事项linode1](https://raw.githubusercontent.com/ptpt52/openwrt-opewrt.wiki/master/linode1.png)

