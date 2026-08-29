# NRadio C8-688：OpenClash 官方版重装、网络固化与故障恢复 Runbook

> 适用设备：NRadio C8-New688 / C8-688 及相近的 Manper-zcy / Mwrt 固件环境  
> 实测固件：Manper-zcy V5.1.1139-20、ImmortalWrt 21.02-SNAPSHOT、MT7981、aarch64、kernel 5.4.255  
> 已验证迁移：厂商修改版 OpenClash 0.46.137 → 官方 `luci-app-openclash 0.47.075`  
> 最后实测：2026-08-29  
> 文档目标：以后重装 C8-688 时，可以从备份、安装、固化、重启验收到故障恢复一次完成。

---

## 0. 先看结论

本次事故并非单一 OpenClash 故障，而是两个独立问题叠加：

1. **M2 本机 Clash Verge 与路由器 OpenClash 构成两层代理。**  
   路由器虽然配置了 M2 bypass，但 OpenClash 生成的 fake-IP `198.18.0.0/16` 规则排在内置 bypass 前面，部分 WebSocket/TLS traffic 仍会先被路由器截获，导致 Codex Remote 反复 `ECONNRESET`。

2. **C8-688 本身就是移动 5G CPE；其内置 modem 只提供 public `/64`，没有提供可用的 IPv6 delegated prefix。**
   `192.168.66.1` 是 C8-688 的 OpenWrt 管理面，`192.168.8.1` 是同一设备内的 modem/data interface，并非另一台上游路由器。C8-688 必须通过 RA / DHCPv6 / NDP relay 把 modem 获得的同一个 `/64` 延伸到 LAN。厂商固件内的 `odhcpd-ipv6only 2021` 存在 cold-boot timing 及 macOS NDP source 兼容问题，M2 虽然收到 global IPv6，却可能没有正确的 `/128` return route 和 WAN NDP proxy；Tailscale 因而退回 DERP，SSH TUI 延迟很高。

手机 hotspot 看似“一次解决全部问题”，是因为它同时：

- 绕过了家中路由器 OpenClash；
- 提供了可直接使用的 IPv6 / 较容易的 NAT path。

最终采用的稳定架构是：

```text
M2 Air
├─ Clash Verge：负责 M2 自己的代理
├─ Tailscale：通过 public IPv6 direct 连接远端设备
└─ C8-688 OpenClash：对 M2 完整 bypass

C8-688
├─ 官方 OpenClash：继续服务其他 LAN 设备
├─ OpenClash IPv6 proxy / IPv6 DNS：关闭
├─ RA + DHCPv6 + NDP relay：开启
├─ OpenClash bypass guard：防止规则顺序或 package update 回退
└─ IPv6 relay guard：处理旧 odhcpd cold boot、ULA source 和 prefix change
```

正常状态应满足：

```text
Codex Remote：稳定
tailscale netcheck：IPv6: yes
tailscale status：远端设备为 direct，不是 relay "..."
SSH：建连通常低于 1 秒，RTT 通常为几十毫秒
100-packet loss test：应接近 0%；不能只凭 `direct` 判断链路健康
```

---

## 1. 六条红线

### 红线 1：不要使用 `--force-overwrite`

如见到：

```text
check_data_file_clashes
But that file is already provided by package ...
```

代表两个 package 正在争抢文件。应先查 package ownership，不要执行：

```sh
opkg install --force-overwrite ...
```

### 红线 2：不要为了 OpenClash 强行升级 kernel、kmod 或整套 firmware

本机已验证：

```text
kernel:          5.4.255
kmod-inet-diag: 5.4.255-1
kmod-tun:       5.4.255-1
```

feed 中的 `0.00-r0 dummy` metadata 不代表已安装 module 不匹配。

### 红线 3：不要把正式 IPK 只放在 `/tmp`

`/tmp` 是 tmpfs，会在重启后清空。正式安装包应放：

```text
/root/openclash-<version>.ipk
```

### 红线 4：任何替换前，备份必须同时保存在 router 和电脑

至少备份：

- `/etc/config/openclash`
- `/etc/openclash`
- `/etc/config/dhcp`
- `/etc/config/network`
- LuCI controller
- package list / status
- OpenClash debug log

### 红线 5：不要直接停止或卸载 OpenClash而不准备 DNS rollback

OpenClash停止后，`dnsmasq` 有机会继续指向已经不存在的：

```text
127.0.0.1#7874
```

结果是整网 DNS failure。停止前必须先备份 `/etc/config/dhcp`，停止后立即测试 DNS。

### 红线 6：不要同时让 M2 本机 Clash 与 router OpenClash处理同一批 traffic

“双 Clash”在本文指：

```text
M2 Clash Verge + 路由器 OpenClash
```

并不表示路由器同时安装了两个 OpenClash package。M2 应由本机 Clash负责，router 对 M2完整 bypass。

---

## 2. 重装前记录变量

先在 Mac 查询当前网络身份：

```sh
ipconfig getifaddr en0
ifconfig en0 | awk '/ether / {print $2; exit}'
route -n get default | awk '/gateway:|interface:/ {print}'
```

记录：

