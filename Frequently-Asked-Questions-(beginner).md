## What is Drive Badger?

Drive Badger is a software tool for data exfiltration – which means, for **copying data from the computer to external USB drive**.

Drive Badger is installed on [USB drive](Recommended-hardware), and it uses [Kali Linux](Kali-Linux), which is the distribution of Linux focused around security.


## Why ever use Drive Badger? This can be done manually, or by ad-hoc script.

That's true. Unlike many other tools from IT security area, Drive Badger is not a Proof-of-Concept kind of tool, bringing some groundbreaking techniques. Everything, what Drive Badger does, can be as well run manually, step by step. 

Instead, what Drive Badger really does, is **doing it all better**, by putting the maximum focus on:

- **speed** - all operation is fully automated, and there are over 340 unique [exclude rules](Configuration-repositories), which reduce the amount of files to be copied by eliminating low-value files and directories from the list, and thus save typically over 95% of the time, that would be spent by "naive" script
- **stealth** - all operation is done below the installed operating system, so totally invisible to the installed security software (anti-virus, DLP, SIEM, EDR etc.)
- **support for drive encryption** - Microsoft BitLocker and Apple FileVault encryption is supported, including automated matching the keys given as flat list, to particular encrypted partitions
- **operator safety** - there is no way to distinguish between Drive Badger and ordinary Kali Linux Live drive, or to prove the fact of data exfiltration, until someone knows the proper [password](LUKS-performance) (and thanks to PBKDF2 algorithm, there is no way to crack it)

So, the real purpose of Drive Badger is to **change the economics of covert data exfiltration attacks (make them more affordable)**, by reducing the overall risk of the operation, and also by lowering the entry threshold for the operator, who no longer needs to have IT background.


## If the operation is done offline, then only the local computer is exfiltrated, right?

Wrong. Please see [hooks](Hook-repositories).

Hooks analyze each copied partition - and **if particular files are found, they are analyzed and Drive Badger can use information extracted from them to exfiltrate network shares as well**:

- on Windows - `wcx_ftp.ini` files from Total Commander
- on Linux - `/etc/fstab` files with statically mounted `smbfs`/`cifs` and `nfs` shares


## Ok, I have a prepared drive. How to use it?

- shutdown the operating system on target computer
- connect the USB drive - preferably to USB 3.0 port
- boot the computer from connected USB drive (typically by pressing F12, F11, F9 or F2 during pre-boot process, and then choosing the connected drive from boot menu)
- on the following screen, choose option Live USB Encrypted Persistence
<img src="https://www.kali.org/docs/usb/usb-persistence/kali-live-usb-persistence.png" width="550">
- after few seconds, you'll be asked for password - enter it
- after a while, attack will start automatically in the background, while you will get the text console - you can use it as a disguise, or to show attack progress in the realtime


## Why Drive Badger uses Kali Linux?

To leverage:

- existing boot infrastructure (any minimal Linux would be ok, and in fact we also want to release a separate standalone version, that could run fully headless and keyboardless, eg. to exfiltrate NAS devices)
- existing Debian systemd/udevd infrastructure (including udevd ruleset) – to properly detect hardware and handle network configuration
- upstream updates and security fixes
- [persistent encrypted partitions](LUKS-performance) – so the exfiltrated data are inaccessible to any 3rd party in case you lose the drive, or eg. it is forcibly taken from you
