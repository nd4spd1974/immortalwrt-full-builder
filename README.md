# 🔥 ImmortalWrt 25.12.2 x86_64 全能功能版自动化编译 (full.config)

基于官方 **ImmortalWrt 25.12 稳定维护分支 (`openwrt-25.12`)** 与 **Linux 6.12 LTS 稳定内核**，采用全量功能配置 `full.config`，集成纯血原生 eBPF (Daede / Honk) 双引擎、突破 208KB 套接字限制、纯净现代 Firewall4 以及开机自愈网络适配。

**本仓库为公开纯净开源仓库，享受 GitHub Actions 无限免费编译时长！**

---

## ⚡ 核心规格与特性
- **固件底座**：ImmortalWrt 25.12.2 (同步官方 `openwrt-25.12` 分支最新代码与安全补丁)
- **编译配置**：`full.config`（全功能全量版）
- **内核驱动**：Linux 6.12 LTS（硬核开启 `CONFIG_KERNEL_DEBUG_INFO_BTF=y` 原生 BTF）
- **网络调优**：套接字收发缓冲跃升至 64MB (`99-custom-network-tuning.conf`)，突破 BDP 物理限制，单连接理论吞吐暴增 315 倍
- **透明代理**：Daede 原生 eBPF 与 Honk 新代 Rust eBPF 双引擎按需选用
- **流量控制**：集成 iQoS (ilxp/iqos-openwrt) 智能 QoS 引擎，支持 CAKE-MQ / HFSC+CAKE / HTB+CAKE / HTB+FQ-CoDel 四种队列算法及 ACK 限速、TCP 升级、UDP 限速、动态分类等增强功能
- **官方隔离**：独家 `@daed` / `@honk` apk 软件源命名空间沙箱隔离与 `package-manager-call` 智能过滤，杜绝魔改包污染官方源
- **防火墙**：100% 现代 Firewall4 (fw4) + Nftables + 双向 FullCone NAT1
- **远程互联**：原生 WireGuard (`kmod-wireguard` + `luci-proto-wireguard` + `wireguard-tools` + `rpcd-mod-wireguard`)，已移除 Tailscale 及其相关组件
- **虚拟网卡**：内置内核级 TUN/TAP 驱动 (kmod-tun)，开箱支持 OpenVPN / WireGuard / ZeroTier / Mihomo / sing-box 及容器 TUN 隧道
- **存储扩展**：集成 FUSE 3 全栈 (`kmod-fuse`, `libfuse3`, `fuse3-utils`)，Docker 容器联动秒变轻 NAS
- **开机自愈**：`99-custom-settings` 自动识别物理网口、单网桥清理、自动创建 br-lan、TTYD 终端免密登录

---

## 🚀 如何触发云端编译

1. 进入当前 GitHub 仓库的 **Actions** 页面。
2. 点击左侧工作流中的 **Build ImmortalWrt Firmware (Full)**。
3. 点击右侧的 **Run workflow** 按钮，GitHub Actions 将自动分配云端构建机进行全速多核编译！
4. 编译完成后，固件会自动在仓库的 **Releases** 中归档发布。

---

## 📢 更新日志

### 2027-01-02
- **新增 iQoS 智能流量控制插件**：`diy-part1.sh` 同步 `ilxp/iqos-openwrt` 源码至 `custom-apps` 自定义源（`iqos` 引擎包 + `luci-app-iqos` 配置界面双包结构）；`full.config` 启用 `iqos`、`luci-app-iqos`、`luci-i18n-iqos-zh-cn`，并补齐其依赖的 `tc-full`、`bash`、`kmod-ifb`、`kmod-sched-cake`、`kmod-sched-connmark`、`kmod-sched-ctinfo`、`kmod-sched-flower`、`kmod-nf-nathelper-extra`（`ip-full`、`ethtool`、`conntrack`、`nftables-json`、`kmod-sched-core`、`kmod-nf-nathelper` 等原配置已启用）。

### 2026-12-13
- **新增 OpenList 自动上传与历史旧文件清理**：工作流集成 .github/scripts/upload_openlist.py（支持 >10MB 分片上传），每次云端编译后自动将最新固件上传至 OpenList 目录并清理历史旧文件，始终保留最新固件。

### 2026-12-12
- **彻底移除 Lucky 与 rtp2httpd**：从 `full.config`、构建脚本（`diy-part1.sh` / `diy-part2.sh`）及工作流（`.github/workflows/build-immortalwrt.yml`）中全面剔除 `lucky`（`luci-app-lucky` / `luci-i18n-lucky-zh-cn`）与 `rtp2httpd`（`luci-app-rtp2httpd`），保持固件更加轻量纯净。
- **清理无效历史残留配置**：移除 `full.config` 中未启用的 Passwall 历史子项、`luci-app-iptv-seven-days`（含 `CONFIG_OVERRIDE_PKGS` 覆盖项）及 `CONFIG_WEECHAT_ZSTD` 等死配置。
- **重构服务菜单排序**：清理已移除插件对应的菜单处理逻辑，并将 `diy-part2.sh` 中 LuCI「服务」子菜单权重统一调整为连续步进排序（`Daede 10` → `Honk 20` → `UPnP 30` → `Docker 40`）。
