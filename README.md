# OpenWrt Docker

[![Build Packages](https://github.com/MinimaxFlora/openwrt_docker/actions/workflows/build-packages.yml/badge.svg?branch=master)](https://github.com/MinimaxFlora/openwrt_docker/actions/workflows/build-packages.yml)

[Software Source](https://docker.tatalvpai.vip/) · [中文说明](README_ZH.md)

`openwrt_docker` is a signed package feed that builds the Docker stack for OpenWrt and ImmortalWrt
with the exact-release official SDKs, for OpenWrt 24.10 (opkg) and 25.12 (apk) across
`x86_64`, `aarch64_generic` and `aarch64_cortex-a53`.

## Packages

| Package | Description |
|---|---|
| `dockerd` | Docker daemon |
| `docker` | Docker client |
| `containerd` | Container runtime |
| `runc` | OCI runtime |
| `luci-app-dockerman` | LuCI application for managing Docker, with `luci-i18n-dockerman-zh-cn` |

## Install

### OpenWrt 24.10 — opkg

```sh
# 1. trust the feed key
wget -O /tmp/key-build.pub https://docker.tatalvpai.vip/key-build.pub
opkg-key add /tmp/key-build.pub

# 2. add the feed for your architecture
echo "src/gz docker https://docker.tatalvpai.vip/openwrt-24.10/$(. /etc/openwrt_release ; echo $DISTRIB_ARCH)" \
  >> /etc/opkg/customfeeds.conf

# 3. refresh and install
opkg update
opkg install luci-app-dockerman
```

### OpenWrt 25.12 — apk

```sh
# 1. trust the feed key
wget -O /etc/apk/keys/key-build.pem https://docker.tatalvpai.vip/key-build.pem

# 2. add the feed for your architecture
echo "https://docker.tatalvpai.vip/openwrt-25.12/$(cat /etc/apk/arch)/packages.adb" \
  >> /etc/apk/repositories.d/customfeeds.list

# 3. refresh and install
apk update
apk add luci-app-dockerman
```

Both feeds are signed with the public keys in `.github/keys/`. Dependencies are resolved from the
official OpenWrt feeds, so the device needs network access and working official sources. A reboot
after installing the LuCI package is recommended so the new menu entries load.

## How the feed is produced

The manually dispatched **Build Packages** workflow resolves the latest 24.10.x / 25.12.x point
releases, builds the five packages in digest-pinned official SDK containers for the three
architectures (six builds), signs the indexes and force-pushes the result to the `opkg` branch,
which GitHub Pages serves at [docker.tatalvpai.vip](https://docker.tatalvpai.vip/).

### Published tree (`opkg` branch = site root)

```text
openwrt-24.10/<arch>/   .ipk packages, Packages, Packages.gz, Packages.sig
openwrt-25.12/<arch>/   .apk packages, packages.adb, index.json
key-build.pub           opkg signing public key
key-build.pem           apk signing public key
CNAME                   docker.tatalvpai.vip
```

## Repository secrets and Pages

Signing uses the `OPKG_PRIVATE_KEY` and `APK_PRIVATE_KEY` repository secrets, the same unified
keypair as the other MinimaxFlora feeds. Pages: source branch `opkg`, directory `/`; custom domain
`docker.tatalvpai.vip`; DNS is a CNAME to `minimaxflora.github.io` with HTTPS enforced.
