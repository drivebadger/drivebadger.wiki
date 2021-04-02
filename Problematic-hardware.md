## Overview

This page describes lists certain hardware models, that we found to be problematic.


## Problems with LUKS encryption

These hardware models don't work with LUKS-encrypted Kali Linux persistent partitions ([see details](LUKS-performance)):

- Acer Aspire One D270
- Dell OptiPlex FX160
- HP ThinClient T5740

**Solution:** use a separate Drive Badger USB drive, with unencrypted persistent partition (32-bit version only, since all these models are 32-bit).


## Problems with 32-bit Kali Linux

Some early-[UEFI](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface) (2013 and older) Dell PowerEdge servers don't work properly with 32-bit version of Kali Linux.

**Solution:** always have both versions of Drive Badger: 32-bit and 64-bit.


## Kali Linux shows black screen instead of booting

This is a very common problem, affecting computers with certain graphics cards: **the whole screen is black** and there is no blue boot menu.

**Solution** is hardware-specific:

- try to disable graphics accelerator card in BIOS settings, switching to integrated graphics card
- try to manipulate available graphics modes available in BIOS
- try to enable Intel VT in BIOS (on some Asus/Gigabyte motherboards)
- if this happens on VirtualBox, check if the VM settings are compatible with Kali (it simply re-add it using settings for Ubuntu)
- check if Ctrl+Alt+F2 keyboard combination works on black screen

Don't forget to restore previous settings after finishing exfiltration.


## Kali Linux shows black frame on top of boot menu, and hangs during boot on Dell hardware

<img src="https://preview.redd.it/nm8ciwu9no941.jpg?width=1024&auto=webp&s=a2de8fab9538a7810f9d9f507242505fcb7db571" width="550">

This error is very commonly confused with the previous one. In this scenario, boot menu is properly displayed - user can even switch between standard view and boot details for each menu entry. However right after trying to boot anything, computer hangs with black frame.

It happens exclusively on 64-bit Dell hardware that supports UEFI.

**Solutions:**

- always have both versions of Drive Badger: 32-bit and 64-bit
- try to enable Legacy boot mode in UEFI configuration (disabling Secure Boot)
- try to combine various boot modes with both 32/64-bit modes - for some hardware models it really helps

Don't forget to restore previous settings after finishing exfiltration.


## Problems with booting from USB 3.0 port

These models don't boot from USB 3.0 port:

- Acer Aspire ES1-131
- Dell PowerEdge T-series, eg. T310 (depending on firmware version)
- Dell PowerEdge R-series made at least before 2012, eg. R710
- Sandy Bridge motherboards with Asmedia 104x USB controllers (or similar, eg. [Asus P8H67-M PRO](https://www.komputronik.pl/product/119637/asus-p8h67-m-pro-rev-3-0.html))

**Solution:** boot Drive Badger from USB 2.0 port. Make sure that you use [UASP-enabled USB device](Recommended-hardware), otherwise data transfer will be very slow.


## Kingston DataTraveler G3/G4 pen drives are not recognized in boot stage by Dell PowerEdge servers

Some Dell PowerEdge servers (at least T- and R- series) don't recognize Kingston DataTraveler G3/G4 pen drives properly - and can't boot from them, even in USB 2.0 mode.

**Solution:** consider using the [recommended USB drives](Recommended-hardware).


## My LUKS password doesn't work, but I'm 100% sure it's valid

There are 3 common reasons for that:
- password stopped working at some later point? keyboard layout set in OS doesn't match physical keys layout
- for country-specific keyboards with additional keys: physical keys layout doesn't match the generic keyboard layout
- for laptops: "function" mode is enabled

Example keyboard with german physical keys layout:

<img src="https://i.imgur.com/LVl2h7D.jpg" width="450">

**Solutions:**
- check if replacing "Z" and "Y" is enough - it's the most common difference between various keyboard layouts
- replace the current keyboard with standard 101-keys PC USB keyboard
- change your keyboard settings at OS level - use standard US keyboard layout
- on laptops, try to look closer on key descriptions for alternate meanings, and try to enter these keys while holding "function" key (often located between left CTRL and left ALT)
