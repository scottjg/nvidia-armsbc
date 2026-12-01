# NVIDIA Open Kernel Modules with armsbc Patches

Build DKMS packages for NVIDIA GPUs on ARM platforms like the RK3588 that lack DMA cache coherency.

## Patches

This project applies patches from [scottjg/open-gpu-kernel-modules](https://github.com/scottjg/open-gpu-kernel-modules) to the official NVIDIA open kernel modules. These patches are written originally by [@mariobalanica](https://github.com/mariobalanica). I have been updating them for the latest drivers and packaging them for easy installation. These packages are meant to replace the Fedora and Ubuntu system packages (not the mainline drivers from NVIDIA).

My goal with these packages was to provide a relatively simple way to setup an AI inference server with a low-cost ARM single board computer, and a spare graphics card I had lying around. That said, these drivers have been known work for actual gaming with a 3d accelerated desktop on RK3588 and RPi5 platforms. I have shown [some benchmarks here](https://scottjg.com/posts/2026-01-08-crappy-computer-showdown/). I was inspired by [@geerlingguy's blog post](https://www.jeffgeerling.com/blog/2025/nvidia-graphics-cards-work-on-pi-5-and-rockchip) on the subject.

## Requirements

- **Ubuntu** 24.04, 26.04, 26.10 (`.deb` with DKMS)
- **Fedora** 43, 44, 45, rawhide (`.rpm` with akmod)

Note that on an RK3588 platform (like the Orange Pi 5 Plus), these packages were tested using a kernel with a 4k page size. The default devicetree memory maps on these platforms are not compatible out of the box with these drivers. It is recommended you boot with a [UEFI EDK2 firmware](https://github.com/edk2-porting/edk2-rk3588) that was ported to these platforms, which has been configured with an updated device tree, and is capable of booting mainline ARM linux distributions.

## Installation

### Ubuntu

```bash
# Import signing key
sudo apt update
sudo apt install -y curl
curl -fsSL https://pkg.scottjg.com/nvidia-armsbc/signing-key.asc | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-armsbc.gpg

# Add repository
echo "deb [signed-by=/usr/share/keyrings/nvidia-armsbc.gpg] https://pkg.scottjg.com/nvidia-armsbc/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/nvidia-armsbc.list
sudo apt update

# First, find the latest available driver major version:
NVIDIA_VERSION=$(apt-cache search nvidia-dkms | grep -oP 'nvidia-dkms-\K[0-9]+(?=-open)' | sort -n | tail -1)
echo "Latest NVIDIA driver version: $NVIDIA_VERSION"

# if you're on a raspberry pi kernel, install the raspi kernel headers
uname -r |egrep -q 'raspi$' && sudo apt install linux-headers-raspi

# Install this kernel driver
sudo apt install -y nvidia-dkms-${NVIDIA_VERSION}-open-armsbc

# Install NVIDIA userspace (from Ubuntu repos)
sudo apt install -y nvidia-headless-${NVIDIA_VERSION}-open nvidia-utils-${NVIDIA_VERSION}

# If you want the desktop to work, install the desktop video drivers
sudo apt install -y nvidia-driver-${NVIDIA_VERSION}-open-armsbc
```

### Fedora

```bash
# Setup RPMFusion (we replace the drivers, but not the other dependencies)
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

# Import signing key
sudo rpm --import https://pkg.scottjg.com/nvidia-armsbc/signing-key.asc

# Add repository
sudo tee /etc/yum.repos.d/nvidia-armsbc.repo << 'EOF'
[nvidia-armsbc]
name=NVIDIA ARM SBC Drivers
baseurl=https://pkg.scottjg.com/nvidia-armsbc/fedora/$releasever/aarch64/os/
enabled=1
gpgcheck=1
gpgkey=https://pkg.scottjg.com/nvidia-armsbc/signing-key.asc
EOF

# Install the kernel drivers
sudo dnf install akmod-nvidia-armsbc

# Install NVIDIA userspace (from RPM Fusion)
sudo dnf install xorg-x11-drv-nvidia-cuda
```

### Local Build (requires Docker)

```bash
# Build for your preferred distro
./build.sh ubuntu
./build.sh fedora

# Build all
./build.sh all

# Specify NVIDIA driver version
./build.sh --nvidia-version 580.95.05 ubuntu
```

Packages are output to `./output/`.

## License

The build scripts in this repository are MIT licensed.
The NVIDIA kernel modules are subject to NVIDIA's license terms.
