# u-boot-rockchip

This package provides U-Boot binaries for Rockchip devices.

Source code is available on GitHub but packaged on [Launchpad](https://launchpad.net/~jjriek/+archive/ubuntu/rockchip).

## Building

To compile for all boards:
```bash
dpkg-buildpackage -a arm64 -b -us 
```

To compile for a specific board:
```
dpkg-source --before-build .
dpkg-buildpackage -a arm64 -us -d -T orangepi-5b-rk3588s 
dpkg-source --after-build .
```

### Pbuilder


First, you need to set up pbuilder, a tool that creates a clean, minimal environment for the build. This ensures that the build will work everywhere and that it's not dependent on something unusual in your own environment.

Install the following packages on your host system to setup pbuilder:

```bash
# Update package list
sudo apt-get update

# Upgrade packages
sudo apt-get upgrade -y

# Install build dependencies
sudo apt-get install -y pbuilder binfmt-support qemu-user-static qemu-system-arm
```

### 
Building the package is quite easy. Change your working directory to the root of the source tree and type the following commands:

```bash
# Create orig tarball
./debian/rules orig

# Build source package
dpkg-source -b .

# Create base tarball env for pbuilder
sudo pbuilder create --architecture arm64 --distribution "$(dpkg-parsechangelog -S Distribution)" --mirror http://ports.ubuntu.com/ubuntu-ports

# Build using the base tarball env and source package
sudo pbuilder build --architecture arm64 --distribution "$(dpkg-parsechangelog -S Distribution)" --buildresult ../out --debbuildopts "-a arm64" ../u-boot-rockchip_$(dpkg-parsechangelog -S Version).dsc

```
