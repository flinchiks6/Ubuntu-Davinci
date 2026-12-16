<!--
  Ubuntu Davinci
  Project documentation
-->

<div align="center">

# Ubuntu Davinci

### Ubuntu 24.04 LTS for Xiaomi Mi 9T

**A mainline Linux desktop bring-up for the Xiaomi Mi 9T — codename `davinci`.**

<br/>

[![Device](https://img.shields.io/badge/device-Xiaomi%20Mi%209T-333333?style=for-the-badge&logo=xiaomi&logoColor=white)](https://github.com/SheroAbi/mi9t-mainline-linux)
[![Architecture](https://img.shields.io/badge/architecture-ARM64-orange?style=for-the-badge)](#)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Kernel](https://img.shields.io/badge/kernel-7.1.0--sm7150fix-6f42c1?style=for-the-badge)](https://github.com/flinchiks6/Ubuntu-Davinci/releases)

<br/>

[**Project website**](https://flinchiks6.github.io/ubuntu-davinci-site/) ·
[**Kernel releases**](https://github.com/flinchiks6/Ubuntu-Davinci/releases) ·
[**Installer**](https://github.com/flinchiks6/ubuntu-davinci-test)

</div>

---

## Overview

Ubuntu Davinci is a community project bringing a full ARM64 Ubuntu desktop environment to the **Xiaomi Mi 9T (davinci)**, powered by the Qualcomm Snapdragon 730.

The project builds on the mainline Linux work for the device and packages the kernel and Ubuntu userspace into images that can be installed on the phone.

> This is an experimental device port. Hardware support and day-to-day reliability may differ from a conventional desktop or officially supported mobile device.

## Project status

| Component | Status |
|:--|:--|
| Ubuntu 24.04 ARM64 userspace | Available |
| GNOME desktop image | Booted on device |
| Mainline-based device kernel | Built and packaged |
| Automated image build | GitHub Actions |
| Automated kernel release | GitHub Releases |
| Full image published as a Release asset | Not currently configured |

The GNOME image build currently uploads its output as a GitHub Actions artifact. Artifacts are temporary and expire after **7 days**. The Releases page currently contains the separately packaged kernel build; it should not be mistaken for a complete installable Ubuntu image.

## Downloads

<div align="center">

[![Kernel releases](https://img.shields.io/badge/Download-Kernel%20releases-6f42c1?style=for-the-badge&logo=github)](https://github.com/flinchiks6/Ubuntu-Davinci/releases)
[![Builds](https://img.shields.io/badge/View-GNOME%20builds- E95420?style=for-the-badge&logo=github)](https://github.com/flinchiks6/Ubuntu-Davinci/actions/workflows/build-gnome.yml)

</div>

- **Kernel package:** available from [GitHub Releases](https://github.com/flinchiks6/Ubuntu-Davinci/releases).
- **Full GNOME image:** currently available from the successful [Build Ubuntu GNOME workflow](https://github.com/flinchiks6/Ubuntu-Davinci/actions/workflows/build-gnome.yml), under its Artifacts section.
- **Installer application:** see the [Ubuntu Davinci Installer releases](https://github.com/flinchiks6/ubuntu-davinci-test/releases).

Do not use an expired or incomplete build artifact as installation media.

## Device information

| Property | Value |
|:--|:--|
| Device | Xiaomi Mi 9T |
| Codename | `davinci` |
| SoC | Qualcomm Snapdragon 730 |
| CPU architecture | ARM64 |
| Ubuntu userspace | Ubuntu 24.04 LTS |
| Desktop | GNOME |
| Kernel build | `7.1.0-sm7150fix` |

## Build pipeline

The project uses GitHub Actions to keep the kernel and root filesystem image builds separate.

1. **Build the kernel** — the kernel workflow compiles the device kernel and publishes a versioned kernel package.
2. **Build the GNOME image** — start the GNOME workflow manually and provide the tag of a successful kernel release.
3. **Verify the output** — the workflow checks the kernel package checksum before using it to build the Ubuntu image.
4. **Download the image** — after a successful run, download the `ubuntu-gnome-davinci` artifact from the workflow run page.

### Building the GNOME image

1. Open [Actions → Build Ubuntu GNOME for Xiaomi Mi 9T](https://github.com/flinchiks6/Ubuntu-Davinci/actions/workflows/build-gnome.yml).
2. Select **Run workflow**.
3. Enter the tag of a kernel release in the `kernel_tag` field (for example, `davinci-kernel-...`).
4. Start the workflow and wait for it to finish successfully.
5. Download the `ubuntu-gnome-davinci` artifact from the completed run.

The workflow requires an `IMAGE_PASSWORD` repository Actions secret. Configure it under **Settings → Secrets and variables → Actions**. The secret is used during image creation; never put its value in source files, commits, issues, or chat messages.

## Installation

Installation is intended for the **Xiaomi Mi 9T (davinci)** with an unlocked bootloader and a compatible build.

The known-good partition mapping for this device setup is:

| Image | Fastboot partition |
|:--|:--|
| `uboot.img` | `boot` |
| `esp.img` | `cache` |
| `rootfs.img` | `userdata` |

The `esp.img` file is written to the device's `cache` partition in this layout. There is no separate `esp` partition in the verified mapping.

For a guided installation, see the [Ubuntu Davinci Installer](https://github.com/flinchiks6/ubuntu-davinci-test). Read its instructions and the notes supplied with the exact image build before proceeding.

## Important safety notes

- **Back up your data.** Installing this system can erase Android data and existing partitions.
- Use images built specifically for **davinci**. Do not flash them to another Xiaomi model.
- Verify downloaded files with the provided `SHA256SUMS` file when one is included.
- Keep the bootloader unlocked and follow the installation instructions for the exact build.
- A successful CI build does not guarantee that every hardware feature works correctly.
- This project is community-developed and is not an official Xiaomi or Canonical product.

## Upstream

This project is based on the community mainline Linux port:

- [SheroAbi/mi9t-mainline-linux](https://github.com/SheroAbi/mi9t-mainline-linux)
- Pinned source revision: `3c7f1c33cef24511f25cdcde338e4f7800cf60ea`

Kernel builds use the `sm7150-mainline/linux` source tree, pinned in the build workflow.

## Project links

| Resource | Link |
|:--|:--|
| Project website | [ubuntu-davinci-site](https://flinchiks6.github.io/ubuntu-davinci-site/) |
| Firmware repository | [Ubuntu-Davinci](https://github.com/flinchiks6/Ubuntu-Davinci) |
| Kernel releases | [GitHub Releases](https://github.com/flinchiks6/Ubuntu-Davinci/releases) |
| GNOME image workflow | [GitHub Actions](https://github.com/flinchiks6/Ubuntu-Davinci/actions/workflows/build-gnome.yml) |
| Desktop installer | [ubuntu-davinci-test](https://github.com/flinchiks6/ubuntu-davinci-test) |
| Installer downloads | [Installer Releases](https://github.com/flinchiks6/ubuntu-davinci-test/releases) |
| Upstream device port | [mi9t-mainline-linux](https://github.com/SheroAbi/mi9t-mainline-linux) |

---

<div align="center">

**Ubuntu Davinci** · An independent community project for Xiaomi Mi 9T

*Built with curiosity, Linux, and a little patience.*

</div>
