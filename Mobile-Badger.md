Because of technical limitations, Drive Badger **project** is divided into 2 separate **products**, sharing the same [source code](https://github.com/drivebadger/drivebadger), the same [configuration](Configuration-repositories) and [extensions](Hook-repositories), but run in a different way:

### Drive Badger

Is [installed](Installing) on your [USB drive](Recommended-hardware), and it uses [Kali Linux](Kali-Linux), which is the Linux distribution focused around security (pentesting etc.). It **runs directly on the victim [computer](Hardware-compatibility-list)**, detects your external drive as well as [all other drives](Tested-systems), and exfiltrates data to your USB drive.

For [operator safety](Emergency-procedure), Drive Badger [boots](Understanding-the-boot-process) only after manual choosing "Live USB Persistence" or "Live USB Encrypted Persistence" option in Kali Linux boot menu. In case of no action, ordinary Kali Linux is run, without access to the partition containing exfiltrated data, and Drive Badger code itself.

<img src="https://www.kali.org/docs/usb/usb-persistence/kali-live-usb-persistence.png" width="550">

### Mobile Badger

Is [installed](https://github.com/drivebadger/mobilebadger/wiki/Installing) on your own [computer (Raspberry Pi, laptop, or even desktop computer)](https://github.com/drivebadger/mobilebadger/wiki/Recommended-hardware), and it uses Debian, Ubuntu, Raspbian or Kali Linux. Computer with Mobile Badger recognizes connected:

1. [Mobile devices](https://github.com/drivebadger/mobilebadger/wiki/Tested-systems) (all brands and models that connect to the computer using USB, and support either MTP or PTP protocol for transferring data):
   - Android phones, tablets and possibly other devices
   - iOS-based devices (iPhone, iPad)
   - Windows Phone 8/10 (Lumia phones)
   - Symbian

2. USB Mass Storage devices:
   - mobile devices not supporting MTP/PTP (eg. some older phones)
   - mobile devices configured as mass storage (phones, mp3 players, photo cameras etc.)
   - pen drives
   - external USB drives
   - internal drives connected via [USB bridge](https://www.x-kom.pl/p/518557-przejsciowka-i-tec-adapter-usb-sata-iii.html) (eg. pulled from computers, where standard Drive Badger cannot be run, because [all USB ports are damaged](Hardware-problems-(damaged-USB-ports)))
   - including [drives encrypted](Encryption-support) using [Bitlocker](Encryption-support-(Bitlocker)), [LUKS](Encryption-support-(LUKS)), [VeraCrypt](Encryption-support-(VeraCrypt)) or APFS with [Apple FileVault](Encryption-support-(FileVault)), using the same [exclusion rules](Exclusion-rules) and [key configuration methods](https://github.com/drivebadger/fieldmanual/wiki/Configuring-encryption-keys), that are used by Drive Badger




Unlike many tools from IT security area, Mobile Badger is not a Proof-of-Concept kind of tool, bringing some groundbreaking techniques. Everything, what it does, can be as well done manually.

The purpose of both Drive Badger and Mobile Badger is to **change the economics of covert data exfiltration attacks - make them more affordable**, by reducing the overall risk of the operation, and also by lowering the entry threshold for the attack operator.

 - this separate product is meant for data exfiltration from [mobile devices](https://github.com/drivebadger/mobilebadger/wiki/Tested-systems) (Android, iPhone and many others), photo cameras and USB drives, to either your [USB drive or internal memory card](https://github.com/drivebadger/mobilebadger/wiki/Data-storage).