```text
ROUTER_IP=<例如 192.168.66.1>
M2_STATIC_IP=<计划保留给 M2 的 LAN IP>
M2_WIFI_MAC=<当前 SSID 的固定私有 MAC>
REMOTE_TAILSCALE_HOST=<例如远端 Linux 主机名>
```

macOS：

```text
System Settings
→ Wi-Fi
→ 当前网络 Details
→ Private Wi-Fi Address / 私有 Wi-Fi 地址
→ Fixed / 固定
```

不要设为 Rotating。若“忽略此网络”或重设网络设置，MAC 可能改变，之后必须同步更新 DHCP lease 和 bypass identity。

---

## 3. 第一阶段：只读检查

SSH 到路由器：

```sh
ssh root@<ROUTER_IP>
```

### 3.1 系统与磁盘

```sh
hostname
uname -a
cat /etc/openwrt_release 2>/dev/null
df -h
```

### 3.2 OpenClash package

```sh
opkg list-installed | grep -i openclash
opkg status luci-app-openclash 2>/dev/null | grep -E 'Package|Version|Status'
opkg status luci-app-openclash-NRadio 2>/dev/null | grep -E 'Package|Version|Status'
```

目标是最终只保留：

```text
luci-app-openclash
```

### 3.3 kernel / kmod

```sh
uname -r
opkg list-installed | grep -E '^kmod-(tun|inet-diag) '
```

### 3.4 厂商魔改特征

```sh
test -e /etc/config/Outofnetwork \
  && echo 'Outofnetwork EXISTS' \
  || echo 'Outofnetwork MISSING'

grep -n 'Outofnetwork' \
  /usr/lib/lua/luci/controller/openclash.lua 2>/dev/null
```

如果 controller 有：

```lua
if nixio.fs.access("/etc/config/Outofnetwork") then
```

说明 package 名可能叫 `luci-app-openclash`，但内容已被厂商修改。

### 3.5 IPv6与 odhcpd基线

```sh
opkg list-installed | grep odhcpd
uci show dhcp.lan
uci show dhcp.wan6
ubus call network.interface.wan6 status
ip -6 addr show dev eth1
ip -6 addr show dev br-lan
ip -6 route show
ip -6 neigh show proxy
```

如 `ipv6-prefix` 为空，但 WAN6有 global `/64`，代表上游没有 PD，需要 relay模式。

---

## 4. 第二阶段：完整备份

先建立备份目录，但不要立即停止 OpenClash：

```sh
RUNBOOK_DATE="$(date +%Y%m%d-%H%M%S)"
BK="/root/c8-688-backup-$RUNBOOK_DATE"
mkdir -p "$BK"
```

保存配置及诊断：

```sh
cp -a /etc/config/openclash "$BK/openclash.config" 2>/dev/null
cp -a /etc/openclash "$BK/openclash" 2>/dev/null
cp -a /etc/config/dhcp "$BK/dhcp.config"
cp -a /etc/config/network "$BK/network.config"
cp -a /usr/lib/lua/luci/controller/openclash.lua \
  "$BK/openclash.lua.before" 2>/dev/null

opkg list-installed > "$BK/opkg-list-installed.txt"
opkg status luci-app-openclash \
  > "$BK/opkg-openclash-status.txt" 2>&1
opkg status luci-app-openclash-NRadio \
  > "$BK/opkg-openclash-nradio-status.txt" 2>&1
uname -a > "$BK/uname.txt"
df -h > "$BK/df.txt"

/usr/share/openclash/openclash_debug.sh 2>/dev/null
cp -a /tmp/openclash_debug.log \
  "$BK/openclash_debug.before.log" 2>/dev/null
```

打包：

```sh
tar -czf "/root/$(basename "$BK").tar.gz" \
  -C /root "$(basename "$BK")"
ls -lh "/root/$(basename "$BK").tar.gz"
```

从 Mac拉回：

```sh
scp root@<ROUTER_IP>:/root/c8-688-backup-<timestamp>.tar.gz ~/Downloads/
```

确认电脑端文件存在后才进入下一阶段。

---

## 5. 第三阶段：迁移到官方 OpenClash

### 5.1 版本原则

同一固件重装时，优先使用已经验证过的 `0.47.075` IPK。若改用未来版本：

1. 只从官方 release下载；
2. 先看依赖和 release notes；
3. 必须执行 dry-run；
4. 不要为了新 OpenClash升级旧 vendor kernel；
5. 测试不过就回到已验证版本。

官方来源：

- <https://github.com/vernesong/OpenClash>
- <https://github.com/vernesong/OpenClash/releases>

上传 IPK：

```sh
scp ~/Downloads/luci-app-openclash_<version>_all.ipk \
  root@<ROUTER_IP>:/root/openclash-<version>.ipk
```

### 5.2 一定先 dry-run

```sh
opkg --noaction install /root/openclash-<version>.ipk
```

正常路径应类似：

```text
Upgrading luci-app-openclash ...
```

如出现 file clash，暂停并检查：

```sh
opkg list-installed | grep -i openclash
opkg files luci-app-openclash 2>/dev/null | head
opkg files luci-app-openclash-NRadio 2>/dev/null | head
```

### 5.3 正式安装

只有 dry-run正常时才执行：

```sh
opkg install /root/openclash-<version>.ipk
```

即使中间出现单行：

```text
uci: Entry not found
```

