## Overview

Drive encryption is becoming something more and more common in recent years. Since 2018, when GDPR became enforceable, drive encryption became a de facto standard for laptops and mobile devices, securing corporate data in case of eg. device theft.

Drive Badger supports 4 most important drive encryption schemes (see the below table). Obviously, to exfiltrate data from computer with encrypted drive, you need the encryption key (in most circumstances, either user password, or recovery key). Drive Badger automates storage and management of such keys - but **it is up to you to obtain and configure them before the attack** (eg. buy them from disgruntled IT employee).

Additionally, Drive Badger ensures operator safety by encrypting its persistent partition (the one on [your USB drive](Recommended-hardware), to which exfiltrated files are saved) using [LUKS](LUKS-performance). In case of [getting caught](Frequently-Asked-Questions-(legal)), there is no way to distinguish between Drive Badger and ordinary [Kali Linux Live](Kali-Linux) drive, or to prove the fact of data exfiltration, until someone knows the proper password. 


## Supported encryption schemes

Currently Drive Badger supports the following drive encryption schemes:


| Encryption | Supported | Not supported  |
| ---------- | ----------| -------------- |
| [Bitlocker](Encryption-support-(Bitlocker))  | - recovery key | - user password |
|  |  | - PIN |
|  |  | - FVEK file |
|  |  | - TPM interaction |
| [Apple FileVault](Encryption-support-(FileVault))  | - APFS filesystems | - HFS+ filesystems |
|  | - user password |  |
|  | - recovery key |  |
| [LUKS](Encryption-support-(LUKS))  | - user password | - keyfile |
|  | - all 8 keyslots |  |
| [VeraCrypt](Encryption-support-(VeraCrypt))  | - system partitions | - non-system partitions |
|  | - user password | - TrueCrypt partitions |
|  |  | - hidden partitions |
|  |  | - entire system drives |
|  |  | - PIN |
|  |  | - keyfile(s) |


## Encryption key storage

Drive Badger uses 2 types encryption keys:
- keys assigned to given drive (matched by model and serial number)
- unassigned keys

Algorithm of mounting a new drive is very simple:
- get the drive serial number
- load the keys (using `get-drive-encryption-keys.sh` script, see below), with keys assigned to given drive at the start, and removed from the rest of the list (in case if duplicated)
- iterate keys, until the right key is found
	- if there was a key assigned to this drive, it will be found again at the first try
- when key is found, save it to local file in exfiltration directory, and use `save-drive-encryption-key.sh` script (see below) to assign it with the current drive

#### Keys assigned to given drive

Such keys are stored in so called "keys directory" - which is simply a directory on persistent partition, that contains multiple files, one per hard drive serial number and encryption scheme.

Most of such files contain exactly 1 key, which is valid for all encrypted partitions on the same drive. However in some rare scenarios, each partition can be encrypted with different key - then such files contain multiple keys, 1 per line.

#### Keys directory location

Keys directory location and behaviour differs between Drive Badger and [Mobile Badger](https://github.com/drivebadger/mobilebadger/wiki) modes:

1. In Drive Badger mode, keys directory location is pointed by script `/opt/drivebadger/internal/kali/get-keys-directory.sh` - and it is relative to persistent partition mount point, and created automatically if not exists.

2. Mobile Badger doesn't support target drive encryption, so for operator safety, there are some differences:
	- keys directory **needs to be created manually** on target drive, as `.support/.keys`, `.files/.keys` or `files/keys` subdirectory
	- if no such directory is found, then fallback `/etc/drivebadger/keys` is used

So the operator can decide, if he wants to keep drive keys on unencrypted target drive, or on (also unencrypted) internal SD card.


#### Unassigned keys

Unassigned keys, are the keys provided in [configuration repositories](Configuration-repositories), in `/opt/drivebadger/config/keys-*/*.keys` files, or more exactly:

- `bitlocker.keys` files for [Bitlocker](Encryption-support-(Bitlocker))
- `veracrypt.keys` files for [VeraCrypt](Encryption-support-(VeraCrypt))
- `luks.keys` files for [LUKS](Encryption-support-(LUKS))
- `filevault.keys` files for [Apple FileVault](Encryption-support-(FileVault))

There can be multiple such files - eg. one per department, building storey etc.



## Scripts

There are 3 scripts to operate on such keys:
- `get-drive-encryption-keys.sh`
- `save-drive-encryption-key.sh`
- `show-key-stats.sh`


## Statistics

