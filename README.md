# Ubuntu-Davinci

Ubuntu 24.04 ARM64 desktop for Xiaomi Mi 9T (davinci / Snapdragon 730), based on the community mainline Linux port.

## Goal

Add KDE Plasma Desktop as an optional desktop session while preserving the existing GNOME desktop as the default and fallback environment.

## Safety principles

- Keep the upstream device kernel, boot chain, firmware, and hardware configuration unchanged.
- Do not remove GNOME, GDM, or its existing session configuration.
- Add KDE Plasma in a separate session; retain a way to boot into GNOME if Plasma fails.
- Validate package availability and root filesystem configuration before attempting a full phone image build.
- CI must never flash or install anything onto a phone.

## Validation status

Project setup only. KDE Plasma integration, image build, and on-device testing are not complete. A generic QEMU boot or package check cannot prove that the phone's GPU acceleration, touchscreen, audio, suspend, or other hardware works.

## Upstream

- https://github.com/SheroAbi/mi9t-mainline-linux

Do not install images until they have been independently validated and a complete backup and recovery path are available. The upstream installation procedure warns that installing Ubuntu erases Android user data.
