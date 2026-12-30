# 更新记录

## OpenWrt 25.12.7 · 2026-12-30 Nginx + GuardLab V2 联动版

### 新增

- 镜像清单与 rootfs 校验增加 `nftables-json`、`/usr/bin/nginx-util`、`/usr/sbin/nft` 及 GuardLab V2（`2.x`）前后端资源与默认配置检查。

### 修改

- LuCI 宿主切换为 `luci-nginx` + `nginx-ssl`（含 `nginx-ssl-util`、`uwsgi`），使用 OpenSSL 后端。

### 移除

- 移除 `uhttpd`、`uhttpd-mod-ubus`、`luci-light`、`luci-app-uhttpd` 与 `luci-ssl-openssl`。

### 修复

- APK v2 转原生 APK v3 时保留生命周期钩子脚本（`pre/post-install`、`pre/post-upgrade`、`pre/post-deinstall`），避免第三方插件安装/升级/卸载钩子丢失。

## OpenWrt 25.12.7 · 2026-12-28 预装扩展插件版

### 新增

- 预装内核模块 `kmod-nft-queue`。
- 构建时拉取并预装第三方插件 APK：`luci-app-dnslab`、`luci-app-proxylab`、`luci-app-guardlab`、`rtp2httpd`（含 `luci-app-rtp2httpd` 与简体中文语言包），并校验内置二进制与语言包。

### 移除

- 移除预装的 `luci-app-upnp`、`luci-app-banip`、`luci-app-ttyd` 及对应中文语言包。

## OpenWrt 25.12.7 · 2026-12-26 OpenSSL 版

### 新增

- 保留 `ca-bundle`，增加 `ca-certificates`，同时校验合并证书文件与独立根证书。

### 修改

- APK 和 LuCI 的 libustream 改用 OpenSSL 后端。

## OpenWrt 25.12.7 · 2026-12-26 重构建

### 修改

- 构建时写入 LuCI 简体中文、上海时区和 NTP 默认值，移除自定义首启脚本 `zz-localize`。

## OpenWrt 25.12.7 · 2026-12-26

### 新增

- 简体中文 LuCI、上海时区、国内 NTP 和中科大 APK 软件源。
- 预装 VMware 工具、DDNS、ACME、UPnP、banIP、ttyd、uHTTPd、网络模块和诊断工具。
- 校验预装包和中文翻译，检查成品镜像和压缩包完整性。

### 修改

- 仓库更名为 `openwrt-firmware`，使用 OpenWrt 官方稳定版 ImageBuilder 和官方构建依赖。
- 提供 x86_64 UEFI ext4 镜像，根分区与文件系统均为 2560 MiB。
- 使用 dnsmasq-full 和 OpenSSH/SFTP，按版本和包清单分别缓存构建工具与 APK。

### 移除

- 取消 root 密码预置。首次启动请先在隔离网络中设置密码。