也应以最终 package状态判断：

```sh
opkg status luci-app-openclash | grep -E 'Package|Version|Status'
```

### 5.4 确认官方 controller接管

```sh
grep -n 'Outofnetwork' /usr/lib/lua/luci/controller/openclash.lua
head -n 15 /usr/lib/lua/luci/controller/openclash.lua
```

成功状态：`grep` 无输出。

### 5.5 清 LuCI cache

```sh
rm -f /tmp/luci-indexcache* /tmp/luci-modulecache*
rm -f /var/luci-indexcache* /var/luci-modulecache*
/etc/init.d/rpcd restart
/etc/init.d/uhttpd restart
```

### 5.6 配置文件和 core

```sh
ls -lah /etc/openclash/config/
ls -lh /etc/openclash/core/
```

`Error: Config Not Found` 只表示没有 YAML，并不代表 package安装失败。通过 LuCI添加订阅或上传配置，但不要把订阅 URL提交到 GitHub。

确认 Mihomo core：

```sh
/etc/openclash/core/clash_meta -v 2>/dev/null \
  || /etc/openclash/clash -v 2>/dev/null
```

### 5.7 第一次启动

```sh
uci set openclash.config.enable='1'
uci commit openclash
/etc/init.d/openclash restart
```

检查：

```sh
pgrep -af 'clash|mihomo'
tail -n 100 /tmp/openclash.log
```

---

## 6. 第四阶段：固定 M2身份

假设 named section使用 `m2air`：

```sh
uci -q delete dhcp.m2air
uci set dhcp.m2air='host'
uci set dhcp.m2air.name='m2air'
uci set dhcp.m2air.mac='<M2_WIFI_MAC>'
uci set dhcp.m2air.ip='<M2_STATIC_IP>'
uci set dhcp.m2air.leasetime='infinite'
uci commit dhcp
/etc/init.d/dnsmasq reload
```

验证：

```sh
uci show dhcp.m2air
grep -R '<M2_WIFI_MAC>' \
  /var/etc/dnsmasq.conf.* /tmp/etc/dnsmasq.conf.* 2>/dev/null
```

---

## 7. 第五阶段：确认 M2 bypass真正在 fake-IP之前

先检查当前 runtime顺序：

```sh
iptables-save -t nat | grep -n -E \
  'M2 Air|198\.18\.0\.0/16|lan_ac_black'

iptables-save -t mangle | grep -n -E \
  'M2 Air|198\.18\.0\.0/16|lan_ac_black'
```

如果内置 `lan_ac_black_ips` / `lan_ac_black_macs` RETURN排在 `198.18.0.0/16` 后面，仅在 LuCI设置 bypass并不足够。

> 以下脚本适用于本次实测的 iptables版 vendor firmware。若系统只有 `fw4` / nftables而没有对应 OpenClash iptables chain，应停止，不要照搬。

### 7.1 Canonical custom firewall hook

建立：

```text
/root/local-overrides/openclash_custom_firewall_rules.sh
```

内容：

