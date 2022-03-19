## Overview

Drive Badger is developed and periodically retested on [our own hardware](Hardware-compatibility-list).

Additionally, we are sometimes permitted to test it on other hardware. Below you can find logs from such tests.


## Hardware list

### Dell PowerEdge R710 server (2009 model, Xeon E5504, LSI MegaRAID SAS 1078)

Tested in March 2021. Found problems:

- no USB 3.0 ([UASP](Recommended-hardware#uasp-support) on USB 2.0 still worked), this is a [known problem](Hardware-problems-(universal)#problems-with-booting-from-usb-30-port)
- Kingston DataTraveler G3 pen drives (3 different pieces) were not recognized (SanDisk Extreme Portable SSD and PNY Elite Portable SSD were recognized properly on both front and rear USB ports), this is a [known problem](Hardware-problems-(Dell)#kingston-datatraveler-g3g4-pen-drives-are-not-recognized-in-boot-stage-by-dell-poweredge-servers)
- graphical mode didn't work (crashed the whole machine before X finished loading)
- LSI MegaRAID SAS 1078 didn't properly reported SMART for drives - drive serial numbers were not recognized, but it didn't affect the functionality

### MSI Omen GL75 9SC (Core i7-9750H)

Tested in April 2021. Found problems:

- both USB 3.0 ports on the right side work improperly with USB Storage devices under Linux and cannot be used to boot Drive Badger, this is a [known problem](Hardware-problems-(MSI)#drive-badger-works-very-slow-or-doesnt-start-at-all-being-stuck-at)
- in graphical mode, built-in touchpad doesn't work (this is a common issue for MSI laptops)

### HP ProLiant ML110 G7 server with front panel opened by force (without key)

Tested in April 2021. Found problems:

- drives were not spinning, most probably there was no power in the drive cage (effect of breaking in to the case?) - this was probably related to [lots of errors](Hardware-problems-(HP-ProLiant)#my-console-on-hp-proliant-ml110-g7-gets-flooded-with-lots-of-error-messages) referencing very similar device number, as topology visible in `/dev/disk/by-path`
- P410 controller reported itself empty
- however 2 RAID1 devices were visible in `/dev/disk/by-path`, but inaccessible when trying to access them

### Lenovo V14-IIL (Core i5-1035G1)

Tested in April 2021. The only found problem is the one [descibed here](Hardware-problems-(Lenovo)) (V14-IIL is an Ideapad model without Novo Button, without classic boot menu).

### Fit-PC2 by CompuLab (Atom Z530)

Tested in April 2021. Found several problems:

- [no LUKS support](Hardware-problems-(universal)#problems-with-luks-encryption)
- [Intel GMA 950](https://www.techpowerup.com/gpu-specs/gma-950.c3127) has problems supporting WQHD and 4K monitors - HDMI signal is switching off right after loading `gma500` Linux kernel module (after boot, but before asking for LUKS password for persistent partition)

### Sony Vaio PCG-7V1M / VGN-FE48M (Core 2 T5500)

Tested in June 2021. All 3 USB 2.0 ports didn't allow booting from USB device (tried 3 different devices: SanDisk, PNY, Kingston), even when properly configured in BIOS, and the same devices were visible by preinstalled Windows 7.

### MSI Leopard GL75 10SCXR (Core i7-10750H)

Tested in June 2021. Found problems:
- in UEFI boot mode, Kali Linux Live in both 32/64-bit variants is completely skipped during boot, and also not seen in boot menu - booting Drive Badger requires going into UEFI settings and changing boot mode to Legacy (this is a problem, since UEFI settings can be password protected)

### MSI GF63 Thin 10SC (Core i5-10300H)

Tested in September 2021. Found problems exactly as in the above MSI Leopard GL75 10SCXR.

### HP ProLiant Microserver G7 (AMD Turion II Neo N54L)

Tested in December 2021. Found problems:
- several problems with recognizing network interfaces and DHCP on current Linux kernels (solution: install `firmware-linux-nonfree` package, duplicate `eth0` or `enp0s*` entries in `/etc/network/interfaces` file for interface name `enp2s0`)
- specific method of internal drives enumeration on G7 in connection with LUKS-encrypted drives, make Kali Linux in Encrypted Persistent Partition mode to ask for LUKS passwords for these drives first. Kali won't start, until you enter the proper LUKS passwords for all such drives, or disconnect them. You need to reconnect them right after entering LUKS password for your persistent partition, to allow them to be detected when Drive Badger starts.

### Lenovo ThinkPad W530 (Core i7-3740QM)

Tested in March 2022. No problems affecting Drive Badger functionality in any way, however handling of USB NVMe drives (Samsung T7, properly connected to USB 3.0 port using original cables) was noticeably slower than non-NVMe ones.
