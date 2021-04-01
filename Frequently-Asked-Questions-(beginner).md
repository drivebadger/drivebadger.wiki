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


## Do you want any money?

No. We created Drive Badger for purely ideological reasons. We have money for living.

- Drive Badger software is 100% free and open source, without any exceptions
- underlying [Kali Linux](Kali-Linux) is also open source
- you need an USB drive, [preferably a few fast ones](Recommended-hardware) - however you buy them separately in your local computer store, not from us


## How do I trust you?

You don't need to. We don't sell anything.

- everything is open source, including all manuals
- the code is written in possibly high-level languages, to be as short and easy to understand/verify as possible
- you build Drive Badger USB devices yourself, [using manuals](Installing)
