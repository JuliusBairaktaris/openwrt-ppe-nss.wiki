# Installing and Upgrading

Get the image from [ppenss.github.io](https://ppenss.github.io/). There is
no factory image: install stock OpenWrt first, then flash the sysupgrade
image in LuCI (System → Backup / Flash Firmware) or with `sysupgrade -n`.

After a fresh install:

- Wi-Fi is off and has no key. Connect by cable and set it up under
  Network → Wireless.
- SSH is OpenSSH, and LuCI redirects to HTTPS.
- Hardware flow offloading and the NSS Wi-Fi offload are on.

## Upgrading

System → Firmware update in LuCI, or `ppe-update update`. It keeps the
settings and reinstalls the packages you added. A plain sysupgrade that
keeps settings works too.

Kernel modules come from the release's own feed:
`apk update && apk add kmod-<name>`. Modules from the official OpenWrt
feeds do not load on these images.

Coming from an `edma-nss` image: see [[Migrating from edma-nss]].