```sh
#!/bin/sh

QUIET=0
[ "$1" = "--quiet" ] && QUIET=1

log_message() {
    [ "$QUIET" -eq 1 ] || logger -t openclash-m2-bypass "$*"
}

M2_SECTION="m2air"
M2_BYPASS_IP="$(uci -q get dhcp.${M2_SECTION}.ip)"
M2_BYPASS_MAC="$(uci -q get dhcp.${M2_SECTION}.mac | tr 'a-f' 'A-F')"

if [ -z "$M2_BYPASS_IP" ] || [ -z "$M2_BYPASS_MAC" ]; then
    log_message "Static DHCP identity dhcp.${M2_SECTION} is incomplete."
    exit 1
fi

delete_full_bypass_rules() {
    local table="$1"
    local chain="$2"

    while iptables -t "$table" -C "$chain" \
      -m mac --mac-source "$M2_BYPASS_MAC" \
      -m comment --comment "M2 Air full bypass" \
      -j RETURN >/dev/null 2>&1; do
        iptables -t "$table" -D "$chain" \
          -m mac --mac-source "$M2_BYPASS_MAC" \
          -m comment --comment "M2 Air full bypass" -j RETURN
    done

    while iptables -t "$table" -C "$chain" \
      -s "$M2_BYPASS_IP/32" \
      -m comment --comment "M2 Air full bypass" \
      -j RETURN >/dev/null 2>&1; do
        iptables -t "$table" -D "$chain" \
          -s "$M2_BYPASS_IP/32" \
          -m comment --comment "M2 Air full bypass" -j RETURN
    done
}

ensure_full_bypass() {
    local table="$1"
    local chain="openclash"
    local bypass_line
    local fakeip_line

    iptables -t "$table" -nL "$chain" >/dev/null 2>&1 || return 0

    bypass_line="$(iptables-save -t "$table" \
      | grep -n "^-A ${chain} .*M2 Air full bypass" \
      | head -n 1 | cut -d: -f1)"
    fakeip_line="$(iptables-save -t "$table" \
      | grep -n "^-A ${chain} .*198.18.0.0/16" \
      | head -n 1 | cut -d: -f1)"

    if [ -n "$bypass_line" ] && [ -n "$fakeip_line" ] \
      && [ "$bypass_line" -gt "$fakeip_line" ]; then
        delete_full_bypass_rules "$table" "$chain"
    fi

    iptables -t "$table" -C "$chain" \
      -s "$M2_BYPASS_IP/32" \
      -m comment --comment "M2 Air full bypass" \
      -j RETURN >/dev/null 2>&1 || \
    iptables -t "$table" -I "$chain" 1 \
      -s "$M2_BYPASS_IP/32" \
      -m comment --comment "M2 Air full bypass" -j RETURN

    iptables -t "$table" -C "$chain" \
      -m mac --mac-source "$M2_BYPASS_MAC" \
      -m comment --comment "M2 Air full bypass" \
      -j RETURN >/dev/null 2>&1 || \
    iptables -t "$table" -I "$chain" 1 \
      -m mac --mac-source "$M2_BYPASS_MAC" \
      -m comment --comment "M2 Air full bypass" -j RETURN
}

delete_dns_bypass_rules() {
    local chain="openclash_dns_redirect"

    while iptables -t nat -C "$chain" \
      -m mac --mac-source "$M2_BYPASS_MAC" \
      -m comment --comment "M2 Air DNS bypass" \
      -j RETURN >/dev/null 2>&1; do
        iptables -t nat -D "$chain" \
          -m mac --mac-source "$M2_BYPASS_MAC" \
          -m comment --comment "M2 Air DNS bypass" -j RETURN
    done

    while iptables -t nat -C "$chain" \
      -s "$M2_BYPASS_IP/32" \
      -m comment --comment "M2 Air DNS bypass" \
      -j RETURN >/dev/null 2>&1; do
        iptables -t nat -D "$chain" \
          -s "$M2_BYPASS_IP/32" \
          -m comment --comment "M2 Air DNS bypass" -j RETURN
    done
}

ensure_dns_bypass() {
    local chain="openclash_dns_redirect"
    local bypass_line
    local hijack_line

    iptables -t nat -nL "$chain" >/dev/null 2>&1 || return 0

    bypass_line="$(iptables-save -t nat \
      | grep -n "^-A ${chain} .*M2 Air DNS bypass" \
      | head -n 1 | cut -d: -f1)"
    hijack_line="$(iptables-save -t nat \
      | grep -n "^-A ${chain} .*OpenClash DNS Hijack" \
      | head -n 1 | cut -d: -f1)"

    if [ -n "$bypass_line" ] && [ -n "$hijack_line" ] \
      && [ "$bypass_line" -gt "$hijack_line" ]; then
        delete_dns_bypass_rules
    fi

    iptables -t nat -C "$chain" \
      -s "$M2_BYPASS_IP/32" \
      -m comment --comment "M2 Air DNS bypass" \
      -j RETURN >/dev/null 2>&1 || \
    iptables -t nat -I "$chain" 1 \
      -s "$M2_BYPASS_IP/32" \
      -m comment --comment "M2 Air DNS bypass" -j RETURN

    iptables -t nat -C "$chain" \
      -m mac --mac-source "$M2_BYPASS_MAC" \
      -m comment --comment "M2 Air DNS bypass" \
      -j RETURN >/dev/null 2>&1 || \
    iptables -t nat -I "$chain" 1 \
      -m mac --mac-source "$M2_BYPASS_MAC" \
      -m comment --comment "M2 Air DNS bypass" -j RETURN
}

ensure_full_bypass nat
ensure_full_bypass mangle
ensure_dns_bypass

log_message "M2 bypass verified ahead of OpenClash interception."
exit 0
```

安装为 OpenClash hook：

```sh
mkdir -p /root/local-overrides /etc/openclash/custom
chmod 755 /root/local-overrides/openclash_custom_firewall_rules.sh
cp /root/local-overrides/openclash_custom_firewall_rules.sh \
  /etc/openclash/custom/openclash_custom_firewall_rules.sh
chmod 755 /etc/openclash/custom/openclash_custom_firewall_rules.sh
```

### 7.2 防止 OpenClash package update覆盖 hook

建立：

```text
/root/local-overrides/openclash-m2-guard.sh
```

```sh
#!/bin/sh

CANONICAL="/root/local-overrides/openclash_custom_firewall_rules.sh"
TARGET="/etc/openclash/custom/openclash_custom_firewall_rules.sh"

restore_custom_hook() {
    [ -r "$CANONICAL" ] || return 1
    mkdir -p "${TARGET%/*}"

    if ! cmp -s "$CANONICAL" "$TARGET" 2>/dev/null; then
        local staged="${TARGET}.guard-tmp"
        cp "$CANONICAL" "$staged" || return 1
        chmod 755 "$staged"
        mv "$staged" "$TARGET"
        logger -t openclash-m2-guard \
          "Restored protected OpenClash firewall hook."
    fi
}

enforce_once() {
    restore_custom_hook || return 1
    "$CANONICAL" --quiet
}

case "$1" in
    --once)
        enforce_once
        ;;
    --watch)
        while :; do
            enforce_once
            sleep 15
        done
        ;;
    *)
        echo "Usage: $0 --once|--watch" >&2
        exit 2
        ;;
esac
```

建立 init service：

```text
/etc/init.d/openclash-m2-guard
```

