### Dell PowerEdge R710 server (2009 model, Xeon E5504, LSI MegaRAID SAS 1078)

Tested in March 2021. Found problems:

- no USB 3.0 ([UASP](Recommended-hardware#uasp-support) on USB 2.0 still worked), this is a [known problem](Hardware-problems-(universal)#problems-with-booting-from-usb-30-port)
- Kingston DataTraveler G3 pen drives (3 different pieces) were not recognized (SanDisk Extreme Portable SSD and PNY Elite Portable SSD were recognized properly on both front and rear USB ports), this is a [known problem](Problematic-hardware#kingston-datatraveler-g3g4-pen-drives-are-not-recognized-in-boot-stage-by-dell-poweredge-servers)
- graphical mode didn't work (crashed the whole machine before X finished loading)
- LSI MegaRAID SAS 1078 didn't properly reported SMART for drives - drive serial numbers were not recognized, but it didn't affect the functionality

### MSI Omen GL75 9SC (Core i7-9750H)

Tested in April 2021. Found problems:
