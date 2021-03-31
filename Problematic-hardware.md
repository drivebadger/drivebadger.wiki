## Overview

This page describes lists certain hardware models, that we found to be problematic.


## Problems with LUKS encryption

These hardware models don't work with LUKS-encrypted Kali Linux persistent partitions ([see details](LUKS-performance)):

- Acer Aspire One D270
- Dell OptiPlex FX160
- HP ThinClient T5740

**Solution:** use a separate Drive Badger USB drive, with unencrypted persistent partition (32-bit version only, since all these models are 32-bit).


## Problems with 32-bit Kali Linux

Some early-UEFI (2013 and older) Dell PowerEdge servers don't work properly with 32-bit version of Kali Linux, especially in combination with Kingston DataTraveler 100 G3 pen drives.

**Solution:** always have both versions of Drive Badger: 32-bit and 64-bit. Also, consider using the [recommended USB drives](Recommended-hardware).


## Kali Linux hangs during boot on Dell hardware


## Problems with USB 3.0

These models don't boot from USB 3.0 port:

- Acer Aspire ES1-131
- Dell PowerEdge T-series, eg. T310 (depending on firmware version)
- Sandy Bridge motherboards with Asmedia 104x USB controllers (or similar, eg. [Asus P8H67-M PRO](https://www.komputronik.pl/product/119637/asus-p8h67-m-pro-rev-3-0.html))

**Solution:** boot Drive Badger from USB 2.0 port. Make sure that you use [UASP-enabled USB device](Recommended-hardware), otherwise data transfer will be very slow.


## My LUKS password doesn't work, but I'm 100% sure it's valid

There are 3 common reasons for that:
- password stopped working at some later point? keyboard layout set in OS doesn't match physical keys layout
- for country-specific keyboards with additional keys: physical keys layout doesn't match the generic keyboard layout
- for laptops: "function" mode is enabled

**Solutions:**
- replace the current keyboard with standard 101-keys PC USB keyboard
- change your keyboard settings at OS level - use standard US keyboard layout
- on laptops, try to look closer on key descriptions for alternate meanings, and try to enter these keys while holding "function" key (often located between left CTRL and left ALT)
