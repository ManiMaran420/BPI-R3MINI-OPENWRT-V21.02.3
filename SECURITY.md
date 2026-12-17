# Security policy

This OpenWrt 21.02 tree is a historical hardware reference, not a supported production router release. Even with targeted fixes, inherited components and third-party feeds are obsolete. See https://openwrt.org/docs/guide-user/security/secure.access and migrate to a supported OpenWrt/ImmortalWrt base.

Do not expose management interfaces to WAN, configure unique credentials on first boot, and do not publish configuration backups, keys, subscription URLs or modem data. Report security issues privately to the owner via GitHub private vulnerability reporting if available.

The enabled SSR Plus subscription/list updater requires HTTPS and verified certificates, including redirects. HTTP-only sources intentionally stop working; change to trusted HTTPS sources rather than disabling verification. Remaining optional inherited feeds have not been comprehensively patched.
