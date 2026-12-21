<div align="center">
  <a href="https://github.com/VSWSL/Fedora-WSL">
    <img src="https://github.com/VSWSL/Fedora-WSL/blob/main/FedoraWSL-Appx/Assets/StoreLogo.scale-150.png?raw=true" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">Fedora WSL</h3>

  <p align="center">
    This is an unofficial Fedora WSL based on the rootfs of fedora docker images with a few packages installed to make your life easy
    <br />
    <a href="https://github.com/VSWSL/Fedora-WSL#readme"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://apps.microsoft.com/store/detail/fedora-wsl/9NPCP8DRCHSN">Download</a>
    ·
    <a href="https://github.com/VSWSL/Fedora-WSL/issues">Report Bug</a>
    ·
    <a href="https://github.com/VSWSL/Fedora-WSL/issues">Request Feature</a>
  </p>
</div>

<p align="center">
  <a herf="https://github.com/VSWSL/Fedora-WSL/graphs/contributors">
    <img src="https://img.shields.io/github/contributors/VSWSL/Fedora-WSL" />
  </a>
  <a herf="https://github.com/VSWSL/Fedora-WSL/network/members">
    <img src="https://img.shields.io/github/forks/VSWSL/Fedora-WSL" />
  </a>
  <a herf="https://github.com/VSWSL/Fedora-WSL/stargazers">
    <img src="https://img.shields.io/github/stars/VSWSL/Fedora-WSL" />
  </a>
  <a herf="https://github.com/VSWSL/Fedora-WSL/issues">
    <img src="https://img.shields.io/github/issues/VSWSL/Fedora-WSL" />
  </a>
  <a herf="https://github.com/VSWSL/Fedora-WSL/blob/master/LICENSE.md">
    <img src="https://img.shields.io/github/license/VSWSL/Fedora-WSL" />
  </a>
</p>

![image](https://user-images.githubusercontent.com/52851879/211003617-2df2e292-a6a0-48d1-8842-2d59eb387248.png)


## Installation

- Make sure WSL is enabled in you system - https://learn.microsoft.com/en-us/windows/wsl/install

- You can install Fedora WSL from [Microsoft Store](https://apps.microsoft.com/store/detail/fedora-wsl/9NPCP8DRCHSN) ***OR*** if you don't want to use Microsoft Store then download the latest msix package from [Release Page](https://github.com/VSWSL/Fedora-WSL/releases/latest)

***Note*** - to install manually from the msix package you need to install the .cer file first to the "Trusted Root Certificate Store" of the "local machine"

- After installation is complete from microsoft store or manual install when you open the app you will be presented with a screen to create a user account go ahead with it and complete the account creation to finish installation

![image](https://user-images.githubusercontent.com/52851879/211003117-5ce50ea6-4598-4bdf-8314-c9de65a9947b.png)

***Note*** - The password entering feild does not display your password but it still records it

## FAQ

### WSL 2 requires an update to its kernel component (0x800701bc)

Run `wsl --update` in PowerShell, then start the app again.

### Running programs for other CPU architectures

Install `qemu-user-binfmt`, then run `wsl --shutdown` in PowerShell and start Fedora again. Installations made with a version before 45 also need these lines in `/etc/wsl.conf`:

```ini
[boot]
command = "shopt -s nullglob; for f in /usr/lib/binfmt.d/*.conf; do cat $f > /proc/sys/fs/binfmt_misc/register; done"
```

### Using systemd

systemd is off by default. To turn it on, replace the contents of `/etc/wsl.conf` with these lines, then run `wsl --shutdown` in PowerShell. It needs WSL 2.5.1 or newer:

```ini
[boot]
systemd=true
```

Installations made with a version before 45 also need the units that get in the way of WSL turned off first:

```sh
sudo systemctl mask NetworkManager.service systemd-networkd.service systemd-resolved.service tmp.mount
```

### Graphical apps do not use the GPU

If `glxinfo -B` (from `glx-utils`) shows llvmpipe, update Fedora and ask for the WSL driver:

```sh
sudo dnf install mesa-dri-drivers
export GALLIUM_DRIVER=d3d12
```

### "error loading dictionary" when setting a password

The password is still set. To get rid of the message, run `sudo dnf install cracklib-dicts`.

## Build

### Prerequisites

- Visual Studio 2022 with the "Desktop development with C++" and "Universal Windows Platform development" workloads. Visual Studio 2026 does not work, because it lacks the v143 tools for UWP
- Python

### Getting Started

- Fork and clone your fork of the Project

- Generate a test certificate:

  - In Visual Studio, open FedoraWSL-Appx/MyDistro.appxmanifest
  - Select the Packaging tab
  - Select "Choose Certificate"
  - Click the Configure Certificate drop-down and select Create test certificate.

- Download `rootfs.amd64.tar.gz` from the [rootfs releases](https://github.com/VSWSL/Fedora-WSL-RootFS/releases/latest), copy it into the x64 folder at the root of the project and rename it to rootfs.tar.gz

- Then open a terminal window in the root of the project and type in the command

```sh
python build.py --target=build --config=debug --platform=x64
```

https://user-images.githubusercontent.com/52851879/211007722-3743c1a9-62a4-474c-b1be-f31c2ec4e25a.mov

### Root FS

- The main Root FS file this app is based on is at - https://github.com/VSWSL/Fedora-WSL-RootFS

- It is based on Fedora Docker Image with few tweaks and pre-installed dependencies
