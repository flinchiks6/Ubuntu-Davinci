# Ubuntu-Davinci

Ubuntu 24.04 ARM64 desktop for Xiaomi Mi 9T (davinci / Snapdragon 730), based on the community mainline Linux port.

## Goal

Provide a separate Hyprland-based desktop variant with touch-oriented defaults while preserving the upstream device kernel, boot chain, firmware, and hardware support.

## Status

Project initialization only. Hyprland integration and on-device validation are not complete. A successful generic root filesystem build or QEMU boot does not prove that the compositor, GPU acceleration, touchscreen gestures, audio, or suspend work on the phone.

## Safety

No flashing is performed by CI. Do not install images until they have been independently validated and you have a complete backup. The upstream installation procedure warns that installing Ubuntu erases Android user data.

## Upstream

- https://github.com/SheroAbi/mi9t-mainline-linux
