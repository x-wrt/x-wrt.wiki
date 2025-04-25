# x-wrt 旁路部署：旁路由作为 DHCP 分配服务器

本文将详细介绍如何在 x-wrt 系统上配置旁路由作为 DHCP 服务器，为不同设备分配不同的静态 IP、默认网关以及自定义的 DNS 服务器。

---

## 环境准备

### 1. 网络拓扑

1. **主路由**：负责网络的最终出口。
   - **IP 地址**：192.168.1.1
2. **旁路由（x-wrt）**：作为 DHCP 服务器。
   - **IP 地址**：192.168.1.2
   - **默认网关**：192.168.1.1（主路由的 IP 地址）
3. **设备分类**：
   - 设备 A 和 B（Tag1）：流量通过旁路由出口，使用自定义 DNS（8.8.8.8）。
   - 设备 C 和 D（Tag2）：流量通过主路由出口，使用自定义 DNS（1.1.1.1）。

---

## 配置步骤

### 1. 配置旁路由基本网络

1. 登录旁路由管理页面（默认地址：`192.168.1.2`）。
2. 进入 **网络 -> 接口** 页面，配置 LAN 接口：
   - **IP 地址**：192.168.1.2
   - **子网掩码**：255.255.255.0
   - **网关**：192.168.1.1（主路由的 IP 地址）
   - **DNS**：可以使用主路由的地址（192.168.1.1）或公共 DNS（如 8.8.8.8）。
3. 保存并应用。

---

### 2. 启用旁路由的 DHCP 服务

1. 进入 **网络 -> 接口 -> LAN口 -> 编辑 -> DHCP服务** 页面。
2. 确保 DHCP 服务已启用并设置分配范围：
   - **DHCP 起始地址**：192.168.1.100
   - **DHCP 结束地址**：192.168.1.250
   - **租期时间**：12h
3. 保存并应用。

---

### 3. 编辑 `/etc/config/dhcp` 文件

通过 SSH 登录到旁路由，并编辑 DHCP 配置文件 `/etc/config/dhcp`，确保配置正确。

#### 配置示例

以下是一个完整的 `/etc/config/dhcp` 配置示例：

```plaintext name=/etc/config/dhcp
config dhcp 'lan'
	option interface 'lan'
	option start '100'
	option limit '150'
	option leasetime '12h'
	option dhcpv4 'server'
	option dhcpv6 'server'
	option ra 'server'
	list ra_flags 'managed-config'
	list ra_flags 'other-config'
	option force '1'
	option preferred_lifetime '5m'
	# 根据 Tag1 分配的默认网关为旁路由，并设置自定义 DNS 为 8.8.8.8
	list dhcp_option 'tag:Tag1,3,192.168.1.2'  # 默认网关
	list dhcp_option 'tag:Tag1,6,8.8.8.8'     # 自定义 DNS
	# 根据 Tag2 分配的默认网关为主路由，并设置自定义 DNS 为 1.1.1.1
	list dhcp_option 'tag:Tag2,3,192.168.1.1'  # 默认网关
	list dhcp_option 'tag:Tag2,6,1.1.1.1'     # 自定义 DNS

config host
	option mac 'AA:BB:CC:DD:EE:FF'
	option ip '192.168.1.101'
	option tag 'Tag1'

config host
	option mac '11:22:33:44:55:66'
	option ip '192.168.1.102'
	option tag 'Tag1'

config host
	option mac '22:33:44:55:66:77'
	option ip '192.168.1.103'
	option tag 'Tag2'

config host
	option mac '33:44:55:66:77:88'
	option ip '192.168.1.104'
	option tag 'Tag2'
```

---

## 配置说明

1. **`config dhcp 'lan'`**：
   - 配置 LAN 接口的 DHCP 服务。
   - `start` 和 `limit` 定义 DHCP 分配的 IP 范围。
   - `list dhcp_option`：
     - `tag:Tag1` 的设备网关为 `192.168.1.2`（旁路由），DNS 为 `8.8.8.8`。
     - `tag:Tag2` 的设备网关为 `192.168.1.1`（主路由），DNS 为 `1.1.1.1`。

2. **`config host`**：
   - 定义特定设备的静态 IP 和对应的 `tag`。
   - `option mac`：设备的 MAC 地址。
   - `option ip`：分配的静态 IP 地址。
   - `option tag`：为设备打上特定的标签（`Tag1` 或 `Tag2`）。

3. **DHCP 选项编号**：
   - `3`：默认网关。
   - `6`：DNS 服务器。

---

### 4. 重启 DHCP 服务

编辑完成后，重启 DHCP 服务以应用配置：

```bash
/etc/init.d/dnsmasq restart
```

---

## 测试与验证

### 1. 验证设备的 IP、网关和 DNS

在各设备上检查网络配置，确保设备获取的 IP 地址、默认网关和 DNS 符合配置。

- Windows 用户：
  ```bash
  ipconfig /all
  ```
- Linux/macOS 用户：
  ```bash
  ifconfig
  cat /etc/resolv.conf
  ```

### 2. 测试网络出口和 DNS

1. **设备 A/B**（Tag1）：
   - 验证流量通过旁路由：
     ```bash
     traceroute www.bing.com
     ```

2. **设备 C/D**（Tag2）：
   - 验证流量通过主路由：
     ```bash
     traceroute www.bing.com
     ```

---

## 故障排查

1. **IP 地址未正确分配**：
   - 检查设备的 MAC 地址是否正确配置。
   - 确保设备获取的 IP 地址在 DHCP 范围内，并与静态分配一致。

2. **默认网关或 DNS 未正确生效**：
   - 检查 `/etc/config/dhcp` 文件中的 `dhcp_option` 配置是否正确。
   - 确保 `dnsmasq` 服务已成功重启。

---

完成上述配置后，您已成功实现旁路由作为 DHCP 服务器，并为不同设备分配不同的默认网关和 DNS 服务器。
