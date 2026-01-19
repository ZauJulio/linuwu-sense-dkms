# Linuwu-Sense DKMS Package

This is an Arch Linux DKMS package for the Linuwu-Sense driver (Acer WMI Extras).
It is designed to work with **any** installed kernel (Standard, LTS, CachyOS, etc.) and automatically detects if the kernel was built with GCC or Clang (LLVM).

## Features

- **Universal Kernel Support**: Installs the module for all kernels found in `/usr/lib/modules/`.
- **Compiler Detection**: Automatically detects if a kernel was built with Clang and enables `LLVM=1` for the build.
- **Automated Hooks**: `linuwu-sense.hook` triggers on any kernel update (`/usr/lib/modules/*/vmlinuz`) to ensure the module is rebuilt.
- **Helper Scripts**:
  - `linuwu-sense-setup.sh`: Manually runs the detection and install process for all kernels.
  - `linuwu-sense-check.sh`: Verifies if the module is loaded and installed correctly.

## Installation

### Build and Install

```bash
makepkg -si
```

This will:
1. Download the source.
2. Install the DKMS module.
3. Trigger the setup script to build for your current kernels immediately.

## Verification

After installation, you can verify the status:

```bash
linuwu-sense-check.sh
```

## Manual Trigger

If you add a new kernel or need to force a rebuild:

```bash
sudo linuwu-sense-setup.sh
```

## Credits

Driver Source: [Linuwu-Sense](https://github.com/0x7375646F/Linuwu-Sense)
Package Maintainer: ZauJulio
