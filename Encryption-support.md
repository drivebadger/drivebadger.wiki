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


Additionally, persistent partition (the one on [your USB drive](Recommended-hardware), to which exfiltrated files are saved) can be encrypted using [LUKS](LUKS-performance) to improve operator safety (there is no way to distinguish between Drive Badger and ordinary [Kali Linux](Kali-Linux) Live drive, or to prove the fact of data exfiltration, until someone knows the proper password).