```sh
#!/bin/sh /etc/rc.common

START=98
STOP=10
USE_PROCD=1

GUARD="/root/local-overrides/openclash-m2-guard.sh"

start_service() {
    "$GUARD" --once

    procd_open_instance
    procd_set_param command "$GUARD" --watch
    procd_set_param respawn 3600 5 5
    procd_close_instance
}

reload_service() {
    stop
    start
}
```

启用：

```sh
chmod 755 /root/local-overrides/openclash-m2-guard.sh
chmod 755 /etc/init.d/openclash-m2-guard
/etc/init.d/openclash-m2-guard enable
/etc/init.d/openclash-m2-guard start
```

重启 OpenClash后检查：

```sh
/etc/init.d/openclash restart

iptables-save -t nat | grep -n -E \
  'M2 Air|198\.18\.0\.0/16'
iptables-save -t mangle | grep -n -E \
  'M2 Air|198\.18\.0\.0/16'

iptables -t nat -nvL openclash | grep 'M2 Air'
iptables -t mangle -nvL openclash | grep 'M2 Air'
```

bypass必须排在 fake-IP前，packet counter应随 M2 traffic增加。

---

## 8. 第六阶段：OpenClash IPv6边界

M2已由 router完整 bypass，因此不要再让 router OpenClash处理 M2 IPv6。

```sh
uci set openclash.config.ipv6_enable='0'
uci set openclash.config.ipv6_dns='0'
uci commit openclash
/etc/init.d/openclash restart
```

验证：

```sh
uci -q get openclash.config.ipv6_enable
uci -q get openclash.config.ipv6_dns
```

两项都应为 `0`。

---

## 9. 第七阶段：WAN6 relay配置

当上游只有 public `/64`、没有 delegated prefix时：

```sh
uci set dhcp.lan.ra='relay'
uci set dhcp.lan.dhcpv6='relay'
uci set dhcp.lan.ndp='relay'

uci set dhcp.wan6.ra='relay'
uci set dhcp.wan6.dhcpv6='relay'
uci set dhcp.wan6.ndp='relay'
uci set dhcp.wan6.master='1'

uci commit dhcp
/etc/init.d/odhcpd restart
```

不要看到 M2有 global IPv6就认为已经成功。必须同时验证：

```sh
ip -6 route show dev br-lan
ip -6 neigh show proxy dev eth1
```

应存在 LAN client的 public IPv6 `/128` host route和 WAN proxy entry。

---

## 10. 第八阶段：旧 odhcpd / macOS NDP兼容 guard

### 10.1 已确认问题

本机版本：

```text
odhcpd-ipv6only 2021-07-18-bc9d317f-1
```

Cold boot时曾出现：

```text
Failed to send to ff02::1%lan@br-lan (Address not available)
```

此外，LAN的 ULA地址会令旧 odhcpd用 ULA作为 relay NDP source。packet capture显示 upstream NS已被 relay到 LAN，但 macOS不回应；移除 `br-lan` ULA后，odhcpd改用 link-local source，M2立即出现 `/128` route和 WAN proxy，Tailscale转为 direct。

新版 odhcpd已有 `ndp_from_link_local`，官方说明明确标注为 macOS compatibility；但直接把新 binary跨版本装进 vendor firmware有 ABI及 package风险，因此本 runbook使用兼容 guard，不直接升级 odhcpd。

### 10.2 IPv6 relay guard

建立：

```text
/root/local-overrides/ipv6-relay-guard.sh
```

```sh
#!/bin/sh

CHECK_INTERVAL=20
SETTLE_SECONDS=5

wan6_signature() {
    ubus call network.interface.wan6 status 2>/dev/null \
      | jsonfilter -e '@["ipv6-address"][*].address' 2>/dev/null \
      | sort \
      | tr '\n' ' '
}

remove_conflicting_ula() {
    local changed=1
    local address

    if [ -n "$(uci -q get network.lan.ip6assign)" ]; then
        uci -q delete network.lan.ip6assign
        uci commit network
        changed=0
    fi

    for address in $(ip -6 -o addr show dev br-lan scope global \
      2>/dev/null | awk '$4 ~ /^f[cd]/ {print $4}'); do
        ip -6 addr del "$address" dev br-lan 2>/dev/null \
          && changed=0
    done

    if [ "$changed" -eq 0 ]; then
        logger -t ipv6-relay-guard \
          "Removed LAN ULA so legacy odhcpd uses link-local NDP source."
    fi

    return "$changed"
}

relay_ready() {
    ubus call network.interface.wan6 status 2>/dev/null \
      | jsonfilter -e '@.up' 2>/dev/null \
      | grep -qx 'true' || return 1

    ip -6 addr show dev br-lan scope link 2>/dev/null \
      | grep -q 'inet6 fe80:' || return 1

    [ -n "$(wan6_signature)" ]
}

restart_relay() {
    local signature="$1"
    /etc/init.d/odhcpd restart
    logger -t ipv6-relay-guard \
      "Restarted legacy odhcpd after WAN6/LAN ready: $signature"
}

watch_relay() {
    local last_signature=""
    local signature

    while :; do
        if remove_conflicting_ula; then
            last_signature=""
        fi

        if relay_ready; then
            signature="$(wan6_signature)"
            if [ "$signature" != "$last_signature" ] \
              || ! pidof odhcpd >/dev/null 2>&1; then
                sleep "$SETTLE_SECONDS"
                signature="$(wan6_signature)"
                [ -n "$signature" ] && restart_relay "$signature"
                last_signature="$signature"
            fi
        fi

        sleep "$CHECK_INTERVAL"
    done
}

case "$1" in
    --watch)
        watch_relay
        ;;
    *)
        echo "Usage: $0 --watch" >&2
        exit 2
        ;;
esac
```

