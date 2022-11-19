**The whole Drive Badger solution is contained on a single USB Storage device**:

- pen drive
- external SSD drive
- external hard drive
- standard SATA drive behind USB bridge

## Pen drive vs external SSD drive

In theory, SSD drives and pen drives work in the same way: inside they have a flash memory, a controller to manage operations on this memory, and USB bridge. But at a closer look:

- SSD drives have completely different types of memory, with different (much better) parameters (allowing faster writes, degrading much slower, because of bigger size, better heat management and optimizations to work parallel) - while memory chips for pen drives are designed mainly for miniaturization at all cost
- SSD drives mostly have a few separate memory chips, to allow parallel writes and slow down the degradation process
- SSD controller itself is also different, more powerful, often with dedicated RAM memory for buffering write operations

These differences make **SSD drives much more powerful in means of write performance and durability, than pen drives**. On the other hand, SSD drives are more expensive, and bigger, harder to hide and operate, especially comparing with models like SanDisk Ultra Fit or Samsung Fit Plus, which are smaller than just USB-C adapter (see the below photo).

<img src="https://allegro.stati.pl/AllegroIMG/PRODUCENCI/SANDISK/ExtremePortableSSD/3-akcesoria.jpg" width="500">

<img src="https://static2.multimarkt.pro/pol_pl_Mini-pendrive-USB-Sandisk-Cruzer-Fit-32GB-do-Radia-124897_3.jpg" width="60">

### UASP support

UASP (USB Attached SCSI Protocol) is a data transmission protocol, allowing USB Storage devices to communicate using SCSI standard and achieve faster data transfers. It was introduced a part of USB 3.0 standard, however it can also work with USB 2.0, assuming use of compatible hardware, firmware and drivers.

