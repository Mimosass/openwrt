# 定制说明（x86_64 / J4125）

自用 iStoreOS 固件源码，基于 [iStoreOS 25.12](https://github.com/istoreos/istoreos)（OpenWrt 25.12.6 / 内核 6.12），针对 x86_64 软路由定制，GitHub Actions 全量编译。

## 目标硬件

- Intel Celeron J4125，8G 内存
- 4 × Intel I226-V（2.5G 网口，`igc` 驱动）
- 1 × 10G 网口（`atlantic` 驱动）
- 系统盘 256M 内核分区 + 2G rootfs，数据盘 NVMe 512G + SATA 1T

## 与上游的差异

只有三处，其余与 iStoreOS 官方 `istoreos-25.12` 一致：

1. `configs/istoreos-25.12-x86_64-j4125.config`
   - 以官方 `x86_64/config.buildinfo` 为基线派生
   - 补 `kmod-igc`：官方 25.12 的 x86 配置里没有 I226 驱动，不补则网口全哑
   - 剔除无线（ath/mt76/rtl/iwlwifi、hostapd、wpa、wifi-scripts）、Modem/WWAN、USB 串口、打印机共 162 项
   - 开启 `CONFIG_CCACHE=y` 加速重复编译
2. `.github/workflows/build-x86_64.yml`：编译流水线
3. `CUSTOM.md`：本文件

## 内置软件

基础（随 iStoreOS 上游）：iStore 应用商店、quickstart 首页、argon 主题、Docker + Dockerman、Samba4、NFS、Diskman、MergerFS、hd-idle、防火墙、UPnP、DDNS、WOL、ttyd、OTA。

额外内置：

| 包 | 用途 |
|---|---|
| `v2raya` + `xray-core` + `v2ray-geodata` | 代理面板 |
| `tailscale` + `luci-app-tailscale-community` | 组网 |
| `pbr` | 策略路由，按域名/IP 段分流 |
| `sqm-scripts` | QoS |
| `irqbalance` | 多网口中断均衡 |
| `smartmontools` | 硬盘 SMART 监控 |

## 编译

推送 `v*` tag 或手动触发 `Build iStoreOS x86_64 (J4125)` workflow：

```bash
git tag v25.12.6-custom1 && git push origin v25.12.6-custom1
```

产物为 `bin/targets/x86/64/istoreos-x86-64-generic-squashfs-combined*.img.gz`，从 Actions artifact 或 Release 下载。

本地编译：

```bash
./scripts/feeds update -a && ./scripts/feeds install -a
cp configs/istoreos-25.12-x86_64-j4125.config .config
make defconfig && make -j$(nproc) download && make -j$(nproc) V=s
```

## 增删软件包

改 `configs/istoreos-25.12-x86_64-j4125.config` 里的 `CONFIG_PACKAGE_xxx=y`，或：

```bash
cp configs/istoreos-25.12-x86_64-j4125.config .config
make menuconfig          # 图形界面挑选
make defconfig           # 归约依赖
cp .config configs/istoreos-25.12-x86_64-j4125.config
```

25.12 使用 **apk** 包管理器，24.10 及更早的 ipk 插件不能直接装，需要 apk 版本。

## Tailscale 更新

```bash
apk update && apk upgrade tailscale
```

`kmod-tun` 与内核版本绑定，只有跨内核大版本（25.12 → 26.x）才需要重刷固件。

## 刷机

1. 备份：iStore 维护页「系统备份」+ 已安装列表导出 + 后台「备份/升级」下载配置
2. 25.12 与 24.10 包管理器不兼容，**不支持保留配置升级**；跨版本只能保留配置文件，软件包需重装
3. 写盘：`dd` 到 U 盘或直接写入系统盘，或用后台固件升级页
4. 首次启动默认 `http://192.168.100.1`

## 同步上游

```bash
git remote add upstream https://github.com/istoreos/istoreos.git
git fetch upstream istoreos-25.12
git merge upstream/istoreos-25.12
```
