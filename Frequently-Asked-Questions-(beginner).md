## What is Drive Badger?

Drive Badger is a software tool for data exfiltration – which means, for **copying data from the computer to external USB drive**.

Drive Badger is installed on [USB drive](Recommended-hardware), and it uses [Kali Linux](Kali-Linux), which is the distribution of Linux focused around security.


## Why ever use Drive Badger? This can be done manually, or by ad-hoc script.

That's true. Drive Badger doesn't bring any revolutionary technical solutions. Instead, it is focused on:

- **speed** - all operation is fully automated, and there are over 340 unique [exclude rules](Configuration-repositories), which prevent copying unnecessary files, and thus save typically over 90% of the time
- **operator safety** - there is no way to distinguish between Drive Badger and ordinary Kali Linux, or to prove the fact of data exfiltration, until someone knows the proper [password](LUKS-performance) (and thanks to PBKDF2 algorithm, there is no way to crack it)
- **stealth** - all operation is done below the installed operating system, so totally invisible to the installed security software (anti-virus, DLP, SIEM, EDR etc.)


## If the operation is done offline, then only the local computer is exfiltrated, right?

No. Please see [hooks](Hook-repositories).

Hooks analyze each copied partition - and **if particular files are found, they are analyzed and Drive Badger can use information extracted from them to exfiltrate network shares as well**:

- on Windows - `wcx_ftp.ini` files from Total Commander
- on Linux - `/etc/fstab` files with statically mounted `smbfs`/`cifs` and `nfs` shares


## Why Drive Badger uses Kali Linux?

– to leverage existing boot infrastructure (any minimal Linux would be ok)
– to leverage existing Debian systemd/udevd infrastructure – to detect hardware
– to leverage persistent encrypted partitions – secure data in case when lost&found
