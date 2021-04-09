## Pen drives and SSD drives

You will find the list of our recommended hardware [here](Recommended-hardware).

And [here](Problematic-hardware) you will find the list of hardware, that we don't recommend for some particular reason.

## Our test equipment

Drive Badger is developed and periodically retested on the following hardware:

- laptops
  - Acer Aspire ES1-131
  - Acer Aspire One D270 (see [hardware problems](Hardware-problems-(universal)#problems-with-luks-encryption))
  - Dell Inspiron 1545
  - Dell Latitude 5400
  - Fujitsu LifeBook A512
  - Intel Classmate PC
  - MSI Apache Pro GE62
- thin clients
  - Dell OptiPlex FX160 (see [hardware problems](Hardware-problems-(universal)#problems-with-luks-encryption))
  - HP ThinClient T510
  - HP ThinClient T5740 (see [hardware problems](Hardware-problems-(universal)#problems-with-luks-encryption))
- desktop computers
  - Dell OptiPlex 780
  - Dell OptiPlex 7010 (less often)
  - Dell OptiPlex 7070
  - Dell OptiPlex 9010
  - Mac Mini A1347
- entry servers (with desktop-grade internals)
  - HP Microserver G8
  - HP Microserver G10
  - HP Microserver G10+
- servers
  - Dell PowerEdge T310 (less often)

### Additional tests

Additionally to the above list, Drive Badger was also tested with partial success on the following hardware:

#### Dell PowerEdge R710 (2009 model, Xeon E5504, LSI MegaRAID SAS 1078) - found problems:

- no USB 3.0 ([UASP](Recommended-hardware#uasp-support) on USB 2.0 still worked), this is a [known problem](Hardware-problems-(universal)#problems-with-booting-from-usb-30-port)
- Kingston DataTraveler G3 pen drives (3 different pieces) were not recognized (SanDisk Extreme Portable SSD and PNY Elite Portable SSD were recognized properly on both front and rear USB ports), this is a [known problem](Problematic-hardware#kingston-datatraveler-g3g4-pen-drives-are-not-recognized-in-boot-stage-by-dell-poweredge-servers)
- graphical mode didn't work (crashed the whole machine before X finished loading)
- LSI MegaRAID SAS 1078 didn't properly reported SMART for drives - drive serial numbers were not recognized, but it didn't affect the functionality