建立 init service：

```text
/etc/init.d/ipv6-relay-guard
```

```sh
#!/bin/sh /etc/rc.common

START=97
STOP=9
USE_PROCD=1

GUARD="/root/local-overrides/ipv6-relay-guard.sh"

start_service() {
    procd_open_instance
    procd_set_param command "$GUARD" --watch
    procd_set_param respawn 3600 5 5
    procd_close_instance
}

reload_service() {
    stop
    start
}
```

启用：

```sh
chmod 755 /root/local-overrides/ipv6-relay-guard.sh
chmod 755 /etc/init.d/ipv6-relay-guard
/etc/init.d/ipv6-relay-guard enable
/etc/init.d/ipv6-relay-guard start
```

检查：

```sh
pgrep -af 'ipv6-relay-guard'
logread | grep ipv6-relay-guard | tail -n 20
uci -q get network.lan.ip6assign
ip -6 addr show dev br-lan
ip -6 route show dev br-lan
ip -6 neigh show proxy dev eth1
```

期望：

- `network.lan.ip6assign` 无输出；
- `br-lan`没有 `fc..` / `fd..` global ULA；
- 有 public IPv6 host routes；
- WAN有相同地址的 NDP proxy entries。

---

## 11. DNS安全停止与恢复

停止 OpenClash前：

```sh
DNS_BK="/root/dhcp-before-openclash-stop-$(date +%Y%m%d-%H%M%S)"
cp -a /etc/config/dhcp "$DNS_BK"
netstat -lnup 2>/dev/null | grep ':7874'
```

停止：

```sh
/etc/init.d/openclash stop
```

立即测试：

```sh
nslookup openwrt.org 127.0.0.1
```

如果 DNS失败，而且 `dnsmasq`仍指向 `127.0.0.1#7874`，最可靠恢复方式是还原刚才的配置：

```sh
cp -a "$DNS_BK" /etc/config/dhcp
/etc/init.d/dnsmasq restart
```

只有 DNS fallback已验证，才考虑卸载 OpenClash。通常没有必要卸载；对 M2正确 bypass比卸载更稳妥。

---

## 12. 分层验收

### 12.1 Package / process

```sh
opkg list-installed | grep -E 'openclash|clash|mihomo'
pgrep -af 'clash|mihomo'
```

应只有一个官方 package及一个 core process。

### 12.2 OpenClash IPv6边界

```sh
uci -q get openclash.config.ipv6_enable
uci -q get openclash.config.ipv6_dns
```

应均为 `0`。

### 12.3 Bypass顺序与 counter

```sh
iptables-save -t nat | grep -n -E \
  'M2 Air|198\.18\.0\.0/16'
iptables-save -t mangle | grep -n -E \
  'M2 Air|198\.18\.0\.0/16'

iptables -t nat -nvL openclash | grep 'M2 Air'
iptables -t mangle -nvL openclash | grep 'M2 Air'
```

### 12.4 Router IPv6 data plane

```sh
uci -q get dhcp.wan6.ra
uci -q get dhcp.wan6.dhcpv6
uci -q get dhcp.wan6.ndp
uci -q get dhcp.wan6.master

ip -6 route show dev br-lan
ip -6 neigh show proxy dev eth1
```

### 12.5 M2 Tailscale

```sh
tailscale netcheck
tailscale status
tailscale ping -c 5 <REMOTE_TAILSCALE_HOST>
ping -c 100 <REMOTE_TAILSCALE_IP>
```

期望：

```text
UDP: true
IPv6: yes
remote host: direct [...]:41641
```

#### `direct` 不等于链路健康

Tailscale 显示 `direct` 只代表双方已经建立 UDP 直连，不代表跨运营商公网路径没有丢包。实测曾出现：

```text
Tailscale：IPv6 direct
RTT：通常为几十毫秒
100-packet loss：约 10%–30%
SSH：间歇停顿、建连偶尔超过数秒
```

因此验收必须加入较长样本，而不是只执行 5 次 `tailscale ping`。以下阈值只作为运维判断参考：

- `0%` 最理想；
- 持续高于 `2%` 应继续定位；
- 持续达到 `10%` 或以上，通常已不适合交互式 SSH / TUI。

建议按同一时间窗口比较：

1. M2 到远端 Tailscale IP 的 100-packet loss；
2. M2 到普通公网 IPv6 target 的 loss；
3. 远端同一 LAN 内设备之间的 loss；
4. 10 次 SSH 建连时间。

如当前 M2 IPv6 已同时具备 LAN `/128` route 和 WAN NDP proxy，而同一远端 LAN 内测试正常，问题更可能位于移动网络到远端宽带的跨运营商 IPv6 path，而不是 OpenClash、SSH 或 Tailscale 配置。

