Older edutainment content from the mid-90s through early-2000s will run most accurately in their natural habitat. We can provide that with a virtual machine.

## Setup

### Prerequisites

This guide assumes you have licenses and installation media for both Windows XP and the content you wish to run.

### Host dependencies

To get the best performance, first ensure that virtualization is enabled in your BIOS settings. Look for an option named either VT-x or AMD-V, and once booted, you'll know if it's set up by running `kvm-ok`:

```
$ kvm-ok
INFO: /dev/kvm exists
KVM acceleration can be used
```

Then install QEMU with `sudo apt install qemu-system`.

### Guest installation

Generally speaking, follow [Computernewb's guide for installing Windows XP in QEMU](https://computernewb.com/wiki/QEMU/Guests/Windows_XP), but with the following in mind:

* If the child PC does not support KVM, disable it by removing `-accel kvm`. If this is the case, you may want to install the content on a different Linux PC that supports KVM first and then copy the VM back to the child PC afterwards.
* Add the AC97 virtual sound device for out-of-the-box support with `-audio pa,model=ac97`.
* I *highly* recommend disabling networking if your content doesn't require it as Windows XP is out of date and very insecure. Just remove `-nic user,model=virtio` from the QEMU command lines.
* 32-bit Windows uses local, not UTC, time in the hardware clock. Add `-rtc base=localtime` so that the time is correct.
* During installation, if you have a volume license key, you should use that to avoid Windows eventually nagging you about activation.

I'd recommend copying the VM once Windows is fully installed for reuse when setting up other content.

### Guest application installation

TODO: installation via ISO, how to make one if needed

### Guest application hardening

TODO: boot script

```bash
#!/usr/bin/env bash

qemu-system-i386 -M q35,usb=on,acpi=on,hpet=off -global q35-pcihost.x-pci-hole64-fix=false -m 4G -cpu host -accel kvm -drive if=virtio,file=winxp.qcow2 -device usb-tablet -device VGA,vgamem_mb=64 -monitor stdio -rtc base=localtime -audio pa,model=ac97 -display gtk,show-menubar=off -cdrom CF-3rdGrade.iso
```

TODO: cmdlet, including screenshots

```cmd
cd "C:\Program Files\DK Multimedia\ClueFinders Years 3 & 4 Adventures"
start /wait 3rdadv32.exe
shutdown /s /t 0
```

## Configuration

## Child-friendly content examples