You can read more about UASP on [Wikipedia](https://en.wikipedia.org/wiki/USB_Attached_SCSI).

#### Checking, if the USB device supports UASP

On Linux console, run `lsusb -t`, and look at the `Driver` field:

```
Port 3: Dev 9, If 0, Class=Mass Storage, Driver=uas, 5000M          # UASP on USB 3.0
Port 3: Dev 14, If 0, Class=Mass Storage, Driver=uas, 480M          # UASP on USB 2.0
Port 1: Dev 6, If 0, Class=Mass Storage, Driver=usb-storage, 5000M  # no UASP support
```

Then run `lsusb` and match `Port` and `Dev` numbers, to read the device name.

### Magnetic drives

Magnetic (classic) hard drives are not suitable for "production" use with Drive Badger because of several reasons: bigger weight and size, fragility and relatively low performance are the most important ones. And, in case of [Mobile Badger](Mobile-Badger), too big power usage.

On the other hand, magnetic drives can handle theoretically unlimited number of write operations, where both pen drives and SSD drives are degrading. This makes magnetic drives a good choice for development/testing use, if you eg. develop functional extensions for Drive Badger and want to test each code revision: they are cheaper, more durable for rewriting over and over again, and slower, which makes it easier to spot any problems.


## Recommended pen drive models

All recommended models have relatively low durability - enough if used only for real attacks, but not enough for daily/development usage.

#### SanDisk Ultra Fit, first generation models:

- available sizes up to 128 GB
- great write performance at the beginning (as for mini pen drive), but quickly degrading with each write cycle
- metal enclosure
- discrete look, easy to confuse with Bluetooth dongle for wireless mouse etc.
- hard to buy (replaced by second generation)

<img src="https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcRM8ptE9vwE--VHcx2vUSqwO0epPjJ5MHgRCGAaZ7qR3i9pFJ7u&usqp=CAE" width="200">

#### SanDisk Ultra Fit, second generation models:

- available sizes up to 512 GB
- black plastic enclosure, less durable physically
- a bit less discrete look

<img src="https://encrypted-tbn0.gstatic.com/shopping?q=tbn:ANd9GcQ5jNcjqWs18VgZuEq9MJ_c0Tt1Yl4zI-gKfqZtjFRqw0NjMS26665u8JFjRUTMeUFXUXdCOv4&usqp=CAE" width="200">

#### Samsung Fit Plus:

- available sizes up to 256 GB
- faster than SanDisk Ultra Fit, degrading slower
- much more noticeable, when connected

<img src="https://images.samsung.com/is/image/samsung/pl-usb-3-1-flash-drive-fit-plus-muf-256ab-eu-rperspectiveblack-thumb-109059145" width="200">


## Recommended external SSD drive universal models

SSD drives are physically bigger and more expensive than pen drives - but also offer much bigger write performance and durability, so can be used for development, or any other tasks and don't need to be reserved only for attacks.

#### Samsung Portable SSD T5:

- available sizes up to 2 TB
- available in 4 different colors
- supports UASP
- **warning:** avoid newer [T7/T7 Touch](https://macperformanceguide.com/SamsungT7-2TB.html) models, which use [thermal throttling](https://eclecticlight.co/2021/02/26/how-fast-ssds-slow-to-a-crawl-thermal-throttling/) to avoid overheating (see below)

<img src="https://images.samsung.com/is/image/samsung/pl-portable-ssd-t5-b2b-mu-pa1t0b-eu-dynamicblack-94614801?$684_547_PNG$" width="300">

<img src="https://img.us.news.samsung.com/us/wp-content/uploads/2019/06/14102533/T5_AllColors_webversion.jpg" width="350">

#### SanDisk Extreme 500 Portable SSD:

- available sizes up to 1 TB
- most resistant to negative external conditions (waterproof, dustproof, durable case)
- hard to buy, replaced by the newer generation below

<img src="https://payload.pl/wp-content/uploads/2021/12/SanDisk-Extreme-510.jpg" width="300">

#### SanDisk Extreme Portable SSD, Gen.1:

- available sizes up to 2 TB
- supports UASP
- very similar hardware to Samsung Portable SSD T5 (see [detailed comparison](https://www.mbreviews.com/samsung-t5-vs-sandisk-extreme-ssd/))
- hard to buy, replaced by Gen.2 below

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSh7Xh_s7U7jB_x2WRe4hxXnMhRICxLTszjug&usqp=CAU" width="300">


## Recommended external SSD drive NVMe models

These drives are NVMe models, not SATA.

Theoretically NVMe standard is backwards compatible with SATA, but:

- there are many older motherboards that don't work properly with NVMe, even when attached via USB (eg. [Sandy Bridge](https://en.wikipedia.org/wiki/Sandy_Bridge) and older architectures, or with problematic USB 3.0 controllers like Asmedia 104x)
- NVMe drives are getting much hotter than non-NVMe - for internal NVMe drives there are dedicated heat sinks, also [Samsung X5 has built-in heat sink](https://9to5mac.com/2018/09/05/review-samsung-x5-thunderbolt-3-portable-ssd-video/) - but cheaper NVMe drives (eg. Samsung T7 and T7 Touch) often use [thermal throttling](https://eclecticlight.co/2021/02/26/how-fast-ssds-slow-to-a-crawl-thermal-throttling/) and can't handle sustained write during exfiltration

So:

- using NVMe models is recommended only for [bigger operations](https://github.com/drivebadger/fieldmanual/wiki/Planning-the-big-attack), where you have several computers to exfiltrate, several target drives, and an option to choose an alternative drive for any particular computer, that doesn't work with NVMe drive
- when buying NVMe drive, you should first check, how your desired model handles high temperatures: using heat sink (Samsung X5), using better and more expensive memory type (SanDisk Extreme PRO Portable SSD V2) - or just using thermal throttling (Samsung T7 and T7 Touch)

#### SanDisk Extreme PRO Portable SSD V2:

- available sizes up to 4 TB
- the fastest and most durable from all models (except for Thunderbolt), but also most expensive
- much better handling of sustained write ([see details](https://www.tomshardware.com/reviews/sandisk-extreme-pro-portable-ssd/2)), than the below, cheaper model
- similar look as Gen.1, but a bit bigger than all "non-PRO" models

<img src="https://cdn.x-kom.pl/i/setup/images/prod/big/product-new-big,,2022/8/pr_2022_8_1_11_12_30_143_01.jpg" width="250">

#### SanDisk Extreme Portable SSD, Gen.2:

- available sizes up to 4 TB
- a bit bigger than Gen.1, but smaller than PRO and PRO V2

<img src="https://cdn.x-kom.pl/i/setup/images/prod/big/product-new-big,,2021/1/pr_2021_1_4_13_0_56_363_03.jpg" width="250">


## Recommended external SSD drive Thunderbolt models

**These are Thunderbolt 3 drives, not USB** - they work only with Apple computers, and very few others.

#### Samsung Portable SSD X5 Thunderbolt 3:

- available sizes up to 2 TB
- the fastest possible model
- durable magnesium alloy housing, resistant to strong vibrations and falls (but not waterproof or dustproof) 

<img src="https://images.samsung.com/is/image/samsung/pl-portable-ssd-x5-mu-pb2t0b-eu-dynamicgray-115090430?$684_547_PNG$" width="300">


## Additional materials

- [Recommended and not recommended SSD models (article in polish language)](https://payload.pl/pen-drive-czy-ssd/)
- [SSD Buying Guide + lots of other related links](https://ssd.borecraft.com/)
- [Spreadsheet with SSD models and their technical parameters](https://docs.google.com/spreadsheets/d/1B27_j9NDPU3cNlj2HKcrfpJKHkOf-Oi1DbuuQva2gT4/edit#gid=0)
- [How Reliable are SSDs? (by BackBlaze)](https://www.backblaze.com/blog/how-reliable-are-ssds/)