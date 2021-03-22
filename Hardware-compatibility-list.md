## Pen drives and SSD drives

You will find the list of our recommended hardware [here](Recommended-hardware).

And below you will find the list of hardware, that we don't recommend for some particular reason.

## Our test equipment

Drive Badger is developed and periodically retested on the following hardware:

- Acer Aspire ES1-131
- Acer Aspire One D270 (see incompatible hardware below)
- Dell Inspiron 1545
- Dell Latitude 5400
- Dell OptiPlex 780
- Dell OptiPlex 7010 (less often)
- Dell OptiPlex 7070
- Dell OptiPlex 9010
- Dell OptiPlex FX160 (see incompatible hardware below)
- Dell PowerEdge T310 (less often)
- Fujitsu LifeBook A512
- HP Microserver G8
- HP Microserver G10
- HP Microserver G10+
- HP ThinClient T510
- HP ThinClient T5740 (see incompatible hardware below)
- Intel Classmate PC
- MSI Apache Pro GE62


## Incompatible or problematic hardware

### Problems with LUKS encryption

These models don't work with LUKS-encrypted Kali Linux persistent partitions ([see details](LUKS-performance)):

- Acer Aspire One D270
- Dell OptiPlex FX160
- HP ThinClient T5740

**Solution:** use a separate Drive Badger USB drive, with unencrypted persistent partition (32-bit version only, since all these models are 32-bit).

### Problems with 32-bit Kali Linux

These models don't work properly with 32-bit version of Kali Linux.

- Dell PowerEdge T-series, eg. T310 (depending on firmware version - mostly just black screen when trying to boot, or silently skipping USB device with 32-bit bootloader)

**Solution:** always have both versions of Drive Badger: 32-bit and 64-bit.

### Problems with USB 3.0

These models don't boot from USB 3.0 port:

- Acer Aspire ES1-131
- Dell PowerEdge T-series, eg. T310 (depending on firmware version)
- Sandy Bridge motherboards with Asmedia 104x USB controllers (or similar, eg. [Asus P8H67-M PRO](https://www.komputronik.pl/product/119637/asus-p8h67-m-pro-rev-3-0.html))

**Solution:** boot Drive Badger from USB 2.0 port. Make sure that you use [UASP-enabled USB device](Recommended-hardware), otherwise data transfer will be very slow.

### My LUKS password doesn't work, but I'm 100% sure it's valid

There are 3 common reasons for that:
- keyboard layout set at OS level doesn't match physical keys layout
- physical keys layout doesn't match the generic keyboard layout (you use a keyboard model with additional, country-specific keys)
- "function" mode is enabled (for laptops)

There a few solutions:
- if you use a non-standard keyboard model, replace it with standard 101-keys PC keyboard - if you can't, change your OS keyboard layout to match the physical keys layout
- if you have this problem on laptop, connect an external USB keyboard - if you can't, try to look closer on key descriptions for alternate meanings, and try to enter these keys while holding "function" key (often located between left CTRL and left ALT)
