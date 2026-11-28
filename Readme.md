# 小米路由器 4：OpenWrt + PassWall + VLESS REALITY 部署记录

> 记录日期：2026-11-27。目标是低资源占用、基本可用、可随时关闭代理，而非追求极限性能。本文为个人实测记录，版本及软件源可能随时间变化。

## 1. 硬件与软件环境

| 项目 | 配置 |
| --- | --- |
| 路由器 | Xiaomi Mi Router 4（非 4A） |
| SoC | MediaTek MT7621 |
| 架构 | mipsel_24kc / MIPS little-endian |
| 内存 | 128 MB |
| OpenWrt | 24.10.6，ramips/mt7621 |
| 内核 | 6.6.127 |
| 包管理器 | opkg |
| PassWall | 26.11.23 |
| Xray | 26.10.21，softfloat |
| WAN | MiniEAP 校园网认证 |

保留原有校园网认证、无线网络及 DHCP 配置，不安装额外代理核心或中文界面。

## 2. 备份与 ZRAM

```sh
sysupgrade -b /tmp/openwrt-backup.tar.gz
opkg update
opkg install zram-swap
uci set system.@system[0].zram_size_mb='64'
uci commit system
/etc/init.d/zram enable
/etc/init.d/zram restart
cat /proc/swaps
free -m
```

将备份文件通过 SCP/WinSCP 下载到电脑；`/tmp` 重启后会清空。备份可能包含密码，不应上传公开仓库。实际记录中已生成备份，但未确认下载完成。

## 3. VPS 节点安排

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| 443 | VLESS TCP REALITY + xtls-rprx-vision | 路由器 |
| 任意 | VLESS XHTTP REALITY | 独立客户端 |
| 任意 | Hysteria2 UDP | 独立客户端 |

路由器仅配置第一个节点，独立使用客户端凭据。TCP REALITY 使用单一 SNI `www.microsoft.com`，该入站未启用 ML-DSA-65。其他两个节点不需要安装在路由器上。三者共享 VPS 带宽及资源。

## 4. 安装与升级 Xray

```sh
opkg install xray-core curl
xray version
```

官方软件源中的 Xray 25.1.30 可以启动，但实测 REALITY 握手失败，日志出现 `REALITY: processed invalid connection`。相同配置更换为 26.10.21 后成功连接，具体不兼容原因未进一步确认。

