## September 2021

- added support for filesystem injection (making changes to exfiltrated partitions), along with [documentation](Filesystem-injection-support) and [a few examples](https://github.com/drivebadger/injectors-playground)
- reimplemented old hardware drivers for Mobile Badger (now available in a [separate repository](https://github.com/drivebadger/ext-mobile-drivers) to avoid possible copyright problems with future drivers), see the [new Wiki page](https://github.com/drivebadger/mobilebadger/wiki/Events-display)


## August 2021

- added support for MMC drives
- added [detailed comparison](https://tinyurl.com/pegasus-vs) between Drive Badger and competitive tools for lawful interception
- finally implemented proper loading of drive encryption keys previously matched to current drive


## July 2021

- Windows 11 is officially supported and joins the group of continuously retested systems
- Drive Badger can be run in new mode, as primary OS on Raspberry Pi or any other computer with Debian/Ubuntu - this new mode leverages all [configuration](Configuration-repositories) and [hooks](Hook-repositories), and brings support for:
  - MTP devices: phones, tablets etc.
  - PTP devices: mainly photo cameras, but also phones etc.
  - external USB drives (when it's [impossible to exfiltrate data](Hardware-problems-(damaged-USB-ports)) straight from victim computer)


## June 2021

- added support for [VeraCrypt](Encryption-support-(VeraCrypt)) encryption

## April 2021

- added support for [LUKS](Encryption-support-(LUKS)) encryption
- finished the documentation (as planned for the start)

## March 2021

- finally added support for exfiltrating Mac OS (including new APFS filesystem and [FileVault](Encryption-support-(FileVault)) encryption)

## Earlier history

- see full project history since April 2017 on [this page](https://drivebadger.com/history.html)
