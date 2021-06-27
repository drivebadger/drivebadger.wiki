Currently Drive Badger supports the following drive encryption schemes:

- [Bitlocker](Encryption-support-(Bitlocker)) (using recovery keys)
- [Apple FileVault](Encryption-support-(FileVault)) (using recovery keys and user passwords)
- [LUKS](Encryption-support-(LUKS)) (using passwords for all 8 key slots)
- [VeraCrypt](Encryption-support-(VeraCrypt)) (using passwords)

Additionally, persistent partition (the one on [your USB drive](Recommended-hardware), to which exfiltrated files are saved) can be encrypted using [LUKS](LUKS-performance) to improve operator safety (there is no way to distinguish between Drive Badger and ordinary [Kali Linux](Kali-Linux) Live drive, or to prove the fact of data exfiltration, until someone knows the proper password).