从 [Xray-core Releases](https://github.com/XTLS/Xray-core/releases) 下载对应版本的 `Xray-linux-mips32le.zip`，解压 `xray_softfloat`，使用 WinSCP 上传为 `/root/xray-new`。建议校验发布方提供的校验值。

```sh
chmod 755 /root/xray-new
/root/xray-new version
```

独立测试配置示例（所有占位符必须替换）：

```json
{
  "log": {"loglevel": "warning"},
  "inbounds": [{"listen": "127.0.0.1", "port": 10808, "protocol": "socks", "settings": {"udp": true}}],
  "outbounds": [{
    "protocol": "vless",
    "settings": {"vnext": [{"address": "YOUR_VPS_IP", "port": 443, "users": [{"id": "YOUR_UUID", "encryption": "none", "flow": "xtls-rprx-vision"}]}]},
    "streamSettings": {"network": "tcp", "security": "reality", "realitySettings": {"fingerprint": "chrome", "serverName": "www.microsoft.com", "publicKey": "YOUR_PUBLIC_KEY", "shortId": "YOUR_SHORT_ID", "spiderX": "/YOUR_SPIDERX"}}
  }]
}
```

保存至 `/etc/xray/config-new.json` 后：

```sh
chmod 600 /etc/xray/config-new.json
/etc/init.d/xray stop
/root/xray-new run -test -c /etc/xray/config-new.json
/root/xray-new run -c /etc/xray/config-new.json
```

另开 SSH 窗口测试：

```sh
curl --proxy socks5h://127.0.0.1:10808 https://api.ipify.org
curl --proxy socks5h://127.0.0.1:10808 -I https://www.google.com
```

实测返回 VPS 出口 IP，Google 返回 HTTP/2 200。测试结束按 Ctrl+C 停止独立核心，避免与 PassWall 重复运行。

## 5. 安装 PassWall

下载来源：

- [PassWall Releases](https://github.com/Openwrt-Passwall/openwrt-passwall/releases)
- [PassWall 24.10 mipsel_24kc 依赖](https://sourceforge.net/projects/openwrt-passwall-build/files/releases/packages-24.10/mipsel_24kc/passwall_packages/)

本次使用的本地 IPK：

- `22.03-_luci-app-passwall_26.11.23_all.ipk`
- `chinadns-ng_2025.08.09-r1`（对应架构 IPK）
- `dns2socks_2.1-r3`（对应架构 IPK）
- `tcping_0.3-r1`（对应架构 IPK）

上传至 `/tmp/passwall/`，先检查依赖：

```sh
opkg --noaction install /tmp/passwall/*.ipk
```

### 5.1 dnsmasq-full 替换

本次遇到 dnsmasq 与 dnsmasq-full 冲突。操作前准备当前版本的普通 dnsmasq 和 dnsmasq-full 两个 IPK，存放在 `/root/dns-backup/`，以便离线恢复。不要在仅有远程 WAN 管理权限时贸然替换。

```sh
mkdir -p /root/dns-backup
cp /etc/config/dhcp /etc/dnsmasq.conf /root/dns-backup/
opkg install libnettle8 libnetfilter-conntrack3
opkg remove dnsmasq && opkg install /root/dns-backup/dnsmasq-full_2.93-r1_mipsel_24kc.ipk
cp /root/dns-backup/dhcp /etc/config/dhcp
cp /root/dns-backup/dnsmasq.conf /etc/dnsmasq.conf
/etc/init.d/dnsmasq restart
ubus call network.interface.wan status
ping -c 3 223.5.5.5
nslookup baidu.com 127.0.0.1
```

确认 WAN 与 DNS 正常后继续。若安装失败，使用事先保存的普通 dnsmasq IPK 恢复，并恢复配置。

### 5.2 安装及透明代理依赖

```sh
opkg install /tmp/passwall/*.ipk
opkg install kmod-nft-socket kmod-nft-tproxy
/etc/init.d/passwall stop
/etc/init.d/passwall disable
```

内核模块必须匹配当前 OpenWrt 内核 ABI，不要强制忽略依赖。缺少上述模块时曾出现 nftables 透明代理错误，安装后恢复正常。

## 6. 配置 PassWall

进入 LuCI：`Services → PassWall`。

在 App Update 中配置 Xray 路径。本次直接使用 `/root/xray-new` 时 URL Test 曾出现临时路径执行权限错误，最终使用以下符号链接：

```sh
mkdir -p /root/passwall-bin
ln -s /root/xray-new /root/passwall-bin/xray
uci set passwall.@global_app[0].xray_file='/root/passwall-bin/xray'
uci commit passwall
/root/passwall-bin/xray version
```

在 Node List 导入自己的 VLESS TCP REALITY 节点；Basic Settings 中开启 Main switch，选择该节点。无需开启额外 SOCKS 服务。保存后执行：

```sh
/etc/init.d/passwall restart
pgrep -f xray
netstat -lnp | grep ':1041'
tail -n 50 /tmp/log/passwall.log
```

实测透明代理监听端口为 1041。LuCI 曾显示 TCP/UDP NOT RUNNING，但手机实际可以使用代理；怀疑与自定义核心路径的状态检测有关，未确认根因。以实际连接、监听和防火墙规则为准。

## 7. 国内外分流与自定义规则

目标配置（需在 Basic Settings → Mode 中核对实际选项）：

| 选项 | 目标 |
| --- | --- |
| Use Direct List | 开启 |
| Use Proxy List | 开启 |
| Use Block List | 开启 |
| Use GFW List | 开启 |
| China List | Direct |
| Default Proxy Mode | Proxy |

在 Rule List 中按类别维护，每行一个域名或 IP。不要直接粘贴 v2rayN 的 `domain:`、`geosite:`、`geoip:` 或正则表达式。普通域名后缀匹配与 v2rayN 的完整匹配、关键字匹配并非完全等价。

直连域名示例：

```text
api.deepseek.com
api.tushare.pro
eastmoney.com
qt.gtimg.cn
proxy.finance.qq.com
ifzq.gtimg.cn
hq.sinajs.cn
weixin.qq.com
wx.qq.com
res.wximg.cn
alidns.com
doh.pub
dot.pub
```

代理域名示例：

```text
query1.finance.yahoo.com
query2.finance.yahoo.com
finance.yahoo.com
stooq.com
stooq.pl
api.binance.com
fapi.binance.com
dapi.binance.com
data.binance.vision
www.okx.com
finnhub.io
alphavantage.co
api.tiingo.com
financialmodelingprep.com
data.sec.gov
www.sec.gov
google.com
googleapis.com
gstatic.com
youtube.com
googlevideo.com
```

阻止域名示例（个人策略，可影响登录、更新和云服务）：

```text
adobe.com
adobe.io
```

Direct IP List 中可保留自己的 VPS IP，以避免独立客户端连接 VPS 时被路由器再次代理。PassWall 实测也会自动将节点服务器 IP 加入 `psw_vps` 直连集合。

日志显示默认代理 UDP 443 已被屏蔽；这与全局阻止 UDP 443 并不完全相同。未安装额外 GEO 数据包，国内外规则覆盖范围仍需核对，以上名单是示例而非完整迁移或已验证的最终配置。

## 8. 金融服务与指定 iPhone 全部直连

银行、证券、支付域名可以加入 Direct Domain List，例如 `icbc.com.cn`、`ccb.com`、`boc.cn`、`cmbchina.com`、`eastmoney.com`、`alipay.com`。域名名单不能覆盖所有 App 后台连接，不作为完全绕过代理的保证。

对专用手机使用设备级 ACL：

1. 进入 `Services → PassWall → Access control`。
2. 开启 Main switch，点击 Add。
3. 按下表设置并保存。

| 字段 | 值 |
| --- | --- |
| Enable | 勾选 |
| Remarks | Finance-Phone-Direct |
| Source Interface | All |
| Source | 手机当前 Wi-Fi MAC 地址 |
| Mode | No Proxy |

使用 MAC 匹配无需固定 DHCP IP。iPhone 当前 Wi-Fi 的私有无线局域网地址建议选择 Fixed（固定），避免轮换导致规则失效；修改后核对实际 MAC。

### 8.1 关键故障：保存后规则未生效

本次配置正确，但手机仍能访问 Instagram。手动重启 PassWall 后问题解决。

```sh
/etc/init.d/passwall restart
uci show passwall | grep -E 'acl|Finance-Phone'
tail -n 50 /tmp/log/passwall.log
nft list ruleset | grep 'Finance-Phone-Direct'
```

实际日志摘要（MAC 已脱敏）：

```text
【Finance-Phone-Direct】，不代理所有 TCP 端口
【Finance-Phone-Direct】，不代理所有 UDP 端口
【Finance-Phone-Direct】，DNS 重定向到专用服务器[53]
【默认】，代理 TCP 使用全局节点(REDIRECT:1041)
【默认】，代理 UDP 使用全局节点(TPROXY:1041)
防火墙规则加载完成！
```

防火墙应出现对应 MAC 的 TCP/UDP `return` 规则。重启后立即查看计数可能为零；让手机建立新连接后再观察计数。

验证时关闭手机自身 VPN 和移动数据，重新连接 Wi-Fi，通过 IP 查询服务比较实际出口与 VPS IP。DNS 重定向到本地 53 不代表上游 DNS 必然直连，本次未独立验证全部 DNS 路径及 IPv6。敏感金融操作仍可使用可信移动网络或彻底关闭代理。

## 9. 日常管理

```sh
# 开机自启（本次最终已执行）
/etc/init.d/passwall enable
# 配置变更后重启
/etc/init.d/passwall restart
# 临时停止
/etc/init.d/passwall stop
# 恢复运行（Main switch 应为开启）
/etc/init.d/passwall start
# 取消开机自启
/etc/init.d/passwall disable
```

需要持久关闭代理时：

```sh
uci set passwall.@global[0].enabled='0'
uci commit passwall
/etc/init.d/passwall stop
```

恢复时将 enabled 改为 `1`，提交后启动服务。

## 10. 实测结果与限制

- 新版 Xray 独立运行 RSS 约 20 MiB。
- PassWall 启动后可用内存约 18.5 MiB，Swap 使用约 6.5 MiB（当时快照）。
- 路由器独立 SOCKS 下载测试约 0.49 Mbps，Windows 客户端对照约 18.7 Mbps；未确认瓶颈或严格控制全部测试条件。
- 手机代理访问正常；指定 iPhone 的 No Proxy 问题在重启后解决。
- 未继续做性能优化，也未确认所有国内外规则、DNS 和 IPv6 的完整覆盖。

低配置路由器优先保障基本可用。性能较强的电脑和手机可以使用自身代理客户端，路由器为其直连转发，以减少路由器负担。

## 11. 发布安全检查

公开仓库只保存操作步骤和脱敏配置。不要上传真实节点链接、UUID、密码、私钥、订阅 Token、校园网认证信息、设备 MAC、原始配置备份或未脱敏日志。若凭据曾被公开，应重新生成或轮换。
