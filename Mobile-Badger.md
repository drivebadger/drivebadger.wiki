Mobile Badger is a subproject of Drive Badger, dedicated for stealth data exfiltration from:

1. Mobile devices (all brands and models that connect to the computer using USB, and support either MTP or PTP protocol for transferring data):

   - [Android phones, tablets and possibly other devices](https://github.com/drivebadger/mobilebadger/wiki/Tested-systems)
   - iOS-based devices (iPhone, iPad)
   - Windows Phone 8/10 (Lumia phones)
   - Symbian

2. USB Mass Storage devices:

   - mobile devices not supporting MTP/PTP
   - mobile devices configured as mass storage (older phones, mp3 players etc.)
   - external USB drives
   - internal drives connected via USB bridge (eg. pulled from computers, where standard Drive Badger cannot be run, because [all USB ports are damaged](Hardware-problems-(damaged-USB-ports)))
   - including [drives encrypted](Encryption-support) using [Bitlocker](Encryption-support-(Bitlocker)), [LUKS](Encryption-support-(LUKS)), [VeraCrypt](Encryption-support-(VeraCrypt)) or APFS with [Apple FileVault](Encryption-support-(FileVault)), using the same [exclusions and key configuration repositories](Configuration-repositories), that are used by Drive Badger

Unlike many tools from IT security area, Mobile Badger is not a Proof-of-Concept kind of tool, bringing some groundbreaking techniques. Everything, what it does, can be as well done manually.

The purpose of both Drive Badger and Mobile Badger is to **change the economics of covert data exfiltration attacks - make them more affordable**, by reducing the overall risk of the operation, and also by lowering the entry threshold for the attack operator.
