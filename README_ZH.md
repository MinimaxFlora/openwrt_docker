# OpenWrt Docker

[![Build Packages](https://github.com/MinimaxFlora/openwrt_docker/actions/workflows/build-packages.yml/badge.svg?branch=master)](https://github.com/MinimaxFlora/openwrt_docker/actions/workflows/build-packages.yml)

[软件源](https://docker.tatalvpai.vip/) · [English](README.md)

`openwrt_docker` 是为 OpenWrt / ImmortalWrt 构建 Docker 全栈的签名软件源，使用精确版本官方 SDK，
覆盖 OpenWrt 24.10（opkg）与 25.12（apk），架构为 `x86_64`、`aarch64_generic`、`aarch64_cortex-a53`。

## 软件包

| 软件包 | 说明 |
|---|---|
| `dockerd` | Docker 守护进程 |
| `docker` | Docker 客户端 |
| `containerd` | 容器运行时 |
| `runc` | OCI 运行时 |
| `luci-app-dockerman` | Docker 管理 LuCI 应用，含 `luci-i18n-dockerman-zh-cn` 中文包 |

## 安装

### OpenWrt 24.10 — opkg

```sh
# 1. 信任软件源公钥
wget -O /tmp/key-build.pub https://docker.tatalvpai.vip/key-build.pub
opkg-key add /tmp/key-build.pub

# 2. 添加对应架构的软件源
echo "src/gz docker https://docker.tatalvpai.vip/openwrt-24.10/$(. /etc/openwrt_release ; echo $DISTRIB_ARCH)" \
  >> /etc/opkg/customfeeds.conf

# 3. 刷新并安装
opkg update
opkg install luci-app-dockerman
```

### OpenWrt 25.12 — apk

```sh
# 1. 信任软件源公钥
wget -O /etc/apk/keys/key-build.pem https://docker.tatalvpai.vip/key-build.pem

# 2. 添加对应架构的软件源
echo "https://docker.tatalvpai.vip/openwrt-25.12/$(cat /etc/apk/arch)/packages.adb" \
  >> /etc/apk/repositories.d/customfeeds.list

# 3. 刷新并安装
apk update
apk add luci-app-dockerman
```

两个软件源均用 `.github/keys/` 中的公钥签名。依赖从 OpenWrt 官方源解析，设备需要联网且官方源可用。
安装 LuCI 包后建议重启，使新菜单生效。

## 软件源的生成方式

手动触发的 **Build Packages** 工作流先解析最新的 24.10.x / 25.12.x 小版本，在 digest 锁定的官方
SDK 容器中为三个架构编译五个软件包（共六个构建），签名索引后强推到 `opkg` 分支，由 GitHub Pages
在 [docker.tatalvpai.vip](https://docker.tatalvpai.vip/) 提供服务。

### 发布结构（`opkg` 分支即站点根目录）

```text
openwrt-24.10/<arch>/   .ipk 包、Packages、Packages.gz、Packages.sig
openwrt-25.12/<arch>/   .apk 包、packages.adb、index.json
key-build.pub           opkg 签名公钥
key-build.pem           apk 签名公钥
CNAME                   docker.tatalvpai.vip
```

## 仓库 Secrets 与 Pages

签名使用仓库 Secrets `OPKG_PRIVATE_KEY` 与 `APK_PRIVATE_KEY`，与 MinimaxFlora 其他软件源共用同一套
统一密钥。Pages：源分支 `opkg`，目录 `/`；自定义域名 `docker.tatalvpai.vip`；DNS 为指向
`minimaxflora.github.io` 的 CNAME，并强制 HTTPS。
