# 🔐 PassWall2 on OpenWrt 25.x — Installation Guide

> **Step-by-step guide to install PassWall2 on OpenWrt version 25.x.x**  
> 📺 [Watch the full video tutorial on YouTube](https://youtu.be/g9otQTXxuxU)

---

## 📋 Prerequisites

- A router running **OpenWrt 25.x.x**
- SSH access to your router
- A computer connected to the same network
- The `.apk` packages downloaded from the PassWall2 releases page

---

## 🚀 Installation Steps

### Step 1 — Find Your Router IP

On your computer, run:

```bash
ipconfig
```

> Look for the **Default Gateway** — that's your router's IP address (e.g. `192.168.10.1`)

---

### Step 2 — Connect via SSH

```bash
ssh root@192.168.10.1
```

---

### Step 3 — Check Your Architecture

```bash
cat /etc/apk/arch
```

> This tells you which architecture your router uses (e.g. `aarch64`, `x86_64`).  
> You'll need this to download the correct `.apk` files.

---

### Step 4 — Download PassWall2 Packages

Go to the official releases page and download the `.apk` files matching your architecture:

🔗 **[github.com/Openwrt-Passwall/openwrt-passwall2/releases](https://github.com/Openwrt-Passwall/openwrt-passwall2/releases)**

---

### Step 5 — Enable Repositories & Install Dependencies

SSH into your router and run:

```bash
ssh root@192.168.10.1

sed -i 's/# src/src/g' /etc/apk/repositories 2>/dev/null

apk update

apk add --allow-untrusted \
  dnsmasq-full ip-full iptables-nft \
  kmod-nft-tproxy kmod-nft-socket kmod-nft-nat \
  coreutils coreutils-base64 coreutils-nohup \
  curl unzip lua libuci-lua
```

---

### Step 6 — Transfer the PassWall2 `.apk` Files to Router

From your **local machine** (in the directory where you downloaded the `.apk` files):

```bash
scp -O *.apk root@192.168.10.1:/tmp/
```

---

### Step 7 — Install PassWall2 on the Router

SSH back in and install:

```bash
ssh root@192.168.10.1
cd /tmp
apk add --allow-untrusted *.apk
```

---

### Step 8 — Restart Required Services

```bash
/etc/init.d/firewall restart
/etc/init.d/passwall2 restart
/etc/init.d/rpcd restart
/etc/init.d/uhttpd restart
```

✅ **Done! PassWall2 should now be accessible from your router's LuCI web interface.**

---

## 🧭 Quick Reference

| Step | Action | Command |
|------|--------|---------|
| 1 | Find router IP | `ipconfig` |
| 2 | SSH into router | `ssh root@192.168.10.1` |
| 3 | Check CPU arch | `cat /etc/apk/arch` |
| 4 | Enable repos | `sed -i 's/# src/src/g' /etc/apk/repositories` |
| 5 | Install dependencies | `apk add --allow-untrusted ...` |
| 6 | Transfer packages | `scp -O *.apk root@192.168.10.1:/tmp/` |
| 7 | Install PassWall2 | `apk add --allow-untrusted *.apk` |
| 8 | Restart services | `/etc/init.d/passwall2 restart` ... |

---

## ⚠️ Troubleshooting

- **`apk update` fails** — Make sure Step 5 (`sed` command) ran successfully to uncomment repositories.
- **`scp` not working** — Try using `-O` flag (legacy SCP mode) as shown above.
- **LuCI doesn't show PassWall2** — Run `/etc/init.d/rpcd restart` and `/etc/init.d/uhttpd restart` again, then hard-refresh your browser.
- **Wrong `.apk` files** — Double-check your architecture with `cat /etc/apk/arch` and re-download matching packages.

---

## 🔗 Resources

- 📦 [PassWall2 Releases](https://github.com/Openwrt-Passwall/openwrt-passwall2/releases)
- 📺 [Video Tutorial](https://youtu.be/g9otQTXxuxU)
- 🌐 [OpenWrt Official Site](https://openwrt.org)

---

> 💡 *If this guide helped you, consider giving the repo a ⭐ and sharing the video!*
