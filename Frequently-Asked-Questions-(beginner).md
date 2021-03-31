## What is Drive Badger?

Drive Badger is a software tool for data exfiltration – which means, for **copying data from the computer to external USB drive**.

Drive Badger is installed on [USB drive](Recommended-hardware), and it uses [Kali Linux](Kali-Linux), which is the distribution of Linux focused around security.


## Why ever use Drive Badger? This can be done manually, or by ad-hoc script.

That's true. Drive Badger doesn't bring any revolutionary technical solutions. Instead, it is focused on:

- **speed** - all operation is fully automated, and there are over 340 unique [exclude rules](Configuration-repositories), which prevent copying unnecessary files, and thus save typically over 90% of the time
- **stealth** - all operation is done below the installed operating system, so totally invisible to the installed security software (anti-virus, DLP, SIEM, EDR etc.)
- **operator safety** - there is no way to distinguish between Drive Badger and ordinary Kali Linux, or to prove the fact of data exfiltration, until someone knows the proper password (and thanks to PBKDF2 algorithm, there is no way to crack it)


## Why Drive Badger uses Kali Linux?

– to leverage existing boot infrastructure (any minimal Linux would be ok)
– to leverage existing Debian systemd/udevd infrastructure – to detect hardware
– to leverage persistent encrypted partitions – secure data in case when lost&found
