![PeacockProject header](profile/header.png)

# PeacockProject

We build open software for phones.

We do this because we can. Our goal is to provide clean tools, recovery
options, and a Linux system you can actually use.

We care about control, repair, and learning by doing. If you like testing on
real hardware, digging into boot chains, and making broken things work again,
you are in the right place.

## How it fits together

PeacockOS is the **base layer**. It owns the root filesystem (`LABEL=ROOT`),
the kernel, firmware, init (`peacock-init`, PID 1), the persistent `/apps`,
`/compat`, and `/data` trees, and base configuration under `/etc/peacock`.
A conventional distro
(Arch, Debian, Alpine, Fedora, Void, Kali, openSUSE, …) is installed as a
**flavor** under `/flavors/<flavor>` and entered as a namespaced guest by
`peacock-init`. The base provides the boot chain and supervision; the flavor
provides the service manager, desktop, and distro userland.

## What lives here

- `Peacock` — the CLI and builder GUI for compiling ports and assembling the
  base, flavor, disk image, and `boot.img`; the GUI's flash-set path also
  builds the bootloader and PRP recovery artifacts.
- `peacock-ports` — package manifests for the base layer, device ports,
  compat shims, and flavor markers, plus the signed install and first-boot
  OOBE blueprints.
- `feather` — `ftr`, the package manager for the Peacock base layer. Flavors
  keep using their own distro package manager.
- `PRP` — the Peacock Recovery Project: a from-scratch recovery environment
  and the on-device installer that lays down the base, the device package,
  and the selected flavor.
- `MinKernel` — `mk`, a MediaTek chainloader inspired by lk2nd that
  chainloads Linux from extlinux.
- `lk2nd_peacock` — our Qualcomm lk2nd fork. Beyond the boot menu and logo,
  it adds partition probing for the nested Peacock layout, extlinux and A/B
  boot fixes, and device-tree support.
- `peacock-mkinitfs` — the standalone initramfs builder used by Peacock.

## Why we do this

Devices are shackled by what their vendor thinks you should be doing with
them. We try to open a path for you to really get in the driver's seat. Good
hardware still deserves good software.

## Join in

Issues and patches are welcome. Keep your eyes peeled — we still need to make
the code less stupid (no guarantees on that part).
