## Requirements

To use Drive Badger, you need at least one USB drive:
- for learning and testing, you can use absolutely any USB drive, that has at least 4 GB capacity
- for real attacks, you should read [Recommended hardware](Recommended-hardware) - you will find the detailed explanation of differences between cheap pen drives and more expensive external SSD drives, as well as our hardware recommendations


## Installing

[Here](Installing) you can find the installation manual, divided between installing [Kali Linux](Kali-Linux) and Drive Badger itself. If you don't need to customize anything, [here you can find](Install-script) the complete install script. This is the minimum.

Now, to really understand Drive Badger, you should also read about:

- [configuration repositories](Configuration-repositories) - this is the way of configuring Drive Badger devices (choosing most relevant exclude rules, and configuring recovery keys for [Bitlocker](Bitlocker-support), [Apple FileVault](FileVault-support) and [LUKS](LUKS-support))
- [hook repositories](Hook-repositories) - this is the way of extending Drive Badger with additional functionality


## Ok, I have a prepared drive. How to use it?

- shutdown the operating system on target computer
- connect the USB drive - preferably to USB 3.0 port
- boot the computer from connected USB drive:
  - on PC, try pressing F12, F11, F9 or F2 during pre-boot process, and then choosing the connected drive from boot menu (if you can't get into boot menu, look for your computer model [here](Troubleshooting))
  - on Mac, follow [these simple instructions from Apple](https://support.apple.com/pl-pl/guide/mac-help/mchlp1034/mac)
- on the following screen, choose option Live USB Encrypted Persistence
<img src="https://www.kali.org/docs/usb/usb-persistence/kali-live-usb-persistence.png" width="550">

- after few seconds, you'll be asked for password - enter it
- after a while, attack will start automatically in the background, while you will get the text console - you can use it as a disguise, or to show attack progress in the realtime


## How long the attack will take?

It depends on:

- fast vs slow computer (in general)
- [USB 3.0 vs 2.0 port](Hardware-problems-(universal))
- [external SSD drive vs slower pen drive](Recommended-hardware)
- amount of local data to exfiltrate
- are there any network shares available to exfiltrate?

On fast computer, with one of recommended external SSD drives, connected to USB 3.0 port, with the amount of data typical for CxO or office worker, **the whole attack phase should take below 1 minute**.

On slow computer, with the same external SSD drive, but connected to USB 2.0 port, and with the amount of data typical to software developer with lots of projects in progress, the whole attack phase takes usually [between 10 and 20 minutes](LUKS-performance).