可以做一次受控 modem reconnect 作为 A/B，但必须先记录 baseline，并在重连后重新验证 WAN6、prefix、`/128` route、NDP proxy、100-packet loss 及 Codex proxy。最多尝试一至两次；如只取得轻微或不稳定改善，应停止循环重拨，避免频繁中断工作。

如见到：

```text
MappingVariesByDestIP: true
IPv6: no, but OS has support
relay "..."
```

代表 IPv4是 hard NAT且 public IPv6 data plane失效，优先检查 NDP route/proxy，不要先换代理节点。

### 12.6 Codex / Clash Verge system proxy

```sh
scutil --proxy
curl -x http://127.0.0.1:<CLASH_MIXED_PORT> \
  --connect-timeout 5 --max-time 12 \
  -o /dev/null -w '%{http_code}\n' \
  https://chatgpt.com/
```

返回非 `000` HTTP code即证明 TLS / HTTP path可建立。

注意：macOS CLI `curl`不会自动继承 System Settings里的 system proxy。若 Clash处于 system-proxy + fake-IP模式，直接 `curl https://...` 可能连接到 `198.18.0.0/16`并出现证书错配；这不等于 Codex Remote失败。CLI测试应显式使用 `-x`，或为该 shell单独配置 proxy环境变量。

---

## 13. 必做 A/B test

每次只改一个变量，并记录结果：

| Test | 操作 | 观察重点 |
|---|---|---|
| A | Router OpenClash开启，M2 bypass开启 | Codex WebSocket是否稳定；counter是否增加 |
| B | 临时停止 Router OpenClash | Codex是否立即恢复；同时确认 DNS没有断 |
| C | `tailscale netcheck` | `IPv6: yes/no`、hard NAT |
| D | `tailscale status/ping` | direct还是 DERP |
| E | restart `odhcpd` | `/128` route和 proxy是否出现 |
| F | OpenClash restart | bypass rule顺序是否保持 |
| G | Router reboot | static lease、guards、IPv6 direct是否自动恢复 |
| H | 100-packet loss + 10次 SSH建连 | direct path是否实际可交互使用 |

手机 hotspot只可作为对照，不能单独证明是节点、OpenClash或运营商问题，因为它同时改变多个变量。

---

## 14. Reboot验收

所有 service-level测试通过后才执行：

```sh
sync
reboot
```

Router回来后：

```sh
uptime
pgrep -af 'clash|mihomo|openclash-m2-guard|ipv6-relay-guard'
uci show dhcp.m2air
uci -q get network.lan.ip6assign
ip -6 addr show dev br-lan
ip -6 route show dev br-lan
ip -6 neigh show proxy dev eth1
logread | grep -E 'ipv6-relay-guard|Address not available' | tail -n 40
```

M2再执行：

```sh
tailscale netcheck
tailscale status
tailscale ping -c 5 <REMOTE_TAILSCALE_HOST>
/usr/bin/time -p ssh -o BatchMode=yes \
  -o ConnectTimeout=8 <REMOTE_TAILSCALE_HOST> 'printf connected'
```

不要因为 router已经发出 RA、M2已经显示 global IPv6就判定成功；最终标准是 `tailscale netcheck IPv6: yes`及远端 `direct`。

---

## 15. 常见症状与定位

| 症状 | 最可能位置 | 最小检查 |
|---|---|---|
| Codex Remote反复断线 | M2 traffic仍被 router OpenClash截获 | rule order、bypass counter、停 OpenClash A/B |
| 手机 hotspot正常，CPE Wi-Fi失败 | Router OpenClash路径或 CPE IPv6 relay | 分开测试 Codex proxy与 Tailscale IPv6 |
| M2有 global IPv6但 Tailscale显示 IPv6 no | 缺 `/128` route / WAN NDP proxy | `ip -6 route`、`ip -6 neigh show proxy` |
| x330 SSH TUI卡 | Tailscale走 DERP，或虽为 direct 但跨运营商 path高丢包 | `tailscale status`、100-packet loss、10次 SSH建连 |
| reboot后 IPv6回退 | 旧 odhcpd cold-boot race / ULA source | log、guard process、br-lan ULA |
| 停 OpenClash后全网断网 | dnsmasq仍指向 `127.0.0.1#7874` | DNS listener及 `/etc/config/dhcp` |
| LuCI没有 OpenClash菜单 | 魔改 controller / cache | `grep Outofnetwork`、清 LuCI cache |
| `Error: Config Not Found` | 没有 YAML | `/etc/openclash/config/` |
| CLI curl证书错配 | CLI没使用本机 Clash system proxy | `curl -x ...` 对照 |

同一远端 LAN 内的设备改为 SSH jump host，通常不能绕过「移动网络到该远端宽带」的坏路径，因为最差的一段公网链路仍然相同。只有 jump host 另有稳定的 relay、VPS tunnel、第二 ISP 或不同公网入口时，才可能带来改善。

---

## 16. Rollback

### 16.1 OpenClash bypass guard

```sh
/etc/init.d/openclash-m2-guard stop
/etc/init.d/openclash-m2-guard disable
```

还原安装前 custom hook：

```sh
cp -a <BACKUP_PATH>/openclash_custom_firewall_rules.sh \
  /etc/openclash/custom/openclash_custom_firewall_rules.sh
/etc/init.d/openclash restart
```

