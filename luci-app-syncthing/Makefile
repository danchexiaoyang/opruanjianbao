include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-syncthing
PKG_VERSION:=1.0
PKG_RELEASE:=3

LUCI_TITLE:=LuCI support for Syncthing
LUCI_PKGARCH:=all
LUCI_DEPENDS:=+syncthing

include $(TOPDIR)/feeds/luci/luci.mk

define Package/$(PKG_NAME)/conffiles
/etc/config/syncthing
endef

# call BuildPackage - OpenWrt buildroot signature