# 龙物 S20P（Super Gateway S20P）闭源 mtwifi 编译说明

本仓库 fork 自 `padavanonly/immortalwrt-mt798x-mtwifi`（分支 `openwrt-24.10-6.6`，内核 6.6，ImmortalWrt 24.10，opkg）。
它自带 MTK 闭源 `mt_wifi` 驱动、WARP v2 硬件加速、HNAT，以及龙物 S20/S20L/S20M/S20P 的全套设备树。

## 本次新增的文件

| 文件 | 作用 |
|---|---|
| `defconfig/mt7986-s20p-mtwifi.config` | S20P 的编译配置种子（MT7986 + AX6000 SKU + `kmod-mt_wifi`） |
| `.github/workflows/build-s20p.yml` | GitHub Actions 自动编译工作流，产物自动发 Release |

## 配置要点

- 目标：`mediatek/filogic`，设备 `supergateway_s20p`（`CONFIG_TARGET_DEVICE_mediatek_filogic_DEVICE_supergateway_s20p=y`）
- 设备默认包被清空（`CONFIG_TARGET_DEVICE_PACKAGES_mediatek_filogic_DEVICE_supergateway_s20p=""`），
  避免再拉进 mt76 开源驱动（`kmod-mt7915e` / `kmod-mt7986-firmware`）
- 无线驱动：`CONFIG_PACKAGE_kmod-mt_wifi=y`，`CONFIG_MTK_MT_WIFI=m`，SKU `AX6000`，`CONFIG_PACKAGE_kmod-warp=y`
- 无线页面：`luci-app-mtwifi-cfg` + 中文包
- 硬件转发：`kmod-mediatek_hnat`

## 怎么编译（GitHub Actions）

1. 进 Actions → `Build S20P (mtwifi closed-source)` → Run workflow
2. 约 1.5～2.5 小时后出结果，固件在 Release 和 Artifact 里：
   `bin/targets/mediatek/filogic/*supergateway_s20p*`
3. `build.log` 会在每次构建时上传，失败时先看它

## 提醒

- 固件不含射频校准数据：刷机前先备份原厂 `factory` 分区，闭源 `mt_wifi` 会从 `factory` 里的 EEPROM 读功率/校准参数
- 首次从原厂系统刷入 ImmortalWrt 需要走 U-Boot / initramfs 过渡，不要直接 sysupgrade 原厂网页
