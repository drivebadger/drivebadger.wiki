## What is Drive Badger?

Drive Badger is a software tool for data exfiltration – which means, for **copying data from the computer to external USB drive**.

## What is Mobile Badger?

Because of technical limitations, Drive Badger is split into 2 projects, sharing the same source code, but run in a different way:

- Drive Badger is installed on [USB drive](Recommended-hardware), and it uses [Kali Linux](Kali-Linux), which is the distribution of Linux focused around security. It runs directly on the victim computer, detects your external drive as well as all other drives, and exfiltrates data to your USB drive.
- Mobile Badger is installed on [your own computer (Raspberry Pi, laptop, or even desktop computer)](https://github.com/drivebadger/mobilebadger/wiki/Recommended-hardware), and it uses Debian/Ubuntu/Raspbian - this separate part is meant for data exfiltration from mobile devices (Android, iPhone and many others) and USB drives, to either your [USB drive or internal memory card](https://github.com/drivebadger/mobilebadger/wiki/Data-storage).


## Why ever use Drive Badger? This can be done manually, or by ad-hoc script.

That's true. Unlike many other tools from IT security area, Drive Badger is not a Proof-of-Concept kind of tool, bringing some groundbreaking techniques. Everything, what Drive Badger does, can be as well run manually, step by step. 

Instead, what Drive Badger really does, is **doing it all better**, by putting the maximum focus on:

- **speed** - the whole operation is fully automated, and there are over 340 unique [exclude rules](Configuration-repositories), which reduce the amount of files to be copied by eliminating low-value files and directories from the list, and thus save typically over 95% of the time, that would be spent by "naive" script
- **stealth** - the whole operation is done below the installed operating system, so totally invisible to the installed security software (anti-virus, DLP, SIEM, EDR etc.)
- **support for drive encryption** - [Microsoft BitLocker](Encryption-support-(Bitlocker)), [Apple FileVault](Encryption-support-(FileVault)), [LUKS](Encryption-support-(LUKS)) and [VeraCrypt](Encryption-support-(VeraCrypt)) encryption is supported, including automated matching the keys given as flat list, to particular encrypted partitions
- **operator safety** - there is no way to distinguish between Drive Badger and ordinary Kali Linux Live drive, or to prove the fact of data exfiltration, until someone knows the proper [password](LUKS-performance) (and thanks to PBKDF2 algorithm, there is no way to crack it)

So, the real purpose of Drive Badger is to **change the economics of covert data exfiltration attacks (make them more affordable)**, by reducing the overall risk of the operation, and also by lowering the entry threshold for the operator, who no longer needs to have IT background.


## My country bought Pegasus (or any similar solution). Do our police officers still need Drive Badger for anything?

Pegasus is [very expensive](https://docs.google.com/spreadsheets/d/1Ux0WeL-K4NOZTEQgJXuRzHPcG_ewKmcMNADuFhamytg/edit?usp=sharing). Basic license allows tracking only 10 devices. Each another device costs $10k - and of course this needs to be paid by your employer (eg. police). This fact will always limit its use only against the most dangerous criminals.

**From your individual perspective** as an officer, you either are the lucky guy who has been granted access, or not. And you either can use Pegasus as your career booster, or not. **This is not your decision.**

On the contrary, Drive Badger is fully open source project. You get all the software and manuals for free. What you need, is:
- time to read and understand everything
- time to plan the individual operation against your target
- some small money for the [hardware equipment](Recommended-hardware) (everything should be available at normal computer stores)
- trusted partner(s) with [similar badge/powers](Frequently-Asked-Questions-(legal)) as yours (to perform bigger operations)

So you can use Drive Badger just like any other private, non-standard equipment, to improve your work results. **This is only your decision.**


## If the operation is done offline, then only the local computer is exfiltrated, right?

Wrong. Please see [hooks](Hook-repositories).

Hooks analyze each copied partition - and **if particular files are found, they are analyzed and Drive Badger can use information extracted from them to exfiltrate network shares as well**:

- on Windows - passwords for FTP accounts stored in `wcx_ftp.ini` files by Total Commander
- on Linux - `smbfs`/`cifs` and `nfs` shares mounted statically in `/etc/fstab` files


## Do you want any money?

No. I created Drive Badger and Mobile Badger for purely ideological reasons. I have money for living, and I don't sell anything here.

- Drive Badger and Mobile Badger software are 100% free and open source, including all manuals - and all the code is written in possibly high-level way, to be as short and easy to understand/review as possible
- underlying [Linux](Kali-Linux) distributions are also open source
- you need just an USB drive, [preferably a few fast ones](Recommended-hardware) (or [a bit more equipment](https://github.com/drivebadger/mobilebadger/wiki/Recommended-hardware) for Mobile Badger) - however you buy them separately in your local computer store
