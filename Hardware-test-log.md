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

- drives were not spinning, most probably there was no power in the drive cage (effect of breaking in to the case?) - this was probably related to [lots of errors](Hardware-problems-(HP)#my-console-on-hp-proliant-ml110-g7-gets-flooded-with-lots-of-error-messages) referencing very similar device number, as topology visible in `/dev/disk/by-path`
- P410 controller reported itself empty
- however 2 RAID1 devices were visible in `/dev/disk/by-path`, but inaccessible when trying to access them

### Lenovo V14-IIL (Core i5-1035G1)

Tested in April 2021. Lenovo laptops have a few different ways of entering boot menu ([see here](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/lenovo-v-series-laptops/v14-iil/solutions/ht500216-recommended-way-to-enter-bios-ideapad)) - this particular model uses the first way:

- attaching USB drive
- entering BIOS setup by pressing F2 during start
- disabling Fast boot
- permanent reordering drives, so Drive Badger USB drive is above internal hard drive
- saving and exiting setup

This may lead to accidentally running Windows - which in turn will see the connected USB device (without any filesystems) and register its model and serial number, which is mostly unwanted.