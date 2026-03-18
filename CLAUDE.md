# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

zgenera runs Symbolics Genera (the 1980s Lisp Machine OS) on modern Linux via QEMU. It wraps the **qemu-opengenera** project, which provisions an Ubuntu 18.04 VM containing the VLM (Virtual Lisp Machine) emulator and Genera 8.5 world files.

## Architecture

The setup is layered: **Host → QEMU VM → VNC → VLM → Genera OS**

- `qemu-opengenera/` — cloned from github.com/li-yiyang/qemu-opengenera
  - `Makefile` — orchestrates download, ISO creation, and QEMU launch
  - `provision.sh` — runs inside the VM via cloud-init; installs NFS, VNC, networking, and the VLM
  - `provisioning/` — config files copied into the VM (`.VLM`, NFS exports, inetd, VNC, run/stop scripts)
  - `snap4/` — VLM binary (`genera`), world file (`Genera-8-5.vlod`), debugger
  - `img/genera.img` — the QEMU disk image (Ubuntu 18.04 + Genera, ~2.5GB)
  - `img/cidata.iso` — cloud-init ISO with provisioning scripts and artifacts

## Commands

```bash
# First-time build (downloads ~500MB, provisions VM):
cd qemu-opengenera && make qemu-install

# Normal run (after initial provisioning):
cd qemu-opengenera && make run

# Connect via VNC:
# vnc://localhost:5902  password: genera

# SSH into the VM:
ssh -p 2333 ubuntu@localhost
```

## Genera First-Boot Setup

After connecting via VNC:
1. `login Lisp-Machine`
2. `define site <SiteName>`
3. Set "Namespace Server Name" → `genera`, "Unix Host Name" → `genera-host`
4. Press `<End>` to accept
5. `:reset network`

## Key Details

- **Ports**: SSH=2333, VNC=5902
- **VLM config**: `provisioning/dotVLM` — network is `tap0:INTERNET|10.0.0.2`, 2GB virtual memory
- **Save World does not work** — use QEMU snapshots instead
- **VNC window manager**: ratpoison — `C-t 0` xterm, `C-t 1` snap4 console, `C-t 2` cold boot, `C-t 3` Genera main screen
- **Genera apps**: `F1`+`D` Document Examiner, `F1`+`E` Zmacs editor, `F1`+`L` Lisp listener, `F1`+`I` Inspector
- **Keyboard**: Left Alt=Meta, Right Alt=Super, F1=Select, F6=Abort, F12=Help, Delete=Rubout
