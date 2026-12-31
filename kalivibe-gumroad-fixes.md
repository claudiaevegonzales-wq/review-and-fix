# Kali-Vibe Gumroad page: copy to paste in

## 1. Title
Kali-Vibe: Boot Kali Linux + Offline AI from a USB Stick (Intel Macs)

## 2. Summary (the box beside the price)
Step-by-step guide + build script. Persistent Kali on a USB stick, with a local AI assistant that works with no internet.

## 3. Description

**Your own security lab on one USB stick: Kali Linux + an AI assistant that runs offline. No cloud. No accounts.**

Plug it in, boot it, and you have a full Kali Linux setup that remembers your work. Your Mac's drive is never changed. When you're done, pull the stick out.

### What you get
- **Beginner guide:** every step in plain English, from a blank USB stick to a booted Kali desktop
- **Build script for macOS:** downloads the official Kali image, checks it, and builds the USB for you. Double-click it and answer 3 prompts
- **Persistence:** your files, tools and settings are still there after a reboot
- **Offline AI assistant:** a local language model on the stick. No internet, no sign-up, no data leaves the machine

### Compatibility (read before buying)
- ✅ **Intel Macs (2012–2020):** supported
- ⚠️ **Intel Macs with a T2 chip (2018–2020):** first turn on "Allow booting from external media" in Startup Security Utility (the guide shows you how). The built-in keyboard, trackpad and Wi-Fi may not work in Kali, so plan on a USB keyboard, mouse and Wi-Fi adapter.
- ❌ **Apple Silicon Macs (M1/M2/M3/M4):** can't boot Kali from USB. Apple doesn't allow it. On these Macs you can still use the stick in a virtual machine (UTM): ⚠️ ONLY KEEP THIS LINE IF THE GUIDE COVERS IT
- Also works on most Windows/Linux PCs: ⚠️ ONLY KEEP THIS LINE IF YOU'VE TESTED IT

### What you need
- A USB 3.0 stick, **32 GB or more** (64 GB+ recommended if you add the AI model). A fast stick makes a big difference.
- Homebrew + `brew install e2fsprogs` (the guide shows you how)
- For the AI step: the free Ollama app on your Mac with one model downloaded
- 8 GB RAM or more on the computer you boot, for the AI assistant
- About 30–45 minutes, mostly download time

### What's in the download (one ZIP)
- `Portable-Kali-AI-USB-Guide.pdf`: the step-by-step guide (Mac, Windows, Linux)
- `kali-build-drive.command`: the macOS build script. It downloads and verifies the official Kali image for you
- `START-HERE.txt`: a quick start
- `icons/`: custom drive icons

### Who it's for
Beginners learning cybersecurity, students, CTF players, and homelab tinkerers.

### Support & refunds
Stuck? Reply to your receipt email and I'll help. If it won't work on your supported Mac, email me within 14 days for a full refund.

---
*For use on your own devices and in labs you're allowed to test. Kali Linux is a trademark of OffSec Services Ltd. This product is an independent guide and is not affiliated with or endorsed by OffSec. Kali itself is free at kali.org. You're paying for the guide, the script and the offline AI setup.*

## 4. Page fixes
- **Cover image:** "ACCESS GRANTED" overlaps "FILE 0x2A // IDENTITY". Move one of them.
- **Cover image:** add "Intel Macs" or a small compatibility badge so Apple Silicon owners don't buy by mistake. This is the #1 refund risk.
- **Add 3 screenshots:** the booted Kali desktop, the script running in Terminal, and the AI answering with Wi-Fi off. Real screenshots build the most trust.
- **⚠️ The wrong file may be uploaded.** Gumroad shows "2 files · YML, ZIP · 2.1 MB", but the real kit is one 5.6 MB ZIP with no YML. Check the Content tab and re-upload the fixed kit.
- **Pick one name:** the kit says "KaliStick — HackWithAI" and the page says "Kali-Vibe". Use the same name on the cover, title, ZIP and PDF.
- **Tags:** kali linux, cybersecurity, ethical hacking, usb boot, mac, offline ai, homelab, ctf
- **Turn on a "Pay what you want" minimum of $17** or a launch discount code. Both help early sales.

## 5. Test results (builder script, Dec 31 2026)

**The original `kali-build-drive.command` fails for every buyer.** It was written for the seller's own machine:
- It reads the ISO, backup and AI files from the seller's own `/Volumes/KaliBackup` drive, which buyers don't have
- It refuses to run without the seller's personal "backup verified" log
- It copies the seller's personal folders (SecOps, tools, wordlists, training, VMs) onto the buyer's stick
- It only accepts drives over **200 GB**, but the listing and START-HERE say 32 GB
- Double-clicking it exits right away with "run me with sudo"
- The PDF says you need a 200 GB drive and a 100 GB persistence partition, which doesn't match START-HERE

**Fixed version** (`kali-build-drive.FIXED.command`, saved next to the original on the Mac and kept out of this public repo):
- Downloads the current Kali live ISO from kali.org and checks it against the official SHA256SUMS
- Works with 32 GB+ drives and sizes persistence automatically (half the free space, max 100 GB)
- Lists the USB drives with their names and sizes, refuses internal or non-USB disks, and makes you type the disk ID to confirm
- Asks for your password on double-click
- AI step is optional: downloads Ollama for Linux and copies one model you've already pulled, checksum-verified
- `KALI_DRY_RUN=1` mode shows every step without erasing anything

**Tests run:**
- `bash -n` syntax check: PASS (Linux + Mac)
- shellcheck: clean (one intentional word-split left in)
- Full dry run with mocked macOS disk tools: PASS (ISO download + checksum, AI model copy, drive pick, partition math for a 64 GB stick = 32 GB persistence + 32 GB KALIDATA)
- Corrupt ISO: caught and deleted. Wrong confirmation: cancels. Bad drive number: stops. Missing model: clear error. All PASS
- A bug the tests caught was fixed (ISO size read wrong off macOS)

**Not tested yet:** a real write to a USB stick and a real boot. These need an **Intel** Mac or PC and a spare stick (the seller's Mac is Apple Silicon, so it can't boot the result). Do one real run before putting the fixed kit on sale.

**To finish the kit:** replace the old script in the ZIP with the fixed one, fix the PDF's 200 GB / 100 GB numbers, and re-upload to Gumroad.
