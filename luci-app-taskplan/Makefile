#
# Copyright 2019-2026 sirpdboy 
#
# This is free software, licensed under the Apache License, Version 2.0 .
#


include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-taskplan
PKG_VERSION:=3.0.0
PKG_RELEASE:=20261215


PKG_LICENSE:=GPL-2.0
PKG_MAINTAINER:=sirpdboy

LUCI_PKGARCH:=all

define Package/luci-app-taskplan
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=LuCI Support for Task Plan
  PKGARCH:=all
  DEPENDS:=+rpcd +luci-base +bash
endef

define Package/luci-app-taskplan/description
  Scheduled tasks and startup tasks management.
  Includes restart, shutdown, network restart, memory release,
  system cleaning, and custom scripts.
endef

define Build/Compile
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/taskplan
endef

# FIX: 源码脚本在 git 中均为 100644（无可执行位），luci.mk 的 root/ 安装会
# 原样保留权限，导致 rpcd 无法注册 luci.taskplan、init.d 无法执行。
# 用 postinst 在安装阶段强制补齐可执行权限并重启 rpcd（升级时也会执行，
# 不像 uci-defaults 只在首次刷机运行一次）。
define Package/$(PKG_NAME)/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] && exit 0
chmod +x /usr/libexec/rpcd/luci.taskplan \
         /etc/init.d/taskplan \
         /etc/taskplan/taskplanrun \
         /usr/bin/taskplanhandler \
         /etc/uci-defaults/luci-taskplan 2>/dev/null
/etc/init.d/rpcd restart >/dev/null 2>&1
exit 0
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature

