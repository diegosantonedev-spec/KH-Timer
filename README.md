# KH TIMER™ - KINGDOM HALL TIMER

**OFFICIAL VERSION 3.2.5**  

---

## Description

KH Timer™ is an advanced software for managing time and activities during meetings and assemblies in Kingdom Halls.


## System Requirements

- ☕ **Java 17** installed  
- 🪟 **Compatible with**: Windows 10 and 11 (32/64 bit)  
- 💾 **RAM**: at least 4GB  
- 🗂️ **Disk Space**: 45MB free  

---

## ⚠️ Important Note

If you plan to use **projection on a second screen**, it is **strongly recommended** to use a **graphics card and CPU capable of handling multiple monitors**, especially in setups where a **single computer must manage up to 6 monitors simultaneously** during meetings.  

---

## 📥 Download

You can download the latest version of KH Timer here:  
🔗 [Download KHT_3.2.5_setup.exe](https://github.com/diegosantonedev-spec/KH-Timer/releases/download/3.3.1.0/KHT_setup_3.3.1.0.exe)  

> If the link does not work, please visit the [Releases](https://github.com/diegosantonedev-spec/KH-Timer/releases) page directly.  

---

## What's New in 3.3.1.0

### 🆕 New Features
- Introduced `.khtimerschemas`, a proprietary ZIP-based file format for importing and exporting custom schemas directly between computers.
- Added double-click file association support for `.khtimerschemas`: KH Timer automatically launches and prompts for confirmation to import the file(s).
- Redesigned the web UI of the remote server interface.
- Redesigned the Top Bar with more settings and network information, plus a more responsive layout.
- Redesigned the program selection section, giving greater prominence to importing the exact program via API while reducing reliance on the standard program.
- Updated the startup/splash screen.
- Introduced **sleepy-updates**: background software updates designed to avoid interrupting the Timer operator.
- Changed versioning scheme from `X.X.X` to `X.X.X.X`.

### 🟢 Fixes
- Updated a Wrapped feature that prevented the previous year from being displayed correctly.
- Fixed an issue that prevented live emergency notifications from appearing.
- Permanently removed built-in Assembly and Convention programs, as custom schemas can now be created directly within the software.
- Fixed an XSS vulnerability in the HTML of the online timer server.
- Fixed a CSV Formula Injection vulnerability in the final times summary export.
- Added automatic Windows folder migration on first launch for improved reliability and security.
- Updated the behavior of the Status Label (the green/red indicator in the bottom-right corner), fixing reliability issues and removing unnecessary redundancy.
- Fixed a bug where custom messages were not displayed in the preview and on the remote server while a song was playing.
- Removed the startup GIF.
- Minor bug fixes.

---

## Updates

Updates will be published on the official GitHub repository:  
👉 [https://github.com/diegosantonedev-spec/KH-Timer](https://github.com/diegosantonedev-spec/KH-Timer)  

---

To report bugs or request improvements, please write to this email: **khtsoftware@gmail.com**  
> *Developed and tested by Diego Santone and Donato Perrone.*

---

**Legal Notices:**
* 📜 [Software License (LICENSE.md)](./LICENSE.md)
* 🔏 [Trademark & Branding Guidelines (BRANDING/TRADEMARK.md)](./BRANDING/TRADEMARK.md)
