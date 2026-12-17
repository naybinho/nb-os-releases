# NB-OS — Private Cloud & NAS OS (Official Releases)

**NB-OS** is a proprietary, **closed-source freeware** NAS operating system designed for physical servers and virtual machines (hybrid UEFI + BIOS, based on Ubuntu Server 24.04 LTS), featuring an exclusive Desktop OS Web UI, Storage Manager (RAID / BTRFS / ZFS / SMART / SMB / NFS), File Manager, Docker App Store, and 1-click OTA updates.

> **License**: NB-OS is **free to download and use** for personal and commercial servers, **not open source**. See [LICENSE](LICENSE) for full terms.

---

## Download Latest Bootable ISO

Go to **[Releases](https://github.com/naybinho/nb-os-releases/releases/latest)** and download:
- All `nbos-*-amd64.iso.part*` files *(split into <= 1.77 GiB parts due to GitHub's 2 GiB per-file limit)*
- `nbos-*-amd64.iso.sha256`
- `montar-iso.ps1` *(Windows)* or `montar-iso.sh` *(Linux / macOS)*

### Reassemble & Verify ISO
Place all downloaded files in the same folder and run:

- **Windows (PowerShell)**:
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\montar-iso.ps1
  ```
- **Linux / macOS**:
  ```bash
  bash ./montar-iso.sh
  ```

Then flash the resulting `nbos-*-amd64.iso` to a USB drive (**Rufus in DD mode**, **BalenaEtcher**, or `dd`) or attach it directly as a virtual CD/DVD in **Proxmox VE**, **VMware**, **VirtualBox**, **Hyper-V**, or **QEMU/KVM**.

---

## System Updates (OTA)
Already installed NB-OS servers automatically check this release channel and update with **1 click** from **Settings → Updates** (**Configurações → Atualizações**).