注意：这会重新引入 M2被 fake-IP提前截获的风险，只用于诊断。

### 16.2 IPv6 relay guard

```sh
/etc/init.d/ipv6-relay-guard stop
/etc/init.d/ipv6-relay-guard disable
cp -a <BACKUP_PATH>/network.config /etc/config/network
cp -a <BACKUP_PATH>/dhcp.config /etc/config/dhcp
```

恢复 network配置会造成短暂中断。应在可接受 outage时执行：

```sh
/etc/init.d/network restart
```

### 16.3 OpenClash package

完整回退应使用原版本 IPK正常安装，不要长期使用“新 package + 旧 controller”的混合状态。

---

## 17. 完整验收 Checklist

- [ ] 备份 tar.gz已拉回电脑
- [ ] 只有一个官方 `luci-app-openclash`
- [ ] package status为 installed
- [ ] controller不再包含 `Outofnetwork`
- [ ] `/etc/openclash/config/`有有效 YAML
- [ ] Mihomo / Clash core可运行
- [ ] M2 Private Wi-Fi Address为 Fixed
- [ ] `dhcp.m2air` static lease正确
- [ ] M2 bypass在 fake-IP / TPROXY前
- [ ] bypass packet counter持续增加
- [ ] OpenClash IPv6 proxy为 `0`
- [ ] OpenClash IPv6 DNS为 `0`
- [ ] WAN6 RA / DHCPv6 / NDP均为 relay
- [ ] WAN6 master为 `1`
- [ ] `br-lan`没有冲突 ULA source
- [ ] LAN有 client public IPv6 `/128` route
- [ ] WAN有相同 public IPv6 proxy entry
- [ ] OpenClash restart后以上状态不变
- [ ] Router reboot后 guards自动运行
- [ ] `tailscale netcheck`显示 `IPv6: yes`
- [ ] 远端主机为 direct，不是 DERP
- [ ] SSH建连和 TUI延迟恢复正常
- [ ] Codex system proxy完成 TLS / HTTP
- [ ] 停 OpenClash测试时 DNS rollback已准备
- [ ] GitHub文档不包含密码、订阅 URL、token或真实节点信息

---

## 18. 更新维护纪律

### OpenClash package更新后

```sh
cmp -s \
  /root/local-overrides/openclash_custom_firewall_rules.sh \
  /etc/openclash/custom/openclash_custom_firewall_rules.sh

pgrep -af openclash-m2-guard
iptables-save -t nat | grep -n -E 'M2 Air|198\.18\.0\.0/16'
```

### Firmware更新后

Firmware upgrade可能覆盖 `/etc/init.d`、`/root`或 vendor network regeneration逻辑。升级后必须重新执行整份验收 checklist，不要假设 guards仍在。

### 不建议自动升级

这台设备的价值在于稳定，不在于追逐最新版本。建议：

1. OpenClash手动升级；
2. 升级前备份；
3. dry-run；
4. service restart验收；
5. controlled reboot；
6. 隔夜观察长连接和 prefix renewal。

---

## 19. 安全边界

不要提交到 GitHub：

- router密码；
- Clash订阅 URL；
- API key / token；
- SSH private key；
- 真实 proxy节点名称；
- 包含 credential的 YAML；
- 未脱敏的 debug log。

即使 repository是 private，也应只保存模板、脚本和经过脱敏的诊断结果。

---

## 20. 官方参考

- OpenClash官方 repository：<https://github.com/vernesong/OpenClash>
- OpenClash releases：<https://github.com/vernesong/OpenClash/releases>
- OpenWrt odhcpd README：<https://git.openwrt.org/project/odhcpd/tree/README.md>
- OpenWrt 2023 IFF_RUNNING修复讨论：<https://lists.openwrt.org/pipermail/openwrt-devel/2023-March/040710.html>
- Tailscale device connectivity：<https://tailscale.com/docs/reference/device-connectivity>
- Tailscale DERP troubleshooting：<https://tailscale.com/docs/reference/troubleshooting/network-configuration/derp-routing>

---

## 21. 一页版执行顺序

```text
记录 router IP / M2 fixed MAC / static IP
 ↓
只读检查 system / package / kmod / Outofnetwork / WAN6
 ↓
完整备份并拉回电脑
 ↓
官方 IPK放 /root
 ↓
opkg --noaction dry-run
 ↓
正式安装，确认只有一个官方 package
 ↓
配置 YAML及 core
 ↓
固定 M2 DHCP lease + Private Wi-Fi Address
 ↓
安装 OpenClash bypass hook及 guard
 ↓
关闭 router OpenClash IPv6 proxy / DNS
 ↓
配置 RA + DHCPv6 + NDP relay
 ↓
安装 legacy odhcpd / macOS compatibility guard
 ↓
检查 rule order、counter、DNS listener、IPv6 route/proxy
 ↓
M2检查 Tailscale IPv6与 direct path
 ↓
OpenClash restart验收
 ↓
Controlled router reboot验收
 ↓
隔夜 soak test
```

核心维护原则：

> 保留已经稳定的 firmware、kernel及 modem层；只对 OpenClash、firewall rule order和 IPv6 relay做可备份、可验证、可回滚的最小修改。
