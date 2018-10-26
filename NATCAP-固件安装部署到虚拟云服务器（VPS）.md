介绍：把openwrt系统部署到云服务器（VPS），因为openwrt是网络系统，对转发做了不少优化，而且有良好的配置界面，很多服务比如OpenVPN等可以一键部署

***

# 下面简单介绍一下部署安装流程

### 固件下载（https://router-sh.ptpt52.com/rom/）
> 选择x86 64bits (MBR dos)或者x86 64bits (UEFI gpt)

### VPS系统部署（我们首先安装其它系统比如Ubuntu，然后从Ubuntu系统刷机，变成Openwrt系统）

1. 安装VPS初始系统

`在安装VPS的时候，选择Ubuntu系统，哪个版本都可以，不同的运营商可能不同。`

2. 上传固件

`把固件（比如natcap-4.0-b2018xxxxxxxx-x86-64-combined-ext4.img.gz）上传的VPS的/root/目录（其它目录也是可以的）`

3. 确定磁盘的路径 

`用df -h 命令，查看 / 挂载的设备是什么，比如 /dev/vda1 那么就可以确定磁盘路径是 /dev/vda（去掉了1）`

4. 确定网络配置

`判断是自动获取IP还是静态配置IP，不同的运营商不一样 大概的判断方法是查看看配置 cat /etc/network/interfaces`

5. 刷机准备

`要把 /etc/fstab 修改一下，把 / 挂载选项改成 ro 只读挂载，然后 reboot 重启VPS系统`

6. 开始刷机