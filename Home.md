# u-boot-rockchip

This package provides U-Boot binaries for Rockchip devices.

Source code is available on GitHub but packaged on [Launchpad](https://launchpad.net/~jjriek/+archive/ubuntu/rockchip).

## Building

Fetch the orig tarball:
```
./debian/rules orig
```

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
