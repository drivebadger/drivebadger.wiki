Currently Drive Badger supports the following drive encryption schemes:

- [Bitlocker](Bitlocker-support) (using recovery keys)
- [Apple FileVault](FileVault-support) (using recovery keys and user passwords)
- [LUKS](LUKS-support) (using passwords for all 8 key slots)

Additionally, persistent partition (the one on [your USB drive](Recommended-hardware), to which exfiltrated files are saved) can be encrypted using [LUKS](LUKS-performance) to improve operator safety (there is no way to distinguish between Drive Badger and ordinary [Kali Linux](Kali-Linux) Live drive, or to prove the fact of data exfiltration, until someone knows the proper password).